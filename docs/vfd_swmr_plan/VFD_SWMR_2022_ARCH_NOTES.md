# VFD SWMR 2022 implementation: architecture notes

- Date: 2026-11-19
- Ref examined: `origin/feature/vfd_swmr` @ 5ceaf920ecc (2022-07-05, "VFD SWMR: Warning fixes and minor cleanup (#1847)")
- Read-only source study. Nothing was built or run. All refs were read with `git show`, `git grep` and `git diff`.
- Purpose: a map of the 2022 implementation to plan a staged re-implementation on current `develop`.

## 0. Method and diff baseline

- The real merge base with `origin/develop` (33c0016eb63, Aug 2020) predates clang-format. That diff is 527 files, +193k/-133k in `src`, and mostly noise.
- The branch was last synced with develop on 2022-06-23 (ac7bddf2af3, "VFD SWMR: sync with develop"). Diffing against develop commit **`8937054d5af`** (2022-07-01) gives the smallest diff: **92 files in `src`, +18,521/-1,601**.
- Reproduce with:

  ```
  git diff 8937054d5af origin/feature/vfd_swmr --stat -- src
  git diff 8937054d5af origin/feature/vfd_swmr -- src/<file>
  ```

  Everything in section 2 comes from this diff.
- "Verified" means the code or diff was read. Inferred items are marked and collected in section 6.
- Line numbers are for files at the branch tip (`git show origin/feature/vfd_swmr:<path>`) and are approximate.

## 1. Components (line counts at the branch tip)

| Component | Files (lines) | Responsibility |
|---|---|---|
| Core logic | `src/H5Fvfd_swmr.c` (2568) | Init, writer and reader EOT, EOT queue, metadata-file header/index encode and write, shadow deferred frees, delayed-write lookup, updater files, log, manual EOT API internals |
| Reader VFD | `src/H5FDvfd_swmr.c` (1945), `src/H5FDvfd_swmr.h` (70) | Read-only VFD stacked over the HDF5 file; serves reads from the metadata file when the page is in the index |
| Page buffer rewrite | `src/H5PB.c` (4865; +4471/-1183 vs develop), `H5PBpkg.h` (1727), `H5PBprivate.h` (699) | Hash index + LRU, plus writer-only tick list (TL), delayed write list (DWL) and multi-page metadata entries (MPMDEs) |
| H5MV | `H5MV.c` (683), `H5MVsection.c` (375), `H5MVpkg.h` (85), `H5MVprivate.h` (54), `H5MVmodule.h` (34) | In-memory free-space manager for the metadata file, built on H5FS with new client `H5FS_CLIENT_MD_VFD_ID` |
| Aux process | `utils/vfd_swmr/aux_process.c` (1595) | Standalone poller that applies updater files to a local copy of the metadata file (NFS case) |
| Support | `src/H5queue.h` (672), `src/H5retry_private.h` (114) | NetBSD `sys/queue.h` copy (TAILQ/SIMPLEQ); retry loop with doubling sleep |
| Tests | `test/vfd_swmr*.c`, `test/test_vfd_swmr.sh.in`, `utils/test/vfd_swmr_check_compat_vfd.c` | About 33k lines in `test/` |
| Docs | `doc/VFD_SWMR_Punch_List.md`, `doc/VFD_SWMR_RFC_200916.{docx,pdf}` | Punch list dated Nov 2019, partly stale |

Details, all verified.

### Reader VFD

- `H5F_open` pushes it onto the user's fapl with `H5P_push_vfd_swmr_reader_vfd_on_fapl` and pops it on exit with `H5P_pop_vfd_swmr_reader_vfd_off_fapl` (both defined in `H5FDvfd_swmr.c`, about lines 323 and 419).
- `H5FD__vfd_swmr_read` (about line 996) binary-searches the index by page (`H5FD_vfd_swmr_pageno_to_mdf_idx_entry`, inline in `H5FDprivate.h`). A hit reads the metadata file and verifies the entry checksum; a miss passes through to the underlying file.
- `H5FD__vfd_swmr_load_hdr_and_idx` (about line 1313) reads header, then index, then header again, and retries on mismatch (up to `H5FD_VFD_SWMR_MD_LOAD_RETRY_MAX` = 120, sleeping 0.1 to 1 s).
- `H5FD_vfd_swmr_get_tick_and_idx` (about line 1672) is how H5F pulls the tick and index.
- "make_believe" mode (Feb 2022, for VDS): the reader may open before the metadata file exists if `presume_posix_semantics` is set, using an empty index until `H5FD_vfd_swmr_assess_make_believe` finds the file.
- The underlying file is hard-wired to `H5P_FILE_ACCESS_DEFAULT` (sec2) in `H5FD__vfd_swmr_open`, despite the fapl push/pop machinery.
- `ctl` passes through to the underlying VFD when `H5FD_CTL_ROUTE_TO_TERMINAL_VFD_FLAG` is set. Write and truncate are unreachable stubs.

### Metadata ("shadow") file format

Defined in `H5FDprivate.h`; encoders are `H5F__vfd_swmr_construct_write_md_hdr` and `H5F__vfd_swmr_construct_write_md_idx` in `H5Fvfd_swmr.c`.

- Header at offset 0: `"VHDR"`, page size u32, tick u64, index offset u64, index length u64, checksum u32.
- Index: `"VIDX"`, tick u64, entry count u32, then entries of 4 x u32 (HDF5 page offset, metadata-file page offset, length in bytes, entry checksum), then checksum u32.
- **Page offsets are u64 in memory (`H5FD_vfd_swmr_idx_entry_t`) but encoded as u32 on disk.**
- In-memory index entries also carry writer-only fields: `entry_ptr`, `tick_of_last_change`, `clean`, `tick_of_last_flush`, `delayed_flush`, `moved_to_lower_file`, `garbage`.
- The first `md_pages_reserved` pages hold the header (page 0) and the initial index. When the index outgrows that, `H5F_vfd_swmr_enlarge_shadow_index` moves it and defers freeing the old one.
- The writer uses raw POSIX `lseek`/`write` on `shared->vfd_swmr_md_fd`, not a VFD.
- Write order per tick: page images, then index, then header.

### EOT queue

- Global `eot_queue_g` (TAILQ of `eot_queue_entry_t`, one per `H5F_t`, sorted by `end_of_tick`) plus global counter `vfd_swmr_api_entries_g`, both defined in `H5Fvfd_swmr.c`.
- Functions: `H5F_vfd_swmr_insert_entry_eot`, `H5F_vfd_swmr_remove_entry_eot`, `H5F_vfd_swmr_update_entry_eot`, `H5F_vfd_swmr_process_eot_queue`.

### Deferred frees

There are two separate queues.

- `shared->shadow_defrees` (`shadow_defree_t`, `H5Fpkg.h`): metadata-file space. Released via `H5MV_free` once `tick_num + max_lag <= current tick`, inside `H5F_update_vfd_swmr_metadata_file`.
- `shared->lower_defrees` (`lower_defree_t`, `H5Fpkg.h`): HDF5-file space, handled in `H5MF.c` (see section 2.4).

### Updater files

- `H5F__generate_updater_file` (`H5Fvfd_swmr.c` about line 2212) writes `<updater_file_path>.ud_tmp` through `H5FD_open` with the default fapl, then renames it to `<updater_file_path>.<seq>` and increments `shared->updater_seq_num`.
- Layout: header `"VUDH"` (version, flags, page size, sequence number, tick, change list offset and length, checksum), change list `"VUCL"`, then page-aligned images, the metadata-file index and the metadata-file header.
- Flags: `CREATE_METADATA_FILE_ONLY_FLAG` (0x0001), `FINAL_UPDATE_FLAG` (0x0002).
- A test-only fapl property (`H5F_ACS_GENERATE_MD_CK_CB_NAME`) installs a checksum callback (`shared->generate_md_ck_cb`).
- `aux_process` usage: `aux_process [options] <md_file> <ud_path>`, polling `polls_per_tick` times per tick (default 10).

### Config and public API

- `H5F_vfd_swmr_config_t` (`H5Fpublic.h`): `version`, `tick_len` (tenths of a second), `max_lag`, `presume_posix_semantics`, `writer`, `maintain_metadata_file`, `generate_updater_files`, `flush_raw_data`, `md_pages_reserved`, `pb_expansion_threshold`, and four 1025-byte paths (`md_file_path`, `md_file_name`, `updater_file_path`, `log_file_path`).
- `H5Pset_vfd_swmr_config` / `H5Pget_vfd_swmr_config` (`H5Pfapl.c`, set at about line 6220). Validation: version, `max_lag >= 3`, `md_pages_reserved >= 2`, threshold <= 100, name lengths, and at least one of `maintain_metadata_file` / `generate_updater_files` for a writer. `tick_len` is not validated.
- `H5Fvfd_swmr_end_tick`, `H5Fvfd_swmr_disable_end_of_tick`, `H5Fvfd_swmr_enable_end_of_tick` (`H5F.c`), routed through three new native VOL optional ops (`H5VL_NATIVE_FILE_VFD_SWMR_DISABLE_EOT` 29, `_ENABLE_EOT` 30, `_END_TICK` 31) to `H5F__vfd_swmr_end_tick`, `H5F__vfd_swmr_disable_end_of_tick`, `H5F__vfd_swmr_enable_end_of_tick`.
- Disable simply removes the file's entry from the EOT queue. Enable re-inserts it and calls `H5F_vfd_swmr_process_eot_queue(TRUE)`.
- Also new: `H5_VFD_SWMR` (12), `H5FD_FEAT_SUPPORTS_VFD_SWMR` (0x00020000), `H5FD_CTL_GET_TERMINAL_VFD` (8).

### Other

- Debug log: `H5F_POST_VFD_SWMR_LOG_ENTRY` (`H5Fpkg.h`), enabled by `log_file_path`.
- `examples/nbcompat.[ch]` is used only by the examples `credel.c` and `gaussians.c`, not by the library.

## 2. Intrusions into generic code (vs develop 8937054d5af)

### 2.1 End-of-tick trigger: `H5private.h` (+104)

- `VFD_SWMR_ENTER(err)` is added to `FUNC_ENTER_API` and `FUNC_ENTER_API_NOCLEAR`. `VFD_SWMR_LEAVE` is added to `FUNC_LEAVE_API` (about lines 2123 to 2152, 2162, 2192, 2427).
- ENTER: `if (vfd_swmr_api_entries_g++ > 0)` do nothing (re-entrant); else if the queue is empty do nothing; else `H5F_vfd_swmr_process_eot_queue(TRUE)`.
- LEAVE: `if (--vfd_swmr_api_entries_g > 0)` do nothing; else if `err_occurred` do nothing; else if the queue is empty do nothing; else `H5F_vfd_swmr_process_eot_queue(FALSE)`.
- New `FUNC_ENTER_API_NO_EOT` / `FUNC_LEAVE_API_NO_EOT` are used only by `H5Fvfd_swmr_end_tick`.
- **There is no timer, thread or signal.** `H5F_vfd_swmr_process_eot_queue` (`H5Fvfd_swmr.c` about line 1982) calls `clock_gettime(CLOCK_MONOTONIC)` (Windows: `timespec_get(TIME_UTC)`) and runs writer or reader EOT for each queue head whose `end_of_tick` has passed. If the `H5F_shared_t` already has a later `end_of_tick` than the queue entry (several `H5F_t` sharing one file), it only updates the entry.
- So EOT happens only on the outermost API entry and exit, for both writer and reader. An idle process or a long-running call never ticks.
- The macros carry "TBD assert that the API lock is held"; both globals are unprotected.

### 2.2 Metadata cache

Files: `H5C.c` (+625/-68), `H5Cpkg.h` (+247), `H5Cprivate.h` (+179), `H5Cquery.c` (+104), `H5Ctag.c` (+76), `H5Cdbg.c` (+172), `H5Ctest.c` (+52), `H5AC.c` (+86).

- **Page index.** `H5C_t` gains `vfd_swmr_reader`, `page_size` and `page_index[H5C__PAGE_HASH_TABLE_LEN]`. Each entry gains `page`, `refreshed_in_tick`, `pi_next`, `pi_prev`. `H5C__INSERT_IN_INDEX` / `H5C__DELETE_FROM_INDEX` (`H5Cpkg.h` about lines 1365 and 1408) maintain the hash when `vfd_swmr_reader` is set. `page` is set in `H5C_insert_entry`, `H5C__load_entry`, `H5C_move_entry` and `H5C__generate_image`. The array is allocated in every cache, reader or not.
- **`H5C_evict_or_refresh_all_entries_in_page(f, page, length, tick)`** (`H5C.c` about lines 1039 to 1330), run per changed page at reader EOT. It scans one hash bucket and, for each entry on that page:
  - asserts the entry is not protected and not dirty;
  - **unpinned:** `H5C__flush_single_entry` with `H5C__FLUSH_INVALIDATE_FLAG | H5C__FLUSH_CLEAR_ONLY_FLAG`;
  - **pinned, tagged, no refresh callback:** `H5C_evict_tagged_entries(f, tag, TRUE)`, which evicts the whole object, then restarts the bucket scan;
  - **pinned with a refresh callback:** re-reads the image via `H5F_block_read`, calls `type->refresh(f, entry, image, &len)`, retries once if the callback asks for a different length, sets `refreshed_in_tick`, and swaps `image_ptr`;
  - **pinned, untagged, no refresh:** `HDassert(FALSE)`.
- **Refresh callback.** `H5C_class_t` gains a `refresh` member (`H5C_vfd_swmr_refresh_func_t`, `H5Cprivate.h` about line 980), so every cache class table gets a trailing `NULL` (H5B2cache, H5Bcache, H5EAcache, H5FAcache, H5FScache, H5Gcache, H5HFcache, H5HGcache, H5HLcache, H5Ocache, H5SMcache, H5ACproxy_entry, H5Cepoch, H5Cprefetched). **The only implementation is `H5F__cache_superblock_refresh`** (`H5Fsuper_cache.c`, +276). It verifies the fixed fields, tolerates status-flag transitions (to 0 or to `WRITE_ACCESS | SWMR_WRITE_ACCESS`), and updates the EOA from `stored_eof` via `H5F__set_eoa`.
- **Page buffer hints.** `curr_io_type` and `curr_read_speculative` are set by `H5C__SET_PB_READ_HINTS` / `H5C__SET_PB_WRITE_HINTS` (`H5Cpkg.h` about line 3624) around `H5F_block_read` / `H5F_block_write` in `H5C__load_entry` and `H5C__flush_single_entry`, and read back by `H5C_get_curr_io_client_type` / `H5C_get_curr_read_speculative` (`H5Cquery.c`). The page buffer needs them to split EA/FA sub-allocated I/O that crosses page boundaries and to handle speculative reads.
- **`H5C__load_entry`.** The retry loop is rewritten on `h5_retry_t`. The speculative-load re-read now re-reads the whole entry instead of the tail (JRM 3/24/20: the page buffer depends on atomic metadata reads; "done so crudely").
- **`H5C_protect`** (about line 2771). On load failure for a reader it re-reads the tick and adds "Reader's API time exceeds max_lag ticks".
- **Other.** `H5C_set_vfd_swmr_reader` / `H5AC_set_vfd_swmr_reader`, called from `H5AC_create` and again from `H5F_vfd_swmr_init` because the page size can change after superblock read. `H5C_expunge_all_tagged_metadata` / `H5AC_expunge_all_tagged_metadata` (Spring 2022) is used in `H5F_open` error cleanup for root-group entries. `H5Cdbg.c` adds entry dump helpers.
- **Drift, not SWMR:** the epoch-marker ring-buffer checks and `uint32_t` to `int32_t` pel-length changes in `H5C.c`, the `H5Cimage.c` age-out tweak, and `H5Cmpio.c`.

### 2.3 H5F

- **`H5Fint.c` (+263/-23), `H5F_open`:**
  - reads the config from the fapl and requires a non-zero page buffer size;
  - rejects legacy SWMR flags, and requires the `writer` flag to match RDWR/RDONLY;
  - forces `use_file_locking = FALSE` for readers;
  - removes the `H5E_BEGIN_TRY` around the tentative `H5FD_open`;
  - rejects a re-open with a different config (`memcmp`);
  - opens the log;
  - calls `H5F_vfd_swmr_init(file, file_create)` when `nrefs == 1`, and `H5F_vfd_swmr_insert_entry_eot` for every `H5F_t`;
  - makes the writer set `H5F_SUPER_SWMR_WRITE_ACCESS` and unlock the file as legacy SWMR does, and makes the reader go through the legacy SWMR status-flag check.
- **`H5F_vfd_swmr_init`** (`H5Fvfd_swmr.c` about line 165):
  - writer: creates the metadata file (`O_CREAT | O_TRUNC`), reserves `md_pages_reserved` pages via `H5MV_alloc`, writes an empty index and header when opening an existing file, sets `tick_num = 1`;
  - reader: allocates the index and loads tick and index from the VFD;
  - both: set `end_of_tick`.
- **Other `H5Fint.c` hooks:**
  - `H5F__new` initializes the fields.
  - `H5F__dest` calls `H5F_vfd_swmr_writer_prep_for_flush_or_close` before `H5PB_dest`, then `H5F_vfd_swmr_close_or_flush(f, TRUE)`, removes the EOT entry and frees the indexes.
  - `H5F__flush_phase2` calls the same prep before `H5PB_flush`.
  - `H5F__flush` calls `H5F_vfd_swmr_close_or_flush(f, FALSE)`.
  - `H5F_get_access_plist` returns the config.
- **`H5Fio.c`:** under VFD SWMR, `H5FD_MEM_GHEAP` is **not** remapped to `H5FD_MEM_DRAW`, so the global heap is treated as metadata and goes through the page buffer and shadow file. `H5F_block_read` / `H5F_block_write` collapse to the `_shared_` versions.
- **`H5Fpkg.h` (+218), `H5Fprivate.h` (+330), `H5Fquery.c` (+39), `H5Ftest.c` (+373), `H5VLnative_file.c`, `H5VLnative.h`:** fields, macros (`H5F_USE_VFD_SWMR`, `H5F_VFD_SWMR_CONFIG`), updater structs, test hooks, VOL ops.

### 2.4 H5MF (`H5MF.c` +144/-7, `H5MFaggr.c`, `H5MFsection.c`)

- `H5MF_xfree` is split into a wrapper plus `H5MF__xfree_impl` / `H5MF__xfree_inner_impl`.
- For a writer that is not closing, **raw-data frees only** (`alloc_type == H5FD_MEM_DRAW`) are queued by `H5MF__defer_free` with `free_after_tick = tick_num + max_lag`. Metadata frees are immediate.
- `H5MF_process_deferred_frees(f, tick)` runs from `H5MF_alloc` and `H5MF_xfree`, and with `UINT64_MAX` from `H5MF_free_aggrs` at close. It frees entries with `tick > free_after_tick`.
- Reason: readers read raw data straight from the HDF5 file, so freed raw space must not be reused within max_lag.
- `H5MF__xfree_impl` now calls `H5PB_remove_entries(addr, size)` for frees of at least one page. A JRM 4/28/20 comment says this is "not the correct place" because an earlier `HGOTO_DONE` bypasses it.
- `H5MF__sect_small_merge` now removes raw pages from the page buffer too.

### 2.5 H5FD

- `H5FD_cmp` (`H5FD.c` +84) resolves both files to their terminal VFD via `H5FD_ctl(H5FD_CTL_GET_TERMINAL_VFD)`, so a reader-VFD-wrapped file compares equal to the plain file.
- Hence new or extended `ctl` callbacks in sec2, core, direct, family, log, stdio, ros3, multi, mpio. sec2 and core also advertise `H5FD_FEAT_SUPPORTS_VFD_SWMR`.
- `H5FDprivate.h` (+227) holds the metadata-file format, the index entry struct and the reader-VFD prototypes.

### 2.6 Object layer

- **`H5Dchunk.c` (+59):** "Stopgap fix for VFD SWMR" (about line 2790). `H5D__chunk_read` ends by calling the new `H5D__chunk_index_close(dset, false)` to unpin chunk-index entries, because the cache cannot refresh them. `H5D_chunk_ops_t` (`H5Dpkg.h`) gains a `close` member. EA, FA and BT2 use their `dest` function; v1 B-tree, none and single use NULL. This runs for every chunked read, not just under SWMR.
- **`H5Oflush.c` / `H5Oprivate.h`:** `H5O_refresh_metadata` preserves the dataset's `dapl_id` across close and reopen via the new `H5O_refresh_state_t`. The `H5O_refresh_metadata_reopen` signature changes. `H5F__start_swmr_write` passes NULL, with an XXX comment.
- **`H5HG.c`:** `H5HG_read` returns an error rather than asserting when `hobj->idx >= heap->nused`.
- **No SWMR logic in H5B2*, H5EA*, H5FA*, H5HF*, H5G*, H5O cache code** beyond the `refresh = NULL` slot. The `shadow_epoch` code in H5B2 is pre-existing legacy SWMR. The `H5B2int.c`, `H5Dvirtual.c`, `H5EAcache.c` line 644 and `H5Dmpio.c` diffs are comment or format drift.

### 2.7 Other

- `H5Pfapl.c` (+282): the config property with encode/decode, set/get, and the test callback property.
- `H5system.c` (+140): `H5_dirname`, `H5_basename`.
- `H5trace.c`, `H5FDpublic.h`, `H5Ppublic.h`, `hdf5.h`, CMake and Makefile wiring.

## 3. End-of-tick sequences as coded

### 3.1 Writer: `H5F_vfd_swmr_writer_end_of_tick(f)` (`H5Fvfd_swmr.c` about line 876)

1. If `flush_raw_data`: `H5D_flush_all(f)`, then `H5MF_free_aggrs(f)`.
2. If the cache exists: `H5AC_prep_for_file_flush`, `H5AC_flush`, `H5AC_secure_from_file_flush`. This flushes the whole metadata cache into the page buffer. Then `H5FD_truncate(lf, FALSE)`.
3. If `tick_num == 1`: `H5F__vfd_swmr_create_index`, sized from `md_pages_reserved - 1` pages.
4. `H5PB_vfd_swmr__update_index` (`H5PB.c` about line 2052): for each tick-list entry, find or append an index entry and set `entry_ptr` to the page image, `tick_of_last_change`, and `clean = FALSE`. A size change defers freeing the old shadow image. The index is enlarged if full. Index entries not on the tick list whose page is gone or clean in the page buffer are marked `clean` with `tick_of_last_flush = tick`.
5. `H5F__clean_shadow_index`: drop entries with `clean && tick_of_last_flush + max_lag < tick_num`, deferring the free of their shadow image.
6. `H5F_update_vfd_swmr_metadata_file` (about line 523):
   - qsort the index by HDF5 page;
   - for each entry with an image: defer-free the previous shadow image, `H5MV_alloc` new space, checksum, write the image;
   - write the index (`H5F__vfd_swmr_construct_write_md_idx`), then the header (`H5F__vfd_swmr_construct_write_md_hdr`);
   - release expired `shadow_defrees` via `H5MV_free`;
   - optionally run the checksum callback and `H5F__generate_updater_file`.
7. `H5PB_vfd_swmr__release_tick_list` (`H5PB.c` about line 1852): empty the tick list. MPMDEs with no write delay are flushed and evicted.
8. `H5PB_vfd_swmr__release_delayed_writes` (`H5PB.c` about line 1780): DWL entries with `delay_write_until <= tick_num` move to the LRU. MPMDEs are flushed and evicted.
9. `H5F__vfd_swmr_update_end_of_tick_and_tick_num(shared, TRUE)`: `tick_num++`, `H5PB_vfd_swmr__set_tick`, `end_of_tick = now + tick_len`. Then remove and re-insert the EOT queue entry.

### 3.2 Writer flush and close

- `H5F_vfd_swmr_writer_prep_for_flush_or_close` (about line 762) forces one EOT, then loops while `page_buf->dwl_len > 0`, calling `H5F__vfd_swmr_writer_wait_a_tick` (`H5_nanosleep(tick_len)` plus an EOT).
- `H5F_vfd_swmr_close_or_flush` (about line 372) then writes an empty index and header.
  - On flush it also increments the tick.
  - On close it closes and **unlinks** the metadata file, calls `H5MV_close`, frees the shadow deferred-free list, and emits a final updater file (`FINAL_UPDATE_FLAG`).
- `H5PB_flush` skips dirty entries with `delay_write_until != 0`, which is why the drain loop above is needed.

### 3.3 Reader: `H5F_vfd_swmr_reader_end_of_tick(f, entering_api)` (about line 1115)

1. If in make_believe: `H5FD_vfd_swmr_assess_make_believe`. If there is still no metadata file, skip to step 9.
2. `H5FD_vfd_swmr_get_tick_and_idx(file, TRUE, &tmp_tick, &vfd_entries, NULL)`, which reloads the header and index inside the VFD.
3. If `!entering_api && tmp_tick >= tick_num + max_lag`: fail with "Reader's API time exceeds max_lag ticks" (marked `TODO: review this`). On exit it also records a histogram via `H5FD_vfd_swmr_record_elapsed_ticks`.
4. If `tmp_tick == tick_num`, skip to step 9.
5. Swap `mdf_idx` and `old_mdf_idx`, grow both if needed, and copy the new index out of the VFD (`H5FD_vfd_swmr_get_tick_and_idx(..., FALSE, ...)`).
6. Merge-walk the old and new sorted indexes into a `change[]` list: changed `md_file_page_offset`, removed, or added. It asserts `nent->length <= oent->length`.
7. Pass 1: `H5PB_remove_entry` for every changed page.
8. Pass 2: `H5C_evict_or_refresh_all_entries_in_page` for every changed page. The order matters because refresh re-reads through the page buffer.
9. Set `tick_num = tmp_tick` and `end_of_tick = now + tick_len`. Remove and re-insert the EOT queue entry.

The reader does not count ticks itself. It adopts the writer's tick from the header. Its own `tick_len` is only a polling interval.

## 4. Invariants and timing assumptions

- **Tick length:** `tick_len x 0.1 s`, measured from the end of EOT processing (`now + tick_len` in `H5F__vfd_swmr_update_end_of_tick_and_tick_num`), so ticks drift with EOT cost and API-call spacing.
- **Shadow image retention:** a superseded image and a relocated index stay allocated until `defer_tick + max_lag <= tick_num`.
- **Index entry retention:** an entry stays until it has been clean in the HDF5 file for more than `max_lag` ticks (`H5F__clean_shadow_index`).
- **Delayed writes:** `H5PB__mark_entry_dirty` (`H5PB.c` about line 3610) calls `H5F_vfd_swmr_writer_delay_write` only for pages loaded from the file (`entry_ptr->loaded`), not for pages freshly allocated via `H5PB_add_new_page`.
  - Not in the index: delay until `tick_num + max_lag`.
  - In the index with `delayed_flush >= tick_num`: reuse that value.
  - Otherwise: no delay.
  - DWL invariant: sorted by decreasing `delay_write_until`, and never more than `max_lag` ahead.
- **Tick list and MPMDEs:** every metadata write during a tick puts the page on the tick list. Regular pages also sit on the LRU (flushable, not evictable) or the DWL. Multi-page metadata entries never appear on the LRU.
- **Raw data:** bypasses the page buffer entirely in VFD SWMR mode (`H5PB_read` / `H5PB_write`; `H5PB_create` forces `min_rd_pages = 0`). Consistency rests only on the max_lag deferred raw-space frees and the optional `flush_raw_data`.
- **Atomic metadata I/O:** the page buffer assumes each metadata entry is read and written whole, and that allocations larger than a page are page-aligned. EA/FA sub-allocation breaks this and is patched with the hint mechanism (section 2.2).
- **Page buffer size:** not bounded for the writer during a tick ("VFD SWMR ignores the limits on page buffer size").
- **Required configuration:** page buffering enabled (non-zero size) and paged aggregation; legacy SWMR flags are rejected.
- **Publication ordering:** index before header on write; header, index, header on read; a single `write(2)` each. This assumes local POSIX semantics. Updater files plus the aux process exist because NFS does not provide them.
- **Wall-clock dependencies:**
  1. Every correctness window is counted in writer ticks, but safety needs a reader to finish each API call within `max_lag x tick_len` of real time. Nothing enforces that. The reader detects overrun only after the fact (reader EOT step 3 and `H5C_protect`).
  2. `H5Fflush` and `H5Fclose` on a writer sleep up to about `max_lag x tick_len`, draining the DWL one tick per sleep.
  3. A writer that makes no API calls publishes nothing. The reader cannot distinguish that from a dead writer.
  4. Reader retry budgets are wall-clock (120 tries at up to 1 s for header and index; `H5FD_VFD_SWMR_MD_FILE_RETRY_MAX` = 50 for opening the metadata file).
  5. The Windows path uses `TIME_UTC`, which is not monotonic.
- **Documented but not enforced:** if the writer deletes an object a reader has open, the reader errors, crashes or reads the wrong object after max_lag (punch list item 35).

## 5. Visibly unfinished, hacked or flagged (SWMR-specific code)

### Config fields that do less than documented

- **`pb_expansion_threshold` is never consumed.** It is validated and encoded only; no early EOT exists (punch list item 10). Verified by grep over `src`.
- **`tick_len == 0`** is documented as "manual EOT only", but the code has no special case. The only uses are `now + tick_len` and the sleep (`H5Fvfd_swmr.c` about lines 1602 and 1962).
- `H5Pset_vfd_swmr_config` comment: "Hard-wired to set the driver in the fapl ... will be changed later".
- The public API declarations carry `\todo Add missing documentation`.

### Reader-side limitations

- **Only the superblock has a refresh callback.** A pinned, untagged entry of any other type hits `HDassert(FALSE)`; pinned tagged entries cause whole-object eviction. The `H5Dchunk.c` "Stopgap fix" exists for this reason.
- Reader EOT asserts `nent->length <= oent->length`. The "new entry is longer" case is unhandled ("John will address the > case"). There are two `TODO: review this` comments (`H5Fvfd_swmr.c` about lines 1186 and 1297), and "lets not worry about this for the first cut".
- `H5C_evict_or_refresh_all_entries_in_page`: "passing TRUE for match_global ... verify that it is the right thing"; "should eventually ... only evict entries if they have in fact changed".
- The comment there says reader EOT "occurs only on API call entry", but `VFD_SWMR_LEAVE` also runs it on exit.

### Reader VFD hacks

- The `pb_configured` flag ("should not exist"; "John's hack to allow the library to find the superblock signature", `H5FDvfd_swmr.c` about lines 704 and 1088) disables checksum and size checks until the page buffer exists. `H5FD_vfd_swmr_set_pb_configured` is marked "should be removed".
- The underlying VFD is hard-wired to sec2 (punch list item 14).
- Two `XXX XXX XXX` blocks in `H5FD__vfd_swmr_index_deserialize` (about lines 1563 and 1579) describe an intended protocol in which a short read would be a hard error.
- `static uint64_t last_index_offset` in `H5FD__vfd_swmr_load_hdr_and_idx` is written but otherwise unused, and is process-global.
- `H5FD__vfd_swmr_get_eof`: "LATER: need to determine the metadata file or underlying HDF5 file ?".
- `H5FD_vfd_swmr_dedup` is declared in `H5FDprivate.h` (about line 403) with no definition anywhere in `src`.

### Page buffer

- `H5PB_dest`: "very inefficient, and will fail if there are any outstanding delayed writes -- must fix this".
- `H5PB_vfd_swmr__update_index` calls `HDexit(EXIT_FAILURE)` if the index cannot be enlarged (about line 2110), ignores the return of `H5F_shadow_image_defer_free` (`ret` unused), and always sets `clean = FALSE` although its header comment says otherwise.
- `#if 0` around `skip_read = (addr >= eof)` in `H5PB__load_page` (about line 3296).
- `#if 1 bypass_pb = TRUE` for any MPI file in `H5PB_enabled` (about line 2711; "MSC - why this stopped working ?").
- TODO at `H5PB__flush_entry` (about line 3198): the free-space manager should tell the page buffer about deallocations.
- "code around the problem" / "program around the issue for now" for EA/FA (about lines 941 and 2266).
- Stats TODO at line 219.

### Writer core (`H5Fvfd_swmr.c`)

- `#if 1` log-on-close block (line 437) and "TODO: Please REVIEW" on log close (line 444).
- TODO on the modulo in the end-of-tick computation (line 1618).
- The writer EOT header still says raw-data flush is "Not for first cut" (line 834).

### Elsewhere

- `H5Fint.c`: `#if 1 /* JRM */ /* probably want to re-work this */` around `#include "H5FDvfd_swmr.h"`; a comment that page-size mismatch on re-open "should be thought about"; "TODO: Tested, can be commented out" on the open log entry.
- `H5MV.c`: two `XXX` comments questioning maxaddr use (lines 538 and 648).
- `H5MF.c`: the `H5PB_remove_entries` placement is "not the correct place".
- `H5C.c`: "VFD SWMR TODO: ... extend this for multi-page metadata entries" in `H5C__flush_single_entry` (about line 7447); the speculative-read reversion "done so crudely -- before merge, we should remove the infrastructure".
- `H5F.c`: "TODO: Revisit this when VFD SWMR + parallel works" in all three new API calls.
- `aux_process.c`: `--skip_aux` is "to be implemented in the future"; `h5_file_page_offset` is "future usage".
- Still open on the punch list (`doc/VFD_SWMR_Punch_List.md`):
  - variable-length and global-heap data "cannot work in a simple and reliable fashion" (items 25 and 36);
  - a permanent superblock flag (23 and 24);
  - the EOA/EOF race in page-buffer `skip_read` (21);
  - page-hash allocation in non-reader caches (15);
  - letting a writer start after a reader (37);
  - index write optimizations, NFS/object-store and journaling designs (1 to 3);
  - unit/integration/performance test suite design (18).
- Punch list item 8 ("raw data is always flushed at EOT") is stale: the `flush_raw_data` knob now exists.

## 6. Inferences (not directly verified)

- If `FUNC_ENTER_API_INIT` or `FUNC_ENTER_API_PUSH` fails before `VFD_SWMR_ENTER` runs, `FUNC_LEAVE_API` still executes `--vfd_swmr_api_entries_g`, which would underflow the unsigned counter. Read from the macro order; not tested.
- With `tick_len == 0`, `end_of_tick == now`, so EOT probably fires on every outermost API entry and exit rather than "manual only".
- The u32 on-disk page offsets cap the addressable file at 2^32 pages. No check for it was seen.
- A writer flush publishes an empty index while the in-memory index stays populated, so the next EOT republishes the full index. This looks safe, since everything was just flushed to the HDF5 file, but the reader's view across that transition was not traced.
- The reader-side page-buffer paths (`H5PB__read_meta`, `H5PB_remove_entry`) were read through their header comments and call sites, not line by line. The claim that reader reads reach the reader VFD as whole pages or whole entries rests on those comments and the asserts in `H5FD__vfd_swmr_read`.
- H5MV and `aux_process.c` were outlined (function lists, headers, README) but the bodies were not read in full.
- The RFC documents (docx and PDF) were not opened.
