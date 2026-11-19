# VFD SWMR re-implementation plan

Draft 3, 2026-11-19. Status: for discussion. One design question (reader-side
pinned cache entries, section 7) is deliberately left open.

Companion notes, in the repo root:

- `VFD_SWMR_RFC_NOTES.md`: design intent across the three RFCs.
- `VFD_SWMR_2022_ARCH_NOTES.md`: the 2022 implementation.
- `VFD_SWMR_2022_TEST_NOTES.md`: the 2022 tests and where their time goes.
- `VFD_SWMR_DEVELOP_NOTES.md`: the state of develop that this lands on.
- `VFD_SWMR_PORT_NOTES.md`: bugs and lessons from `feature/vfd-swmr-port`.

## 1. Decisions so far

| Topic | Decision |
|---|---|
| Approach | Re-implement on `develop`. `feature/vfd-swmr-port` is a source of lessons and regression cases, not a code base. |
| Scope | Local POSIX first. No updater files, auxiliary process, NFS, config-string language, recovery tool, or "make believe" reader mode in the core. |
| Baseline | Not bound to the 2022 tip, the 2026 Lifeboat snapshot, or any RFC. Take whichever behaviour is more robust, or design a new one. |
| Compatibility | None owed to earlier config structs, APIs, or file formats. |
| Structure | Two projects: **A**, rework the page buffer (planned in `docs/pb_plan/PAGE_BUFFER_PLAN.md`); **B**, VFD SWMR on top of it. |
| Branches | A on `feature/page-buffer-rework` off develop. B on a separate branch on top of A. Both kept current with develop by rebasing. |
| Parallel | Out of scope for VFD SWMR. |
| Global heap | Keep develop's behaviour: global heap I/O is treated as raw data (section 5, "Global heap"). |
| Raw-data pages in the new page buffer | Kept as single-page entries for plain serial files. Metadata-only under VFD SWMR and parallel. |
| Pinned cache entries on the reader | **Open.** To be explored (section 7). |

## 2. Why re-implement: what the research found

Sources: the 2022 branch (`origin/feature/vfd_swmr`, 5ceaf920ecc), the port
branch and its removed planning docs, `origin/develop` (eaeb113f091), and the
RFCs of Feb 2020, Sept 2020 and May 2022.

- **No RFC is an authoritative spec.** The May 2022 RFC says its section 3
  "disagrees with the code in a number of places". Publication and load
  protocols, index-entry removal, minimum `max_lag`, and crash semantics are
  contradictory or missing. Deferred frees of HDF5-file space are in the code
  but in no RFC.
- **The 2022 design has unenforced edges** that a faithful port would
  reproduce (section 9 lists them as regression cases).
- **The port lost at least ten 2022 mechanisms silently** in merges, with no
  test failing. Most of its page-buffer bugs came from grafting tick logic
  onto develop's skip-list page buffer.
- **Develop has no VFD SWMR code** and has moved: `H5C.c` is split into many
  files; threading (H5TS) is rewritten with three build levels; VFD
  registration follows a new pattern; VFD value 12 is taken (15 is free);
  `H5queue.h` and `H5retry_private.h` are gone; `HD*` prefixes, `hbool_t`
  and the old `HGOTO_ERROR` form are gone.
- **The 2022 tests are slow because they sleep.** Each writer/reader
  handshake waits a fixed `(max_lag + 1) × tick_len` (3.2 s at the usual
  settings); two scenarios spend about 50 s each in pacing sleeps; writer
  flush and close sleep real ticks inside the library; scenarios run one at a
  time in a shared directory.

## 3. Design principles

1. **Write the spec first.** A short normative list of invariants, each with
   a test that names it.
2. **Time is an input.** Ticks come from a tick source (monotonic clock or
   manual calls). No library code reads the clock or sleeps except through
   one seam that tests can replace.
3. **Violations are detected, not undefined.** A reader that has fallen
   behind gets a clean error.
4. **Every hook in generic code has a named test** that fails when the hook
   is removed.
5. **Pure logic is separated from I/O and from `H5F`**, so most of the
   feature is unit-testable without a file, a second process, or a clock.
6. **The page buffer knows nothing about SWMR.** It offers generic
   mechanisms that SWMR (and later parallel) drive.
7. **Rebase on develop often**, so neither branch drifts. B rebases onto A
   after A rebases onto develop.

## 4. Project A: page buffer rework

Project A is now planned in its own document,
`docs/pb_plan/PAGE_BUFFER_PLAN.md`, with the supporting critique in
`docs/pb_plan/PAGE_BUFFER_NOTES.md`. That plan replaces the earlier text of
this section. It lives on the branch `feature/page-buffer-rework`.

What Project B needs to know about it:

- **Stages.** P0 fixes defects on develop; P1 adds test infrastructure; P2 is
  the new core for serial files, including multi-page metadata entries; P3
  is the *write gate*; P4a is VFD SWMR (Project B here); P4b is parallel
  HDF5.
- **The write gate replaces "epochs".** An entry can be held back from the
  file until a client-controlled horizon passes; the client can enumerate
  entries dirtied since a mark; the buffer reports bytes held above its
  limit. For VFD SWMR the horizon is the tick.
- **Old stage names.** A0 corresponds to P0 and P1, A1 and A2 to P2, A3 to
  P3, and A4 to P4b.
- **Raw data: decided.** Single-page raw entries are kept for plain serial
  files. The buffer is metadata-only whenever a write gate client is
  attached, so raw data bypasses it under VFD SWMR.
- **Parallel is in scope for the page buffer project**, as P4b. Parallel VFD
  SWMR remains out of scope, and B must not depend on P4b.
- **When the page buffer branch merges to develop** relative to B is decided
  at the end of P2.

## 5. Project B: VFD SWMR

### Design changes from 2022

1. **Tick source.** Monotonic clock or manual. `tick_len = 0` means manual.
   Flush and close drain write holds by advancing ticks through the seam,
   so they cost no wall time under test.
2. **Explicit retention horizon.** The shadow header carries the oldest
   valid tick. The writer recycles only below it; the reader checks it
   after reads from either file and fails cleanly when its snapshot has
   expired.
3. **Shadow file module.** Pure encode/decode. u64 page offsets, a version
   field, tick 0 reserved as invalid. One protocol: write pages, then index,
   then header; read header, index, header again. I/O through a small
   function table for fault injection.
4. **Index-entry removal in two phases:** mark as moved to the HDF5 file on
   one tick, delete on a later one unless re-dirtied.
5. **End-of-tick queue** keyed on the shared file struct, with a per-thread
   API depth count and a single flag test as the fast path for files that
   do not use the feature.
6. **Reader VFD** redirects metadata reads only, stacks on the lower VFD
   named in the fapl, shares one shadow-file descriptor per file, and
   treats a zero-byte read as an error.
7. **Per-tick delta as a seam.** End of tick produces "changed images, new
   index, new header" for a sink. The shadow file is the only sink now;
   updater files can be a second one later.
8. **Config trimmed** to what is implemented. Fields return when their
   feature does.
9. **One predicate** for "legacy SWMR or VFD SWMR" at each status-flag and
   locking check. Three port bugs were missing second clauses.

### Stages

B2 to B4 do not depend on Project A's new mechanisms and can proceed
alongside it.

| Stage | Content | Depends on | Exit test |
|---|---|---|---|
| B0 | Test harness feasibility. Can one process open the same file as writer and as reader with separate shared file structs, through a test-only seam? See below. | | A written answer with a throwaway prototype on develop, and the chosen harness design. |
| B1 | Spec: invariants, shadow format, hook checklist, error semantics. No code. | B0 | Reviewed document. |
| B2 | Config property, validation, public API stubs, tick source and clock seam, end-of-tick queue, API entry/exit hook. Nothing is published. | B1 | Tier 0 tests; microbenchmark of per-call cost on ordinary files; thread-safe and concurrency builds pass. |
| B3 | Shadow file module: format, publish, load, space allocation, deferred frees against the horizon. Fed synthetic pages. | B1 | Tier 0 and tier 2 tests. |
| B4 | Reader VFD. | B3 | Reads against hand-built shadow files: hit, miss, raw pass-through, torn header, expired snapshot. |
| B5 | Writer lifecycle: open, create, flush, close, writer end of tick, status flags and locking, deferred raw-data frees in `H5MF`. | P3 (page buffer plan), B3 | Decode the shadow file after each tick and compare page images with the writer's; hook tests. |
| B6 | Reader lifecycle: page index in the cache, reader end of tick, superblock refresh and EOA, pinned-entry mechanism. | B4, B5, section 7 | Tier 1 harness and snapshot oracle run end to end. |
| B7 | Scenario coverage: groups, attributes, dataset operations, each chunk index type, the "zoo" of object kinds, variable-length data policy, multiple files, lag tests. | B6 | Scenario matrix passes in seconds. |
| B8 | Real-clock smoke tests, stress tier, performance: overhead against no SWMR and legacy SWMR, write-to-visibility latency. | B7 | Budgets in section 6 met. |
| B9 | Optional, each its own decision: virtual datasets and "make believe" open, updater files and NFS, recovery, config strings, tool options, Windows, early end of tick on buffer pressure. | B8 | |

### B0: test harness feasibility

The fast test tier (section 6, tier 1) assumes a writer and a reader of the
same file in one process. This is unverified, and it decides how every later
stage is tested, so it comes first.

What stands in the way on develop:

- `H5F_open` searches the list of open shared files (`H5F__sfile_search`)
  using the VFD `cmp` callback and reuses the existing `H5F_shared_t`.
- A second open must agree with the first on access flags.
- File locking: the writer holds a lock, unless it drops it as legacy SWMR
  writers do.
- Process-global state that a real reader process would own separately:
  the end-of-tick queue, the API depth count, open-object tables, ID
  registries.

Questions to answer:

1. What is the smallest test-only seam that gives the reader its own
   `H5F_shared_t`? Candidates: a private fapl property that skips the shared
   file search; or a reader VFD whose `cmp` never matches a writer's file.
2. Does anything else assume one shared struct per file per process?
3. Does sharing process globals hide bugs a real two-process run would
   expose, or expose false ones?
4. Does it work on Windows and under the thread-safe build?

Outcomes:

- **Feasible:** tier 1 is in-process. Tier 3 covers what only real
  processes show (cross-process write visibility, real clock).
- **Not feasible:** tier 1 uses fork and pipes with manual ticks and
  condition-driven handshakes. Still no sleeps, but POSIX-only, and harder
  to debug.

### Global heap

Decision: keep develop's behaviour. Global heap I/O is mapped to raw data in
`H5Fio.c`. That mapping dates from the original page-buffer work (2017,
first released in 1.10.1), not from 2.0. #6686 (October 2026) extended the
same classification to page-buffer accounting.

The global heap is a hybrid: it is a metadata cache client (heap
collections are cached entries) whose I/O is classed as raw, and it holds
variable-length data and region references. The 2022 SWMR branch handled
this by treating it as metadata whenever VFD SWMR was on, so that it was
shadowed. Keeping develop's rule means, for a SWMR reader:

- Heap collections are not in the shadow file, so the reader's index diff
  never invalidates cached collections.
- Collections are rewritten in place in the HDF5 file, outside the tick
  protocol, so a reader can see a collection newer than its metadata
  snapshot, or a partly written one. To confirm: whether the collection
  format has any checksum that would detect a torn read.
- Deferred raw-data frees still protect against freed heap space being
  reused within `max_lag`.

So variable-length data through the global heap is not snapshot-consistent
under this rule, the same limitation every RFC lists as unsolved. B7 sets
and tests the policy. Starting point: the reader drops all cached global
heap collections at every tick, and the limitation is documented.

A better answer is wanted if one can be found without changing how
existing files are read or written. Anything that changes allocation or
the file format for the global heap is a compatibility risk and needs its
own review.

### Open points for B

- **Shadow I/O through the VFD layer or direct POSIX calls?** The function
  table works with either.
- **Space allocation in the shadow file:** reuse `H5MV` on top of `H5FS`,
  or a simple page-granular free list? All allocations are whole pages.
- **Idle writer.** Ticks fire only at API entry and exit, so a writer that
  stops calling the library publishes nothing. Accept and document, or add
  a tick thread later?
- **Raw-data consistency statement.** Metadata is tick-consistent; raw data
  is not ordered with it. Decide what `flush_raw_data` promises, if kept.
- **Single-writer enforcement** and stale shadow files after a crash.

## 6. Testing strategy

Target: the pull-request suite for this feature runs in about a minute, and
almost all of it is deterministic.

| Tier | What | Clock | Budget |
|---|---|---|---|
| 0 | Pure unit tests: format encode/decode with negative cases, index diff, write-hold decision, horizon arithmetic, allocator, queue ordering | None or fake | Milliseconds each |
| 1 | Writer and reader in one process, ticks stepped by hand | Manual | Seconds for the whole matrix |
| 2 | Fault injection: torn header or index, short reads, bad checksums, writer stopped at each end-of-tick step | Manual | Seconds |
| 3 | Real multi-process smoke tests, three to five, `tick_len = 1` | Real | Under 30 s in total |
| 4 | Stress and soak: many readers, index growth, long runs | Real | Nightly only |

- **Tier 1 harness.** Needs a test-only way for one process to open the
  same file as writer and as reader with separate shared file structs.
  **Feasibility is unverified**; stage B0 settles it. Fallback: fork and
  pipes, still with manual ticks.
- **Snapshot oracle.** After each writer tick the writer walks its file and
  records a digest. A reader at tick *t* must compute the same digest. One
  check serves every scenario and supports seeded random operation
  sequences.
- **Lag tests.** Hold the reader 0 to `max_lag` ticks behind: the old
  snapshot must stay readable. Beyond that: the expired-snapshot error.
- **Scenarios are tables** of steps: writer operation, tick; reader tick,
  verify.
- **Tier 3 rules.** Wait on conditions with bounded timeouts, never a fixed
  tick budget. Own directory per test, no fixed ports, safe under
  `ctest --parallel`.
- **Guards against vacuous passes.**
  - Tests are registered in CMake in the same change as the code.
  - A ctest fails if the expected feature test count is zero.
  - Each hook test is shown once to fail with its hook removed.
  - CI adds a Debug build with sanitizers.

## 7. Open question: pinned cache entries on the reader

At each reader tick, cached metadata on changed pages must be discarded or
updated. Entries pinned while an object is open (v2 B-tree, extensible and
fixed array, fractal heap, object, local heap and free-space headers) cannot
simply be evicted. In 2022 only the superblock could be refreshed in place;
other cases either evicted the whole object by tag or asserted.

Options:

| Option | Idea | Concern |
|---|---|---|
| Refresh callbacks | Each pinnable class re-decodes in place. | One hand-written partial decoder per class; must rebuild derived state. The v2 B-tree fix touched non-SWMR code paths and first caused double frees in four unrelated tests. |
| No pins across reader API calls | Close index structures at the end of each call (the 2022 chunk-index stopgap, generalised). | Cost per call; does not cover object headers of open objects. |
| Object-level refresh | Reuse the legacy `H5Orefresh` close, evict by tag, reopen path for each changed open object. | Puts SWMR logic back in the object layer, against the RFC's modularity goal; cost per tick. |

Exploration plan, before B6:

1. Inventory every pin taken on a read-only file, by class and holder.
2. Prototype each option on the two hardest cases: the v2 B-tree header and
   the object header of an open dataset.
3. Compare on: changes to non-SWMR code paths, whether completeness can be
   enforced by a test, cost per tick, and behaviour for open handles.

Whatever is chosen, each of the 30 cache classes declares its reader-tick
behaviour, and a unit test fails on any class that has not.

## 8. Hook checklist (seed for B1)

Each line becomes a named test.

- API entry and exit: end-of-tick check; depth count; skip on error exit.
- `H5F_open`: page buffer required; legacy SWMR flags rejected; writer flag
  matches access mode; config mismatch on re-open; reader does not lock;
  status-flag checks accept the feature; queue insert once per shared file.
- `H5F` flush: publishes to the shadow file.
- `H5F` close: drain, final publish, unlink, queue removal, index buffers
  freed.
- `H5AC_create`: reader flag set before the first metadata load.
- Cache index macros: page index maintained on insert, delete, move, resize.
- Superblock refresh: reader EOA follows the writer.
- Global heap: I/O stays classed as raw; reader drops cached collections at
  each tick.
- `H5MF_xfree`: deferred raw-data frees; drained at allocate, tick, close.
- `H5MF` frees invalidate page-buffer entries.
- `H5FD_cmp`: a reader-VFD file compares equal to the plain file.
- VFD registration and feature flags.

## 9. Regression cases from the 2022 code and the port

Bugs present in the 2022 design or code; each gets a deterministic test.

1. Reader re-reads the shadow header on every API call when the writer has
   not ticked (deadline left in the past).
2. Reader VFD loops forever on a zero-byte read at shadow-file EOF.
3. Reader gets stale raw data when a chunk shares a page with shadowed
   metadata.
4. Pinned entries block reader end of tick (section 7).
5. End-of-tick queue use-after-free: entries held a file handle and were
   inserted on every open of the same file.
6. Queue processing dereferences the head before testing it.
7. Off-by-one in the elapsed-ticks histogram (drop the histogram).
8. Shadow index cannot grow from zero length.
9. Writer closes before any tick: index never allocated.
10. Decode of the fapl property and of a peer-written index does not
    validate lengths and counts.
11. `H5MV`: no rollback on section-add failure; unsigned underflow in a
    section split.
12. Reader re-opens the shadow file by path on every open of the same file,
    and stalls if the writer has unlinked it.
13. Reader can see a newly extended chunk before its data. This is a
    property of the design; document it and test it as such.
14. Reader assumes a changed index entry never grows.
15. API depth counter can underflow if entry fails before the increment.

From the port, as process lessons: tests not built for months; a silent
change from a monotonic to a wall-clock tick clock; scripted conflict
resolution of about 390 files.

## 10. Deferred, with the reason

| Item | Why deferred |
|---|---|
| Updater files, auxiliary process, NFS | Separable second sink for the per-tick delta; the reader needs no change. The RFC leaves index-entry removal on NFS unresolved. |
| "Make believe" reader open | Rests on an unenforced assumption that the file is never opened for ordinary read/write or left by a crashed writer. Needed for virtual datasets; decide at B9, probably with an on-disk marker. |
| Recovery and journaling | No write-ordering rule exists in any design document. |
| Config-string language | Convenience layer. |
| Variable-length data in datasets | Global-heap data is metadata that becomes raw I/O; unsolved in every RFC. B7 sets and tests a policy (section 5, "Global heap"). |
| Parallel VFD SWMR | Out of scope. |
| Windows | 2022 tests were stubs there. Tier 0 to 2 should run on Windows by construction. |
| Object stores | Not designed. |
