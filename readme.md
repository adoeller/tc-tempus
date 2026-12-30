# Tempus — additions in this build

![prev](prev.png)

This build of the Tempus content plugin adds four things on top of the original
(age/date, type, group columns): **Everything integration**, an **`ESize`** column,
a **`Locked`** column, and a configurable **age pad character**. Everything is optional and
off-by-default where it could surprise you; all of it is configured in `Tempus.ini`.
Existing Windows ANSI INIs and UTF-8 INIs with or without a BOM are supported.

---

## 1. Everything (voidtools) integration

Tempus can read [Everything](https://www.voidtools.com/)'s index over IPC to
**(a)** get a folder's newest-descendant date without scanning the filesystem, and
**(b)** show a folder's recursive size. **No extra DLL is shipped or required** —
Tempus talks to a running Everything directly.

### Requirements

- **Everything must be running.** Download: [voidtools.com](https://www.voidtools.com/).
- **Everything 1.4.1 or later.**
- For **folder sizes** (the `ESize` field on folders): enable **"Index folder size"**
  in Everything → **Tools → Options → Indexes**. Tempus checks this over IPC and only
  reads folder sizes when it is actually on.
- Junction/symlink paths (e.g. `C:\Dokumente und Einstellungen\...`) are resolved to
  Everything's real target path automatically.

### Keys (`[Everything]`)

- `UseEverything=1` (default) — the folder-date fields (`Age (Update Dirs)` /
  `Update Dirs Only`) get the newest descendant date from Everything's index instead
  of scanning. Falls back to scanning when Everything is unavailable / the drive isn't
  indexed. Only local fixed drives use the index.
- `UseEverythingSize=0` (default) — the `ESize` field reads **folder** sizes from
  Everything. Off by default; needs "Index folder size" enabled (see above).
- `EverythingTimeoutMs=300` — total IPC budget per background query, including
  contention with age queries, version/index status, query send and reply wait
  (plus Windows scheduling overhead). Foreground folder-size requests never send
  IPC or wait on its lock: fresh cached sizes return directly, and cache misses
  use TC's delayed background callback when available.
- `EverythingSizeFallbackMs=5000` — automatic local scan budget per active
  panel when `UseEverythingSize=1`. Tempus scans fixed drives in the background
  if the index is unavailable or still has gaps after retries. It checks small
  folder trees first, skips reparse points, and publishes completed sizes as
  they arrive. `0` disables the automatic scan. The maximum is `30000` ms.
- TC can request sort keys on its window thread with `Flags=0`.
  In that case `Age (Update Dirs)` uses the cached age or the existing folder
  timestamp. If a foreground `ESize` request for the active directory misses
  the cache, Tempus can queue a single background job for the panel. After
  loading indexed sizes it asks TC to refresh the same active directory so its
  sort keys and displayed values are read again. If TC is sorting, the update
  waits in its window message queue. Regular background requests still load
  the indexed values.
- The first background lookup primes the current directory's cache. ESize reads
  direct child folders in one request. `Age (Update Dirs)` groups a bounded,
  newest-first descendant query by direct child folder. If the result is
  truncated, a later cache miss can query the remaining child trees together,
  excluding trees already covered. In 2.1.0.0 the exclusion list can hold up
  to 32,768 UTF-16 code units, covering more child trees in panels with long
  paths. The panel gets at most eight age batches, each within the current
  callback's IPC deadline. A child still missing uses
  the individual query. If Everything is unavailable, the usual local age
  scan and native TC size fallback remain available.
- Failed panel queries have a short retry interval independent of the cache TTL.
  If a successful local size batch omits child folders, Tempus makes bounded
  exact-path queries for the missing sizes. TC receives the available sizes
  while the remaining queries run. Repeated replies with unchanged values
  skip the refresh. For background refreshes, Tempus retries up to three
  times with increasing pauses while the panel stays active.
- Changing the active directory cancels its pending background queries and
  retries. Tempus drops replies for the old view. Windows may let a message
  already being handled by Everything run until the IPC timeout.
- The size cache keeps separate entries for paths with the same hash. A large
  panel can reuse all of its batch results within the cache's total capacity.
- When TC requests each row again, fresh cached sizes and completed age values
  can be returned on the first display call, including after a sort. TC controls
  when it requests and redraws individual rows.
- `EverythingCacheTTLSec=30` — how long a cached Everything result is fresh.
  Ctrl+R requests fresh values. With caching enabled, the ESize panel can keep
  the last known folder size visible during the background check, for up to
  five minutes after the normal cache lifetime. An unchanged size needs no
  additional panel refresh.

SDK reference: [Everything SDK](https://www.voidtools.com/support/everything/sdk/).

---

## 2. The `ESize` column

Add the column `[=tempus.ESize]`.

- **Files** → native size (always, instantly).
- **Indexed folders** → recursive size from Everything with `UseEverythingSize=1`
  and "Index folder size" enabled. With caching enabled, file size and name
  changes under the active local panel are grouped. An automatic background query
  is queued after about one second without new notifications. During sustained
  writes a batch is queued after about five seconds. TC reloads the panel once
  when the batch completes and sizes changed.
- **Local folders on demand** → Space checks the folder under the cursor.
  Shift+Alt+Enter refreshes the whole panel. Both commands work in an active
  `ESize` view with the size cache enabled, including when Everything size
  lookups or the automatic scan are disabled. The local background scan on
  fixed drives has a five-second budget for each manual request. It skips
  junctions and symbolic links. A folder with unreadable subfolders, or one
  that exceeds the time or depth limit, keeps its previous value or stays empty.
- Offers the usual size units (bytes / KB / MB / GB), like TC's own size column.
- **Human readable** → `[=tempus.ESize.HR]` selects the unit at each power of
  1024 and displays up to four digits using the Windows locale. For example,
  169,251,111 bytes appears as `161.4 MB` in English. Sorting uses the byte count.
- **Inside archives / on FTP**, TC supplies its native size display. Calculating
  directory sizes (Alt+Shift+Enter) updates ESize immediately, without reopening
  the custom column view. Unknown directory sizes show TC's directory marker
  instead of a misleading zero. Local Everything results remain plugin values.

For a custom Quick Info tooltip, use `[=tempus.ESize]` for bytes or
`[=tempus.ESize.HR]` for the compact display. TC 11.58.1 x64 asks for tooltips
on its window thread and does not retry an empty value in the background. For
folders, a tooltip can use a fresh Everything size cached by a custom column.
Keep an ESize column in the starting view to load the indexed sizes on TC's
background thread as the panel opens. A tooltip opened before that lookup
finishes can still be empty.

### ESizeDirect for folder tooltips and Multi-Rename

Use `[=tempus.ESizeDirect]` for bytes or `[=tempus.ESizeDirect.HR]` for the
compact display. For an indexed local folder, this field can get a size on the
first tooltip or Multi-Rename preview, before a custom column has loaded it.
It requires `UseEverythingSize=1` and Everything's **Index folder size** setting.
Both size fields share the cache and its `EverythingCacheTTLSec` setting.
Regular files get their size from Windows as usual.

- On a cache miss, a synchronous call on the TC window thread looks up one
  folder. IPC has a 50 ms budget, or less if `EverythingTimeoutMs` is lower.
  Windows scheduling and reading the file attributes can add time. Multiple
  cold lookups can add up. For columns and large rename lists, use `ESize`
  with sizes loaded through the background path.
- The direct lookup skips busy IPC and pauses new direct attempts for one
  second after a timeout. It is limited to regular folders on local fixed
  drives. Paths through aliases may miss because the direct lookup uses the
  supplied path. Network paths and reparse points can still use sizes available
  through the existing background path or TC's fallback where available.
- A size can still be missing if Everything is offline or has not indexed the
  folder yet. A cached size can be out of date until it is refreshed. Check the
  proposed names in Multi-Rename before applying them.

---

## 3. The `Locked` column (files only)

Add the column `[=tempus.Locked]`. Shows whether a **file** is currently in use by
another task — modelled on the *LockedTest* plugin:

- `Access` — the file can be opened (not locked).
- `Locked` — another task holds it (open exclusively / for writing).
- empty — the state is unknown, for example because read permission is missing.
- `Not found` — the file no longer exists.
- Folders are left empty (files only).

Detection = asking Windows whether anybody else has the file open. On local drives this
needs no read access to the data, so virus scanners do not slow down the first display.
If that gives no clear answer, the file is opened for reading with no sharing. It runs on a
**background thread** so the UI never blocks; the fast checks (folder / not-found /
cloud placeholder) answer instantly. **Cloud/offline placeholders are skipped** so
browsing never triggers a download.

**Drive gating.** The open is cheap on local disks but a per-file network round-trip
over SMB (and can spin up removable/optical media). So the probe runs on **fixed/RAM
disks always**, but on **network / removable / CD-ROM only when explicitly enabled**;
otherwise the column is simply left blank there — the gate fires *before* the file is
touched. On network drives a short **result cache** (default 5 s) makes repaints reuse
the last Access/Locked instead of re-opening every file; it's cleared on Ctrl+R.

### Keys

`[Options]`
- `UseLockedField=1` (default) — enable the check. `0` leaves the column empty (the
  check opens every listed file, which touches last-access time and can wake AV/sync).

`[Locked Field]`
- `AllowDriveNetwork=0` / `AllowDriveRemovable=0` / `AllowDriveCDRom=0` (defaults) —
  probe files on those drive types too. Fixed/RAM disks are always probed.
- `NetCacheTTLSec=5` — network-only cache lifetime in seconds (`0` = off).
- `Access=Access`, `Locked=Locked`, `NotFound=Not_found` — the value strings, and they
  are **localizable** exactly like the age suffixes (`_` = space; a `<lang>_` variant
  overrides when that `Language` is active). E.g. with `[Options] Language=deu` set
  `deu_Access=Zugriff`, `deu_Locked=Gesperrt`, `deu_NotFound=Nicht_gefunden`.

---

## 4. Padding the age number

The first display uses the folder date. `Age (Update Dirs)` can update this
value after its background query. The change marker expires after
`CacheTTLSecForUpdatedDirs` seconds and the calculated age remains cached for
`CacheTTLSec` seconds. Rechecking an already calculated row keeps its date
visible without showing the calculating marker again.

The age number can be left-padded so columns line up (`7 days` → ` 7 days`).

### Key (`[Age Field]`)

- `AgeLeadingChar=_` — the pad character: `_` = **space** (default, `7 days` → ` 7 days`),
  `0` = leading zeros (`07 days`), empty = no padding. The width follows the configured
  threshold for each unit: `ThresholdDay=90` → 2 places, `ThresholdDay=180` → 3 places.
  ('_' stands for a space, matching the ini's convention.)

---

Install: close TC, copy `Tempus.wdx` (32-bit TC) and/or `Tempus.wdx64` into the
plugin folder, restart TC, then add the columns via *Configuration → Options →
Custom columns*.
