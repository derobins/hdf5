# Page buffer rework plan

Draft 1, 2026-11-19. Status: for discussion.

Background and evidence: `PAGE_BUFFER_NOTES.md` in this directory. Finding
numbers (C1 to C10) refer to section 3.1 of the notes.

Relation to `docs/vfd_swmr_plan/VFD_SWMR_PLAN.md`: this plan replaces
"Project A" (section 4) of that document, which now points here. Project B
(VFD SWMR) is unchanged and becomes a client of stage P3.

## 1. Decisions

| Topic | Decision |
|---|---|
| Approach | Fix defects on develop first, then build a new core. No extension of the current `H5PB.c`, no port of the 2022 one. |
| Raw data | Single-page raw entries are kept for plain serial files. The buffer is metadata-only whenever the write gate is in use (VFD SWMR or parallel). |
| Parallel | In scope, as a stage of this project. |
| Parallel + VFD SWMR on one file | Out of scope. The page size conflict in the 2026 sketch is not addressed. |
| Bug fixes | One branch per bug off develop, merged to develop, then picked up by the page buffer branch when it rebases. |
| Parallel metadata write strategy | Process-0-only in the first version. The general case comes later. |
| Compatibility | Public API (`H5Pset_page_buffer_size`, `H5Fget_page_buffering_stats`, `H5Freset_page_buffering_stats`) and serial behaviour are kept. No file format change. |

## 2. Principles

1. **Every defect gets a failing test before its fix.** If no test can be
   made to fail, the finding is closed as "not reproduced" with a note
   saying why.
2. **The page buffer knows nothing about ticks, ranks or MPI.** It offers
   the write gate; clients drive it.
3. **Tests check behaviour, not data structures.** They use a small query
   API, so the index can change underneath them.
4. **All file I/O the buffer does goes through one seam** that tests can
   replace.
5. **Each stage leaves develop's tests passing** with the page buffer both
   off and forced on.
6. **Rebase on develop often.**

## 3. Branches

- `develop`: receives every P0 fix through its own PR.
- One short-lived branch per P0 bug, off develop.
- `feature/page-buffer-rework`: created at the start of P1,
  rebased on develop as P0 fixes land.
- VFD SWMR and parallel client branches sit on top of the page buffer
  branch and rebase onto it.

When the page buffer branch merges to develop is decided at the end of P2
(section 6).

## 4. Stages

### P0: confirm and fix defects on develop

Each row is one branch and one PR: a reproducer, then the fix. Order is by
severity.

| Item | Finding | Reproducer |
|---|---|---|
| P0.1 | C3: metadata write across a page boundary overruns the page | Unit test with `H5F_block_write` of a sub-page metadata block that straddles a boundary. Then trace whether extensible or fixed array data-block pages reach it. |
| P0.2 | C1: large raw read with a gap between buffered pages | Dirty pages 0 and 2, read pages 0 to 3, compare with expected data. |
| P0.3 | C2: unaligned large raw read over a dirty middle page | Same shape, unaligned start. |
| P0.4 | C5: dirty raw page survives a free and is written over reused space | `H5MF` alloc, small write, free, large metadata alloc and write, flush, read back. |
| P0.5 | C6: stale "new page" record zero-fills live data | Alloc small page, free without writing, large raw alloc over it, large write, small write, flush, read back. |
| P0.6 | Error-path leaks in `H5PB_read`, `H5PB_write`, `H5PB__make_space`; `H5PB_dest` after a failed flush | Needs I/O failure. Use a test VFD that fails on demand, or defer the test to P1 and land the fix by inspection. |
| P0.7 | C7, C8: EOA off-by-one and the uninitialized page tail | Unit tests at and across the EOA. |
| P0.8 | C4: silent short read across a page boundary | Decide the behaviour first: split the read or return an error. Depends on what P0.1 finds about who does this. |
| P0.9 | C9, C10 and the statistics inconsistencies | Small. May be folded into one PR. |

Notes:

- P0.1 comes first because its answer shapes P0.8 and the multi-page work in
  P2.
- P0.4 and P0.5 may be fixed on develop with a narrow patch (invalidate on
  the paths found), knowing P2 replaces the mechanism.
- Nothing has been built yet. The first task is a debug build and a run of
  `test/page_buffer.c` to establish a baseline.

Exit: each finding is fixed on develop with a regression test, or closed as
not reproduced.

### P1: test infrastructure

On the page buffer branch. No behaviour change.

| Item | Content |
|---|---|
| P1.1 | Query API for tests: is a page present, is it dirty, entry and byte counts by population. Rewrite `test/page_buffer.c` to use it in place of `slist_ptr`, the LRU fields and the counts. |
| P1.2 | I/O seam inside H5PB: one read function and one write function for all file access the buffer makes. A test backend that keeps the file in memory and can fail on a chosen call. |
| P1.3 | Randomized model test: a seeded stream of reads, writes, allocations, frees, flushes and reopen, checked against a plain in-memory image. Seed printed on failure. A short run in the normal test pass, a long run available by option. |
| P1.4 | A way to run the library's existing tests with paged aggregation and a page buffer forced on (an environment switch read by `h5_fileaccess()` and the fcpl helpers, or a CMake test variant). List the tests that cannot run this way and why. |
| P1.5 | I/O-free microbenchmark of lookup, insert and evict at 1e3 to 1e5 entries, for comparing the old and new cores. |
| P1.6 | More geometries in the unit tests: several page sizes, unaligned offsets, straddles under eviction pressure, read-only files, EOA edges. |

Exit: all of the above pass on the current core with the P0 fixes. Anything
P1.3 or P1.4 finds goes back to P0 as a new bug branch.

### P2: new core, serial behaviour

| Item | Content |
|---|---|
| P2.1 | Entry struct and index: variable-size entries, hash index, separate links for each list an entry can be on. Sanity checks compiled in unless `NDEBUG`. |
| P2.2 | Metadata path: single pages plus multi-page entries held as one entry. Large metadata no longer goes around the buffer. The accumulator's role with a page buffer present is settled here (expected: unused). |
| P2.3 | Sub-page metadata that crosses a page boundary: handled as decided in P0.8. |
| P2.4 | Raw path: single-page entries only. Large raw I/O goes to the file and patches or drops overlapping pages, rewritten from scratch with the P0.2 and P0.3 tests as its regression suite. |
| P2.5 | `H5MF` interface: one "invalidate range" call reached by every free path, one "range is newly allocated" call. `H5PB_remove_entry`, `H5PB_add_new_page` and `mf_slist_ptr` go away. |
| P2.6 | Eviction policy written down and implemented: LRU with the two minimum populations, limit enforced in release builds. |
| P2.7 | Flush with vector I/O or coalescing of adjacent pages, if the benchmark shows it matters. |
| P2.8 | Remove the dead parallel code: `bypass_pb` blocks, `H5PB_update_entry`, `H5C__UPDATE_PAGE_BUFFER_FLAG`. The open-time refusal for MPI files stays until P4b. |
| P2.9 | Statistics: same public numbers with a stated definition of each. |

Exit: P1 tests pass unchanged; the forced-on run of the library tests
passes; the microbenchmark shows no regression against the old core.

This is the stage that changes behaviour for existing users and needs the
closest review.

### P3: the write gate

| Item | Content |
|---|---|
| P3.1 | Gate: per-entry `hold_until`, buffer `horizon`. Eviction and flush only write entries that pass. The buffer grows when nothing can be evicted. |
| P3.2 | Dirty set since a mark: enumerate, and retain until the client has. |
| P3.3 | Mark clean without writing, for a list or for all. |
| P3.4 | Pressure: bytes held above the limit, readable by the client. |
| P3.5 | Metadata-only mode: when a gate client is attached, raw I/O bypasses the buffer entirely and `H5PB_enabled` says so. |
| P3.6 | Close and flush semantics with held entries: what the buffer does if asked to shut down while entries are held. |

All of it is driven in tests by a trivial client with no SWMR or MPI code.
The model test from P1.3 is extended with gate operations.

Exit: unit tests step the horizon by hand and check which entries may be
written, evicted or dropped. With no client attached, behaviour and
benchmark are unchanged from P2.

### P4a: VFD SWMR client

Project B of `VFD_SWMR_PLAN.md`. Not planned here. It needs from this
project: P3.1 to P3.6 and multi-page entries (P2.2).

### P4b: parallel client

| Item | Content |
|---|---|
| P4b.0 | Verify the assumption that dirty page sets are identical on all ranks after every rank flushes its metadata cache at a sync point. Read `H5ACmpio.c` and `H5Cmpio.c`; write the argument down. If it fails, P4b.3 needs a broadcast list from the start. |
| P4b.1 | Open: allow a page buffer on an MPI file in metadata-only mode. Reject distributed metadata writes and collective metadata writes with a clear error. |
| P4b.2 | Sync point: after the barrier, every rank flushes its dirty cache entries into its page buffer. |
| P4b.3 | Rank 0 writes all dirty pages or none; the other ranks mark all or none clean. "None" until pressure, file flush or close. |
| P4b.4 | Pressure from the page buffer feeds the metadata cache's sync point trigger. |
| P4b.5 | Flush and close: collective, same pattern as a sync point with "all". |
| P4b.6 | Page loads on every rank through the I/O seam, independent reads. EOF is never consulted under MPI. |
| P4b.7 | Tests: replace the compiled-out section of `testpar/t_file.c`; run the parallel test suite with the page buffer forced on; a rank-count sweep. |
| P4b.8 | Measure: serialization cost on all ranks at sync points, page-load cost at scale, metadata I/O count against no page buffer. |

Later, not in the first version: partial flushes with a broadcast page list,
other metadata write strategies, collective metadata writes, broadcasting
page contents from rank 0 at open.

Exit: the parallel tests pass with the page buffer on at several rank
counts, and P4b.8 has numbers.

## 5. Order and dependencies

```
P0 (bug branches -> develop) ---------------------------+
   |                                                    | new bugs found
P1 (test infrastructure) -------------------------------+
   |
P2 (new core, serial)
   |
P3 (write gate)
   |            \
P4a (VFD SWMR)   P4b (parallel)
```

- P0 and P1 overlap: P1 starts once the baseline build is established, and
  P0.6 may wait for P1.2.
- P4a and P4b do not depend on each other.
- P4b.0 is reading only and can be done at any time. Doing it during P2
  would catch a wrong assumption before P3 is designed around it.

## 6. Open points

- **When the page buffer branch merges to develop.** Options: after P2 (new
  core proven on serial files, gate added later on develop) or after P3. To
  be decided at the end of P2 on the strength of the test and benchmark
  results.
- **Accumulator.** With multi-page metadata in the buffer, the accumulator
  has nothing left to do when a page buffer is present. Confirm in P2.2 that
  it can be skipped and that nothing depends on it.
- **Multi and split drivers.** Paged aggregation is disabled for them, so
  the page buffer is too. Not changed by this plan.
- **Page buffer size semantics under a gate.** With a growing buffer,
  `H5Pset_page_buffer_size` becomes a target, not a cap. Document this in
  P3, and decide whether a hard cap is also needed.
