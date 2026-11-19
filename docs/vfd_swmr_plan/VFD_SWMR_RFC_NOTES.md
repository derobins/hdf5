# VFD SWMR design intent: notes from the RFCs, user guide and punch list

Date: 2026-11-19

These notes distil the design intent of VFD SWMR from the design documents, independent of the code. They merge a digest of the Sept 2020 RFC with a delta against the May 2022 RFC. Each point says which document it comes from, and where the documents disagree.

## Documents read

| Short name | Path | Notes |
|---|---|---|
| RFC-2022 | `docs/VFD_SWMR_RFC_220519.pdf` | May 19 2022, v10, 88 pages. The latest RFC. Page numbers below are from this document. |
| RFC-2020 | `docs/VFD_SWMR_RFC_200916.pdf` / `.docx` | Sept 16 2020, v5 (Friendly User release). |
| Feb-2020 | `docs/VFD_SWMR_RFC_2020-02-03.docx` | Carries David Young's inline review comments and a "Changes from the prototype" section that never reached the later RFCs. |
| User guide | `docs/vfd-swmr-user-guide.md` | Describes the `feature/vfd-swmr-port` branch. |
| Punch list | `docs/VFD_SWMR_Punch_List.md` | 2019–2020. |
| Parallel sketch | `docs/VFD_SWMR_Parallel_Page_buffer_sketch_260601.pdf` / `.docx` | June 2026. |
| Start-time sketch | `docs/start_time_configuration_sketch_v00.docx` | March 2026. |
| TOML rationale | `docs/toml-parser-rationale.md` | |
| TUTR README | `HDF5Examples/C/TUTR/README.md` | Demos, NFS and recovery walkthroughs. |
| Utils README | `utils/vfd_swmr/README.md` | `aux_process`, `recovery_tool`, `crasher`. |

Also consulted for the config struct and API names only: `src/H5Fpublic.h`, `src/H5Ppublic.h`, and the config validation in `src/H5Pfapl.c`.

## How the text was extracted

- The machine had no `pdftotext`, poppler or `unzip`.
- `.docx` files: text pulled from `word/document.xml` (and `word/footnotes.xml` for RFC-2020) with Python's `zipfile`.
- RFC-2022 (PDF only): a small pure-Python extractor (FlateDecode streams plus ToUnicode maps), with page markers. Table and byte-box layouts are flattened, so field widths in diagrams are lost unless the text states them.
- RFC-2022 pages 36–49 (the `H5PB_t` / `H5PB_entry_t` header comments) were confirmed word-for-word identical to RFC-2020 by diff, not re-read.

## How to read the citations

- "§" numbers follow the RFC-2022 table of contents. RFC-2020 uses the same numbering for everything it contains.
- "p." numbers are RFC-2022 pages. "fn" is an RFC-2022 footnote number.
- RFC-2022 is mostly RFC-2020 plus the NFS/updater design. Unless a point says otherwise, core POSIX text is the same in both.
- Both RFCs warn that §3 is stale against the code (§1.3 p.7, §3 p.13, revision history p.88). §4 is "TBD" in both.
- Anything labelled **Analysis** is my own reading, not a statement in the documents.

---

## 1. Goals, non-goals, guarantees

### 1.1 Goals (abstract p.1, §1 p.5)

- **Modularity is the primary goal.** Legacy SWMR touches most of the library. VFD SWMR confines SWMR to the metadata cache, the page buffer and a reader VFD, with nothing SWMR-specific in cache clients.
- **"Almost full SWMR."** The writer may create and delete groups, datasets and attributes. VFD SWMR is selected at open or create; there is no mode switch after open (§3.1.1 p.14, user guide).
- **Bounded write-to-visibility latency.** Legacy SWMR gives none.
- **Possible extension to NFS and object stores**, because snapshots travel outside the HDF5 file.
- The reader VFD is separable and could ship as a plugin or add-on (§1 p.5, §3.7 p.74).
- No change to the HDF5 file format, and no change to the pattern of metadata writes to the HDF5 file except for delayed writes (§3.8 p.77, fn 32).

### 1.2 Non-goals and exclusions

- **No raw-data guarantee.** "No version of SWMR makes guarantees about the state of raw data" (§1 p.5). Only metadata consistency is promised.
- **No support for readers on overloaded hosts.** Detecting an over-lagged reader and retrying the API call was considered and rejected, because it reintroduces SWMR code throughout the library (§2.2.2 p.12, option 3).
- **Single writer is the user's responsibility** (§3.1.1 p.15). The only check is that create fails if the metadata file already exists (§3.8.1 p.78).
- **Not supported or not working:**
  - Variable-length data in datasets, because the global heap is metadata (§1.3 pp.6–7, user guide, punch #25, #36).
  - File formats older than "latest" (user guide; §3 p.13 on unbounded local heaps).
  - VDS: "not well integrated" in RFC-2020 and the user guide; dropped from the outstanding list in RFC-2022 after metadata file names became auto-generated (see 3.1).
  - Windows and Windows shares are untested or unsupported (user guide).
- **No embedded snapshots, no raw-data snapshots.** Feb-2020 mentions both as possibilities without a design.

### 1.3 Guarantees

- **What a reader sees.** On each API entry where a tick has elapsed and a newer snapshot exists, the reader switches to the latest published snapshot. A snapshot is the writer's metadata at an API-call boundary, after the metadata cache was flushed to the page buffer (§2 p.7, §2.2.1.1 p.11). Nested API calls from callbacks count only at the outermost entry and exit (fn 2 p.7).
- **Staleness bound.** With t the desired maximum latency, a tick is t/3 (§2 p.7). Actual delay is "a little more than two ticks"; the third tick absorbs I/O and the gap to the writer's next API call (§2.3 p.12). The test criterion is visibility "in no more than 3 ticks" (§5.2 p.85). The bound is conditional on a fast file system, a writer that calls the library frequently, and no long-running API calls on either side (abstract, user guide).
- **Reader past max_lag.** Undefined behaviour.
  - RFC: the reader may "read a page of metadata from the metadata file that has been overwritten or deleted" (§2.2.2 p.12). A page checksum mismatch is treated as unrecoverable (§3.5.3.1.2 p.71).
  - User guide: more than `max_lag - 1` ticks inside one API call means the snapshot may expire; "the writer cannot detect overruns"; the reader "frequently" dies on an assertion.
  - Remedies offered: a longer tick or a larger max_lag. Long calls should be broken up (fn 9 p.11).
  - An optional positive check is sketched but undecided: read the header tick on every metadata read and fail if the index in use is more than max_lag out of date (fn 29 p.74).
- **Stale object handles.** If the writer deletes an object for which the reader holds an `hid_t`, the reader gets an error, a crash, or the wrong object (punch #35, user guide).
- **Writer crash.** No RFC specifies crash semantics. RFC-2022 mentions only "coarse metadata journaling" via updater files and a recovery program "when we get to it" (pp.24, 64, 68). The TUTR README shows the observed behaviour: after `kill -9` the file fails to open until `recovery_tool` replays updater files.
- **Flush and close cost.** `H5Fflush` and `H5Fclose` on the writer can take up to max_lag ticks (§2.1 p.9, §3.10 pp.81–82).

### 1.4 File-system assumptions

- **POSIX.** Writes become visible to other processes in the order issued, ideally atomically. Checksums and retries cover torn writes (§2.1.1.1 p.9, §3.5.3.1 p.69). Feb-2020 states the minimum assumption: on a local file system, the bytes of an earlier `write(2)` are visible no later than the bytes of a later one.
- The metadata file may live on a different file system from the HDF5 file; a RAM disk is suggested (§2.1.1.1 p.9, fn 11).
- The user guide expects same-host POSIX to work on any file system, and GPFS/Lustre to work but untested.
- **NFS.** Guarantees neither ordering nor atomicity, only flush on close (§2.1.1.2 p.9). The design is updater files plus an auxiliary process (section 5 below). Tick sizes of "10s of seconds, or more" are expected (§2.3 p.12).
- **Object store.** As NFS, plus a checksum on each change-list object (§2.2.1.3 p.11). Still TBD in RFC-2022 (§3.5.2.3 pp.68–69).

---

## 2. Core design (POSIX case)

### 2.1 Metadata ("shadow") file format (§3.5.1 pp.49–53)

Feb-2020 renames the metadata file the "shadow file" and the HDF5 file the "lower file". RFC-2022 fn 4 says the terms are synonymous.

**Header**, at offset 0. Total 36 bytes (fn 27 p.70).

| Field | Size | Meaning |
|---|---|---|
| Signature | 4 bytes | `'VHDR'` |
| Page Size | 4 bytes | Page size of both the HDF5 file and the metadata file. Present because the reader cannot reach the superblock extension before the reader VFD is configured (§3.8 p.77). |
| Tick Number | u64 | Incremented by the writer each end of tick. |
| Index Offset | u64, bytes | Either immediately after the header, or the page-aligned address of a relocated index. The index is always contiguous. |
| Index Length | u64, bytes | |
| Checksum | 4 bytes | Over the header. |

**Index.** Overhead is 20 bytes (fn 31 p.75).

| Field | Size | Meaning |
|---|---|---|
| Signature | 4 bytes | `'VIDX'` |
| Tick Number | u64 | Must match the header. |
| Number of Entries | u32 | Zero for an existing file until the writer first modifies metadata. |
| Entries | 16 bytes each | Sorted by increasing HDF5 page offset. |
| Checksum | 4 bytes | Over the index. |

**Index entry** (four u32 fields):

| Field | Meaning |
|---|---|
| HDF5 File Page Offset | In pages. |
| Metadata File Page Offset | In pages. |
| Length | In bytes. Equals page size for a page; greater than page size, and not necessarily a multiple, for a multi-page metadata entry. |
| Entry Checksum | Of the referenced page or entry image. |

Notes:

- 32-bit page offsets cap the HDF5 file at 16 TB with 4 KiB pages. Acknowledged, with a TODO to choose the format from a size hint and to consider index deltas (p.52).
- The file is discarded at close, so there are no compatibility concerns as long as reader and writer use the same release. Otherwise a version field and offset-width field would be needed (fn 21 p.52).
- **Body:** page-aligned page and multi-page images. The current snapshot is the subset the current index lists (§3.5.1.3 p.53).
- **Tick numbering.** Tick 0 is reserved as invalid, and `delay_write_until == 0` means "no delay". The writer starts at tick 1 on create (fn 33 p.77). The header table still says "initialized to zero" (p.50).
- **In-memory index entry** (§3.2.3 pp.22–23) adds writer-only bookkeeping: `entry_ptr`, `tick_of_last_change`, `clean`, `tick_of_last_flush`, `delayed_flush`, `moved_to_HDF5_file`.

### 2.2 The two invariants (§3.5.1 p.49, §3.5.2 p.57)

1. Everything a tick's index references is in the file before that index becomes visible.
2. Nothing in the file is overwritten until it has been absent from the current index for at least max_lag ticks.

**Invariant 2 mechanism** (§3.5.1.4 p.53). A "delayed free space release" list holds superseded images and old index locations, tagged with the tick in which they were superseded. Each end of tick releases entries tagged ≤ current − max_lag to a non-persistent free-space manager (H5MV, a client of H5FS; §3.5.1.4.1 pp.53–55). Punch #34 notes that waiting max_lag for old indexes is longer than needed.

### 2.3 Publishing a tick (invariant 1)

The documents disagree.

- **RFC-2020 and RFC-2022** (§3.5.2.1 p.57): if header and index fit in the first `md_pages_reserved` pages, overwrite both in one `write`. Otherwise write the new index to newly allocated space, then overwrite the header. Moving the index out of the reserved area is one-way (§3.9.1 p.80).
- **Feb-2020 "Changes from the prototype"** (described there as the current implementation): always write pages, then index, then header, as separate writes. The new tick number must exceed any previous one and match the index.

### 2.4 Reading the header and index

Again two versions.

- **RFC-2020 and RFC-2022** (§3.5.3.1.1 pp.69–70), a 12-step protocol:
  - Read the reserved pages in one go. Retry on header or index checksum failure. A header tick one ahead of the index tick is a torn write; retry.
  - Once the index floats: read the header, then the index. Abort on index checksum failure or tick mismatch.
  - A retry limit is explicitly deferred.
- **Feb-2020**:
  - Read the header. If the tick is unchanged, stop. If it decreased, fatal.
  - Otherwise read the index and compare ticks; on mismatch restart.
  - Re-read the header and restart if any field changed.
  - Checksum mismatches and short reads restart. The index checksum is no longer the torn-write detector.

**Reading a page** (§3.5.3.1.2 pp.70–71): read, checksum, and fail hard on mismatch. The possible causes listed are out-of-order writes, a read more than max_lag ticks late, or a free-space bug.

### 2.5 Controlling index growth (§3.5.2 pp.55–56)

Two measures were adopted (options 2 and 3):

- Float the index when it outgrows the reservation.
- Drop index entries whose page has reached the HDF5 file. The clean statement of the rule is in the footnotes: remove any entry "whose clean field is TRUE, and whose tick_of_last_flush is more than max_lag ticks in the past" (fn 23 p.56). Entries are "marked as being moved to the HDF5 file in the index prior to their removal" (fn 28 p.71).

The algorithm text for this (steps 2b–2d, p.58) is garbled in both RFCs; see section 9.

### 2.6 Writer end of tick (§2.1 p.8, §3.9.1 pp.79–81, §3.5.2.1 pp.57–59)

Triggers: the API enter and exit macros when the monotonic clock passes `end_of_tick`; `H5Fvfd_swmr_end_tick()`; and, as designed, `pb_expansion_threshold`.

1. Flush the metadata cache to the page buffer. Pages go on to the HDF5 file as normal unless a write delay applies. Copies of everything modified this tick stay on the page buffer's tick list.
2. Build the list of pages and multi-page entries modified this tick.
3. For each: verify `tick_of_last_change` is the current tick (RFC-2022 only); put any previous image on the delayed-free list; allocate metadata-file space; checksum; write.
4. Update the index and drop entries that qualify as moved to the HDF5 file.
5. Allocate a new index location if needed. Write the index, then the header.
6. Release delayed-free space older than max_lag.
7. Create the updater file if configured (RFC-2022 only; section 5).
8. NULL the `entry_ptr` fields (RFC-2022 moves this last, because the updater needs the images).
9. Page buffer: empty the tick list; move delayed-write entries whose delay has expired to the LRU (multi-page entries are flushed and evicted).
10. Increment the tick, set the next `end_of_tick`, and re-queue in the EOT queue.

Other points:

- End of tick itself requires no writes to the HDF5 file (§2.1 p.8).
- A writer that is not maintaining the metadata file still does all of the above except the writes, to produce the inputs for the updater file (p.59).
- Moving the metadata-file I/O to a thread is a noted future optimisation (pp.57, 81).

### 2.7 Reader end of tick (§2.2 p.10, §3.9.2 p.81, §3.6 pp.71–73)

Checked at API entry only.

1. Ask the reader VFD to reload the header. If the tick is unchanged, do nothing. The local tick is not advanced, so the reader re-polls on every API entry; a retry-delay knob is suggested.
2. Load the new index and diff it against the retained previous index to find new or modified entries. Removed entries can be ignored (fn 28 p.71; see 2.5).
3. Evict those pages from the page buffer first, to avoid "messages from the past" (§3.6.2 p.72).
4. Invalidate metadata cache entries in those pages. A second hash table keyed on `addr / page_size` (`page_entry_hash_table`) finds them. Multi-page entries are found by ordinary lookup (§3.6.1 pp.71–72).
5. Set the local tick to the value read and re-queue.

**Reader VFD** (§3.7 pp.73–76). It satisfies a read from the metadata file if the page is in the index. Everything else, including all raw data, passes to the lower VFD. The lower VFD is hard-wired sec2; RFC-2022 adds that sec2 "must also be used in writer mode" (§1.3 p.7).

### 2.8 Delayed writes and the max_lag rule

**The rule** (§3.2.3 `delayed_flush` p.23, §3.4 requirement 3 p.32, §3.10 p.81). If a page or multi-page entry:

- already exists in the HDF5 file, and
- is not currently in the metadata-file index,

then once modified it must not be written to the HDF5 file until at least max_lag ticks after it first appeared in the index.

**The reasoning.** Readers resolve anything not in their index from the HDF5 file. A reader still on an older index, from before the page was shadowed, would read the new image from the HDF5 file: a "message from the future", "indistinguishable from file corruption". The case arises when an existing file is opened as writer, or after a flush.

**Mechanism.** The page buffer keeps a `loaded` flag (read from file since open or last flush) and a `delay_write_until` tick, on a delayed-write list sorted by that tick. The page buffer "must have access to the metadata file index from the last tick" to decide which writes to hold (fn 36 p.80).

**Consequences.**

- Newly allocated pages need no delay.
- Flush is a loop: flush what is allowed, sleep to end of tick, run end of tick, repeat until the delayed-write list is empty (§3.10 pp.81–82).
- Close does that, then increments the tick, writes an empty index plus header, and closes and unlinks the metadata file. Readers keep their open descriptor, so the file disappears when the last reader closes (§3.10 p.82).

**The symmetric rule.** An index entry may be dropped only after its page has been clean in the HDF5 file for more than max_lag ticks (2.5). The parallel sketch restates the pair: a page modified at tick x must be in the HDF5 file before it is dropped from the metadata file.

### 2.9 Deferred frees

- **Metadata-file space:** fully specified (2.2).
- **HDF5-file space:** not in any RFC, for metadata or raw data. It appears only in the punch list:
  - #30, "Add a delay to the FSM so that freed regions are not reused before max_lag ticks are up" (merged, needs unit test).
  - #29, a fixed free-space-manager threshold bug.
- **Analysis:** the intent has to be inferred. Space freed at tick n must not be reallocated before n + max_lag, or a lagging reader's metadata will point at reused space.

### 2.10 Raw data

- **`flush_raw_data = TRUE`:** raw data is flushed at end of tick "and thus be consistent with the metadata file", at a cost that "will likely break any real time guarantees unless a very large tick_len is selected" (§3.1.1 p.16).
- RFC-2020 §1.3 says it was hard-coded on (also punch #8). RFC-2022 drops that note. The user guide presents it as a working knob.
- **With it off:** a reader may see metadata that references raw data not yet on disk. `H5Fvfd_swmr_end_tick()` publishes metadata but not unflushed raw data (user guide).
- **Application-level tearing remains.** A tick between `H5Dset_extent` and `H5Dwrite` shows fill or garbage. The advice is to have the reader trail by a frame, or bracket the calls with disable/enable end of tick (user guide; punch #26).
- **Raw-data EOA/EOF race** in the page buffer (punch #21); "EOA hack in H5FD_read()" (punch #13).
- The user guide says that under VFD SWMR all page-buffer pages hold metadata regardless of the min-raw percentage.

### 2.11 Multiple files: the EOT queue (§3.2.2 pp.20–21, §3.3 pp.28–32)

- One global doubly linked list, sorted by `end_of_tick`, with one recycled entry per VFD SWMR file, writer or reader.
- The head's `end_of_tick` and writer flag are cached in globals, so the per-API-call test is one clock comparison (`clock_gettime(CLOCK_MONOTONIC)`, §3.3.1 p.29).
- Each end-of-tick function removes, updates and re-inserts its entry. The test loop continues while the head changes.
- Files in one process need not share tick_len or max_lag. One file cannot be open as both writer and reader (fn 16 p.29).
- **Re-entrant API calls.** Callbacks can re-enter the API while the library is not in a stable state. Keep an API call depth counter and test for end of tick only at depth zero (fn 15 pp.28–29).
- **Acknowledged flaw:** at API exit a reader entry at the head can mask an expired writer entry until the next API entry (p.29).
- Feb-2020 calls the globals premature optimisation. It proposes moving all expired entries to a processing queue and handling them in order, with a livelock guard.
- No cross-file consistency is promised.

### 2.12 Page buffer requirements (§3 pp.13–14, §3.4 pp.32–49)

**Prerequisites.**

- Paged aggregation in the file-creation property list and a page buffer in the file-access property list. Open fails otherwise (§3.1.1 p.18).
- Latest file format, to bound metadata sizes. Entries can still reach 64 KiB or more.

**Invariants relied on** (§3.4.1 p.33).

- Each metadata entry is allocated individually. An entry smaller than a page never crosses a page boundary. An entry of a page or more is page-aligned, and its trailing fragment is unused.
- Each entry is read and written in one I/O.

**Functional requirements** (§3.4 p.32).

1. Retain all metadata pages modified this tick.
2. Retain all multi-page metadata writes this tick. These never go on the LRU; they are flushed and evicted at end of tick unless delayed.
3. Delayed writes (2.8).
4. A tick list for finding this tick's modifications.
5. Track bytes added this tick and trigger an early end of tick at `pb_expansion_threshold`. "At present" not implemented (p.36; punch #10).

These need variable-size entries and an expandable buffer, hence a rewritten H5PB with a hash index, LRU, tick list and delayed-write list (§3.4.2 pp.35–36). Folding the page buffer into the metadata cache was considered and deferred (p.33). An occasional page-buffer assertion failure is noted as uninvestigated (fn 18 p.33; punch #17).

### 2.13 Cache-client complications

- **Extensible and fixed array data blocks** violate the allocation invariant. Their internal "pages" are sub-allocated from one allocation, so they can straddle a page boundary or be unaligned (§3.4.1 pp.33–35, fn 13 p.14).
  - Plan: split such I/O into two or three conforming pieces in the page buffer, assert that only these two clients do it, and review the reader's eviction code.
  - The real fix is a file format change.
  - Tests wanted: punch #31, #32.
  - No RFC has text about a chunk-index "stopgap" under that name.
- **Pinned entries and eviction order** (§3.6.2 pp.72–73). Some clients need a particular order, via flush dependencies or legacy-SWMR artefacts. Three options:
  1. A per-client `refresh()` callback. The eventual goal if VFD SWMR replaces legacy SWMR.
  2. Evict dependents first.
  3. Evict the whole on-disk structure via tags. Chosen. It is heavy, and the evict-on-close machinery only covers groups and datasets.
- **The superblock** cannot be evicted, so it gets a refresh routine (p.73). It must also propagate EOA (punch #13, #21).
- **Global heap and variable-length data** (see 1.2). VL attributes "should work" but were untested (RFC-2020 §1.3).
- **Old-format local heaps** are unbounded in size, hence the latest-format requirement (§3 p.13).
- **Deleted objects behind open handles**, long iterations with callbacks, and VDS source-file opens that inherit the base file's property list (user guide).
- **Noted optimisations, not planned** (§3.6.3 p.73): compare per-entry checksums to skip unchanged entries; lazily mark entries as possibly stale.

---

## 3. Configuration and public API

### 3.1 `H5F_vfd_swmr_config_t` (§3.1.1 pp.15–18)

RFC-2020 defines nine fields. RFC-2022 adds `presume_posix_semantics`, `maintain_metadata_file`, `generate_updater_files`, `md_file_name` and `updater_file_path`, and narrows `md_file_path` to a directory.

| Field | Meaning | Source |
|---|---|---|
| `version` | Must be `H5F__CURR_VFD_SWMR_CONFIG_VERSION` (1). | Both |
| `tick_len` | Tick length in tenths of a second. 0 means ticks are ended only manually via `H5Fvfd_swmr_end_tick()`. | Both |
| `max_lag` | Maximum expected reader lag in ticks. See the disagreement below. | Both |
| `presume_posix_semantics` | Reader only. See below. | RFC-2022 |
| `writer` | Must agree with the open flags. `H5Fcreate` implies writer. | Both |
| `maintain_metadata_file` | Writer only. If TRUE, the writer creates and maintains the metadata file at `md_file_path`. | RFC-2022 |
| `generate_updater_files` | Writer only; readers ignore it. If TRUE, all modifications to the metadata file, including its creation, are described in an ordered sequence of updater files. | RFC-2022 |
| `flush_raw_data` | Flush raw data at end of tick. | Both |
| `md_pages_reserved` | Pages reserved at the head of the metadata file for header plus index, and the size of the reader's first read. | Both |
| `md_file_path` | RFC-2020: path of the metadata file. RFC-2022: directory only. Defined for a writer that maintains the file, and for any reader, where it is "the (possibly local copy of the) metadata file". | Both |
| `md_file_name` | Name only, under the same conditions. If "defined but NULL", the name is the HDF5 file name plus `.md`. | RFC-2022 |
| `updater_file_path` | For a writer generating updater files, "the path and base name of the metadata file updater files". Ignored by readers. | RFC-2022 |
| `log_file_path` | Per-process log file. Empty disables. | Both |
| `pb_expansion_threshold` | 0–100. 0 disables. Otherwise an early end of tick fires when the page buffer exceeds its size multiplied by this value. Not a hard cap. | Both |

**Valid combinations.**

- A writer must set at least one of `maintain_metadata_file` and `generate_updater_files`. Both may be TRUE. (RFC-2022 p.16; enforced in the property-list validation.)
- `strlen(md_file_path) + strlen(md_file_name)` must not exceed MAX_PATH, possibly detected only at open (p.17).
- Auto-generated metadata file names are "required when VFD SWMR is used in concert with virtual data sets, as the FAPL used to open the base file is also used to open the source files" (p.17).
- Open or create must fail if the call does not match `writer`, if paged allocation was not set at creation, or if page buffering is not enabled (p.18).

**`presume_posix_semantics`** (pp.15–16). Set it TRUE iff both hold:

1. The metadata file and the HDF5 file are both on a POSIX file system local to the reader.
2. The writer maintains the metadata file directly, with no updater files or auxiliary process.

If FALSE, the reader makes two adjustments:

1. The VFD reading the HDF5 file must allow reads past EOF without error, as in legacy SWMR, because writes reflected in the metadata file may not have reached the HDF5 file.
2. The reader may not open an existing HDF5 file before the writer opens it or after the writer closes it, because file creations are not guaranteed to appear in order.

**Disagreements.**

- **Minimum max_lag.**
  - RFC-2020: "at least 10" (§2.1); "at least 3, with 10 being the recommended minimum" (§3.1.1).
  - RFC-2022: "at least 7" (§2.1 p.8); "at least 3, with 7 being the recommended minimum" (p.15).
  - User guide examples use 7.
- **Minimum md_pages_reserved.** ≥ 1 in RFC-2020 and RFC-2022 (pp.16, 55). ≥ 2 in Feb-2020 and the user guide, where the header gets its own page.
- **What must match between writer and readers.** Both RFCs say tick_len, max_lag, md_pages_reserved and md_file_path (p.15). The user guide says tick_len and max_lag "must be identical". With NFS the reader's `md_file_path` is local and cannot match.

### 3.2 Public API

- `H5Pset_vfd_swmr_config(plist_id, config_ptr)` / `H5Pget_vfd_swmr_config(plist_id, config_ptr)` (§3.1.1 p.14).
- `H5Fvfd_swmr_end_tick(file_id)` (§3.1.2 p.18). Forces an end of tick on writer or reader. Fails if the file is not VFD SWMR or end of tick is disabled. Must not double-fire with the macro-triggered one.
- `H5Fvfd_swmr_disable_end_of_tick(file_id)` / `H5Fvfd_swmr_enable_end_of_tick(file_id)` (§3.1.3 pp.18–19). Per file. An error if already in that state. Enable fires an end of tick immediately if one is overdue. Disable only briefly.
- Later additions (user guide):
  - `H5Fswmr_config_string(config_str, fapl_id, fcpl_id, writer, create_file)`
  - `H5Fswmr_config_file(file_path, fapl_id, fcpl_id, writer, create_file)`
  - `H5Fswmr_config_env(fapl_id, fcpl_id, writer, create_file, env_var_name)`; default variable `HDF5_VFD_SWMR_CONFIG`.
  - They set the page buffer, paged allocation, page size and the SWMR config together. `create_file` TRUE with `writer` FALSE is an error.
- Tools: `--swmr-config-file` on `h5ls` and `h5dump`; `--poll` on `h5ls` (user guide, TUTR README).
- Required companions when configuring by hand: `H5Pset_file_space_strategy(fcpl, H5F_FSPACE_STRATEGY_PAGE, false, 1)`, `H5Pset_page_buffer_size`, `H5Pset_libver_bounds(LATEST, LATEST)` (user guide).

Feb-2020 review comments suggest generalising these to `H5Fcheckpoint()` and `H5Fdisable_checkpoint()` / `H5Fenable_checkpoint()`, and letting the library infer `writer` from the open flags.

---

## 4. File open (§3.8 pp.77–79)

### 4.1 Writer

- **Create:** set up the EOT queue entry with tick 1; create the metadata file but write nothing to it. It is an error if the metadata file already exists. With updater files, emit a header-only updater flagged CREATE_METADATA_FILE_ONLY.
- **Open of an existing file:** additionally write the header and an empty index, "to allow the reader immediate access to the existing HDF5 file". With updater files, emit an updater whose change list holds only the header and empty index.

### 4.2 Reader, and "make believe" mode

RFC-2020: wait until the metadata file exists and contains a header and index. The user guide says the reader sleeps in `H5Fopen` until the writer appears or a timeout of several seconds. Punch #13 and #37 record the problem that a reader opening after the writer finished would fail.

RFC-2022 (§3.8.2 pp.78–79; §3.9.2 p.81) changes this:

- **Goal.** Reader open should succeed if the writer has already closed and exited, and, for pre-existing files, if it happens before the writer opens. This was "not considered in the initial design" and is also needed for VDS tests (fn 34).
- **Algorithm.**
  - Metadata file exists but has no header or index: wait. On create the header and index "should be written within a tick".
  - Metadata file absent and `presume_posix_semantics` FALSE: wait or time out.
  - Metadata file absent, flag TRUE, HDF5 file also absent: wait or time out.
  - Metadata file absent, flag TRUE, HDF5 file present: "pretend that the metadata file exists for tick 0, and contains an empty index". Record the pretence. Check for the metadata file at each end of tick, "replacing our pretend data with real data if the metadata file appears".
- **Stated justification** (fn 35 p.79). The HDF5 file can exist without a metadata file only if the writer has not opened it yet or has already closed it, "given that the HDF5 file will not be opened regular read/write". In both cases the file is directly readable. Over NFS there is no such ordering guarantee, so the reader must wait.
- **Noted future possibility:** a reader holding a file open across a sequence of writers, "a form of MWMR" (fn 34).

---

## 5. NFS support: updater files and the auxiliary process (RFC-2022 only)

RFC-2020 marks NFS "TBD". RFC-2022 adds the design below (v6–v8, 2021).

### 5.1 Concept (§3.2.4 p.24, §3.5.2.2 p.59)

- When no POSIX file system is visible to both the writer and the readers, the writer emits one immutable **updater file** per tick. It packages every change to the metadata file.
- An **auxiliary process** on the reader's host applies updater files in order to a local copy of the metadata file on a POSIX file system.
- The reader is unchanged: deltas for NFS are "None" (§3.5.3.2 p.71, §3.7.4 p.76).
- Each updater is assembled and laid out fully in memory, so it can go out in one vector write (fn 14 p.24) and so the scheme extends to object stores.
- Updaters also carry HDF5-file page offsets, "since the updater files can be used to implement coarse HDF5 metadata journaling" (p.24).

### 5.2 Updater file header (§3.5.2.2.1.1 pp.59–61)

At offset 0.

| Field | Size | Meaning |
|---|---|---|
| Signature | 4 bytes (as drawn) | `'VUDH'` |
| Version Number | u16 | Only 0 is defined. |
| Flags | u16 | See below. |
| Page Size | 4 bytes (as drawn) | Page size of the HDF5, metadata and updater files. Present because the auxiliary process "know[s] nothing about HDF5". |
| Sequence Number | u64 | 0 for the first file, then +1 each. Should match the number in the file name. Need not equal the tick. |
| Tick Number | u64 | |
| Change List Offset | u64, bytes | 0 if CREATE_METADATA_FILE_ONLY. |
| Change List Length | u64, bytes | 0 if CREATE_METADATA_FILE_ONLY. |
| Checksum | 4 bytes (as drawn) | |

The RFC gives the header length only as a `#define`. **Analysis:** the fields sum to 48 bytes.

**Flags.**

- `0x0001 CREATE_METADATA_FILE_ONLY_FLAG`: the auxiliary process creates the metadata file but leaves it empty. Legal only with sequence number 0, and the file is header-only.
- `0x0002 FINAL_UPDATE_FLAG`: the writer is closing. The auxiliary process applies the changes, unlinks the metadata file, and exits.

### 5.3 Updater file change list (§3.5.2.2.1.2 pp.61–64)

| Field | Size | Meaning |
|---|---|---|
| Signature | 4 bytes | `'VUCL'` |
| Tick Number | u64 | |
| Metadata File Header Updater File Page Offset | u32, pages | The header's metadata-file offset is always 0. |
| Metadata File Header Length | u32, bytes | |
| Metadata File Header Checksum | u32 | Of the image; not the checksum embedded in the image. |
| Metadata File Index Updater File Page Offset | u32, pages | |
| Metadata File Index Metadata File Offset | u64, bytes | Either the header size or page-aligned. |
| Metadata File Index Length | u32, bytes | |
| Metadata File Index Checksum | u32 | Of the image. |
| Number of Change List Entries | u32 | May be zero. |
| Entries 0..n | 20 bytes each | |
| Checksum | 4 bytes | |

**Change list entry** (five u32 fields):

| Field | Meaning |
|---|---|
| Updater File Page Offset | In pages. |
| Metadata File Page Offset | In pages. |
| HDF5 File Page Offset | In pages. "Only used when updater files are used to implement coarse metadata journaling. We may choose to omit this field in the pure VFD SWMR case." |
| Length | In bytes. Equals page size for a page; greater for a multi-page entry, not necessarily a multiple. |
| Entry Checksum | |

The version field exists so that "journal running code" can reject unknown formats (p.64).

### 5.4 Layout and apply order

- **Layout** (§3.5.2.2.2.2 p.67): header and change list at the head; then page-aligned images in change-list order; then the page-aligned metadata-file index image; then the page-aligned metadata-file header image. This is "the order in which they should be written to the metadata file".
- **Apply order** (p.59): all entries, then the index, then the header. The local metadata file "MUST support POSIX semantics".

### 5.5 Generation (§3.5.2.2.2 pp.64–67)

Entry point: `H5F_generate_updater_file(f, flags, md_file_hdr_image_ptr, md_file_hdr_image_len, md_file_index_image_ptr, md_file_index_offset, md_file_index_image_len)`. It runs after all metadata-file space allocation for the tick.

1. Marshal into `H5F_vfd_swmr_updater_t` and a `change_list[]` array (§3.2.4 pp.24–28). Entries are the index entries with a non-NULL `entry_ptr` and `tick_of_last_change` equal to the current tick.
2. Allocate offsets in the updater file.
3. Serialise the header and change list.
4. Create the file under a temporary name, "say `<metadata file name>.ud_tmp`", through the VFD interface.
5. Write and close.
6. Rename to `<metadata file name>.<sequence number>`. The rename is what makes it visible. "Think on creating a new VFD API call for this."
7. Free buffers, increment `updater_seq_num` (a new `H5F_file_t` field, initialised to 0; §3.2.1 p.19), and "if so directed, delete outdated updater files – say more than max_lag + 1 ticks old".

### 5.6 Lifecycle

- **Create:** header-only updater with CREATE_METADATA_FILE_ONLY. "This is the case in which sequence number and tick number can be out of synch" (§3.8.1 p.78).
- **Open of an existing file:** an updater containing only the metadata-file header and an empty index (p.78).
- **Each tick:** one updater.
- **Close:** the final updater has FINAL_UPDATE_FLAG (§3.10 p.82).

### 5.7 Auxiliary process (§2.2.1.2 p.11, §3.5.2.2.3 pp.67–68)

- **Proposed tool:** `vfd_swmr_aux [options] <md_file> <ud_path>` with `--log_file`, `--polls_per_tick` (default 10), `--stats`, `--tick_len`, `--verbose`, `--vfd_config`. The shipped tool is `aux_process` (utils README), with similar options.
- **Behaviour.**
  - Poll for the next updater file and apply files in strict sequence. Do not skip a gap.
  - An unfilled gap beyond max_lag means the reader "may perceive corruption in metadata read from the HDF5 file proper" (fn 8 p.11).
  - Create the metadata file at sequence 0.
  - On FINAL: apply, unlink, exit. Readers keep their open descriptor until they close.
- **Design note:** it "will likely share a great deal of code with the recovery program when we get to it – and should be designed with this in mind" (p.68).
- **TUTR README requirements:** `aux_process` runs on the reader's host; its metadata file is on a local POSIX file system; the reader's config points at that file. Updates arrive in bursts over NFS, so the reader may show stale or blank output in between.

### 5.8 NFS caveats

- **Index removal is unresolved** (§3.7.4 p.77). The HDF5 file is probably on NFS too, and "we have no guarantee that metadata writes will make it to the HDF5 file before file close. This may make it impossible to safely remove metadata from the metadata file after it has been written to the HDF5 file. In the worst case, all modified metadata may have to be retained in the metadata file until file close."
- The trick of never flushing until close "may not work" off POSIX, and has a "hidden assumption that no entries have been removed from the index" (fn 38 p.82).
- **Object store** (§3.5.2.3 pp.68–69): still TBD. An object-store VFD caches heavily and objects may be immutable, so updater files would also need deltas on the page-to-object mapping. Copying updaters to local storage first may be preferable (fn 5 p.9).
- **Documents disagree on NFS status.** The user guide's "Supported filesystems" section says VFD SWMR "is not generally expected to work with NFS at this time". The TUTR README documents running the demos over NFS.

### 5.9 Recovery (not in any RFC as a design)

- `recovery_tool` replays the updater sequence into the HDF5 file after a writer crash, then relies on `h5clear` (utils README, TUTR README). POSIX only.
- `crasher` kills a writer after a delay, for testing.
- The punch list has "Design work for journaling variation" open (#3).

---

## 6. Logging (§3.11 pp.82–84)

- A per-process log file for diagnosing VFD SWMR, and, pared down, for choosing a safe max_lag.
- Events: open and close times, end-of-tick trigger and processing time, index size, entries added/deleted/modified, counts and sizes of pages written (writer) or evicted (reader).
- Entry format: `<time_stamp> <entry_type_tag> <body>\n`, with tags such as `FILE_OPEN`, `FILE_CLOSE`, `END_OF_TICK`, `EOT_PROCESSING_TIME`.
- Reporting function: `H5F_post_vfd_swrm_log_entry(f, entry_type_code, body)`; a no-op if the file is not VFD SWMR or no log is defined.
- Punch #16 lists the facility as not implemented.

---

## 7. Testing (§5 pp.84–86)

Identical in RFC-2020 and RFC-2022, and headed "TODO: Update this section". The RFC-2022 revision history says the real test plan "has been greatly expanded" but it is not in the document.

- **Unit-test list** (§5.1):
  - Page buffer: non-SWMR behaviour, tick list, delayed-write list, invalidation.
  - Metadata file: free-space management, index outgrowing its reservation, data and index writes.
  - Reader VFD: torn writes, header/index tick mismatch, index lookups, reads and pass-through, lower-VFD management.
  - Metadata cache page index.
  - EOT queue: insertion, deletion, globals, end-of-tick triggering.
  - Flush: delayed-write list drains with the right delays.
- **Acceptance criterion** (§5.2): VFD SWMR API calls work; multiple files work; files are continuously readable by readers; "changes to metadata (and raw data if the flush_raw_data flag is set) are visible to the reader in no more than 3 ticks".
- **Strategy:** exercise every metadata cache client on the writer and verify on readers within three ticks, starting from the cache-image "zoo" create and verify functions. Features to cover: VL data, shared object header messages, dataset create/extend/shrink/delete, all dataset types, all indexing methods, group phase changes.
- **Proposed performance tests** (§5.3):
  - 10,000 extensible datasets round-robined 10,000 times with small appends.
  - Ten n×1000×1000 int32 datasets written one plane at a time.
  - Metrics: elapsed time, write speed, min/max/average write-to-visibility latency.
- **Performance numbers** (§1.3 p.7): about 0% writer overhead with roughly 5 large datasets; about 100% with roughly 1000 small datasets extensible in two dimensions. Synthetic and preliminary. No reader measurements.
- Nothing on testing updater files, the auxiliary process, NFS or crash recovery.
- Punch list: #18 (flesh out test design), #31/#32 (chunk-index paging tests), #33 (automate `credel` and `gaussians`).

---

## 8. Open issues, future work, known weaknesses

### 8.1 From RFC-2022 (May 2022)

- Variable-length data in datasets remains incompatible; no ETA (§1.3 pp.6–7).
- Sec2 only, for reader and writer (p.7; §3.7.1 p.74).
- Reader performance unmeasured (p.7).
- Document debt: §3 stale, §4 "TBD", §5 stale (pp.7, 13, 84, 88).
- Object store design TBD (pp.68–69, 71, 77).
- Index removal on NFS unresolved (p.77).
- Recovery program unwritten; journaling only "coarse" (pp.24, 64, 68).
- Index width and size-hint TODO; index deltas (p.52).
- Version field in the metadata file if releases differ (fn 21).
- Retry limits (p.70).
- Threaded metadata-file and updater writes (pp.57–58, 81).
- Reader retry delay when no new tick is seen (p.81).
- Early-end-of-tick accounting in the page buffer (p.36).
- Occasional page-buffer assertion failure (fn 18 p.33).
- Whether to keep the raw/metadata minimum percentages (fn 20 p.35).
- `refresh()` callbacks and cheaper invalidation (p.73).
- A proper VFD-interface extension, including a rename call (pp.65, 76).
- Optional overrun check on every metadata read (fn 29 p.74).
- Windows and clock cost (p.30).
- Option to retain the metadata file for debugging (fn 39 p.82).
- Parallel VFD SWMR (§2.4 p.13; see 8.4).
- Sequential writers under a persistent reader (fn 34 p.78).
- Long term: remove legacy SWMR and flush dependencies (§1.2 p.6, p.73).

### 8.2 Punch-list items not marked complete

- **#1** Index-write optimisation (deltas, full index every n ticks).
- **#2** NFS and object-store design. (NFS since designed in RFC-2022.)
- **#3** Journaling variation.
- **#6** End-tick-now API (in progress).
- **#7** Enable/disable end of tick (in progress).
- **#8** Raw-data flush option, plus a performance test.
- **#10** `pb_expansion_threshold` early end of tick.
- **#13** One sub-item open: clean up the EOA hack in `H5FD_read()`.
- **#14** Configurable VFD under the reader VFD.
- **#15** Don't allocate the metadata cache's page hash table unless the file is a reader.
- **#16** Logging facility.
- **#17** Page-buffer assertion failures, "probably fixed".
- **#18** Unit, integration and performance test design.
- **#21** EOA/EOF `skip_read` time-of-check race for raw data; may need the reader to poll the superblock EOA.
- **#22** Understand the use of `H5F_t` versus `H5C_t`.
- **#23, #24** Reserve a superblock flag for VFD SWMR, temporarily and then permanently.
- **#25** Global heap.
- **#30** Free-space-manager reuse delay (merged, needs a unit test).
- **#31, #32** Tests of extensible-array and fixed-array paging with small chunks.
- **#33** Automate the `credel` and `gaussians` demos.
- **#34** Reclaim old shadow indexes sooner.
- **#35** Document the deleted-object and open-handle hazard.
- **#36** Variable-length data.
- **#37** Let the reader start before the writer, and the writer enter VFD SWMR mode later. (Reader-first since designed in RFC-2022.)
- **#26** is marked complete, but its last line is open: "Ultimately, we should suspend ticks over the H5Dset_extent/H5Dwrite."

### 8.3 User-guide known issues

Variable-length data; iteration APIs (more than max_lag ticks inside a routine); object handles; NFS and SMB; Windows; the reader sleeping in `H5Fopen`; VDS needs each source file pre-opened with its own metadata file name. The TUTR README adds that `h5dump` fails on the gaussians file.

### 8.4 Later sketches

- **Parallel page buffer sketch (2026).** A metadata-only page buffer for parallel HDF5, kept coherent across ranks the way the parallel metadata cache is. It identifies three conflicts with VFD SWMR:
  - Page size: megabytes for the parallel file system versus kilobytes for SWMR.
  - Time-based ticks versus sync points: a sync point may write a page before its max_lag delay.
  - Flush-to-drop versus never flush.

  Proposed resolutions: an infinite max_lag, or a variable max_lag expressed as a retained-from tick recomputed at sync points. Parallel readers need an application-triggered collective "check for next tick". No option is selected.
- **Start-time configuration sketch (2026).** Reuse the S-expression VFD configuration language (H5CL) so tools and applications can load property-list settings from a string, environment variable or file, mainly so writer and readers share one configuration. It says it "needs more thought".
- **TOML rationale.** Argues for replacing H5CL with the `tomlc17` parser on develop: typed values and an external spec, at the cost of a vendored dependency and a breaking change to config files. The user guide and demos still use S-expressions.

---

## 9. Analysis: vagueness, contradictions, wall-clock assumptions

Everything in this section is my analysis, not a statement in the documents.

### 9.1 Correctness that rests on wall-clock assumptions

1. **Reader overrun is unchecked and unbounded.**
   - A reader holding the index for tick r is safe only while the writer's tick is below roughly r + max_lag. Nothing enforces this.
   - Ticks are counted by the writer. The reader uses its own clock only to decide when to poll.
   - A reader descheduled, stopped with Ctrl-Z, or inside `H5Literate` or a slow callback for longer than (max_lag − 1) × tick silently reads recycled shadow pages, or HDF5-file pages that have since been overwritten.
   - The per-page checksum catches the first case, and the result is fatal. The second case has no checksum. The optional check in fn 29 covers shadow-file reads only.
   - The same hazard exists inside a single API call: pages are fetched lazily long after the index is loaded.
   - Feb-2020 proposes two fixes: a `least_tick` field in the header (or an explicit valid-tick range) that the reader checks, and a reader-to-writer back-channel. A re-implementation should at least re-validate the header tick after reading from either file and fail cleanly.

2. **Ticks can be shortened.** `H5Fvfd_swmr_end_tick()` and the `pb_expansion_threshold` early end of tick advance the tick count without wall time passing. This shrinks the real-time safety window (max_lag × tick_len) arbitrarily. `tick_len = 0` makes the window entirely application-defined. Safety would be better tied to wall time or a reader handshake than to tick counts.

3. **Ticks can be stretched.** The writer only notices expiry at API entry or exit. A writer that computes for ten seconds publishes nothing, so the "3 tick" bound is conditional on API-call frequency. There is no timer or thread.

4. **Flush and close sleep on wall-clock ticks** until the delayed-write list drains. After close, the empty index points lagging readers at the HDF5 file; that is safe only because every delay was honoured.

5. **Reader open.** RFC-2020 waits with a timeout. RFC-2022's "header and index should be written within a tick" at create assumes the writer makes an API call within a tick.

6. **Make-believe mode rests on an unenforced assumption.** Fn 35 depends on the file never being opened for ordinary read/write, and on the writer's metadata file appearing before any HDF5-file write a reader could observe.
   - A reader in make-believe mode reads the HDF5 file directly while a writer starts up, and discovers the metadata file only at its next end of tick. Safety depends on the writer's delayed-write rule covering that window.
   - After a writer crash, the HDF5 file exists with a stale or absent metadata file and may be inconsistent. The reader would read it directly.
   - A re-implementation needs an on-disk marker (compare punch #23/#24, the superblock flag) or a stronger handshake.

7. **NFS adds unbounded lag.** The auxiliary process polls at tick_len/10 with no feedback. The reader's effective lag becomes NFS visibility delay plus poll interval plus apply time. Nothing ties that to max_lag except fn 8's warning, and the writer still recycles on its own tick count. With `presume_posix_semantics` FALSE the reader tolerates reads past EOF, and nothing bounds or detects how late that data arrives.

8. **The POSIX protocol assumes** cross-process visibility in write order and no page-cache anomalies. The RFC's floating-index path aborts on an index checksum failure and does not re-read the header. The Feb-2020 header-index-header protocol is strictly better and should be treated as authoritative, even though no later RFC absorbed it.

### 9.2 Contradictions and vagueness

- **Publication and load protocol:** RFC text versus Feb-2020 (2.3, 2.4). The step numbering in §3.5.3.1.1 is also off: step 6 jumps to "step 12", which is the final return.
- **max_lag and md_pages_reserved minimums** (3.1).
- **Overrun threshold:** `max_lag - 1` ticks in the user guide, max_lag in the RFCs.
- **The `moved_to_HDF5_file` steps are garbled** (p.58, steps 2b–2d). Step 2b sets the flag when the entry is clean and flushed more than max_lag ago. Step 2c clears it under what reads as the same tick condition. Step 2d deletes under 2b's condition. Fn 28 suggests a two-phase intent: mark on one tick, delete on a later one unless re-dirtied. Implement the footnotes (2.5), not the steps.
- **The delayed-write trigger is under-specified.** The rule is "exists in the HDF5 file and not in the index", but the mechanism is "was loaded from file". A page that exists on disk but is fully overwritten without being read, or space that was freed and reallocated, is covered only if the HDF5-file deferred free (punch #30) is in place. No RFC mentions that deferred free.
- **Raw data.** §1 says there is no guarantee; the config comment says `flush_raw_data` makes raw data "consistent with the metadata file". Even with a flush at end of tick, raw data written during tick n+1 is visible to a reader still on snapshot n, since raw data is not versioned. Overwrites and shrink-then-reuse are not snapshot-consistent. Only append-style workloads are effectively consistent.
- **Raw data in the page buffer.** The RFC's H5PB carries raw-data pages and minimum-raw-data settings; the user guide says all pages hold metadata under VFD SWMR; the config language has `metadata_pages_only`.
- **EOT queue.** The pseudocode in §3.3.2 (p.30) tests `tv_sec >= && tv_nsec >=`, which is not a correct timespec comparison. The writer-masked-by-reader flaw is acknowledged but left.
- **Tick numbering.** Header "initialized to zero" versus writer starting at tick 1 with 0 reserved; the make-believe reader uses tick 0.
- **Writer crash semantics are absent.** Because metadata page writes to the HDF5 file are not ordered, a crashed file is not expected to be valid without updater replay. A leftover metadata file blocks re-creation. No document states that the updater for tick n must be durable before tick-n metadata reaches the HDF5 file, and there is no fsync rule and no handling of raw data. The "file unreadable until recovery_tool runs" behaviour is observed, not designed.
- **The single-writer check** amounts to "the metadata file must not exist at create". The existing-file open path has no stated check.
- **Updater naming is inconsistent three ways.** The config comment says `updater_file_path` is "path and base name" (p.17). The generation section names files `<metadata file name>.<seq>` with temp name `<metadata file name>.ud_tmp` (p.65). The proposed tool's usage text calls `<ud_path>` a directory (p.68), while the utils README treats it as path plus base name.
- **Updater deletion conflicts with other uses.** Deleting updaters "more than max_lag + 1 ticks old" breaks journaling and recovery, which need the full sequence, and breaks an auxiliary process that starts late, which needs sequence 0 onward. There is no bootstrap, such as a full snapshot, for a late starter.
- **Updater page arithmetic wastes a page.** `(len / page_size) + 1` (p.67) over-allocates when the length is an exact multiple of the page size, which is every single-page entry. Harmless, but it doubles updater size for typical ticks.
- **Width limits carry into updater files.** The 32-bit page offsets repeat the 16 TB limit, and the u32 index length caps the index image at 4 GB.
- **Lower-VFD assumptions leak into the design.** Sec2 on both sides; the metadata file descriptor is a raw `int`; `unlink` and rename are POSIX. Yet the updater path is told to "use the VFD interface". Decide early whether metadata and updater I/O goes through H5FD or through direct POSIX calls.
- **User-guide drift.**
  - Its API example puts a file name in `md_file_path` and never sets `md_file_name`.
  - One paragraph in the fields discussion is truncated mid-sentence.
  - Its sample config has a stray `'` after the `md_file_name` line.
  - It links to the 2022 RFC but its NFS statement predates the updater design.
  - The TUTR README's `sed` instructions for NFS edit S-expression config files, which would break under the TOML plan.

### 9.3 Judgements on how essential the later additions are

- **Updater files:** not essential to core local-POSIX SWMR. They are a second publication channel. Design the end-of-tick code so it yields a clean "tick delta" (changed pages plus index changes) that either sink can consume.
- **Auxiliary process:** not core. Its value is that it keeps the reader VFD free of NFS logic.
- **NFS support:** not core, and the latency bound does not carry over.
- **Config-string language / TOML:** a convenience layer. The real value is one bundled setup call that makes inconsistent configurations hard to produce; the syntax is secondary. TOML avoids importing H5CL.
- **Journaling / recovery:** not core, but a strong secondary benefit of the same per-tick delta. It needs the missing write-ordering rule.
- **Parallel page buffer:** out of scope for the core, with one design lesson: express the retention horizon as an explicit "oldest valid tick", not a hard-wired `current − max_lag`. Feb-2020's `least_tick` suggestion asks for the same thing.
