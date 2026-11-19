# Page buffer (H5PB) internals: a guided tour

Audience: an HDF5 library developer who knows the metadata cache, H5MF,
H5FD and the accumulator, but has never opened `src/H5PB*`.

Scope: how the code on this branch actually behaves, read from source
(`src/H5PB.c`, `H5PBpkg.h`, `H5PBprivate.h`, `H5PBmodule.h`) and its call
sites. Line numbers refer to `feature/page-buffer-rework` @ 12eba561742.
Defects are only flagged in passing; the full critique, with severity
ratings, is in `PAGE_BUFFER_NOTES.md` in this directory (IDs like **C1**
below refer to that document).

---

## 1. What it is, in one paragraph

The page buffer is a per-file, fixed-size, LRU cache of *file pages*
(`fs_page_size` bytes each, default 4 KiB) that sits **below** the metadata
cache and the dataset raw-data code, and **above** the accumulator and the
VFD. It only exists for files that use the paged file space strategy
(`H5F_FSPACE_STRATEGY_PAGE`), because it relies on the guarantee that paged
aggregation gives: small metadata objects never cross a page boundary, and
metadata and raw data never share a page. It caches small (< 1 page) I/O
only. I/O of a page or more goes around it, and for raw data the buffer
then patches up whatever overlapping pages it holds so it stays coherent
with the file.

It was written by Mohamad Chaarawi for 1.10.1 (paged aggregation release).
Many function headers say "created without documentation, what follows is
my best understanding" (John Mainzer, 2016). It is ~1,575 lines with no
internal layering: two big functions (`H5PB_read`, `H5PB_write`) carry
almost all the logic.

---

## 2. Where it sits

```
   H5C / H5AC (metadata cache)        H5D (contig sieve buf, chunk cache, ...)
                 \                            /
                  \                          /
          H5F_block_read/write, H5F_shared_block_read/write   (src/H5Fio.c)
              - rejects I/O touching the temporary address space
              - maps H5FD_MEM_GHEAP -> H5FD_MEM_DRAW
                              |
                    H5PB_read / H5PB_write                    (src/H5PB.c)
                     /                    \
       "large" / bypass path          "small" path, and all page-level I/O
                 |                     the PB does itself (miss fills,
     H5F__accum_read/write             evictions, flushes)
                 |                              |
                 +--------------> H5FD_read / H5FD_write <---+
```

Key points:

- **Every** `H5F_block_read/write` goes through `H5PB_read/write`, even when
  there is no page buffer. With `f_sh->page_buf == NULL` those functions are
  a thin pass-through to `H5F__accum_read/write`. So the PB layer is the
  permanent gatekeeper between H5F and the accumulator.
- The **global heap is raw data** as far as the PB is concerned
  (`H5Fio.c:94`). `H5MF_mem_type_is_raw()` / `H5MF_mem_page_type_is_raw()`
  encode the same rule and must stay in step with it.
- Page reads/writes the PB issues itself go **straight to `H5FD_*`**, not
  through the accumulator. The accumulator only sees the bypass path.
- **Selection and vector I/O do not go through the PB.**
  `H5F_shared_select_*` / `H5F_shared_vector_*` call `H5FD_*_selection` /
  `H5FD_*_vector` directly. That is why `H5D__contig_may_use_select_io()`
  (`H5Dcontig.c:830`) and the chunk equivalent (`H5Dchunk.c:2909`) call
  `H5PB_enabled()` and turn selection I/O off
  (`H5D_SEL_IO_PAGE_BUFFER`) whenever a page buffer is active. If you add a
  new I/O path that bypasses `H5F_block_*`, you must do the same or the PB
  will go stale.

---

## 3. Lifecycle and configuration

### User-visible knobs

| API | Effect |
|---|---|
| `H5Pset_file_space_strategy(fcpl, H5F_FSPACE_STRATEGY_PAGE, ...)` | Required. No paged strategy, no page buffer. |
| `H5Pset_file_space_page_size(fcpl, n)` | Page size; becomes `page_buf->page_size`. |
| `H5Pset_page_buffer_size(fapl, size, min_meta_perc, min_raw_perc)` | Total size and the two eviction floors (section 6). |
| `H5Fget_page_buffering_stats` / `H5Freset_page_buffering_stats` | Stats (section 8). Fail if the file has no PB. |

The ros3 VFD (`H5FDros3.c:448`) substitutes its own default PB size when the
fapl value is left at the default, so ros3 users of paged files get one
without asking.

### Creation (`H5F_open`, `H5Fint.c:2038-2138`)

1. Read `size`, `min_meta_perc`, `min_raw_perc` from the fapl.
   `H5PB_SIZE_DEFAULT_VALUE` is 0, i.e. off.
2. **Parallel**: if the driver has `H5FD_FEAT_HAS_MPI` and a PB was asked
   for, `H5F_open` **fails** ("page buffering is disabled for parallel"),
   even for one rank. All the parallel code inside `H5PB.c` is therefore
   unreachable today (see section 9).
3. **New file**: `H5PB_create()` is called *before* `H5F__super_init()`, so
   the superblock and root group are written through the PB.
   **Existing file**: the superblock is read first (without a PB, since the
   strategy isn't known yet), then the PB is created only if the file's
   stored strategy is paged; the size is bumped up to one page if it was
   smaller.

`H5PB_create()` (`H5PB.c:278`):

- Errors if the strategy isn't paged.
- Rounds `size` down to a multiple of the page size; errors if it is less
  than one page and not a multiple.
- Converts the percentages to page counts:
  `min_meta_count = size * min_meta_perc / (page_size * 100)`, same for raw.
- Creates two skip lists keyed by `haddr_t` (`slist_ptr`, `mf_slist_ptr`)
  and an `H5FL` factory for page-sized buffers.
- Stores the result in `f_sh->page_buf`. `H5F_get_access_plist()`
  (`H5Fint.c:432`) copies the settings back into a returned fapl.

### Flush and close

- `H5PB_flush()` is called from `H5F__flush_phase2()` (`H5Fint.c:2389`)
  **after** the metadata cache and the accumulator are flushed and **before**
  `H5FD_flush()`. That order matters: the MDC writes through the PB, so the
  PB must drain last. Flush writes every dirty page but evicts nothing. It is
  a no-op for read-only files.
- `H5PB_dest()` is called from `H5F__dest()` after `H5AC_dest()`. It flushes,
  then frees every entry in both skip lists and the factory.

---

## 4. Data structures

### `H5PB_t` (`H5PBprivate.h`) – one per `H5F_shared_t`

| Field | Meaning |
|---|---|
| `max_size`, `page_size` | Capacity in bytes (multiple of `page_size`). Capacity in pages is `max_size / page_size`. |
| `min_meta_perc`, `min_raw_perc` | As set on the fapl; kept only so they can be reported back. |
| `min_meta_count`, `min_raw_count` | Eviction floors in pages. |
| `meta_count`, `raw_count` | Current population of each kind. `meta_count + raw_count == H5SL_count(slist_ptr)`. |
| `slist_ptr` | The index: every resident page, keyed by page address. |
| `mf_slist_ptr` | "Newly allocated, never written" pages reported by H5MF (section 7). These entries have **no buffer** and are **not** resident. |
| `LRU_head_ptr`, `LRU_tail_ptr`, `LRU_list_len` | Doubly-linked LRU of resident pages; head = most recent. `LRU_list_len == H5SL_count(slist_ptr)`. |
| `page_fac` | `H5FL` factory sized to one page. |
| `accesses/hits/misses/evictions/bypasses[2]` | Stats; index 0 = metadata, 1 = raw. |

### `H5PB_entry_t` (`H5PBpkg.h`) – one per page

| Field | Meaning |
|---|---|
| `page_buf_ptr` | The page image (`page_size` bytes from `page_fac`). |
| `addr` | Page-aligned file address; the skip-list key. |
| `type` | `H5F_mem_page_t`, but really the `H5FD_mem_t` of the access that **created** the entry (cast). Used only to (a) pick meta vs raw for the counters and eviction policy and (b) pick the EOA type when writing the page back. |
| `is_dirty` | Needs writing on eviction/flush. |
| `next`, `prev` | LRU links. |

There is no reference count, no pinning, no "being written" state, and no
notion of multi-page entries. An entry is exactly one page.

LRU manipulation is done by the macros at the top of `H5PB.c`
(`H5PB__INSERT_LRU`, `H5PB__REMOVE_LRU`, `H5PB__MOVE_TO_TOP_LRU`), modelled on
the H5C list macros.

---

## 5. The I/O paths

Everything is decided by three facts about the request: is it **raw**
(`type == H5FD_MEM_DRAW`, after the GHEAP mapping), is it **large**
(`size >= page_size` — note: exactly one page counts as large), and is the
file **MPI** (forces `bypass_pb`; unreachable in practice).

### 5.1 Decision table

| Request | `H5PB_read` | `H5PB_write` |
|---|---|---|
| No PB | accumulator | accumulator |
| Large metadata | accumulator, done. PB not consulted. | accumulator, done. PB not consulted (so a cached copy of that page would go stale; see `H5PB_remove_entry`, section 7). |
| Large raw | accumulator (which passes raw through to the VFD), then **overlay dirty PB pages** onto the result (5.3) | accumulator, then **fix up PB pages** covered by the write (5.4) |
| Small metadata | PB, assumed to touch exactly **one** page | PB, one page |
| Small raw | PB, may touch **one or two** pages (an arbitrary hyperslab of a big contiguous dataset can straddle a boundary) | PB, one or two pages |

"Small metadata touches one page" is an assumption, not a check. It is true
because paged aggregation never lets a small metadata allocation cross a
page, but the write path will overrun the page buffer if a caller ever
violates it (**C3** in the notes). The read path clamps instead
(silently short read, **C4**).

### 5.2 Small I/O (the real cache) – `H5PB.c:829-955` (read), `1146-1302` (write)

For each touched page (1 or 2), compute `search_addr` (page-aligned),
`offset` into the page, `buf_offset` into the caller's buffer and
`access_size`, then:

**Hit** (page in `slist_ptr`):
- read: copy page → caller buffer.
- write: copy caller buffer → page, set `is_dirty`.
- move to LRU head, `hits++`.

**Miss**:
1. If the buffer is full (`count * page_size >= max_size`), call
   `H5PB__make_space()` to evict **one** page (section 6).
   If it returns `false` (nothing evictable under the floors), the **whole
   request** goes straight to `H5FD_read/write` (not the accumulator) and
   nothing is cached. This can only happen on the first page (`assert(0 == i)`).
2. Build the page image:
   - **read**: allocate, read the page from the VFD, trimmed to EOA
     (error if the page starts past EOA). Then copy out to the caller.
   - **write, page is in `mf_slist_ptr`** (freshly allocated by H5MF):
     move that entry over, give it a buffer, zero everything outside the
     region being written. No file read. Counted as a **hit**.
   - **write, otherwise**: allocate a zeroed buffer; if the page starts
     below EOF, read it from the VFD (trimmed to EOA), so this is a
     read-modify-write. Pages past EOF stay zero-filled. (EOF is skipped for
     MPI drivers, which can't report it cheaply.)
   - Copy the caller's bytes in; set `is_dirty`.
3. `H5PB__insert_entry()`: insert into `slist_ptr`, bump `meta_count` or
   `raw_count` according to the entry's type, put at LRU head, `misses++`.

Note a read miss creates a **clean** page; a write miss creates a **dirty**
page. Clean pages are never written back.

### 5.3 Large raw read – `H5PB.c:764-828`

The data is read from the file first via the accumulator. Clean resident
pages match the file, so only **dirty** resident pages that overlap the
range need to be copied over the result. The loop walks the skip list from
the first page with `H5SL_find` / `H5SL_next` and handles three cases:
partial first page, partial last page, full middle page.

This loop has two known bugs that produce wrong data (**C1**: assumes
`H5SL_next` returns the *next page in the range*, which is false when there
are gaps; **C2**: middle-page offset is wrong for an unaligned `addr`). Read
it with those in mind.

### 5.4 Large raw write – `H5PB.c:1078-1145`

The data is written to the file first via the accumulator. Then, for each
page the request covers:

- **Partially covered first/last page that is resident**: copy the new bytes
  into it and mark it dirty. (It has to be kept, because it may hold other
  dirty bytes the file doesn't have yet; marking it dirty ensures the
  combined image is written later.)
- **Fully covered page that is resident**: drop it, dirty or not. The file
  now holds newer data for every byte of it.

No new pages are created by a large write.

### 5.5 `H5PB_enabled()` – `H5PB.c:1319`

Answers "might the PB handle raw I/O on this file?" for the dataset layer's
selection-I/O decision (section 2). It ignores size. As a side effect it
bumps `bypasses[1]` when it says no.

---

## 6. Eviction – `H5PB__make_space()` (`H5PB.c:1438`)

Called only when the buffer is exactly full and a miss needs a slot. It
evicts **at most one** page per call; the asserts in `H5PB__insert_entry`
check the size limit is never exceeded.

Policy: LRU, modified by the two floors, and the floors only protect a
population **against the other population**:

- Inserting **raw**: if there are no raw pages and metadata is exactly at its
  floor, return `false` (bypass). Otherwise, start at the LRU tail and walk
  toward the head past metadata pages while `meta_count <= min_meta_count`.
  The first page that isn't a protected metadata page is the victim. In
  practice: when metadata is at or below its floor, the victim is the
  least-recently-used *raw* page.
- Inserting **metadata**: mirror image with `min_raw_count`.
- Inserting a type whose population is above the other's floor: plain LRU
  tail.

So `min_meta_perc = 100` means "raw data never displaces metadata"; raw I/O
then runs uncached once the buffer is full of metadata.

The victim is removed from the index and LRU, the count is decremented, it
is written if dirty (`H5PB__write_entry`), `evictions++`, and both the page
image and the entry are freed.

`H5PB__write_entry()` (`H5PB.c:1537`) writes the page with
`H5FD_write(type = entry->type)`, trimmed to the EOA for that type, and
skips the write entirely if the page now starts past EOA (the file shrank
under it). It always clears `is_dirty`.

Note there is no "write may fail, keep the entry" handling: an error during
eviction leaves the entry already unlinked (notes, section 3.2).

---

## 7. Coherence with the rest of the library

The PB holds page images; other layers change the file without going
through the small path. These are the hooks that keep it honest:

| Hook | Caller | Why |
|---|---|---|
| `H5PB_add_new_page(f_sh, type, page_addr)` | `H5MF__alloc_pagefs()` small-allocation path (`H5MF.c:1009`), when it starts a brand-new page for a small allocation | Lets the first write to that page skip the read from disk: the page has no valid contents yet. Puts a buffer-less entry in `mf_slist_ptr`, which `H5PB_write` consumes on the page's first small-write miss. If an entry for that address already exists it's left alone (it means the page was freed and reallocated). Entries are never removed on free (**C6**). |
| `H5PB_remove_entry(f_sh, addr)` | `H5MF__sect_small_merge()` (`H5MFsection.c:740`) when merging small sections reconstitutes a whole free **metadata** page that is returned to the large free-space manager | That page may later be reallocated as part of a **large** metadata object, whose writes bypass the PB. Without this, the stale small-object page image would survive and could be flushed over the new data (the "fheap corruption bug"). Raw pages don't need it because large raw writes already fix up the PB (5.4). Asserts the entry is metadata. |
| `H5PB_update_entry(page_buf, addr, size, buf)` | `H5C__flush_single_entry()` (`H5Centry.c:770`) when given `H5C__UPDATE_PAGE_BUFFER_FLAG`, which only `H5Cmpio.c` sets | Parallel: when rank 0 writes metadata and the other ranks just mark it clean, their PB copies must be refreshed from the MDC image. Unreachable while parallel PB is refused at open. The callers check for `< 0`. |
| Selection-I/O veto via `H5PB_enabled()` | `H5Dcontig.c`, `H5Dchunk.c` | Selection/vector I/O bypasses the PB (section 2). |

What is **not** hooked (**C5**): the free of a page that is resident in
the PB generally doesn't evict it; it relies on the page either being rewritten
before reuse or being trimmed by the EOA check at write-back. Large metadata
I/O never consults the PB. Truncation of the file (EOA shrink) is handled
only lazily in `H5PB__write_entry`.

---

## 8. Statistics

Indices: `[0]` metadata, `[1]` raw.

- `accesses`: per *call* that reaches the PB path (including large raw).
- `hits` / `misses`: per *page* on the small path. A first write to an
  H5MF-announced new page counts as a hit.
- `bypasses`: per call that went to the accumulator (all large I/O, plus
  `H5PB_enabled() == false`). Large raw I/O is counted as both an access
  and a bypass.
- `evictions`: per page evicted.

`H5PB_print_stats()` (debug only) reports hit rate as
`hits / (accesses - bypasses)`; the raw line mistakenly uses
`bypasses[0]`.

---

## 9. Parallel: what's there and why it doesn't run

`H5PB_read`, `H5PB_write` and `H5PB_enabled` each start with an
`#ifdef H5_HAVE_PARALLEL` block that sets `bypass_pb = true` for any MPI
driver (the `#if 0` alternative, "bypass only if `mpi_size > 1`", carries
the comment "MSC - why this stopped working?"). The intended design was:

- Raw data on MPI files: never cached.
- Metadata on MPI files: writes go through the accumulator and then
  `H5PB_update_entry` refreshes any cached copy; reads still use the PB.
- Non-writing ranks refresh their PB via the MDC
  `H5C__UPDATE_PAGE_BUFFER_FLAG` path.

None of it executes, because `H5F_open` refuses a PB on any MPI file
(`H5Fint.c:2076`), and also refuses one with collective metadata writes.
The parallel test in `testpar/t_file.c` is compiled out. The notes
(section 3.3) explain why the remnants wouldn't be correct if re-enabled.

---

## 10. Invariants worth knowing (and asserting when you change things)

1. `H5SL_count(slist_ptr) == LRU_list_len == meta_count + raw_count`.
2. `H5SL_count(slist_ptr) * page_size <= max_size`.
3. Every resident entry's `addr` is a multiple of `page_size` and has a
   non-NULL `page_buf_ptr`. `mf_slist_ptr` entries have `page_buf_ptr == NULL`
   and are never on the LRU.
4. An address is never in both skip lists at once in the intended design
   (the write miss *moves* the entry), though nothing enforces it.
5. A clean resident page equals the file contents for that page.
   Everything in section 7 exists to preserve this.
6. Small metadata I/O touches one page; small raw I/O touches at most two.
7. The meta/raw classification of an entry is fixed at creation from the
   creating access's type and must agree with `H5MF_mem_page_type_is_raw`.

---

## 11. Reading order for the source

1. `H5PBprivate.h` / `H5PBpkg.h` – the two structs (5 minutes).
2. `H5Fio.c:77-220` – how you get in.
3. `H5PB_read` small path (`H5PB.c:829-955`) – the core idea.
4. `H5PB__make_space`, `H5PB__insert_entry`, `H5PB__write_entry`.
5. `H5PB_write` small path, including the `mf_slist_ptr` handling, then
   `H5MF.c:~1000` to see where those entries come from.
6. Large raw read/write fix-up loops.
7. `H5PB_remove_entry` with `H5MFsection.c:~720` (the fheap story).
8. Last, if you care about parallel: `H5PB_update_entry`, `H5Centry.c:770`,
   `H5Cmpio.c`.

Tests: `test/page_buffer.c` (serial; reaches into `f->shared->page_buf`
via `H5F_FRIEND` and counts skip-list entries), `testpar/t_file.c` (compiled out).
