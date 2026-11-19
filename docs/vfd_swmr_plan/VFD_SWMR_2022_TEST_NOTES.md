# VFD SWMR test inventory (2022 branch and port branch)

- Date: 2026-11-19
- Refs examined: `origin/feature/vfd_swmr` @ 5ceaf920ecc (2022-07-05) and `feature/vfd-swmr-port` @ 5b4db5db045
- Nothing was built or run. Everything here was read from git objects.

"Verified" means the cited code was read. "Inference" means an estimate derived from that code. Line numbers for the 2022 branch refer to `git show origin/feature/vfd_swmr:<path>`.

## Headline findings

1. **Runtime is dominated by fixed real-time waits, not work.** Almost every writer/reader handshake has the writer sleep `(max_lag + 1) * tick_len` deciseconds. With the universal 4/7 config that is 8 x 0.4 s = 3.2 s per handshake, independent of how fast the reader verifies.
2. **The library itself sleeps on the wall clock.** A writer's `H5Fflush`/`H5Fclose` calls `H5_nanosleep(tick_len)` in a loop while the delayed-write list is non-empty (`src/H5Fvfd_swmr.c:762-783`, `1949-1971`).
3. **A deterministic tick hook already exists.** `H5Fvfd_swmr_end_tick()` works for both writer and reader, and `test/page_buffer.c` already uses it to step ticks with no sleeps. There is no injectable clock on either branch.
4. **In 2022 the acceptance script was Autotools-only and monolithic.** CMake ran only the `vfd_swmr` unit test; the list of acceptance programs was commented out (`test/CMakeLists.txt:683-696`).
5. **Real per-scenario timings exist** in the body of port-branch commit 72242b0a7d3 (i386 Release CI): groups_ops 28.85 s, groups_attrs 45 s, many_small 44-47 s, few_big 44.8 s. For bigset (11 option sets per scenario) that is about 4 s each, i.e. roughly one 3.2 s handshake plus startup.

## 1. Inventory (2022 branch)

### Single-process unit tests

**`test/vfd_swmr.c`** (5700 lines; in CMake `H5_TESTS` at `test/CMakeLists.txt:399` and Autotools `Makefile.am:78`). `main` runs these (lines ~5640-5680):

| Test | Notes |
|---|---|
| `test_fapl` (228), `test_file_fapl` (413) | Config validation and round-trip |
| `test_shadow_index_lookup` (3857) | Pure in-memory lookup via `H5FD_vfd_swmr_pageno_to_mdf_idx_entry` |
| `test_writer_create_open_flush` (1005) | Uses `H5F__vfd_swmr_writer_create_open_flush_test` |
| `test_writer_md` (1122) | Builds an index by hand, calls `H5F_update_vfd_swmr_metadata_file`, checks with `H5F__vfd_swmr_writer_md_test`. tick_len 1 / max_lag 3. Three real waits (1213, 1248, 1284) |
| `test_reader_md_concur` (1434) | fork + two `pipe()`s; child reader checks with `H5FD__vfd_swmr_reader_md_test`. Four real waits (1801, 1875, 1930, 1984) |
| `test_multiple_file_opens` (3250), `_concur` (2081) | EOT queue ordering |
| `test_enable_disable_eot` (3957), `_concur` (2403) | |
| `test_file_end_tick` (755), `_concur` (2701) | Reader calls `H5Fvfd_swmr_end_tick` at 2844-2866 |
| `test_updater_flags` (4290), `test_updater_flags_same_file_opens` (4435), `test_updater_generate_md_checksums` (4865) | Updater and checksum files |
| `test_same_file_opens` (3464), `test_vfds_same_file_opens` (5296) | |
| `test_make_believe_multiple_file_opens_concur` (2985) | |
| `test_auto_generate_md` (4989), `test_auto_long_md_path_name` (5175), `test_long_md_path_name` (5091) | |

- The `*_concur` tests are fork-based multi-process inside one executable, synchronized by anonymous pipes. They are skipped on Windows.
- The whole file has only 7 sleep sites, each `(3 + 1) x 0.1 s`, so about 2.8 s of sleeping in total. This test is not the slow part.

**`test/page_buffer.c`** adds VFD SWMR cases to a single-process test:
- `test_spmde_delay_basic`, `test_mpmde_delay_basic`, `test_spmde_lru_evict_basic` (main, ~4177-4179) test delayed writes.
- `vfd_swmr_mode=true` variants exist for `test_raw_data_handling`, `md_entry_splitting_smoke_check` and `md_entry_splitting_boundary_test` (4175-4186).
- Config is tick_len 4 with max_lag 5 (lines 98-109, 701).
- Ticks are driven deterministically: `for (i = 0; i < max_lag + 1; i++) ... H5Fvfd_swmr_end_tick(file_id);` (756-760, 911-915, 954-955, 1075-1079). No sleeps.

**Other files**
- `test/vfd.c` only adds `H5FD_FEAT_SUPPORTS_VFD_SWMR` feature-flag checks (234, 379, 2096, 2223).
- `test/tfile.c` has one incidental mention.
- `test/swmr*.c`, `test/cache*.c` and `testpar/` contain no VFD SWMR cases (grep found none).
- `utils/test/vfd_swmr_check_compat_vfd.c` (66 lines) is the gate that decides whether the script runs at all.

### Multi-process acceptance tests

All are driven by `test/test_vfd_swmr.sh.in` (1790 lines), which Autotools runs as a single `test_vfd_swmr.sh` (`Makefile.am:41`).

**Script mechanics**
- The scenario list is at lines 168-179; scenarios run strictly in sequence. Scenario names can be passed as arguments (187-198).
- `HDF5TestExpress` defaults to 1 (37-39): 0 is exhaustive, 2+ is quick.
- Every process is wrapped in `catch_out_err_and_rc` (124-139), which records pid/rc/out files in the working directory.
- The script then does `wait $pid_reader; wait $pid_writer`. There is no per-scenario timeout.

**Default scenarios (express 1)**

| Scenario | Programs | What it tests | Options and counts |
|---|---|---|---|
| generator | `vfd_swmr_generator` | Creates skeleton file with and without `-s`; single process | x2 index types (`-i ea`, `-i b2`), line 252 |
| expand | `vfd_swmr_writer` + 5 x `vfd_swmr_reader` | Appends records to 5 levels of datasets; readers reopen and check | `Nrecords=200000`, `Nreaders=5`, `Nsecs_add=5` (233-241); x2 index types |
| shrink | `vfd_swmr_remove_writer` + 5 x `vfd_swmr_remove_reader` | Shrinks datasets | `Nrecs_rem=40000`, `Nsecs_rem=3`; depends on expand's file (358-361) |
| expand_shrink | generator, `vfd_swmr_writer -W` (not concurrent), then `vfd_swmr_addrem_writer` + 5 remove_readers | Random grow/shrink | 200000 records twice, `Nsecs_addrem=8` |
| sparse | `vfd_swmr_sparse_writer` (run under `nice -n 20`) + 3 x `vfd_swmr_sparse_reader` | Random-location writes; reader waits for a `seq` attribute | `Nrecs_spa=20000`, `Nrdrs_spa=3` |
| vlstr_null, vlstr_oob | `vfd_swmr_vlstr_writer/reader -n 500` | VL string create/lengthen/shorten/delete while reading; reader errors are expected | Reader failure counts as a soft error (628) |
| zoo | `vfd_swmr_zoo_writer` + `_reader -l 4` (same source plus `genall5.c`) | Create, validate, delete, validate-deleted for every object kind | Once (655-688) |
| groups | `vfd_swmr_group_writer/reader -c 10 -n $GROUP_n -u 5` | Group creation | `GROUP_n` = 20 / 400 / 10 for default / exhaustive / quick (704-711) |
| groups_attrs | group writer/reader `-c 1 -n 1 -a 1 -A <pattern>` | Attribute add/delete/modify, compact/dense transitions, VL strings, object-header blocks | 5 patterns default, 12 exhaustive (n=2), 5 quick (766-799) |
| groups_ops | group writer/reader `-c 1 -n 1 -O <op>` | Group create/delete/move, link insert/delete, storage transitions | 5 ops default, 7 exhaustive, 2 quick (916-942) |
| many_small | `vfd_swmr_bigset_writer/reader -n 25 -s 50 -e 1 -r 16 -c 16` | Extensible chunked datasets | 11 option sets (1095); n/s = 100/100 exhaustive, 10/25 quick |
| few_big | bigset `-n 25 -s 10 -e 8 -r 256 -c 256` | Same with large chunks | 11 option sets (1176); 100/25 exhaustive, 10/3 quick |

The 11 bigset option sets cover 1D/2D expansion, flush, 3D, VDS in a single file (`-V`) and VDS across multiple files (`-M`). If `--enable-aux-process` was configured, `utils/vfd_swmr/aux_process` is launched alongside (1118-1127); it polls for updater files 10 times per tick (`aux_process.c:432-437`, 509).

**Exhaustive-only scenarios (express 0)**

| Scenario | Programs | Options and counts |
|---|---|---|
| attrdset | `vfd_swmr_attrdset_writer/reader` | 2 option sets (1273-1279). The script's default list is defined at 1267 but attrdset is only in the exhaustive `all_tests` (176) |
| dsetops | `vfd_swmr_dsetops_writer/reader` | 2 flush modes x 3 option sets (1337-1339) |
| dsetops_ref | same, with object/region references | 3 x 3 (1399-1401) |
| dsetchks | `vfd_swmr_dsetchks_writer/reader` | 2 x 6 |
| os_groups_attrs | old-style groups (`-G`) | 8 patterns |
| os_groups_ops | old-style groups (`-G`) | 5 ops |
| os_groups_seg | writer only | 1,000,000 groups (1049-1052) |
| independ_wr | `vfd_swmr_indep_wr_p0/p1` | Two processes, each writing one file and reading the other's (1517-1525) |
| gfail_entry_length, gfail_page_size | `vfd_swmr_gfail_writer/reader` | 340,000 and 320,000 groups |
| gfail_index_space | same | 1,000,000 groups |
| gfail_checksum | same | 4,000,000 groups; passes only if the reader prints "suggest to increase the value of max_lag" (1637-1638) |

**Not run by the script**
- `vfd_swmr_gperf_writer/reader` is a performance and log-file demo, built as a check program only (`Makefile.am:57`).
- `examples/credel.c` and `examples/gaussians.c` are demos, moved out of `test/` in commit d9f44665cd1 (2021-03).
- `test/vfd_swmr_log_writer.c` was deleted in 2045b7984b6 (2021-11).
- `testvfdswmr.sh.in` was renamed to `test_vfd_swmr.sh.in` in fbb532cd633 (2022-03).
- No sigchld test exists at this ref; the only `sigchld` hit is in `utils/mirror_vfd`.

## 2. Synchronization mechanisms (2022 branch)

**A. Message file plus busy-wait (legacy tests only)**
- The writer calls `h5_send_message(VFD_SWMR_WRITER_MESSAGE, ...)` after opening (`vfd_swmr_writer.c:389`, `addrem_writer.c:443`, `remove_writer.c:366`, `sparse_writer.c:428`).
- The shell's `WAIT_MESSAGE` (95-116) spins on `date +%s` / `expr` with no sleep, up to `MESSAGE_TIMEOUT=300` s.

**B. Signal to stop the writer (legacy and vlstr)**
- The script runs `kill -USR1 $(cat vfd_swmr_writer.pid)` after `wait $pid_readers` (e.g. line 332).
- The writer blocks signals and then calls `await_signal(fid)` (`vfd_swmr_common.c:246-323`).
- `await_signal` first calls `H5Fflush`, then loops on `sigtimedwait` with a 10 ms timeout, making a dummy `H5Aexists_by_name` call on each timeout so ticks keep firing (298-312).
- On platforms without `sigtimedwait` it uses a pthread timer and `sigwait` (266-295).

**C. Wall-clock run duration with reopen polling (legacy readers)**
- `vfd_swmr_reader.c:343-420` loops `while (curr_time < start_time + nseconds)`: open, check, close, `HDsleep(poll_time)` with a 1 s poll.
- `vfd_swmr_remove_reader.c:299-378` is the same.
- `vfd_swmr_sparse_reader.c:280-312` polls a `seq` attribute per record with `HDsleep(1)` and a 30 s `TIMEOUT` (line 42).

**D. Named FIFOs plus a tick-counted writer wait (zoo, group, bigset, attrdset, dsetops, dsetchks, gfail)**
- FIFOs are created with `HDmkfifo` (zoo 188-195, bigset 962-968, attrdset 1733-1738, dsetops 1932-1937, dsetchks 2013-2018, gfail 609-614).
- The canonical writer side is `np_wr_send_receive()` at `vfd_swmr_group_writer.c:361-401`:
  - write a counter to the FIFO;
  - `for (i = 0; i < s->max_lag + 1; i++) { decisleep(s->tick_len); H5Aexists(s->file, "nonexistent"); }`;
  - blocking `HDread` of the reader's ack, with no timeout.
- Identical loops appear in `notify_and_wait_for_reader` (zoo 249-258, bigset 1072-1080) and `np_writer` (attrdset 1838-1846, plus the dsetops and dsetchks equivalents).
- The reader side is `np_rd_receive` followed by `decisleep(s->tick_len * s->update_interval)` and then verification (group 2002-2009; attrdset 1302, 1329, 1358; dsetops 1521 and following; dsetchks 1452 and following).
- `READER_WAIT_TICKS` is 3 for group (line 26) and 4 for attrdset, dsetops and dsetchks. The script passes `-u 5` for groups.

**E. Retry loops with fixed sleeps**
- bigset: `NUM_ATTEMPTS 500` with `decisleep(1)` and `H5Drefresh` (1469-1485, 1874-1890), plus an `H5_retry_init` loop (2021).
- indep_rw: `NUM_ATTEMPTS 100` (486-548).
- zoo reader: `while (!validate_zoo(...))` spin (zoo ~621, 637).

**F. Timestamp deadlines**
- The writer sends a `CLOCK_MONOTONIC` timestamp through the FIFO; the reader calls `below_speed_limit(&last, &ival)` (`vfd_swmr_common.c:44-73`).
- `MAX_READ_LEN_IN_SECONDS` is 2 (zoo 29, bigset 89); zoo `-l 4` sets it to 4 ticks.
- In the code read, these only print "took too long" (zoo 356-359, bigset 1117-1119, 2209-2211); they do not fail the test.

**G. Explicit ticks and pacing**
- `H5Fvfd_swmr_end_tick` is called in gfail (322, 670) and bigset (853-861).
- Pacing sleeps: zoo `zoo_create_hook` does `decisleep(1)` per created or deleted object (71-76); the vlstr writer sleeps 100 ms per step (110, 264); the vlstr reader sleeps 1.1 ms every other iteration (74, 199).

**H. Unit tests**
- `fork`, `HDpipe` and `waitpid` (`vfd_swmr.c:1505-1512`, 2021).

## 3. Where wall-clock time goes

### Verified constants

- tick_len is 4 (0.4 s) almost everywhere.
- max_lag is 7 for zoo, group, bigset, attrdset, dsetops, dsetchks, gfail, vlstr and indep.
- max_lag is 5 for the legacy writer/reader, addrem and sparse tests; the generator uses 10.
- The sources: `init_vfd_swmr_config` calls (e.g. `vfd_swmr_writer.c:93`, `zoo_writer.c:496`), group 161-162, bigset 90-91, gfail 191-192.
- The gfail writer has `w_sleep_len = 112` deciseconds, i.e. 11.2 s (gfail 190, 676-679).
- Library: `H5F_vfd_swmr_writer_prep_for_flush_or_close` does `while (shared->page_buf->dwl_len > 0) H5F__vfd_swmr_writer_wait_a_tick(f);`, and each wait is `H5_nanosleep(tick_len)` followed by an EOT (`src/H5Fvfd_swmr.c:762-783`, `1949-1971`).
- Reader-side metadata-file load retries use real-time backoff of 0.1 s to 1 s (`src/H5FDvfd_swmr.c:1326-1328`).

### Estimates (inference)

- **Per handshake:** 8 x 0.4 s = 3.2 s, bounded by the writer. The reader's 1.2-2.0 s sleep overlaps it.
- **Per writer flush or close:** up to about `max_lag` ticks, i.e. about 2.8 s, when delayed writes are pending. Every scenario pays this at least once.

| Scenario | Estimated cost and cause |
|---|---|
| groups_attrs, groups_ops | A handshake after nearly every attribute or link operation, because of `-c 1` (handshake sites at group 638, 798, 904, 1030, 1141, 1398, 1423, 1848, 3236, 3298, 3385, 3490, 3592, 3759). Roughly 2-15 handshakes per pattern. Consistent with the CI figures of 29 s and 45 s |
| many_small, few_big | 11 process pairs each; one creation handshake (3.2 s) plus close drain plus startup. CI shows about 4 s per option set, so data volume is not the driver at that express level |
| zoo | About 13 objects x 0.1 s for create, the same for delete, plus a 3.2 s handshake: roughly 6-8 s |
| vlstr x2 | 500 steps x 100 ms = 50 s each. This is pure pacing sleep and likely the largest single avoidable cost in the default run |
| Legacy expand / shrink / expand_shrink / sparse, x2 index types | Reader floors of 5 s, 3 s and 8 s. Otherwise bounded by writer volume: 200,000 single-record `H5Dset_extent` + `H5Dwrite` appends, and for expand_shrink that work is done twice. The writer only notices SIGUSR1 after finishing all records. This is the data-volume-dominated part; the throughput could not be derived from code |
| Exhaustive-only | 1M to 4M group creations (gfail, os_groups_seg), an 11.2 s writer sleep, and dozens of dsetops/dsetchks combinations at 3.2 s per step. This is where "very long" comes from at express 0 |

### Structural multipliers

- Strictly sequential execution, in one working directory with fixed file and FIFO names (script comment at 200-204).
- No per-scenario timeout, so a dead peer means a blocked FIFO read until the outer harness kills the run.

## 4. Deterministic versus racy

**Deterministic**
- `vfd_swmr.c`: `test_fapl`, `test_file_fapl`, `test_shadow_index_lookup`, the updater and auto-name tests, and the EOT enable/disable/end_tick single-process tests.
- All `page_buffer.c` VFD SWMR cases, which are driven by `H5Fvfd_swmr_end_tick`.

**Timing-dependent but usually stable**
- `test_writer_md` and `test_reader_md_concur` assume that sleeping `max_lag + 1` ticks plus one API call yields the expected tick count.

**Inherently racy**
- **Every FIFO scenario.** The writer grants a fixed window of `max_lag + 1` ticks and then blocks forever on the ack. Port-branch commit b906fea6080 documents zoo as "a race against a hard deadline", and 72242b0a7d3 shows that merely changing the clock source hung few_big for 3600 s.
- **Startup.** Reader and writer launch concurrently with no gate for zoo, groups, attrdset, dsetops, dsetchks, vlstr, gfail and indep. Only the legacy tests use `WAIT_MESSAGE`.
- **vlstr.** The script accepts reader failure as a soft error (`nsofterrors`, lines 26 and 628), so these two scenarios cannot fail on the reader side.
- **Legacy readers.** They tolerate fill values (`vfd_swmr_reader.c:379-382` prints "read fill at %d records" and continues), run for fixed durations, and pick random datasets from a random seed.
- **bigset.**
  - The writer never waits for the reader after creation ("Both the reader and writer finish by themselves", bigset ~2757).
  - The reader relies on 500 x 0.1 s retries.
  - How many chunks land per tick depends on `f->shared->tick_num` changing mid-loop (bigset 2470-2495).
  - Unverified suspicion: in that loop, an iteration where the tick has advanced appears to skip the write yet still advance `step`.
- **gfail_checksum.** It passes only if a specific lag error message appears.
- **Time-limit checks.** They are warnings only, so they add noise rather than signal.

## 5. What is not tested (2022 branch)

- **Crash and recovery:** nothing. No test kills a writer or opens a file with a stale shadow file.
- **Reader lag beyond max_lag:** only gfail_checksum, which is exhaustive-only, needs 4M groups, and is checked by grepping for a message. There is no small deterministic test of the "Reader's API time exceeds max_lag" path (`src/H5Fvfd_swmr.c:1190-1192`).
- **Multiple readers:** only the legacy tests (5 and 3 readers), with weak checks. No scenario has readers joining or leaving mid-run or running at different lags.
- **Multiple files:** `test_multiple_file_opens*` (EOT queue only), bigset `-M` (VDS), and independ_wr (exhaustive-only).
- **Index growth** (`H5F_vfd_swmr_enlarge_shadow_index`, `src/H5Fvfd_swmr.c:1867`): only gfail_index_space, exhaustive-only at 1M groups. No unit test.
- **Page buffer under SWMR:** delayed-write and LRU basics exist in `page_buffer.c`. There is no reader-side eviction test and no tick-list-full or over-max_size case. Port-branch commit 49addf8bbd6 found exactly such a bug.
- **Checksum failure and torn-read retry** (`src/H5FDvfd_swmr.c:1081-1099`, `1316-1395`): no fault injection. Nothing corrupts or truncates a shadow file or drives the retry loops.
- **Metadata file format:** `test_writer_md` and `test_reader_md_concur` round-trip the header and index through a live file. There is no pure encode/decode unit test and no negative cases (bad magic, bad checksum, version, truncated index).
- **H5MV (shadow-file free space):** no tests in `test/` (grep for `H5MV` returns nothing).
- **Deferred shadow frees and reclamation after max_lag:** not unit tested.
- **tick_len = 0:** not tested (see section 7).
- **Reader refresh of specific cache entry types:** not unit tested. The port branch needed fixes for the v2 B-tree header and extensible array header (b606844abae, 6361d9dd6b9).
- **Other gaps:** nothing under parallel, VFDs other than the default, or Windows for the acceptance tests; updater and aux_process only if configured; no ctest registration of the acceptance tests.

## 6. Port branch (`feature/vfd-swmr-port` @ 5b4db5db045)

### Registration
- `test/CMakeLists.txt:524-525` puts `vfd_swmr` and the new `vfd_cl` in the unit test list.
- `test/CMakeLists.txt:847-921` builds all acceptance programs, including the reader/writer pairs that share one source, via `ADD_H5_VFD_SWMR_EXE_SRC`.
- `test/ShellTests.cmake:154-213` registers each scenario as its own ctest, `H5SHELL-test_vfd_swmr-<scenario>` (commit 2e67fa274d5):
  - 13 default scenarios, plus 12 more when `HDF_TEST_EXPRESS EQUAL 0`.
  - `HDF5TestExpress` is forwarded to the script.
  - `TIMEOUT ${CTEST_VERY_LONG_TIMEOUT}`.
  - `RESOURCE_LOCK vfd_swmr_h5test_dir`, so scenarios still never run concurrently with each other (shared directory and one fixed TCP port).
  - `shrink` is invoked as `expand shrink` (a53aba00560).

### Synchronization changes
- FIFOs were replaced by TCP sockets on a fixed `DEFAULT_PORT` (commit 7cf008ca781, 2025-12; `test/vfd_swmr_common.c:552-641`).
- Client `connect()` retries every 0.1 s for about 30 s (4096b1f02bd).
- Server `accept()` has a 2-minute `poll` timeout (`vfd_swmr_common.c:623-641`).
- A shared `vfd_swmr_reader_fopen()` retries `H5Fopen` for about 30 s (`vfd_swmr_common.c:108-140`, 49220ec15a3).
- The shell gained `WAIT_MESSAGE` gates for more scenarios (diff of `test_vfd_swmr.sh.in`, +31 lines).
- The `(max_lag + 1) x decisleep(tick_len)` wait loops are still present (`git grep 'max_lag + 1' HEAD -- test` hits zoo, group, bigset, attrdset, dsetops, dsetchks, indep and `vfd_swmr.c`).

### New tests
- `test/vfd_cl.c` (about 7000 lines): around 40 single-process tests of the config-language lexer and parser, `H5F_load_swmr_config_from_string` and `H5Fswmr_config_file`.
- `test/vfd_swmr.c:7242-7249` adds `test_md_alloc_free`, `test_md_try_extend`, `test_md_try_shrink`, `test_md_sect_alignment`, `test_mpmde_read_across_page`, `test_pb_index_bookkeeping`, `test_vfd_swmr_refresh_callbacks` and `test_deferred_raw_data_free`. Only the names were read, not the bodies; the first four look like H5MV coverage (inference).
- `test/stubs.c` now provides `zoo_create_hook_g` as a function pointer (ec32ca46ca0).
- `utils/vfd_swmr/` gained `crasher.c`, `recovery_tool.c`, `test_crash_recovery.sh`, `exec_local_socket_test.sh` and `exec_nfs_socket_test.sh`. The two executables are built, but no ctest or CI registration was found for the scripts, so crash recovery is still manual.

### Flakiness fixes

From `git log --author=Breitenfeld --grep='race\|hang\|timeout\|flak' -i origin/develop..HEAD`:

| Commit | Fix |
|---|---|
| 4096b1f02bd | Retry `connect()`; a writer had hung 27+ minutes in `accept()` |
| 4b276d06cc7, 49220ec15a3 | Reader-open retry for the startup race across all ungated scenarios |
| 1f500627682 | Tolerate a stale-record window in expand_shrink. A retry via `H5Drefresh` was rejected because it triggered a separate eviction bug |
| a53aba00560 | shrink could never pass standalone |
| 61416f12085 | VDS shadow-file-unlink hang and an EOT-queue leak |
| b606844abae, 6361d9dd6b9 | Permanently pinned v2 B-tree and extensible array headers on reader eviction |
| 49addf8bbd6 | Reader left `end_of_tick` in the past, so every API call became a shadow-header disk read; also a page-buffer leak and an untracked-write bypass |
| 0747587b001, reverted by 72242b0a7d3 | Coarse clock for the EOT poll; hung few_big on i386 |
| b906fea6080 (docs) | zoo's fixed-deadline race |

The log also matched unrelated commits (5d58c80090b, c730e682335, e615c7a3512).

## 7. Hooks for driving ticks deterministically

### Present on both branches (public API)
- `H5Fvfd_swmr_end_tick(hid_t)`: 2022 `src/H5Fpublic.h:1840`, implementation `H5F__vfd_swmr_end_tick` at `src/H5Fvfd_swmr.c:2440`; port branch `src/H5F.c:2757`.
  - For a writer it runs `H5F_vfd_swmr_writer_end_of_tick`.
  - For a reader it runs `H5F_vfd_swmr_reader_end_of_tick(f, TRUE)`, which is a forced refresh.
- `H5Fvfd_swmr_disable_end_of_tick` / `H5Fvfd_swmr_enable_end_of_tick` (2022 `src/H5Fvfd_swmr.c:2487`, `2530`) remove or insert the file on the global EOT queue.

### Limits
- **Manual and disabled are mutually exclusive.** `end_tick` fails with "EOT for the file has been disabled" if the file is not on the queue (2440-2470). You cannot turn off wall-clock EOT and still step ticks by hand.
- **No injectable clock.** The 2022 branch calls `HDclock_gettime(CLOCK_MONOTONIC)` directly at `src/H5Fvfd_swmr.c:1593` and `2000`. The port branch uses `timespec_get(TIME_UTC)` or `clock_gettime(CLOCK_REALTIME)` at `1696-1700` and `2125-2127`, which is not monotonic.
- **tick_len = 0 is documented but not implemented.**
  - `H5Fpublic.h:264-267` says a zero tick_len means EOT "may only be triggered manually".
  - No code special-cases it; the only uses are at `src/H5Fvfd_swmr.c:1602` and `1962`.
  - `H5Pset_vfd_swmr_config` validates only `max_lag >= 3` and `md_pages_reserved >= 2` (`src/H5Pfapl.c:6248-6253`).
  - Inference: with zero, `end_of_tick = now`, so EOT would fire on every API entry and exit rather than never.
- **Writer flush and close still sleep.** `H5F__vfd_swmr_writer_wait_a_tick` sleeps on the real clock regardless of manual ticking.
- **EOT polling is global.** `FUNC_ENTER_API` / `FUNC_LEAVE_API` call `H5F_vfd_swmr_process_eot_queue` on every outermost entry and exit (`src/H5private.h:2126-2147`).
- The port branch adds `H5Fswmr_config_env` and the `HDF5_VFD_SWMR_CONFIG` file (`src/H5Fvfd_swmr.c:3313-3330`). These are configuration only, not a clock hook.

### Implication for the redesign (inference)
A fast suite needs three things the library lacks today:
- a real manual-tick mode (make tick_len = 0 mean what the doc says, or allow `end_tick` while wall-clock EOT is disabled);
- a way for close/flush to drain delayed writes by advancing ticks instead of sleeping;
- ideally an injectable clock.

With those, most scenarios can become "writer does an operation, forces a tick, signals; reader forces a tick, verifies, acks", with no sleeps and no fixed `max_lag + 1` window.
