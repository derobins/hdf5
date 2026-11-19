# VFD SWMR: landing zone on `origin/develop`

Date: 2026-11-19

Refs examined:

- `origin/develop` @ eaeb113f091 (2026-11-18, `H5_VERS` 2.4.0)
- `origin/feature/vfd_swmr` @ 5ceaf920ecc (2022-07-05, last commit on the original feature branch)

Everything here was read with `git show` / `git grep` / `git log`. Nothing was checked out, built or run. Line numbers are for the develop commit above and will drift. Paths are relative to the repo root.

Items marked **Inference** are a reading of the code, not something the code states. Everything else was verified against the refs.

## 1. Page buffer (H5PB)

### Verified: develop today

- **Size:** `src/H5PB.c` is 1575 lines, `H5PBpkg.h` 52, `H5PBprivate.h` 98. This is still the original 1.10-era design.
- **Structures:**
  - `H5PB_entry_t` (`H5PBpkg.h`) holds `page_buf_ptr`, `addr`, `type` (`H5F_mem_page_t`), `is_dirty`, and LRU `next`/`prev`.
  - `H5PB_t` (`H5PBprivate.h`) holds `max_size`, `page_size`, min meta/raw percentages and counts, `meta_count`/`raw_count`, two skip lists, an LRU list, a page factory (`H5FL_fac_head_t`), and five 2-element stat arrays.
- **Indexing:** `slist_ptr` is an `H5SL_TYPE_HADDR` skip list keyed by page address. `mf_slist_ptr` is a second skip list of newly allocated pages inserted by `H5MF__alloc_pagefs()` through `H5PB_add_new_page()` (`H5MF.c:1009`). There is no hash table, tick list, delayed-write list or multi-page entry.
- **Bypass rules:** any I/O with `size >= page_size` goes to the accumulator (`H5F__accum_read/write`), so multi-page metadata is never buffered. Large raw I/O only updates or invalidates overlapping pages.
- **Functions:** `H5PB_create`, `_flush`, `_dest`, `_add_new_page`, `_update_entry`, `_remove_entry`, `_read`, `_write`, `_enabled`, three stats routines, and statics `H5PB__insert_entry`, `__make_space`, `__write_entry`.
- **Callers:**
  - `H5Fio.c:97-218`: all block reads/writes.
  - `H5Fint.c:2100` and `:2136` (create), `:2389` (flush in `H5F__flush_phase2`), `:1570` (dest in `H5F__dest`).
  - `H5Centry.c:770-776`: `H5PB_update_entry` under `H5C__UPDATE_PAGE_BUFFER_FLAG`.
  - `H5MFsection.c:740`: `H5PB_remove_entry` in `H5MF__sect_small_merge`.
  - `H5Dchunk.c:2909`, `H5Dcontig.c:830`: `H5PB_enabled`.
- **Meta vs raw accounting:** `H5MF_mem_type_is_raw()` / `H5MF_mem_page_type_is_raw()` (`H5MF.c:256` and `:281`) classify DRAW and GHEAP as raw and everything else as metadata. `H5PB__make_space()` walks the LRU tail, skipping the protected population.
- **Enabling:** `H5Pset_page_buffer_size(fapl, size, min_meta_perc, min_raw_perc)` (`H5Pfapl.c:5767`) sets three fapl properties. `H5F_PAGE_BUFFER_SIZE_DEFAULT` is `SIZE_MAX`, mapped to `H5PB_SIZE_DEFAULT_VALUE` (0, off) in `H5F_open` (`H5Fint.c:2040-2043`). ROS3 overrides the default (`H5FDros3.c:448-455`).
- **Paged-aggregation requirement:**
  - `H5PB_create` fails unless `fs_strategy == H5F_FSPACE_STRATEGY_PAGE`.
  - On opening an existing non-paged file, `H5F_open` silently sets `page_buf_size = 0` (`H5Fint.c:2123`).
  - The size is bumped up to `fs_page_size` if smaller.
  - The buffer is created before `H5F__super_init` on create and after `H5F__super_read` on open.
- **Parallel:** `H5F_open` fails outright with "page buffering is disabled for parallel" when the VFD has `H5FD_FEAT_HAS_MPI` and a page buffer is requested (`H5Fint.c:2058-2078`). `H5PB_read/write/enabled` also hard-code `bypass_pb = true` for MPI.

### Verified: recent history

From `git log --oneline -15 origin/develop -- src/H5PB.c`. Only two functional changes since 2022:

- **#6686** (6fd5deec908, 2026-10-01): added the two `H5MF_*_is_raw()` classifiers, fixed `min_meta_perc` protecting only `H5F_MEM_PAGE_SUPER` pages, stopped `H5MF__sect_small_merge` calling `H5PB_remove_entry` for GHEAP, and added non-zero asserts before every count decrement. It also adds 201 lines to `test/page_buffer.c`.
- **#4279**: buffer read overflows in `H5PB_read`.

The rest are mechanical: #4934 package init, #3496 bool, #3308 `HGOTO_ERROR`, #3211/#3194/#3191 HD-prefix removal, header cleanup, licence rename.

### Verified: the 2022 branch, for contrast

- `H5PB.c` is 4865 lines, `H5PBpkg.h` 1727, `H5PBprivate.h` 699.
- `H5PB_t` has a 4096-bucket hash table (`H5PB__HASH_TABLE_LEN`) plus index list, clean/dirty index stats, LRU, a tick list (`tl_*`), a delayed-write list (`dwl_*`, `max_delay`), `vfd_swmr`, `vfd_swmr_writer`, `cur_tick`, `mpmde_count`, and about 40 stat fields.
- Read/write are split into `H5PB__read_meta/_raw` and `__write_meta/_raw`, with `__load_page`, `__create_new_page`, `__mark_entry_dirty/clean`, `__evict_entry`, `__flush_entry`.
- Added API: `H5PB_vfd_swmr__release_delayed_writes`, `__release_tick_list`, `__set_tick`, `__update_index`, `H5PB_remove_entries`, `H5PB_page_exists`.

### Inference

The 2022 H5PB is a rewrite, not an extension. The index structure, entry struct, statistics and multi-page metadata handling all differ; only the public entry-point names survive. Porting means either replacing develop's H5PB wholesale and re-applying #6686 and #4279, or building the tick and delayed-write machinery fresh on the skip-list design.

## 2. Metadata cache (H5C / H5AC)

### Verified

- **File layout:** H5C is now split into `H5C.c`, `H5Centry.c`, `H5Cint.c`, `H5Ctag.c`, `H5Cimage.c`, `H5Cmpio.c`, `H5Cquery.c`, `H5Cdbg.c`, `H5Cepoch.c`, `H5Cprefetched.c`, `H5Clog*.c`. In 2022 it was one roughly 8k-line `H5C.c`, so old-branch hunks will not apply positionally.
- **`H5C_class_t` callbacks** (`H5Cprivate.h`): `get_initial_load_size`, `get_final_load_size`, `verify_chksum`, `deserialize`, `image_len`, `pre_serialize`, `serialize`, `notify`, `free_icr`, `fsf_size`.
- **No per-class refresh callback exists.** `git grep -i refresh` over `src/H5C*` and `src/H5AC*` on develop returns nothing.
- **What the 2022 branch added:**
  - `H5C_vfd_swmr_refresh_func_t refresh` as a last class member. The only non-NULL implementation was `H5F__cache_superblock_refresh` (`H5Fsuper_cache.c:106` on the old branch).
  - `page`, `pi_next`/`pi_prev` and `refreshed_in_tick` on each entry.
  - A per-cache `page_index[]` hash and `vfd_swmr_reader` flag.
  - `H5C_evict_or_refresh_all_entries_in_page()` and `H5C/H5AC_set_vfd_swmr_reader()`.
- **Notify actions:** AFTER_INSERT, AFTER_LOAD, AFTER_FLUSH, BEFORE_EVICT, ENTRY_DIRTIED/CLEANED, CHILD_DIRTIED/CLEANED/UNSERIALIZED/SERIALIZED. There is no "refreshed" action.
- **Eviction primitives:**
  - `H5C_evict_tagged_entries(f, tag, match_global)` (`H5Ctag.c:456`) loops until no progress. Its callback errors on protected or dirty entries, defers pinned ones, skips `prefetched_dirty`, and fails with "Pinned entries still need evicted?!" if pins remain.
  - `H5C_expunge_entry` (`H5Centry.c:4063`) fails if the entry is pinned or protected.
  - `H5C_expunge_tag_type_metadata`, `H5C_evict` (everything unpinned), `H5C_remove_entry`.
  - `H5C__flush_single_entry` with `FLUSH_INVALIDATE | FLUSH_CLEAR_ONLY | DEL_FROM_SLIST_ON_DESTROY` is the underlying evict.
- **Legacy SWMR refresh path:** `H5O_refresh_metadata` (`H5Oflush.c:186`) is a no-op for RDWR files. Otherwise `H5O__refresh_metadata_close` saves cork state, calls `H5D_mult_refresh_close`, then `H5AC_evict_tagged_metadata(file, tag, true)`, re-corks, and `H5O_refresh_metadata_reopen` follows. It is object-granular and driven by `H5Drefresh`/`H5Orefresh`, not by ticks.
- **Flush dependencies:** `H5C_create/destroy_flush_dependency` and the `H5C__mark_flush_dep_*` helpers (`H5Centry.c`). `H5ACproxy_entry.c` inserts proxies pinned (`:282`).
- **How pinned entries are held:**
  - v2 B-tree header: `H5AC_pin_protected_entry` at `H5B2hdr.c:353` (ref-counted, unpinned at `:388`). Child nodes are pinned only when `hdr->swmr_write` (`H5B2.c:559`, `:762`, `:813`, `:1218`; `H5B2int.c:1661`).
  - Extensible array header `H5EAhdr.c:474`; fixed array header `H5FAhdr.c:268`.
  - Fractal heap header `H5HFhdr.c:548`; indirect blocks `H5HFiblock.c:103`.
  - Object header `H5Oint.c:2692` (ref-counted, unpinned at `:2727`), inserted pinned at `:529`; chunk proxies `:1121`.
  - Local heap prefix/data block `H5HL.c:349`, `H5HLcache.c:842`, `H5HLdblk.c:228`.
  - Free-space header `H5FS.c:130`, `:701`, `:810`.
  - Superblock and driver info `H5Fsuper.c:457`, `:624`, `:1251`, `:1411`.

### Inference

- The reader's tick hook still has nothing to call on develop. The per-entry page index and the "evict by tag, or refresh in place for the pinned superblock" logic must be re-added. `H5Ctag.c` and `H5Centry.c` are the natural homes.
- Adding a class member means touching every `H5AC_class_t` initializer (30 classes, `H5AC_NTYPES` = 30) plus the test classes in `test/cache_common.c`.

## 3. API entry/exit and threading

### Verified: macros (`src/H5private.h`)

- `FUNC_ENTER_API(err)` (line 1458) expands to, in order: declare `H5CX_node_t api_ctx`; `H5_API_SETUP_PUBLIC_API_VARS` (cancel state plus `dlftt`); `H5_API_SETUP_ERROR_HANDLING`; `H5_API_LOCK`; `H5_API_SETUP_INIT_LIBRARY` (`H5_init_library()` plus `H5_PACKAGE_INIT`); `H5_API_SETUP_PUSH_CONTEXT` (`H5CX_push`); `H5E_clear_stack()`.
- `FUNC_LEAVE_API` (line 1762) does `H5CX_pop(true)`, then `H5E_dump_api_stack()` on error, then `H5_API_UNLOCK`, then returns.
- Variants: `_INTLOCK`, `_NOCLEAR`, `_NOCLEAR_INTLOCK`, `_NOINIT`, `_NOINIT_NOERR`, `_NOINIT_NOERR_NOLOCK`, `_NOPUSH`, `_NAMECHECK_ONLY`.
- About 927 `FUNC_ENTER_API*` sites exist in `src/*.c`.
- The old `VFD_SWMR_ENTER/LEAVE` and `FUNC_ENTER_API_NO_EOT` are gone. In 2022, `_NO_EOT` was used once, in `H5F.c`. The old macros kept a global `vfd_swmr_api_entries_g` re-entrancy counter and a global `eot_queue_g` (a BSD `TAILQ`), and called `H5F_vfd_swmr_process_eot_queue(entering_api)`.
- No `H5TRACE` macros remain anywhere in `src/`.
- User callbacks are bracketed by `H5_BEFORE_USER_CB` / `H5_AFTER_USER_CB` (line 1046), which call `H5_user_cb_prepare/restore` (`H5.c:1317`): H5E state always, plus `H5TS_user_cb_prepare` in concurrency builds.

### Verified: threading

- **#4469** (9fd88560d55, 2024-07-31) rewrote H5TS. It now has mutexes, rwlocks, condition variables, semaphores, barriers, once, thread pool, atomics and thread-local keys, on pthreads, Win32 or C11 backends. The API lock became an H5TS recursive mutex. H5CX and H5E per-thread state moved into a common `H5TS_thread_info_t` (`H5TSint.c:61`), reached through `H5TS_get_api_ctx_ptr()` and `H5TS_get_err_stack()`.
- **#6820** (6e3ced9fbe9, 2026-10-29) re-added `HDF5_ENABLE_THREADS` (default ON, `CMakeBuildOptions.cmake`), which sets `H5_HAVE_THREADS`. It is an error to disable it while THREADSAFE or CONCURRENCY is on.
- **Three build levels:**
  - `H5_HAVE_THREADS` only (the default): `H5_API_LOCK` is a no-op. The library may still spawn internal worker threads via `H5TSset_internal_threads()` / `H5TS_pool_g`.
  - `HDF5_ENABLE_THREADSAFE`: `H5TS_api_lock()` takes a recursive `api_mutex`.
  - `HDF5_ENABLE_CONCURRENCY`: `H5TS_api_lock(&dlftt)` takes a write lock on `api_lock` (an rwlock) unless the thread's "disable locking for this thread" count is non-zero, which it is inside user callbacks.
- THREADSAFE and CONCURRENCY are mutually exclusive (`CMakeLists.txt:1181`). Both refuse parallel, Fortran, C++ and HL unless `HDF5_ALLOW_UNSUPPORTED` is set. Both define `H5_HAVE_THREADSAFE_API`.
- `*_INTLOCK` variants take `H5TS_internal_lock()` instead when `H5TS_currently_concurrent_g` is set.
- **Internal concurrency:** `H5Dchunk.c:3487-3523` sets `H5TS_currently_concurrent_g` around thread-pool chunk I/O. Workers call the VFD `read`/`write` directly. This is allowed only if the VFD advertises `H5FD_FEAT_READWRITE_NO_H5_CALLS` (0x00020000, new), has no MPI, and the filters do not re-enter (`H5D__chunk_may_use_threading`, `H5Dchunk.c:2957`).
- **CI coverage:** both THREADSAFE and CONCURRENCY builds are exercised in `.github/workflows/arm-main.yml` and `main.yml`.
- **Library init:** `H5_init_library` (`H5.c:143`) calls `H5TS_first_thread_init`, then `H5E_init`, `H5FD_init`, `H5VL_init_phase1`, `H5P_init_phase1`, `H5L`, `H5O`, `H5FS`, `H5S`, `H5T`, `H5P_init_phase2`, `H5VL_init_phase2`.

### Inference: where a per-call hook fits

- The cleanest site is still the macros: a new `H5_API_SETUP_*` step after `H5_API_SETUP_PUSH_CONTEXT`, and a mirrored step in `FUNC_LEAVE_API` before `H5CX_pop`. Alternatively put it inside `H5CX_push`/`H5CX_pop` to avoid touching every variant, but `_NOPUSH` and `_NOINIT` calls would then skip it.
- Either way the hook runs under the API lock in both locking builds, so a global tick queue is serialized there.
- Risks:
  - The old non-atomic `vfd_swmr_api_entries_g` re-entrancy counter is wrong in the concurrency build. API calls made from user callbacks run with `dlftt > 0` and take no lock, and could run on another thread. It should be per-thread state in `H5TS_thread_info_t` or the H5CX node, or use H5TS atomics.
  - In the default build there is no lock at all, the same as 2022.
  - A reader VFD that touches shared index state in `read()` must either not set `H5FD_FEAT_READWRITE_NO_H5_CALLS` (which disables threaded chunk I/O for that file) or make the index thread-safe.
  - The hook must not call public API from inside the library. #4934 removed such calls because they deadlocked concurrency builds.

## 4. VFD layer

### Verified

- **`H5FD_class_t`** (`src/H5FDdevelop.h`, `H5FD_CLASS_VERSION` 0x01) has the same members and order as the 2022 branch, which had already merged `version`, `read_vector`/`write_vector`, `read_selection`/`write_selection`, `del` and `ctl`. The only type change is `hbool_t` to `bool`.
- **New since 2022:**
  - `H5FD_FEAT_READWRITE_NO_H5_CALLS`.
  - `H5FD_CTL_GET_MPI_INFO_OPCODE` (9) and `H5FD_CTL_GET_MPI_FILE_SYNC_OPCODE` (8).
  - Public `H5FDread/write_{vector_,}from_selection`.
  - Private `H5FD_open(bool try, H5FD_t **file, name, flags, fapl_id, maxaddr)`, which now returns `herr_t` with an out-parameter; the 2022 form returned `H5FD_t *`.
  - `H5FD_read_selection_id`, `H5FD_sort_selection_io_req`.
- **VFD value collision:** the old branch defined `H5_VFD_SWMR` as 12. On develop 12 is `H5_VFD_SUBFILING`, 13 is IOC and 14 is ONION (`H5FDpublic.h:42-44`). The next free value is 15.
- **Registration pattern after #4934:**
  - Each internal driver has `hid_t H5FD_<X>_id_g = H5I_INVALID_HID`, a public macro `#define H5FD_<X> (H5OPEN H5FD_<X>_id_g)`, and package functions `H5FD__<x>_register()` / `__unregister()` declared in `H5FDpkg.h`.
  - Register calls `H5FD_register(&cls, sizeof(H5FD_class_t), false)`; see `H5FDonion.c:226-258`.
  - `H5FD__init_package()` (`H5FD.c:129`) calls every `__register`. `H5FD_term_package()` calls every `__unregister`.
  - The old `H5FD_<x>_init()` / `H5FDperform_init()` pattern and the class `terminate` hook are no longer used for internal drivers.
  - `H5FDdevelop.h` holds the class struct and the `H5FD*` driver-developer API. `H5FDpublic.h` holds the values, feature flags and ctl opcodes.
- **File locking** is centralized: `H5FD_ignore_disabled_file_locks_p` is parsed from `HDF5_USE_FILE_LOCKING` in `H5FD__init_package`.
- **Wrapper patterns:**
  - Splitter (`H5FDsplitter.c`) opens two children with `H5FD_open(false, &file->rw_file, ...)` using fapl IDs carried in its fapl info (`:840-842`). It forwards `set_eoa`, `lock` and so on to both, routes `ctl` with `H5FD_CTL_ROUTE_TO_TERMINAL_VFD_FLAG` (`:1307`), and clears `H5FD_FEAT_READWRITE_NO_H5_CALLS` (`:1356`).
  - Onion opens `original_file`, `onion_file` and `recovery_file` through `H5FD_open` with a `backing_fapl_id`. It uses `H5FD_open(true, ...)` to probe for the onion file (`:1041`).
  - Subfiling/IOC live in `src/H5FDsubfiling/` and now use H5TS, not Mercury.
  - The 2022 reader VFD (`H5FDvfd_swmr.c` on the old branch) opened the HDF5 file with `H5FD_open(name, flags, H5P_FILE_ACCESS_DEFAULT, HADDR_UNDEF)` and the metadata file with a raw `HDopen` (`:532`, `:696`). It also had `H5FD_vfd_swmr_dedup()` and `H5P_push/pop_vfd_swmr_reader_vfd_on_fapl()` helpers.

### Verified: onion VFD design

Files: `H5FDonion.c`, `H5FDonion_header.c`, `H5FDonion_history.c`, `H5FDonion_index.c`.

- The logical file is the original file plus a side "onion" file of page-aligned copy-on-write pages, plus a recovery file while open read-write.
- Side-file metadata is a header (`H5FD_onion_header_t`), a history (the list of revision-record pointers) and per-revision records.
- Each `H5FD_onion_revision_record_t` carries an archival index: a sorted array of `{logical_page, phys_addr}` entries (20 bytes encoded), searched by `H5FD__onion_archival_index_find`.
- While writing, a revision index is kept in memory: a chained hash table starting at 2^10 slots, with `H5FD__onion_revision_index_init/insert/find`. It is merged into the archival index at close by `H5FD__onion_merge_revision_index_into_archival_index`.
- Reads consult the revision index, then the archival index, then the original file (`H5FD__onion_read`, `:1325`). Writes read-modify-write whole pages into the onion file (`H5FD__onion_write`, `:1448`).
- The class implements only `open`, `close`, `read`, `write`, `get/set_eoa`, `get_eof`, `sb_*`, `query` and `ctl` (`H5FD_CTL_GET_NUM_REVISIONS`). It has no `lock`, `cmp`, `flush` or `truncate`, and uses `H5FD_FLMAP_DICHOTOMY`.

### Inference

- The overlap with VFD SWMR is conceptual: page number mapped to an offset in a side file, sorted array plus hash, checksummed records. There is no drop-in reuse.
- The onion index is per-revision, committed once at close, writer-exclusive and VFD-internal. VFD SWMR needs a per-tick index published atomically while readers poll, with delayed-write and max-lag semantics, populated from the page buffer rather than from VFD writes.
- Onion is the best structural template for file layout, encode/decode split and registration. `H5FD__onion_archival_index_find` and the hash index are reasonable code to imitate.

## 5. H5F open/close/flush and legacy SWMR

### Verified

- **`H5F_open(bool try, H5F_t **_file, name, flags, fcpl_id, fapl_id)`** (`H5Fint.c:1826`), in order:
  1. `H5F__check_if_using_file_locks`.
  2. Tentative `H5FD_open(true, ...)` with CREAT/TRUNC/EXCL stripped if the driver has `cmp`, then the real open.
  3. `H5F__sfile_search(lf)`. If the file is already open, check the SWMR and RDWR flags agree and share it.
  4. Otherwise `H5FD_lock(lf, rw)` if locking, then `H5F__new` (which runs `H5AC_create` at `:1349` and `H5F__sfile_add`).
  5. Page-buffer properties and the parallel checks.
  6. New file: `H5PB_create`, `H5F__super_init`, `H5G_mkroot`. Existing file: `H5F__super_read(file, a_plist, true)`, `H5PB_create`, `H5G_mkroot`.
  7. Close degree, evict-on-close, external path, actual name.
  8. Superblock status flags if the driver has a `lock` callback.
- **`H5F__new`** (`:1131`):
  - Requires `H5FD_FEAT_SUPPORTS_SWMR_IO` if either SWMR flag is set (`:1268`).
  - Sets `read_attempts` to `H5F_SWMR_METADATA_READ_ATTEMPTS` and turns the accumulator off for SWMR (`:1299-1304`).
- **Status flags** (`H5Fpkg.h:50-53`): `H5F_SUPER_WRITE_ACCESS` 0x01, `H5F_SUPER_SWMR_WRITE_ACCESS` 0x04.
  - Read-write open on a v3+ superblock fails if either flag is already set ("may use h5clear"). Otherwise it sets them and flushes the superblock and its extension by tag.
  - A SWMR writer then unlocks the file (`H5Fint.c:2221`).
  - A SWMR reader requires both flags set or both clear.
  - A plain read-only open fails if either is set.
- **Other SWMR rules:** SWMR plus cache image is rejected (`:2013`). `H5F__start_swmr_write` is at `:3787`. `H5F__super_read` enforces superblock version 3 or later for SWMR write and skips the EOF check for SWMR read (`H5Fsuper.c:448`, `:560`).
- **Locking controls:** env `HDF5_USE_FILE_LOCKING` (`H5public.h:237`) is parsed in `H5F__parse_file_lock_env_var` (`H5Fint.c:275`, values `BEST_EFFORT` / `TRUE` / `1` / other) and again in H5FD init. The fapl properties are `H5F_ACS_USE_FILE_LOCKING_NAME` and `H5F_ACS_IGNORE_DISABLED_FILE_LOCKS_NAME`. Shared state is `use_file_locking` and `ignore_disabled_locks`. sec2 uses `HDflock` with `LOCK_NB` (`H5FDsec2.c:904`).
- **Flush:**
  - `H5F__flush_phase1` (`:2295`): `H5D_flush_all`, `H5MF_free_aggrs`.
  - `H5F__flush_phase2(f, closing)` (`:2332`): `H5AC_prep_for_file_flush`, `H5AC_flush`, `H5FD_truncate`, `H5AC_flush` again, `H5AC_secure_from_file_flush`, `H5F__accum_flush`, `H5PB_flush`, `H5FD_flush`.
- **`H5F__dest`** (`:1404`): set `closing`; phase 1; `H5AC_prep_for_file_close`; phase 2; EFC destroy; `H5MF_close`; clear status flags; `H5MF_free_aggrs` and truncate; unpin driver info and superblock; `H5F__sfile_remove`; `H5AC_dest`; `H5PB_dest`; root group free; `H5F__accum_reset`; `H5FO_dest`.
- **Superblock:** `H5Fsuper.c` has `H5F__super_read` (`:306`) and `H5F__super_init` (`:1048`). `H5Fsuper_cache.c` holds the `H5AC_SUPERBLOCK` and `H5AC_DRVRINFO` classes. There is no superblock refresh routine on develop.
- `H5F_shared_t` (`H5Fpkg.h`) has no tick, VFD SWMR or deferred-free fields.
- **Old-branch H5F surface** (`H5Fprivate.h` on the old branch, plus `src/H5Fvfd_swmr.c`, 2568 lines, which does not exist on develop): `H5F_vfd_swmr_init`, `H5F_vfd_swmr_close_or_flush`, `H5F_vfd_swmr_writer_prep_for_flush_or_close`, `H5F_vfd_swmr_writer_end_of_tick`, `H5F_vfd_swmr_reader_end_of_tick`, `H5F_update_vfd_swmr_metadata_file`, `H5F_vfd_swmr_writer_delay_write`, `H5F_vfd_swmr_insert/remove/update_entry_eot`, `H5F_vfd_swmr_enlarge_shadow_index`; the public `H5F_vfd_swmr_config_t` (`H5Fpublic.h:376`) and the fapl property `H5F_ACS_VFD_SWMR_CONFIG_NAME`.

### Inference

- The 2022 hooks have clear homes: `H5F_vfd_swmr_init` after superblock read/init in `H5F_open`; `H5F_vfd_swmr_close_or_flush` in `H5F__flush_phase2` and `H5F__dest`; `H5F_vfd_swmr_writer_prep_for_flush_or_close`.
- They must be re-threaded through the new `try` open signature and the `H5F__post_open` / VOL-wrap flow.
- VFD SWMR must decide how it interacts with the superblock status-flag checks and locking (a reader opens read-only while the writer holds `WRITE_ACCESS`), and with the `H5FD_FEAT_SUPPORTS_SWMR_IO` gate.

## 6. H5MF

### Verified

- **Files:** `H5MF.c`, `H5MFaggr.c`, `H5MFsection.c`, `H5MFdbg.c`, `H5MFpkg.h`, `H5MFprivate.h`.
- **Free-space managers** are per `H5F_mem_page_t`: `fs_man[]`, `fs_addr[]`, `fs_state[]` in `H5F_shared_t`. `H5MF__alloc_to_fs_type` (`:299`) maps the allocation type and size to a manager.
- **Allocation:** `H5MF_alloc` (`:799`) goes to `H5MF__alloc_pagefs` (`:911`) for the PAGE strategy, with small/large section classes and `H5PB_add_new_page`. Otherwise it uses the aggregators `meta_aggr` and `sdata_aggr` in `H5MFaggr.c`.
- **`H5MF_xfree(f, alloc_type, addr, size)`** (`:1108`) is a single monolithic function:
  - Sets the ring and unsettles it.
  - Rejects temporary addresses.
  - Calls `H5F__accum_free` for non-raw types.
  - Tries `H5MF_try_shrink` if no manager exists.
  - Drops the space when deleting or when there is no free-space manager.
  - Otherwise builds a section and calls `H5MF__add_sect` or `H5FS_sect_try_merge`.
- **Signature drift:** `H5MF__add_sect` now takes a fifth argument, `bool *section_merged_or_shrunk`.
- **2022 branch shape:** `H5MF_xfree` was a thin wrapper. If the file was a VFD SWMR writer, not closing, and `alloc_type == H5FD_MEM_DRAW`, it called `H5MF__defer_free` (queueing with `free_after_tick = tick_num + max_lag`) then `H5MF_process_deferred_frees`. Otherwise it called `H5MF__xfree_impl` / `__xfree_inner_impl`. `H5MF_alloc` also called `H5MF_process_deferred_frees` at entry.

### Inference

- The intercept is the top of `H5MF_xfree`, before the ring change: rename the current body to an `__xfree_impl` and add the deferral wrapper, plus a drain call at `H5MF_alloc` entry and at tick, flush and close.
- Deferred raw frees must be drained or dropped before `H5MF_close` and `H5MF_settle_raw_data_fsm` (`:2624`) in the close path.
- #6686 means the global heap is "raw" for page-buffer accounting, while the old deferral tested `H5FD_MEM_DRAW` only. Whether GHEAP frees need deferring is a design question.

## 7. Test infrastructure

### Verified

- **Autotools is gone:** no `configure.ac` or any `Makefile.am`. CMake 3.26 minimum, C11 (`config/flags/HDFCompilerFlags.cmake:12`).
- **Test program lists** (`test/CMakeLists.txt`):
  - `H5_EXPRESS_TESTS` (`:448`) and `H5_TESTS` (`:462`, which includes `page_buffer`, `swmr`, `onion`), built via the `ADD_H5_EXE` macro.
  - `H5_CHECK_TESTS` (`:722`, includes `flushrefresh`).
  - `H5_SWMR_TESTS` (`:790`): `swmr_addrem_writer`, `_generator`, `_reader`, `_remove_reader`, `_remove_writer`, `_sparse_reader`, `_sparse_writer`, `_start_write`, `_writer`.
  - `H5_VDS_SWMR_TESTS` (`:806`).
  - Standalone targets `accum_swmr_reader`, `use_append_chunk`, `use_append_mchunks`, `use_disable_mdc_flushes`, `use_append_chunk_mirror`.
  - `swmr_common.c` and `testframe.c` are in the test library (`:24-36`).
- **Test registration** (`test/CMakeTests.cmake`):
  - A `foreach` over `H5_TESTS` creates `H5TEST-<name>`, and `H5TESTXPR-<name>` for express tests. Each runs through `config/cmake/runTest.cmake` (`${HDF_RESOURCES_DIR}/runTest.cmake`) with `TEST_SKIP_COMPARE=TRUE`, or directly under memcheck.
  - Each requires the `clear_H5TEST` fixture and runs in `${HDF5_TEST_BINARY_DIR}/H5TEST` (`:358-436`).
  - `H5TEST_SEPARATE_TESTS` get hand-written blocks.
  - Every test honours `HDF5_DISABLE_TESTS_REGEX`.
- **Multi-process tests:**
  - `test/ShellTests.cmake` is included when `HDF5_TEST_SHELL_SCRIPTS` is ON (the default; `test/CMakeTests.cmake:1057`). On UNIX with bash it configures `test_use_cases.sh.in`, `test_swmr.sh.in`, `test_vds_swmr.sh.in` and, if perl is found, `test_flush_refresh.sh.in`. It registers `H5SHELL-test_flush_refresh`, `H5SHELL-test_use_cases`, `H5SHELL-test_swmr` and `H5SHELL-test_vds_swmr`.
  - The scripts are the old autotools ones: background processes, `wait`, writer message files with a 300 s timeout, and the `swmr_check_compat_vfd` gate from `utils/test` (built only when `HDF5_TEST_SWMR` is ON).
  - On Windows the PowerShell equivalents are configured but their `add_test` lines are commented out.
  - A second flushrefresh driver, `H5TEST-testflushrefresh` via `test/flushrefreshTest.cmake` plus the perl script `bin/runbkgprog`, exists only under `ENABLE_EXTENDED_TESTS` (default OFF; `test/CMakeTests.cmake:1063-1118`).
  - In-process fork tests: `test/swmr.c:2566-3047` and `:5245+` (file locking; needs `H5_HAVE_FORK`, `WAITPID`, `FLOCK`), and `test/accum.c:2218` (execs `accum_swmr_reader`).
  - IPC helpers `h5_send_message` / `h5_wait_message` (`test/h5test.h:1352`, `:1381`).
- **Timeouts:** `DART_TESTING_TIMEOUT` is 1200 s. Derived values are `CTEST_SHORT_TIMEOUT` (/2), `CTEST_LONG_TIMEOUT` (x2) and `CTEST_VERY_LONG_TIMEOUT` (x3), in root `CMakeTests.cmake:39-47`. They are applied per test, for example to `H5TEST-cache`, `H5TEST-big`, `H5TESTXPR-fheap`. `testframe.h` sets `H5_ALARM_SEC` to 1200.
- **Labels:** effectively unused. There is one `LABELS "H5PLUGIN"` in `test/CMakeTests.cmake:1049`. Selection is by name prefix (`H5TEST-`, `H5TESTXPR-`, `H5SHELL-`). No `RUN_SERIAL` or `RESOURCE_LOCK` is used in `test/`.
- **Express level:**
  - CMake cache variable `HDF_TEST_EXPRESS` (0-3, default 3; `cacheinit.cmake` uses 2) becomes the compile definition `H5_TEST_EXPRESS_LEVEL_DEFAULT` (`test/CMakeLists.txt:57`, `:96`).
  - Runtime env `HDF5TestExpress` overrides it in `h5_get_testexpress()` (`test/h5test.c:890`).
  - Also `GetTestExpress` / `SetTestExpress` in testframe.
  - `.github/workflows/testxpr.yml` runs `-R H5TESTXPR`.
- **testframe API** (`test/testframe.h`): `TestInit`, `AddTest(name, func, setup, cleanup, params, param_size, descr)`, `TestParseCmdLine`, `PerformTests`, `TestSummary`, `TestShutdown`, `GetTestVerbosity`, `GetTestExpress`, `GetTestCleanup`, `GetTestNumErrs`, `TestErrPrintf`, `SetTest`, `Get/SetTestMaxNumThreads`, `TestAlarmOn/Off`. Used by `testhdf5`, `ttsafe` and similar; most standalone tests use the `h5test.h` macros (TESTING, PASSED, TEST_ERROR).
- **CI parallelism:** `ctest . --parallel 2` in `main.yml:303`, `main-static.yml:188`, `main-spc.yml` and `testxpr.yml:71`. Builds use `--parallel 3`. `CMakePresets.json` has `"jobs": 2`.
- **Fault injection / mock clock:** none found. Time comes from `H5_now_usec()` (`H5timer.c:137`, `CLOCK_MONOTONIC`) and `H5_nanosleep()` (`H5system.c:857`), with no indirection. The old branch's `test/stubs.c` (clock stubs) is not on develop.
- **Old-branch tests to port:** `test/vfd_swmr.c`, `vfd_swmr_common.[ch]`, about 17 `vfd_swmr_*_{writer,reader}.c` programs, `test_vfd_swmr.sh.in`, `stubs.c`, and a rewritten `page_buffer.c`.

### Inference

- Shell-driven multi-process tests are still the established pattern, so a `test_vfd_swmr.sh` fits `ShellTests.cmake` directly. They are POSIX-only in practice.
- CI runs ctest with two jobs and all `H5SHELL-*` tests share the `H5TEST` working directory with no resource locks. New timing-sensitive tick tests should use unique file names or subdirectories and probably `RUN_SERIAL` or generous max-lag settings.
- A deterministic clock seam would have to be introduced, for example by wrapping `H5_now_usec` or reviving the stubs approach.

## 8. Removed or renamed since mid-2022

### Verified

| 2022 code used | develop today |
|---|---|
| `HDassert`, `HDmemcpy`, `HDfprintf`, `HDmalloc`, `HDstr*` | Removed (#3191, #3194, #3211, #3540); use plain C. Remaining `HD*` wrappers in `H5private.h` are POSIX/portability ones: `HDopen`, `HDclose`, `HDread`, `HDwrite`, `HDpread`, `HDpwrite`, `HDlseek`, `HDaccess`, `HDstat`, `HDfstat`, `HDflock`, `HDftruncate`, `HDunlink`, `HDremove`, `HDgettimeofday`, `HDnanosleep`, `HDsleep`, `HDgetpid`, `HDsetenv`, `HDrealpath`, `HDmkdir`, plus a few more |
| `hbool_t`, `TRUE`/`FALSE` | `bool`, `true`/`false` in `src` (#3496); `hbool_t` survives in one file only |
| `H5F_addr_eq/lt/gt/defined` | `H5_addr_*` (121 files) |
| `HGOTO_ERROR(...)` without a semicolon | Now a `do { } while (0)` macro (#3308); a trailing `;` is required. `HGOTO_ERROR_TAG`, `HDONE_ERROR`, `HSYS_GOTO_ERROR` remain in `H5Eprivate.h` |
| Centralized package init (PR#1024 era; no `H5_MY_PKG_INIT`) | Deferred init restored by #4934: each `H5Xmodule.h` defines `H5_MY_PKG` and `H5_MY_PKG_INIT YES/NO`, with `H5X__init_package()` and `H5_PKG_INIT_VAR`. There is no `H5_PKG_INIT` macro on either ref |
| `H5FD_vfd_swmr_init()` + class `terminate` | `H5FD__x_register/unregister` + `H5OPEN` macro (section 4) |
| `H5FD_open()` returning `H5FD_t *` | `herr_t H5FD_open(bool try, H5FD_t **, ...)`; `H5F_open` and `H5F_prefix_open_file` likewise gained `try` plus an out-parameter |
| `src/H5queue.h` (BSD `TAILQ`, used for `eot_queue_g`) | Not on develop. The Mercury queue header was also removed by #4469. No `TAILQ_` or `SLIST_` use in `src` |
| `src/H5retry_private.h` | Not on develop |
| `src/uthash.h` | Present; used by `H5C.c:1357-1382` for the tag list (`HASH_FIND`, `HASH_ADD`) |
| H5SL, H5FL | Both present with unchanged APIs. Changes since 2022 are mechanical; #6716 is comment-only. Develop's H5PB still depends on H5SL |
| `H5TRACE` API tracing macros | No occurrences in `src/` |
| Autotools (`configure.ac`, `Makefile.am`, `.sh.in` run by `make check`) | Removed; CMake only. The `.sh.in` tests are configured by `ShellTests.cmake` |
| Single `H5C.c` | Split across `H5Centry.c`, `H5Cint.c`, `H5Ctag.c` and others |
| `H5_VFD_SWMR` = 12 | Collides with `H5_VFD_SUBFILING`; use 15 or higher |
| Old H5TS (pthread-only global mutex, own H5CX/H5E thread-local keys) | New H5TS, three build levels, `dlftt` (section 3) |
| C99 | C11 required |

## Not checked

- Changes to deprecated-symbol handling (`H5_NO_DEPRECATED_SYMBOLS` and the 2.0 API removals).
- VOL-side changes: develop's native file optional ops end at `H5VL_NATIVE_FILE_POST_OPEN` (28), but whether the old branch added VOL optional ops for its public VFD SWMR calls was not checked.
- The `git merge-base` of the two refs is from August 2020 (the branch synced with develop by non-merge commits), so `git diff merge-base..branch` is not a usable picture of the feature's footprint. Read the branch files directly instead.
- The old branch's 4032-line `H5Pfapl.c` delta and its public `H5F_vfd_swmr_config_t` and `H5F_ACS_VFD_SWMR_CONFIG_NAME` property were not compared in detail against develop's property registration and encode/decode pattern.
