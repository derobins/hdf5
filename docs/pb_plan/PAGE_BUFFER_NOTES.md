# Page buffer (H5PB): critique and adaptation notes

Date: 2026-11-19. Status: for discussion. If the recommendation in section 5
is accepted, a plan document follows.

Method: `src/H5PB.c` (1575 lines), `H5PBpkg.h`, `H5PBprivate.h`, their
callers, `test/page_buffer.c` and `testpar/t_file.c` were read on `develop`
@ eaeb113f091. **Nothing was built or run.** Every defect below was found by
inspection and none has a reproducer yet. Each is marked:

- **[sure]**: follows directly from the code on the page.
- **[likely]**: the code is wrong, but reaching it depends on caller
  behaviour I traced only partly.
- **[check]**: a hazard that needs a test to confirm or dismiss.

Related documents: `docs/vfd_swmr_plan/VFD_SWMR_PLAN.md` (section 4,
"Project A") and its companion notes; the parallel sketch
`docs/vfd_swmr/VFD_SWMR_Parallel_Page_buffer_sketch_260601.docx`.

## 1. Summary

- The current page buffer is small and works for the cases its tests cover,
  but it has several real defects. Most are in the raw-data paths and in the
  error paths. The worst are a wrong-data read, an unchecked page-boundary
  overrun on metadata writes, and incomplete invalidation when file space is
  freed.
- Its tests exercise a narrow slice: aligned or single-page I/O through
  `H5F_block_read/write`, checked by peeking at the skip list. There is no
  error injection, no randomized test, and no way to run the rest of the
  library's tests with the page buffer on.
- The parallel code inside it is dead. `H5F_open` refuses a page buffer on
  any MPI file, the parallel test is compiled out, and what remains would not
  be correct if switched back on.
- Parallel HDF5 and VFD SWMR need the same three things the current design
  cannot offer: control over *when* a dirty page may reach the file,
  entries larger than a page, and a buffer that may exceed its size limit.
  That argues for a new core, not an extension.
- **Recommendation:** fix the defects on develop first as small PRs with
  tests, then build a new metadata-centred core around a *write gate*, with
  parallel and VFD SWMR as two clients of it. Details in section 5.

## 2. How it works today

- One `H5PB_t` per file, created in `H5F_open` when the fapl asks for a page
  buffer and the file uses paged aggregation.
- Entries are single pages, indexed by a skip list keyed on page address,
  with an LRU list for eviction. A second skip list (`mf_slist_ptr`) records
  pages that `H5MF` has just allocated, so the first write can skip the read.
- `H5F_block_read/write` call `H5PB_read/write`. Global heap I/O is mapped to
  raw data first.
- I/O of a page or more goes to the accumulator. For metadata that is the end
  of it. For raw data, the buffer then patches any overlapping pages it holds
  (read: copy dirty pages over the result; write: update partial pages, drop
  full ones).
- I/O smaller than a page goes through the buffer. Metadata is assumed to sit
  inside one page. Raw data may straddle two.
- Eviction (`H5PB__make_space`) takes the LRU tail, skipping over the
  protected population when the min-metadata or min-raw-data count is in
  force, and writes the page if dirty. If nothing can be evicted the I/O goes
  straight to the VFD.
- `H5PB_remove_entry` drops a metadata page when `H5MF__sect_small_merge`
  frees a whole page. `H5PB_update_entry` is a parallel-only hook from the
  metadata cache.

## 3. Critique

### 3.1 Correctness

| # | Where | Finding | Conf. |
|---|---|---|---|
| C1 | `H5PB_read`, large raw read, `H5PB.c:772-827` | The loop walks the skip list with `H5SL_next` and assumes the next buffered page is the next page of the request. If the buffer holds pages 0 and 2 of a read over pages 0 to 3, then at `i == 1` the node is page 2. Debug builds hit `assert(page_entry->addr == search_addr)`. Release builds copy page 2's data into page 1's slot of the caller's buffer if page 2 is dirty. Silent wrong data. | sure |
| C2 | Same loop, `H5PB.c:818-823` | A fully covered middle page is copied to `buf + i * page_size`. That is only right when `addr` is page-aligned. For an unaligned read the correct offset is `i * page_size - (addr - first_page_addr)`. The data lands in the wrong place and the copy can run past the end of the caller's buffer. | sure |
| C3 | `H5PB_write`, small metadata path, `H5PB.c:1069-1072`, `1171`, `1229-1231`, `1292` | Metadata is forced to `num_touched_pages = 1` with no check that `offset + size` fits in the page. A sub-page metadata write that crosses a page boundary overruns the page's heap buffer on a hit, and on the new-page path passes a wrapped length to `memset`. #4279 added a clamp for exactly this on the read side only. The RFC notes say extensible-array and fixed-array data-block pages do cross page boundaries. | likely |
| C4 | `H5PB_read`, same case, `H5PB.c:855-856`, `930-931` | The #4279 clamp turns an overrun into a short read with no error. The tail of the caller's buffer is left unfilled. Harmless for speculative reads, wrong for anything else that crosses a boundary. | sure |
| C5 | `H5MFsection.c:740`, `H5PB_remove_entry` | Invalidation on free covers one path (two small sections merging into a whole page) and only metadata. A dirty raw page whose space is freed stays in the buffer. If that space is then reused by a large *metadata* allocation, which is written around the buffer, the stale dirty page is written over it at eviction or flush. Other free paths (shrink at EOA, large-section frees) never reach the page buffer. | check |
| C6 | `mf_slist_ptr`, `H5PB.c:525`, `1217` | A "new page" record is removed only by the first sub-page write to that page. If the page is freed first, the record goes stale (the `MSC` comment admits this). If the space is later covered by a large raw allocation, written once with a large write, then partly rewritten with a small write, the small write finds the stale record, zero-fills the page instead of reading it, and the flush destroys the earlier data. The record also carries the old allocation's type, so the page is counted in the wrong population. Records for pages that are never written through the small path are kept until close. | check |
| C7 | `H5PB_read:913`, `H5PB_write:1263`, `H5PB__write_entry:1555` | Three off-by-one EOA tests: a page starting exactly at EOA is treated as inside the file and gets a zero-length read or write. | sure |
| C8 | `H5PB_read:902-922` | A page that straddles EOA is read short into a `malloc`'d page, so the rest of the page is uninitialized. If the EOA later moves and the page is dirtied, those bytes go to the file. The write path uses `calloc` and is fine. | likely |
| C9 | `H5PB_print_stats:262` | Raw hit rate subtracts `bypasses[0]` (metadata) and divides by zero when accesses equal bypasses. | sure |
| C10 | `H5PB_write:1036` | `if (H5PB_update_entry(...) > 0)` can never report failure. Dead code today (see 3.3). | sure |

Notes on these:

- C1 and C2 need a raw read of a page or more over a region where sub-page
  writes left dirty pages behind. The dataset sieve buffer hides this for
  most contiguous I/O, which is probably why it has survived. Nothing in
  `test/page_buffer.c` appears to do an unaligned multi-page read across a
  gap.
- C3 is the one to confirm first. If it is reachable it is heap corruption in
  a default-format file with a large chunk index and the page buffer on.
- C5 and C6 are the same root problem: the page buffer learns about
  allocation and free through two narrow hooks, and correctness depends on
  every other path happening not to matter.

### 3.2 Robustness

- **Leaks on every error path that allocates.** `H5PB_read` and `H5PB_write`
  allocate a page (and in `write` an entry, or take one out of
  `mf_slist_ptr`) and then have six or so `HGOTO_ERROR` exits with no
  cleanup under `done:`. `H5PB__make_space` unlinks the victim before
  writing it, so a failed write leaks the entry and loses the dirty data.
- **`H5PB_dest` gives up if the flush fails.** Everything is leaked and
  `f_sh->page_buf` is left pointing at a half-flushed buffer during file
  close.
- **The size limit is an assert.** `H5PB__insert_entry` asserts the buffer is
  not over `max_size`; release builds have no check.
- **`H5PB__make_space` relies on reasoning that is nowhere checked.** The
  "walk toward the head" loops stop at the head and evict whatever is there.
  It is safe only because of arithmetic about the two minimum counts that
  holds when the buffer is exactly full. The asserts that guard it compare
  for equality with `max_size`.
- **Three I/O routes with no stated rule.** Large I/O goes through the
  accumulator; page loads, page writes and the "can't make space" fallback
  call `H5FD_read/write` directly. This is safe only while large and small
  allocations never share a page, which is an `H5MF` property the page
  buffer neither asserts nor documents.
- **Type punning.** `H5PB_entry_t.type` is declared `H5F_mem_page_t` but
  holds an `H5FD_mem_t`, cast in and out. It works because the low enum
  values coincide.
- **One `write` call per page at flush.** No vector I/O, no coalescing of
  adjacent pages.
- **Statistics are `unsigned`**, fixed by the public
  `H5Fget_page_buffering_stats` signature, and count inconsistently: a large
  raw I/O is both a bypass and an access; hits and misses are per page while
  accesses are per call.
- **The LRU macros have no sanity checks**, and `H5PB__PREPEND` depends on the
  entry's `prev` already being NULL.
- **Six functions carry "created without documentation ... my best
  understanding of Mohamad's intent"** headers. The eviction policy has never
  been written down by someone who knew it.

### 3.3 Parallel remnants

- `H5F_open` fails with "page buffering is disabled for parallel" for any VFD
  with `H5FD_FEAT_HAS_MPI` (`H5Fint.c:2058-2078`), so no `H5PB_t` exists on
  an MPI file.
- `H5PB_read`, `H5PB_write` and `H5PB_enabled` still carry
  `#if 1 bypass_pb = true` blocks with the old one-process test under
  `#else` and the comment "why this stopped working ?".
- The old scheme was: cache metadata reads in pages, write metadata around
  the buffer, and patch pages from the metadata cache through
  `H5C__UPDATE_PAGE_BUFFER_FLAG` (`H5Cmpio.c:835`, `866`, `1227`;
  `H5Centry.c:770`). That keeps a rank's pages current only for entries no
  larger than a page, and only for writes that rank's cache is told about.
- `testpar/t_file.c:test_page_buffer_access` checks that the two opens fail.
  The rest of the test is under `#ifdef PB_OUT`.
- None of this is a base to build on. It should be removed when the new
  parallel support goes in.

### 3.4 Test coverage

What exists: `test/page_buffer.c`, 2319 lines, seven tests (argument
checking, raw data handling, LRU, min thresholds twice, stats, fapl tolerance
at open). `test/fheap.c` and `test/select_io_dset.c` each turn the page
buffer on in one place.

Gaps:

- **Tests are tied to the implementation.** `test/page_buffer.c` has about
  100 references to `slist_ptr`, the LRU fields and the two counts. A new
  index breaks them even if behaviour is unchanged. (This affects the "tests
  pass unchanged" exit test for stage A1 in the SWMR plan.)
- **One geometry.** Almost everything uses an 800-byte page, int-sized
  offsets and `H5FD_MEM_DRAW` or `H5FD_MEM_SUPER`. Unaligned multi-page raw
  reads, two-page straddles under eviction pressure, and metadata near a page
  end are not covered.
- **No test through the real clients** beyond a few datasets. Nothing with
  extensible or fixed array indices, fractal heaps under churn, or file space
  being freed and reused.
- **No error injection.** None of the leak paths in 3.2 can be reached.
- **No randomized or model-based test.** A page buffer is an ideal target: a
  random stream of reads, writes, allocations, frees and flushes checked
  against a plain in-memory image of the file would have caught C1, C2 and
  probably C5 and C6.
- **No "whole test suite with the page buffer on" mode.** There is no
  equivalent of the VFD test runs for paged aggregation plus a page buffer.
- **No EOA or EOF edge cases, no read-only files, no multiple opens of one
  file.**
- **`H5PB_update_entry`, `H5PB_print_stats` and `H5PB_add_new_page` have no
  direct test.** `H5PB_remove_entry` is reached only through `fheap.c`.
- **Parallel: nothing**, as above.
- **Skipped entirely for multi and split drivers.**

## 4. What parallel HDF5 and VFD SWMR need

### 4.1 Requirements side by side

| Need | VFD SWMR writer | Parallel (2026 sketch) | Today |
|---|---|---|---|
| Hold a dirty page back from the file | Until tick + `max_lag` | Until the next sync point, on every rank | No. Any miss can evict and write any dirty page. |
| List the pages dirtied since some point | Per tick, to build the shadow file index | Per sync point, for the "flushed pages" broadcast | No. |
| Mark a dirty page clean without writing it | No | Yes, on every rank but rank 0 | Only the `update_entry` remnant. |
| Buffer may exceed its configured size | Yes, with a pressure signal for an early tick | Yes, with a pressure signal for an early sync point | No. |
| Entries larger than a page | Yes, multi-page metadata must be held too | Yes. If rank 0 alone writes, other ranks must put large entries somewhere. | No. Large metadata goes around the buffer. |
| Complete invalidation on free | Yes | Yes | No (C5, C6). |
| Raw data pages | Bypassed in the 2022 code | Excluded: any rank may write any raw page | Yes, and the source of most defects above. |
| Page size | Small (4 KiB) | File-system block (1 to 16 MiB) | Whatever the file was created with. |

The first six rows are the same list. The last two are where the two
clients differ, and neither difference has to be solved inside the buffer:

- Raw data: both want a metadata-only buffer.
- Page size: it is a property of the file, set at creation. It only becomes
  a conflict when one file is both parallel and VFD SWMR, which the SWMR plan
  has ruled out of scope. The sketch's stacked or dual-page-size buffers are
  not needed until that changes.

### 4.2 One mechanism: a write gate

The SWMR plan proposes "epochs" (retention, write hold, pressure). That is
the right idea. Parallel needs two things it does not list, so I would state
the mechanism slightly differently:

1. **Write gate.** Each dirty entry has a `hold_until` value and the buffer
   has a `horizon`. An entry may be written to the file only when
   `hold_until <= horizon`. Eviction only considers clean entries and dirty
   entries that pass the gate. If none qualify the buffer grows.
   - Serial: `hold_until` is always 0. Behaviour as today.
   - SWMR writer: `hold_until` is the tick at which the page may reach the
     HDF5 file; `horizon` is the current tick.
   - Parallel: every dirty entry is held; the horizon moves only inside a
     sync point, and only on the rank that writes.
2. **Dirty set since a mark.** The client can enumerate entries dirtied since
   it last asked, and those entries cannot be dropped until it has.
3. **Mark clean without writing**, for a list of entries or for all of them.
4. **Pressure.** The buffer reports bytes held above its limit so the client
   can end a tick or call a sync point early.
5. **Invalidate a range**, called from one place in `H5MF` that every free
   path goes through. This replaces `H5PB_remove_entry`. An explicit "this
   range is newly allocated" call replaces `mf_slist_ptr`, with the record
   cancelled by invalidate.
6. **One I/O seam.** All file reads and writes the buffer makes go through a
   single pair of internal functions, so tests can substitute a fake file
   and inject errors, and the parallel client can choose independent or
   collective I/O.

The buffer knows nothing about ticks, ranks or MPI. That matches design
principle 6 of the SWMR plan.

### 4.3 Parallel on top of it

Following the sketch, with one simplification for a first version.

- Metadata only. Raw data never enters the buffer, so selection and vector
  I/O for raw data need no change.
- Between sync points no rank writes a dirty page. Ranks may load pages and
  evict clean ones.
- At a sync point, after the barrier:
  1. Every rank flushes its dirty metadata cache entries into its own page
     buffer. No file I/O.
  2. Rank 0 writes dirty pages.
  3. The other ranks mark the same pages clean.
- **Simplification (inference, to be verified):** because every rank sees the
  same sequence of dirty metadata and step 1 empties every cache, the dirty
  page sets are identical on all ranks after step 1. If rank 0 writes either
  all dirty pages or none, the other ranks can mark all or none clean and no
  list needs to be broadcast. "None until the buffer is over its limit or the
  file is flushed" is the sketch's preferred behaviour anyway. Partial
  flushes with a broadcast list can come later if they are worth it.

Things this changes outside H5PB, which the plan document must cover:

- **Metadata cache sync points.** Today only the writing ranks flush, and the
  rest mark entries clean from a broadcast list. With a page buffer, every
  rank serializes every dirty entry at every sync point. That is CPU on all
  ranks in exchange for less file I/O. It needs measuring.
- **Metadata write strategies.** "Distributed" has every rank write a share
  of the entries. With pages, an entry is no longer the unit of I/O. The
  first version should support process-0-only and reject the other.
- **Collective metadata writes** (`H5Cmpio.c:1053`, a vector write that goes
  around the buffer) are rejected with a page buffer today and should stay
  rejected at first.
- **Page loads.** A rank that applies a small write to a page it does not
  hold must read the page first. With megabyte pages on many ranks this is
  the cost the sketch proposes to avoid by broadcasting pages from rank 0.
  Leave that for later, but keep the I/O seam able to do it.
- **`H5C__UPDATE_PAGE_BUFFER_FLAG` and `H5PB_update_entry`** become
  unnecessary and should be removed.
- **EOF.** `H5FD_get_eof` is not reliable under MPI, so "is this page beyond
  the end of the file" must come from the EOA and from the "newly allocated"
  call, never from EOF.

### 4.4 VFD SWMR on top of it

As in the SWMR plan, stages A3 and B. The mapping is direct:

- Tick list = dirty set since the last mark.
- Delayed write = `hold_until = tick + max_lag` on pages that need it.
- `pb_expansion_threshold` = pressure.
- Multi-page metadata entries are held and listed like single pages.
- The reader side does not use the page buffer for its tick logic.

The only addition from these notes is that the gate should be one mechanism
shared with parallel, with "mark clean without writing" included from the
start so parallel does not need a second design.

## 5. Recommendation

**Fix develop first, then replace the core. Do not extend the current code
and do not port the 2022 `H5PB.c`.**

Reasons:

- The current structure cannot hold a page back, cannot grow, and cannot
  hold a multi-page entry. Those are the three things both clients need.
  Adding them means rewriting `read`, `write` and `make_space`, which is the
  whole file.
- The port notes record what happened when tick logic was grafted onto this
  code.
- The 2022 code is three times the size, has SWMR knowledge throughout, and
  its own list of "must fix" comments.

Proposed order:

1. **P0: confirm and fix on develop, as small PRs.** A reproducer for each of
   C1, C2, C3, C5, C6. Fixes for those that are real, plus C7 to C9 and the
   error-path leaks. These are worth doing whatever happens next, and the
   reproducers become regression tests for the new core.
2. **P1: test infrastructure.**
   - Tests that check behaviour through a small query API (page present,
     dirty, counts) so they survive a change of index.
   - A randomized model test against an in-memory file image.
   - An I/O seam with error injection.
   - A way to run the existing library tests with paged aggregation and a
     page buffer forced on.
3. **P2: new core, serial behaviour only.** Variable-size entries, hash
   index, separate links per list, invalidate and new-range calls wired into
   `H5MF`, sanity checks under `NDEBUG`. Multi-page metadata enters the
   buffer.
4. **P3: the write gate** (section 4.2, items 1 to 4), driven in tests by a
   trivial client.
5. **P4a: VFD SWMR** (Project B in the SWMR plan) and **P4b: parallel**
   (section 4.3). Independent of each other. Each is a client of P3.

This is the SWMR plan's Project A with three changes: bug fixes pulled ahead
as their own step, test infrastructure made a stage of its own, and the
epoch mechanism widened so parallel is a client from the start instead of an
optional stage A4.

### Decisions needed before a plan can be written

All five were settled on 2026-11-19; see section 1 of `PAGE_BUFFER_PLAN.md`.
The text below is kept as the reasoning behind them.

1. **Raw data pages.** My recommendation: the new core is metadata-only when
   a write gate is in use (SWMR or parallel), and keeps single-page raw
   entries for plain serial files so that existing users, ROS3 in
   particular, see no change. The large-I/O overlay code (C1, C2) is
   rewritten, not carried over. The alternative is to drop raw pages
   entirely, which is simpler but changes behaviour for current users.
2. **Is parallel in or out?** Section 4.3 is a sketch. If parallel is only a
   "leave room for it" goal, P3 still includes mark-clean and the I/O seam,
   and P4b is deferred.
3. **Parallel and VFD SWMR on the same file** stays out of scope, so the page
   size conflict is not addressed. Confirm.
4. **Where P0 lands.** Straight to develop as bug fixes, or held on the
   project branch.
5. **Metadata write strategy under parallel:** process-0-only for the first
   version, as suggested above?

## 6. Not checked

- Nothing was compiled or run. Every finding in section 3 needs a
  reproducer.
- C3: I did not trace an extensible-array or fixed-array write down to
  `H5PB_write` to confirm the sizes and offsets that reach it.
- C5 and C6: I did not trace every `H5MF` path to confirm which free and
  reuse sequences are possible, in particular whether a freed small raw page
  can be reused by a large metadata allocation without passing through
  `H5MF__sect_small_merge`.
- The claim in 4.3 that dirty page sets are identical across ranks after a
  full cache flush rests on the parallel metadata cache's invariants as the
  sketch describes them. I did not verify it against `H5ACmpio.c` and
  `H5Cmpio.c`.
- `H5SL` behaviour with `haddr_t` keys was taken as documented.
- The 2022 `H5PB.c` was not re-read for these notes; statements about it come
  from the companion notes in `docs/vfd_swmr_plan`.
