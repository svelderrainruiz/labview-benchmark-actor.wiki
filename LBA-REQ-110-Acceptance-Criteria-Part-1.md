# LBA-REQ-110 Acceptance Criteria (part 1 of 2)

<!-- page-kind: note -->

- `labviewBenchmarkActor.captureTdms` (boolean, default true) turns TDMS on for Capture Desktop and Capture
  LabVIEW Launch on Windows and X11; GNOME Wayland recordings have no ring and no TDMS. When it is on, the
  RAM admission of [[LBA-REQ-109]] also keeps 256 MiB (`TDMS_RAM_RESERVE_BYTES`) for the worker's decoded frame
  and its queued PNG copies, and the refusal names that reserve and the setting that turns it off. The
  frames on their way to the worker never need more than that reserve (`tdmsFrameRamBytes`: two PNG copies,
  the inflated rows, the XRGB words unless the frame is RGBA, and one read-back chunk): a frame that would
  pass it is skipped and counted, and a frame that alone needs more stops TDMS (`TDMS_RAM`).
- After the ring has written a frame's PNG, `CaptureTdmsSink` keeps it when it is the first frame of a new
  second of `epochMs` (wei05 FrameSelector) and copies its bytes for the worker (`src/tdmsWorker.ts`). A
  selected frame whose bytes cannot be copied (no RAM for the copy) or posted to the worker is counted as not
  written, frees its place among those waiting and its share of the reserve, and stops TDMS (`TDMS_OFFER`);
  the ring never sees the failure. At
  most `TDMS_MAX_IN_FLIGHT` (2) frames wait for the worker; a frame chosen while it is busy is counted as
  skipped and the next frame of the same second is tried. The ring releases its bytes as before, so TDMS
  never holds a ring slot. While the bytes that wait for the drive fill at least `TDMS_BACKLOG_LIMIT` (25%)
  of the ring, not counting the frame just written, the sink skips the frames offered and sets a flag it
  shares with the worker. The ring has the sink check its backlog again as frames arrive and as each one
  reaches the drive, so the flag follows the backlog between offered frames; finishing clears it for good.
  While the flag is set, the worker waits, woken as soon as it clears and checking it again at least once a
  second (`TDMS_BACKLOG_WAIT_MS`), before each write of at most 4 MiB (`TDMS_IO_CHUNK_BYTES`) and before each
  fsync, so its drive traffic gives way to the PNG frames.
- The worker decodes 8-bit gray, gray with alpha, RGB and RGBA PNGs with standard compression and filters
  and no interlace into XRGB words, and `TdmsSeriesWriter` appends each as one segment holding channel
  `/'Images'/'Frame_<CaptureMs>'` (u32 values, property `NI_ChannelName`) to `images-00001.tdms` and its
  `.tdms_index` in the frame's stream folder under `tdms/` ([[LBA-REQ-111]]), byte for byte as wei05 `build`
  writes them (wei05 is private, so `test/fixtures/tdms/wei05-golden` keeps what `build` wrote for synthetic
  frames), and rolls over to the next split before one would pass 4,294,967,295 bytes. A frame that would
  pass that cap in a split of its own (with the stream header, [[LBA-REQ-111]]) is refused before a split is
  opened or rolled over, naming its size and the cap. The stream's
  `index.json` lists each frame's capture time, split, byte offset,
  length, width, height, PNG and pixel SHA-256 and each split's size and SHA-256, as wei05 `pull` reads it.
- Before each frame, the writer refuses one that would leave less free space than
  `labviewBenchmarkActor.captureMinFreeGiB`, counting the segment, its index entry, the frame's journal line
  and, for a split about to open, the stream header in both files. The journal line that closes a split and
  the `index.json` written at finish come out of that reserve. A frame that waited for the PNG frames before
  a write chunk or an fsync has the free space checked again against what it has left to write, since the PNG
  frames may have used the drive meanwhile, and is rolled back as `TDMS_LOW_SPACE` when that no longer fits.
  Just before its journal line is written, every frame has the free space checked once more against that
  line, as the fsyncs and the read-back can take long enough for the PNG frames to use the space it was
  checked against, and is cut back as `TDMS_LOW_SPACE` when the line no longer fits. A frame counts only after the segment and its index entry are
  fsynced and its pixels are read back and match their SHA-256 (a mismatch is `TDMS_VERIFY`). A write, fsync
  or read-back that fails truncates both files back to the last whole segment, trying each file on its own.
  A split that cannot be cut back is torn: it takes no more frames, it and its frames stay out of
  `index.json`, it is removed at finish, and the next split takes its number. A split with no frames is
  removed. The read-back uses a chunk allocated for that frame, so a writer holds no buffer between frames,
  and waits for the PNG frames before each chunk it reads, as it does before each write chunk and before the
  frame's journal line. A split header that cannot be written closes and removes both new files, each step
  tried on its own, and the error names every step that failed too. The writer creates each split, its
  `.tdms_index` and the journal itself, exclusively: a file or a link already at one of those names fails
  the frame (`EEXIST`), is never written through, truncated or removed, and only files the writer created
  are removed. A writer that met such a file before it journaled a frame publishes nothing: its finish
  fails without writing `index.json`, naming the file, so a series already in the folder keeps its
  `index.json` or its journal. A series folder that already holds a file or a link at `index.json` (another
  series was published there) is refused when its writer is made (`TDMS_VERIFY`), before any file is created
  in it: no frame goes into it and it is left as it is, since a journal written beside that `index.json` would
  have recovery rebuild a series in its place, and a writer that committed no frame would leave Stop and
  recovery to report that series as this one's. A folder at `index.json` holds no series and is not refused:
  the frames are journaled, and finish, which cannot rename `index.json` over a folder (`EISDIR` or
  `EPERM`), fails with the journal kept, so the series is reported unpublished. A writer that committed no frame for another reason (its first frame failed
  the split cap or the free-space check before any file was opened, or its journal line could not be written
  whole, or it was given none) writes no `index.json` either: its finish returns an empty series, so it
  neither replaces another series' `index.json` nor hides that series' journal from recovery, and removes
  a journal it created, which holds no whole line.
  A split with frames that closes is recorded even when closing it or its index fails, since each of its
  frames was fsynced and read back: both files are closed on their own, a rollover whose close fails
  refuses the frame that rolled over (TDMS stops), and a close that fails at finish is reported, saying
  that the split stays in `index.json` because its frames were synced and read back. A split left out
  (torn, or holding no frame) whose close fails is reported the same way, saying that the split is left
  out, and a torn split whose close fails refuses the next frame, as a rollover does; each refusal names the
  series folder, as every stream's splits have the same names, and the Output channel prints each report as
  the writer words it.
- Once a frame counts, the writer appends its `index.json` entry and the lengths of both files as a line of
  `index.journal.jsonl` in the series folder, and a frame whose line cannot be written is rolled back like a
  failed write; a split that closes adds its `index.json` entry. Finish writes `index.json`, then removes the
  journal. Just before `index.json` is renamed into place, finish checks with `lstat` that each split it lists
  and that split's `.tdms_index` are still the files the writer created (the device and inode each had then):
  a split or index moved, removed or replaced since, a closed split after rollover included, fails finish
  (`TDMS_VERIFY`, naming the file) without writing `index.json`, and the journal stays, so the series is
  listed unpublished and recovery decides what it holds. `index.json` is always written whole to a new file created in the series folder (never through a
  link), synced and renamed over `index.json`, so an `index.json` that is a hard or symbolic link is replaced
  and the file it names is never written, and a write that fails leaves `index.json` as it was and removes its
  temporary file; when `index.json` cannot be written, the journal stays for a later recovery and Stop lists the
  stream's folder and error in `tdms.json` (`unpublished`, also when TDMS had already stopped) and the
  Output channel. A series whose worker died is recovered (`recoverTdmsSeries`) from its journal when the
  journal is there, even beside a whole `index.json` (one published before its writer or recovery could
  remove the journal, or another series'), which is then neither read nor taken, only replaced by the series
  rebuilt; a folder at `index.json`, which can be neither read nor replaced, fails that recovery (`EISDIR`)
  before any file is changed, whether or not the folder's listing named it (one made at the name after the
  listing fails the same way). With no journal, no frame was journaled since the series was published, and a
  whole `index.json` of the series' own is returned as it is; an `index.json` is the series' own only when it is a regular file with one
  link, read without following a link through a handle checked to be the file checked, so a hard or
  symbolic link (to another series' `index.json`) or a file replaced while it is opened is not taken, nor
  is one with a frame or split entry that lacks a field of the journal's records (below), nor one with a
  frame outside the splits it lists (its split not listed, or its bytes ending past that split's size),
  nor one with a split whose path is not exactly a split name joined to the series folder, as the writer
  and recovery write it (copied from another series' folder, relative, in a folder below it, reached
  through `..`, or not named as the writer names a split).
  The journal is
  read the same way, and one that is not the series' own fails recovery (`TDMS_VERIFY`) with every file
  kept, since it could list another series' frames; with no journal, an `index.json` that is not taken
  fails recovery (`TDMS_VERIFY`) too and is left as it is, not replaced by an empty series. The reader tells
  a missing `index.json` from one it does not take, so this holds for one put there after the folder was
  listed; with neither file there, recovery returns an empty series and writes nothing. The
  replay stops at the first line that is not a whole JSON record of exactly one known kind, a frame or a
  split, with every field of that kind (a frame's split, PNG and pixel SHA-256, capture time, size, offsets and
  length and both file lengths, the split's ending exactly where the frame's pixels end; a split's path, times, size and SHA-256), and at a line longer than 1 MiB
  (`TDMS_JOURNAL_MAX_RECORD_BYTES`, several times the longest the writer writes), whole or not, before it
  is held;
  a split number taken again drops the frames journaled for the earlier file; a closed split is kept only at
  its journaled size, when every frame journaled in it ends within that size (where each split's frames
  end is gathered once after the replay, so the check does not grow with frames times splits), with its
  `.tdms_index` at the
  length journaled for its last frame; an open split is kept only when both files are at least their journaled length and
  each frame's pixels read back with their journaled SHA-256, and when its index holds a whole entry for each
  segment in the split's journaled length, in order (a `TDSh` lead-in with the segment's fields, then the
  segment's metadata), ending exactly at the index's journaled length (one that ends inside an entry or past
  the last is left out with its frames), and is then cut back to its last journaled
  frame. `index.json` is written, and only once it is in place are the split files the journal names that
  are not kept and the temporary `index.json` files an earlier write of this process left removed, then
  the journal (a split file the journal does not name, which the writer may never have created, and
  another process's temporary file are not proven the series' own and stay). The journal is removed only
  when recovery read it, and only while its name still leads to the file replayed (its device and inode):
  a journal put at its name since fails recovery (`TDMS_VERIFY`) and is left as it is, so the series is
  listed unpublished. A stop or a failed removal ends that
  clean-up, and the recovered series is still returned (a later recovery replays the journal kept and
  publishes the same series), while a folder replaced meanwhile (below) fails recovery even then.
  Only a split
  file that is missing, of another size or that fails these checks is left out: any other failure to read the
  journal, `index.json` or a split, or to change a file (EIO, EACCES), before `index.json` is in place fails
  recovery and leaves the files for
  a later one, and an `index.json` that cannot be read is never taken for a missing one. Recovery touches and
  publishes only files in the series folder, whatever folder the journal names: a record's split is taken by
  the name it ends in, read with either platform's separators (a series journaled on Windows is recovered on
  Linux and the other way round), and the replay also stops at a record naming no split of the writer's.
  The `tdms` folder and each stream's folder are created, then checked with `lstat` to be folders of their
  own, since `mkdir` accepts a symbolic link or junction already at the name: a link or junction (even to a
  folder), or a file, stops TDMS at the first frame (`TDMS_VERIFY`) and nothing is written through it.
  Each keeps the identity `lstat` gave it (device and inode), and a folder moved away and replaced since,
  by another folder, a link or a junction at its name or a parent's, stops TDMS (`TDMS_VERIFY`): the `tdms`
  folder is checked again before and after each stream's folder is made in it, and a series folder and the
  `tdms` folder it is in before and after each file is created in it, before `index.json` is published
  (before its temporary file is created, after it is opened, before it is renamed into place and before it
  is removed) and before any file is removed from it: a `tdms` folder moved away and replaced by a junction
  to it still leads to the series folder, which `lstat` finds unchanged through it, so the `tdms` folder's
