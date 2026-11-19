# VFD SWMR port: lessons for a clean re-implementation

Date: 2026-11-19

Refs examined:

- `feature/vfd-swmr-port` @ `5b4db5db045` (the 2026 port, "HEAD" below)
- `origin/feature/vfd_swmr` @ `5ceaf920ecc` (the original branch, stopped July 2022, "2022" below)
- `05b54b7046` (the Lifeboat branch the port used as its reference, "the reference" below)

The port's planning documents were removed from the tree in `e2ced6d49b2`. Retrieve them with:

```
git show e2ced6d49b2^:VFD_SWMR_PORT_PLAN.md
git show e2ced6d49b2^:docs/H5PB_index_design_analysis.md
git show e2ced6d49b2^:docs/H5PB_restore_hashtable_plan.md
git show e2ced6d49b2^:docs/VFD_SWMR_config_TOML_migration_plan.md
```

Other sources: `MERGE_NOTES.md` at HEAD, the bodies of the vfd-swmr commits from 2026-06-29 to 2026-09-11, and `SKIPLIST_NOTES.md`.

**Nothing was built or run for these notes.** "Verified" means the source was checked with `git show` or `git grep`. Everything else is what the port's documents or commit messages claim.

## 0. Four findings that change how to read the rest

1. **The port's "reference" is not the 2022 branch.** The plan compares against `05b54b7046` (Lifeboat, merged 2026-06-26), which is 57 commits ahead of `origin/feature/vfd_swmr` (`5ceaf920ecc`). Verified additions since 2022: `src/H5CL*` (config language, about 2,200 lines), `test/vfd_cl.c`, `utils/vfd_swmr/crasher.c`, the recovery tool, socket-based test comms (replacing FIFOs, Dec 2025), and about 1,090 lines in `H5Fvfd_swmr.c`. `H5PB.c`, `H5FDvfd_swmr.c`, `H5MV.c` and `test/vfd_swmr.c` have identical line counts in both. So when the plan says "also present in the reference", that does not automatically mean 2022.
2. **Most page-buffer bugs are port-specific.** The 2022 `H5PB.c` is a 4,865-line hash-table rewrite. The port instead grafted tick-list and delayed-write logic onto develop's 1,575-line skip-list `H5PB.c`. A re-implementation that ports the 2022 page buffer faithfully will not hit most of the H5PB bugs below, but one that grafts onto develop's will.
3. **The plan repeatedly labels bugs "pre-existing" that the 2022 code does not have.** By "pre-existing" it usually means "present on the merged tree before this session". At least eight such cases were found (marked "verified present/handled in 2022" in class (b)).
4. **`origin/develop` contains no VFD SWMR machinery.** `src/H5Fvfd_swmr.c`, `H5FDvfd_swmr.c`, `H5MV.c` and `H5CL.c` are absent (verified). The plan's "Next steps" item 8 says the opposite; it must mean the fork's develop.

## 1. Bug catalogue

### (a) Original 2022 design or code — would recur in a faithful re-implementation

| # | Bug | Root cause | Fix (commit) | Regression test | Confidence |
|---|---|---|---|---|---|
| A1 | Reader busy-polls the shadow header on every API call | `H5F_vfd_swmr_reader_end_of_tick()` updates `end_of_tick` only inside `if (tmp_tick_num != shared->tick_num)`, so the deadline stays in the past when the writer hasn't ticked | Call moved outside the `if` (`49addf8bbd6`) | None | High; verified in 2022 `H5Fvfd_swmr.c:1198-1394` |
| A2 | Reader spins forever at shadow-file EOF | `H5FD__vfd_swmr_read()` loop `while (size > 0)` has no `bytes_read == 0` check | `e6639224863` | None identified | High; verified in 2022 |
| A3 | Reader gets stale raw data when a chunk shares a file-space page with published metadata | The shadow index is page-granular and the reader VFD redirects any read on an indexed page, including `H5FD_MEM_DRAW` | Raw-data reads skip the index lookup (`61416f12085`) | Only statistical (`expand_shrink` loop) | High; verified no DRAW exemption in 2022 |
| A4 | Reader EOT fails with "Pinned entries still need evicted?!" | Only the superblock has a `refresh` callback; reference-count-pinned headers can't be evicted (see section 3) | BT2 header (`b606844abae`), EA header (`6361d9dd6b9`) | `test_vfd_swmr_refresh_callbacks` (only checks the slot is non-NULL for 3 classes); `few_big -d 2` | High; verified only `H5F__cache_superblock_refresh` exists in 2022 |
| A5 | Use-after-free in the EOT queue; "infinite loop closing library" | Queue entries hold an `H5F_t *` and are inserted on every `H5F_open()`, including EFC/VDS re-opens, but removed once | Gated on `nrefs == 1` (`61416f12085`); then re-keyed to `H5F_shared_t` plus a sibling list (`e6639224863`), since the first gate still left the entry pointing at a closable handle | `many_small -V/-M`; existing `test_multiple_file_opens*` | High; verified 2022 `H5Fint.c:2162-2167`, `H5Fprivate.h:942` |
| A6 | NULL dereference in `H5F_vfd_swmr_process_eot_queue` | `do {...} while` dereferences `head` before testing it | Top-tested loop (`df83c523767`) | None | High (verified); low severity, the macro checks `TAILQ_EMPTY` first |
| A7 | Heap overflow in the elapsed-ticks histogram | `MIN(elapsed, nbuckets)` indexes one past the array | `df83c523767` | None | High; verified 2022 `H5FDvfd_swmr.c:1805` |
| A8 | Shadow index can't grow from zero | `new_len = old_len * 2` | `e6639224863` | Not identified | High; verified 2022 |
| A9 | `assert(idx)` when a writer closes before any tick | Lazy index allocation keyed on `tick_num == 1` | Check `mdf_idx == NULL` (`e6639224863`) | `test_writer_create_open_flush` (assumed) | Low: the fragile line is in 2022 (`:953`), but the failure was not verified to occur there |
| A10 | Hostile-input holes: unbounded `strcpy` on FAPL decode, peer-controlled `num_entries` not validated, asserts used as error paths | Review findings | `df83c523767`, `1ca4fa48a99` (stated "not build-verified") | None | Medium; not individually verified in 2022 |
| A11 | `H5MV` (shadow-file free space): no rollback on `H5FS_sect_add` failure; unsigned underflow in `H5MV__sect_split` | Review findings | `1ca4fa48a99` | `test_md_*` unit tests added in `e6639224863` (H5MV was previously untested) | Medium |
| A12 | Self-referencing VDS makes the reader re-open the shadow file by path | The EFC re-open goes through `H5FD__vfd_swmr_open()` and `open()`s `<file>.md` afresh; if the writer has closed and unlinked it, the reader retries for about 46 s per call | **Library not fixed**; only the test was changed so the writer waits (`61416f12085`) | `many_small -V/-M` | Medium; mechanism from a gdb backtrace in the plan, not independently verified |
| A13 | Reader can see a newly extended chunk before its data | Raw data isn't tick-synchronized; a tick can land between `H5Dset_extent()` and `H5Dwrite()` | Test tolerance only (`1f500627682`) | n/a | High that it is inherent (the original test comment admits it) |

Lifeboat-era code that is not in 2022: an inverted error check and `assert(false)` error paths in `H5CL.c`, and several memory-safety bugs in `recovery_tool.c`/`aux_process.c` (`df83c523767`, `1ca4fa48a99`, `e6639224863`).

Unrelated to the design: `MERGE_NOTES.md` says a `getopt` `optchar` bug in `H5system.c` existed on `feature/vfd_swmr` (not verified).

One develop bug to upstream: `H5PB_read()`/`H5PB_write()` leak the just-allocated page on the EOA-check error paths. The allocate-then-check pattern is present on `origin/develop` today (`H5PB.c` near lines 902-909 and 1226-1259, verified by reading). The plan measured RSS growing from 251 MB to 39 GB in 15 s under a retry loop. Fix is in `49addf8bbd6`.

### (b) Introduced by the merge or port

Dropped by the M1–M6 merges (the plan often calls these "pre-existing"):

- **Lifecycle never wired**: develop carried a comment "EOT processing removed in M3"; no shadow file was ever created (Phase 0, `7c57ee5ef2d`).
- **`H5FD_vfd_swmr_init()` never called** after develop's driver-registration change (`7c57ee5ef2d`).
- **`page_index` hooks missing** from the `H5C` index macros (`0f4a936aed7`).
- **Early `H5C_set_vfd_swmr_reader()` in `H5AC_create()` and the superblock `refresh` callback missing**, so the reader's EOA never tracked the writer. This was the real `zoo` blocker (`09c9f16f61c`). Verified both exist in 2022.
- **`TAILQ_INIT(&shadow_defrees)` missing** (`09c9f16f61c`). Verified present in 2022 `H5Fint.c:1315`.
- **`|| H5F_USE_VFD_SWMR(file)` missing** from the superblock status-flag checks, so a reader could never open a writer's file (`09c9f16f61c`). Verified present in 2022.
- **Global heap remapped to raw data unconditionally**, so it was never published (`61416f12085`). Verified 2022 guards it with `!H5F_SHARED_USE_VFD_SWMR`.
- **`mdf_idx`/`old_mdf_idx` leaked at close** (`61416f12085`, `b606844abae`). Verified 2022 frees both at `H5Fint.c:1624-1629`.
- **"Page buffering must be enabled" check dropped**, giving a segfault in `set_tick` (`e6639224863`). Verified present in 2022 `H5Fint.c:1871`.
- **`H5Fflush()` never updated the shadow file** (`e6639224863`). Verified 2022 calls `H5F_vfd_swmr_close_or_flush(f, FALSE)`.
- **Deferred raw-data free dropped** (`H5MF_xfree` dispatcher and `H5MF_process_deferred_frees`), so freed raw space could be reused under lagging readers (`e6639224863`). Verified present in 2022 `H5MF.c`. Test: `test_deferred_raw_data_free`.
- **Config-mismatch check on re-open lost** (`e6639224863`). 2022 has a `memcmp` at `H5Fint.c:1999`; the writer+reader and SWMR+plain concurrent-open detection may be new. Medium confidence.
- **`sigtimedwait` CMake check dropped**, forcing the test's unsafe pthread fallback and a 100% reproducible writer SIGSEGV (`09c9f16f61c`). Verified the check is in 2022's CMake.

Port's own skip-list page buffer (none apply to the 2022 `H5PB.c`):

- `entry->size` never set; `image_ptr` vs `page_buf_ptr`; NULL LRU tail in `make_space`; `dest_cb` double unlink; tick-list entries evictable (`7c57ee5ef2d`). The first two made publishing silently inert while the regression suite passed.
- Untracked-write bypass when the buffer is full; multi-page metadata entries (MPMDE) unsupported, then added (`49addf8bbd6`); `tl_size` not adjusted when an MPMDE grows (`61416f12085`); read clamp used `page_size` not entry size (`2a49ce17a1d`; test `test_mpmde_read_across_page`).
- Six sites touched the LRU for entries that were on the delayed-write list (`09c9f16f61c`).
- `H5PB_remove_entry()` freed entries still on the tick or delayed-write list, and the shadow index doubled until `calloc` failed (`09c9f16f61c`). Verified 2022 handles both lists.
- Raw data must bypass the page buffer under VFD SWMR (`61416f12085`); the plan says the reference has this, not verified.
- Sanity-check and assert fallout (`99e0e9cd7bf`): `magic` never set, 13 macros missing semicolons, clean/dirty accounting, stale asserts, wrong MPMDE bound in `H5FD__vfd_swmr_read`, wrong `FUNC_ENTER` in `H5MV__extend_md`. Test: `test_pb_index_bookkeeping`.
- `make_space` threshold used `count * page_size`; a stats divisor copy-paste (`baa3456dd88`).

Other port regressions:

- `vfd_swmr_md_fd` defaulted to 0, so every ordinary read-write close segfaulted (`7c57ee5ef2d`).
- The B-tree refresh fix first caused double frees in four non-SWMR tests (`page_buffer`, `unlink`, `swmr`, `del_many_dense_attrs`) until `node_info_depth_alloc` was maintained at split and retract sites (`b606844abae`). This shows the blast radius of touching H5B2.
- **Tick clock changed from monotonic to wall clock** (verified, not mentioned in any port document). 2022 uses `CLOCK_MONOTONIC` on POSIX; HEAD uses `timespec_get(TIME_UTC)`/`CLOCK_REALTIME` for both the deadline and the poll, so tick deadlines are exposed to clock steps.
- M1 merge damage: `H5A.c`, `H5Aint.c`, `H5L.c`, `H5Lint.c`, `H5ES*.c`, `H5LT.c`, several tools and 49+ tests were replaced wholesale with feature-branch versions; about 390 files were resolved by script (`MERGE_NOTES.md`). This supports the decision not to use the port as a base.

### (c) Test-harness bugs

| Bug | Fix | Origin |
|---|---|---|
| Client `connect()` had no retry and server `accept()` no timeout; a reader that started first died and the writer hung 27+ min | `4096b1f02bd`, `4b276d06cc7` (2-minute `poll`) | Lifeboat sockets, 2025 |
| Reader `H5Fopen` raced writer `H5Fcreate` in every scenario not gated by a message file (groups, attrdset, dsetops, dsetchks, independ_wr, gfail, vlstr) | Shared `vfd_swmr_reader_fopen()` retry (`49220ec15a3`) | Reference |
| bigset: no writer message; writer closed and unlinked the shadow file while the reader was verifying | `61416f12085`, after three abandoned attempts | Reference |
| `zoo`: writer gives the reader exactly `max_lag + 1` ticks, then blocks in `recv()` making no API calls, so no more ticks | Not changed | Reference |
| `shrink` scenario can't run alone | Registered as `expand shrink` (`a53aba00560`) | Port's ctest wiring |
| Fixed port 42424 and shared work directory | `RESOURCE_LOCK` (`2e67fa274d5`) | Reference |
| `await_signal()` pthread fallback calls HDF5 from a second thread | Avoided by restoring the CMake check | 2022 (verified) |
| Uninitialized `astr_val` freed on error; `assert(H5T_C_S1 != H5I_INVALID_HID)` before any API call; first-call `H5T_NATIVE_UINT32` seen as invalid | `09c9f16f61c`, `99e0e9cd7bf`, explicit `H5open()` | The third was **never root-caused**; `H5OPEN` should prevent it, so it may hide a library-init bug |
| `expand_shrink` stale record treated as a failure | Tolerated (`1f500627682`) | See section 4 |
| `test/vfd_swmr.c`, `vfd_cl.c` and `utils/vfd_swmr/` were not built until the last functional commit | `e6639224863` | Port |
| `HDF5TestExpress` not forwarded to the shell tests | Fixed in `test/ShellTests.cmake` | Port |

### (d) Platform and build

- **`-Werror`**: redundant declarations (`03f165ce835`), unused `err_occurred` (`2f1e8d4e1be`, `9145bc23d0c`). CI was red from Phase 0 until 2026-07-15; every "2726/2726" figure in the plan is from local RelWithDebInfo builds.
- **Windows**: unconditional `CLOCK_MONOTONIC`, a missing stub `main` (`03f165ce835`), `ws2_32` not linked (`a44fa5fb753`), `zoo_create_hook` symbol interposition replaced by a function pointer (`ec32ca46ca0`), Winsock `char *` casts and an `INVALID_SOCKET` redefinition (`7f3ee711ec4`). The tests are stubbed out on Windows, so only the build is covered.
- **Parallel**: `testpar/t_file.c` broke after the index swap because parallel was off locally (`5e9d8be58f2`).
- **macOS**: having PowerShell installed makes `ShellTests.cmake` skip the VFD SWMR shell tests silently; not fixed.
- **i386**: the coarse-clock hang (section 5).
- **No Debug build** was run until `99e0e9cd7bf`, and CI is still RelWithDebInfo only.

## 2. Page-buffer index

- **2022**: 4096-bucket power-of-two hash table with chaining, hash is the page number masked. The RFC considered and rejected a skip list as "not exactly a lightweight data structure". No benchmark existed.
- **Port, "Strategy B"**: keep develop's skip-list index and implement the tick list and delayed-write list on top, purely to minimise divergence from develop. The analysis doc conceded every technical axis favoured the hash table or was neutral.
- **Reversal (`baa3456dd88`, 2026-07-13)**: the divergence argument was judged void because `H5PB.c` already had about 72 `vfd_swmr` references. The swap was index-only; the tick and delayed-write lists use their own pointers, and ordered iteration was never needed because the shadow index is sorted in the F layer. The MF-layer `mf_slist_ptr` stayed a skip list. The change applies to all files, not just VFD SWMR ones.
- **Benchmark (`09f57361bed`)**: `vfd_swmr_bigset` writer+reader, `-d 2`, wall clock. Hash 6/6/5 s against skip list 6/5/6 s; at 2x workload 8/9 s against 8/8 s. No measurable difference. The plan also ruled the index out as the cause of the `zoo` slowness and the VDS hang.

Conclusion (this note's author): the index choice is not a performance question at realistic sizes, and the port's evidence does not justify either structure on speed. What the saga shows is that the writer machinery is index-independent, and that the risk lay in maintaining a second page buffer, not in the lookup structure. Decide it on engineering grounds: if you port the 2022 `H5PB.c` wholesale, take its hash table with it (the sanity-check macros and tests assume it); if you extend develop's page buffer, keep the skip list unless an I/O-free microbenchmark at tens of thousands of entries says otherwise. Entry count is unbounded for a writer (it holds `max_lag` ticks of metadata), which is the one argument for the hash table. `SKIPLIST_NOTES.md` adds two H5SL hazards relevant to keeping it: removing a key can free a different node, and HADDR keys (the type H5PB uses) have no test coverage.

## 3. Pinned entries in the reader's tick-time eviction

At each reader tick, changed pages are diffed and `H5C_evict_or_refresh_all_entries_in_page()` handles every cached entry on them (2022 code, verified):

- Unpinned: evict.
- Pinned with a `refresh` callback: re-read the image and decode it in place.
- Pinned, tagged, no callback: `H5C_evict_tagged_entries()` evicts everything with that tag.
- Pinned, untagged, no callback: a comment says another callback will "probably" need writing.

The tagged sweep only works when the pin comes from a flush dependency that disappears as siblings are evicted. Headers pinned by reference count (an open `H5B2_t` or `H5EA_t` held for the life of an open dataset) stay pinned, and the sweep errors out. Flush dependencies aren't created at all here because they need legacy `H5F_ACC_SWMR_WRITE`. A second hole found during the fix: the sweep can be entered through a sibling without a callback and then meet the pinned header, so the sweep itself had to learn to refresh (`H5C_evict_tagged_entries` gained `do_refresh` and `tick`).

The underlying design issue is that every cache client holding a pinned entry while an object is open needs a hand-written partial deserializer, and nothing enforces that. In-place refresh must also rebuild derived state: the BT2 fix needed a grow-only `node_info[]` and a new high-water field touched at every depth change in ordinary non-SWMR code.

| Cache client | Status |
|---|---|
| Superblock | Original callback (2022) |
| v2 B-tree header | Fixed `b606844abae`; depth change exercised only by temporarily shrinking the node size |
| Extensible array header | Fixed `6361d9dd6b9`; reproduced only at `HDF5TestExpress=0` with an injected refresh loop |
| Fixed array (hdr, dblock, dblk page), free-space (hdr, sinfo), SOHM (table, list), prefetched, proxy | Slot present, NULL, **unfixed** |
| Other four EA classes, v1 B-tree, symbol-table node, fractal heap (hdr, iblock, dblock), global heap, local heap, object header and chunk | No slot, **unfixed** |

The fractal heap header and object headers are the obvious next candidates, since both are pinned while objects are open. The plan warns against suppressing the error: a stale B-tree header means wrong root or depth. The repro for the EA case also showed "data pipeline read failed" on compressed chunks before and after the fix; that was not investigated.

## 4. `zoo` and `expand_shrink`: design races versus test races

**`zoo`** took five sessions and four wrong theories (timing budget, missing MPMDE, pages shared between structures, skip-list speed). The actual cause was a port bug (the missing early reader flag and superblock refresh callback, class (b)): the reader's EOA never advanced, so reads past the stale EOA returned zero bytes and checksum retries failed forever. After the fix, port and reference matched: 7.0 s against 6.8 s. What it exposed about the design:

- Ticks advance only when the application makes API calls. A writer blocked outside HDF5 publishes nothing, and nothing flushes the last tick. Attempts 2 and 3 at the bigset fix both deadlocked on this, the third as a circular wait where both processes' tick numbers froze.
- The test protocols encode fixed tick budgets (`max_lag + 1`) rather than waiting for a condition, so any change in tick timing can hang them. The coarse-clock revert is the same failure.
- A failure in one layer (stale EOA) surfaced as a checksum error four layers up. The reader has no diagnostic for "read beyond my EOA".

**`expand_shrink`** was two separate things:

1. A real design bug (A3): page-granular shadowing froze raw bytes that shared a page with metadata. Fixed in the reader VFD. Failure rate went from about 1 in 4 to about 1 in 10.
2. An inherent consistency window (A13): raw data goes straight to the file while metadata is tick-published, so a reader can see a chunk between `H5Dset_extent()` and `H5Dwrite()`. After shrink and regrow the leftover is a non-zero old record, which the test's fill-value tolerance didn't cover. A raw `pread()` confirmed the file itself held the stale bytes. On macOS this fired nearly every run. The fix only loosened the test. Trying to retry with `H5Drefresh()` is what exposed the EA header pin.

For the re-implementation: A13 is a semantic of the design and should be documented and tested as such (metadata is tick-consistent, raw data is not ordered with it, unless `flush_raw_data` is meant to guarantee more). Tests should be condition-driven with bounded waits, startup should be gated, and there should be a deterministic test that co-locates raw data and metadata on one page.

## 5. Coarse clock and performance numbers

**`0747587b001` (2026-08-27)**: the per-API expiry poll in `H5F_vfd_swmr_process_eot_queue()` was switched to `CLOCK_REALTIME_COARSE` (about 2 ns against 17 ns). The commit says the poll was 16–20% inclusive of a writer profile, at roughly ten clock reads per appended record. Measured on a 3,100-dataset, 158-byte-record append workload, 1.5 M records, one reader:

| Config | Before (rec/s) | After (rec/s) | Gain |
|---|---|---|---|
| tick=1 lag=3 flush_raw=1 | 521,690 | 608,926 | +16.7% |
| tick=1 lag=5 flush_raw=1 | 517,815 | 603,798 | +16.6% |
| tick=4 lag=5 flush_raw=1 | 551,904 | 652,133 | +18.2% |
| tick=4 lag=5 flush_raw=0 | 623,238 | 746,989 | +19.9% |

Reader visibility latency was unchanged (p50 102 ms against 98.7 ms, max 190 against 198 ms).

**Reverted in `72242b0a7d3` (2026-08-28)**: `few_big` on i386 Release went from 44.8 s to a 3,600 s timeout while every other test stayed within noise, so it is a hang. The coarse clock was still the cheaper one there (5.0 ns against 19.3 ns). The stated mechanism, that shifting tick timing perturbs the bigset test's tick-counted waits, is described as "likely" and was not proven. The commit warns the same fragility may affect real applications.

Other numbers recorded:

- Writer EOT steps are sub-millisecond on port and reference; reader per-tick work is sub-millisecond to low tens of milliseconds, scaling with the number of changed pages.
- `generator` through `zoo`: port 156.5 s, reference 214.1 s (3 runs each). Full script: reference 483 s; port about 427 s at express 1 once fixed, under 8 minutes on a later clean run.
- `H5E_printf_stack` on a speculative page-buffer read that legitimately misses took 23% of the reader's retry-loop profile (about 4% on the reference).
- **No comparison with legacy SWMR exists anywhere.** There is also no direct measurement of the overhead on non-SWMR files; the macro's fast path is a counter increment and a `TAILQ_EMPTY` test (verified in `H5private.h`).

## 6. Open items the port left

- **Refresh callbacks** for the cache classes in section 3; whether to do them one by one or change the sweep is undecided.
- **A12** (reader re-opening the shadow file through the EFC) is fixed only in the test.
- **Coarse-clock optimisation** is parked until the tick-counted-wait interaction is understood.
- **Unexplained items**: the first-call `H5T_NATIVE_UINT32` failure; "data pipeline read failed" under refresh pressure; `zoo`'s "validate_zoo took too long" warning (3/3 on the port, 0/3 on the reference).
- **`H5O_refresh_metadata_reopen()`** is called with a NULL placeholder ("XXX" from the original authors) and now conflicts with develop's `apl_id` parameter (`MERGE_NOTES.md`). `H5FD.c` and `H5AC.c` also dropped `H5_PKG_INIT_VAR`.
- **TOML**: replacing `H5CL` with vendored `tomlc17` is plan only. Open questions are where the vendored copy lives, ordering against branch `6153`, the unknown-key policy, the format break (0/1 becomes booleans), and the loss of H5CL's binary-blob type. Note H5CL is 2026 Lifeboat code, so a 2022-based re-implementation can simply leave it out.
- **Standalone PRs never opened**: the B-tree header refresh, the EOT-queue fix, and the develop page-buffer leak.
- **CI**: no Debug job; the plan's last recorded matrix was 95 passed, 5 skipped on 2026-07-15. After that, the i386 hang caused the revert, and the last three commits (2026-09-11) fix codespell, clang-format and a `mirror_vfd.c` build break; no record of a green run after `e6639224863` was found, which claims only "21/21 on a clean serial build".
- **Parallel**: page buffering is disabled under parallel HDF5, so VFD SWMR is unsupported there; only a build fix was made.
- **Windows**: builds only; tests are stubs.
- **Other**: the macOS PowerShell trap; `e6639224863` is a single 2,800-line commit mixing ten fixes with a rewrite of `test/vfd_swmr.c`; `df83c523767` is marked "not yet build-verified"; `few_big -d 2` was last re-isolated before the hash swap; wholesale page-buffer change not yet discussed with the HDF Group.

## 7. Design smells and suggested changes

### Raised by the port plan's author

- **Opt-in refresh callbacks** leave most cache clients exposed; a general fix in the eviction sweep is floated.
- **Page-granular shadowing with unsegregated allocation**, called "a genuine, deeper architectural gap" (A3). The global-heap special case is a symptom of the same blurred raw/metadata line.
- **One `next`/`prev` pair shared by the LRU and the delayed-write list**, so every touch must know which list the entry is on. This is in the 2022 design too.
- **`H5PB_flush()` and the tick list don't know about each other**; a flush can clean an entry that is still on the tick list.
- **The page buffer's size limit is unenforced for a writer**; tracked metadata ignores `max_size`.
- **VFD SWMR is signalled by FAPL config, not an access flag**, so every legacy `H5F_ACC_SWMR_*` check needs a second clause. Three port bugs came from missing ones.
- **EOT processing sits in `FUNC_ENTER_API`/`FUNC_LEAVE_API`**, called "the highest-blast-radius change of the port", and costs a clock read per API call.
- **Ticks are driven only by API calls**; no final tick is forced after the last write.
- **Fragile header ordering**: `eot_queue_t` had to move into `H5private.h`, and `H5Fpkg.h` can't be included first.
- **Sanity checks were hard-coded off** rather than tied to `NDEBUG`.
- **Tests rely on Linux symbol interposition**, a fixed port, a shared directory, `argv[0]` to pick writer or reader, and fixed tick budgets.
- **A bespoke S-expression config parser** (H5CL), with TOML proposed instead.
- **Error-stack formatting on expected speculative misses** is expensive in a retry loop.
- **Process lessons** the author recorded: "pre-existing" is not a reason to stop; gdb in an optimised build misled once; code that compiles but was never run hid bugs repeatedly.

### Added by this note's author, from reading the code

- **The tick clock should be monotonic**, as it was in 2022 on POSIX; the port moved to wall-clock time.
- **`eot_queue_g` and `vfd_swmr_api_entries_g` are unlocked process globals**, which conflicts with any thread-safety work on develop.
- **The reader VFD re-opens the shadow file by path** on every `H5FD_open` of the same file (A12); it should share the existing descriptor.
- **Diff the reference against 2022 before trusting either.** The port silently dropped at least ten 2022 mechanisms without failing any test. A re-implementation needs an explicit checklist of every VFD SWMR hook outside the `vfd_swmr` files, with a regression test for each: `H5AC_create`, `H5Fio.c`, the `H5F_open` status flags, `H5F__flush`, `H5MF_xfree`, the page-buffer-required check, `TAILQ_INIT`, and the `H5C` index macros.
