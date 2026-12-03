# LBA-REQ-110: Captures write one frame per second as TDMS for Measurement Data Viewer

## Status

Proven

## Area

Actor / run-result (capture storage)

## Statement

The extension shall write the first frame of each second of every desktop and LabVIEW-launch capture from the RAM ring into a TDMS image series in the run folder, in the wei05 layout, without ever slowing the ring or the PNG capture.

## Rationale

Allocated from LBA-SYS-REQ-004, LBA-SYS-REQ-005, LBA-SYS-REQ-006 and LBA-SYS-REQ-008 of
the SyRS ([[System-Requirements-Specification]]). The operator reviews captures as TDMS in Measurement Data Viewer (VS Code extension
`wovalab.tdms-viewer`, 0.6.0), the canonical human review tool for wei05 TDMS. wei05 `build` could only
convert a capture after it ended; this is #3 slice 3, which drains the slice-2 RAM ring into TDMS while the
capture runs, on the drive set by [[LBA-REQ-108]]. A frame is stored uncompressed at 4 bytes per pixel
(49,766,570 bytes per segment at 5760x2160, about 180 GB per hour at one frame per second), and decoding one
takes a noticeable time (about 176 ms for a synthetic 5760x2160 RGBA frame), so the work runs on a worker
thread and is dropped, not queued, when it falls behind. Frames reach TDMS from RAM: the ring holds every
frame until its PNG is written, and only the selected frame is copied once more for the worker.

## Acceptance Criteria

The full text is in [[LBA-REQ-110-Acceptance-Criteria-Part-1]], [[LBA-REQ-110-Acceptance-Criteria-Part-2]]: this page would exceed the wiki page budget of 16384 bytes.

## Verification

`node test/capture-tdms.mjs` and `node test/extension-activation.mjs` ([[T-110]]). Three hundred and
twenty-five mutants each fail a check: ignoring the IHDR compression and filter methods, the first-row Paeth filter, the
free-space margin, the index truncation, selecting every frame instead of one per second, the in-flight
limit, losing queued frames at finish, losing them on a worker crash, the worker's stop reason, the ring
tap, the RAM reserve, the setting, and finishing TDMS when the recorder cannot start; and, from the PR #7
review, leaving the index entry or the header's index copy out of the free-space check, giving up on the
index truncation after the split's fails, keeping a torn split's frames, not renumbering after a removed
split, writing on into a torn split, dropping the torn-split message, skipping the read-back, either fsync,
the pace before the fsyncs or between chunks, the write chunks, the worker's pace or its sleep between
re-checks, sorting the
streams, counting split bytes instead of frame bytes, waiting for a close after the deadline, taking replies
or a crash after close, the RAM stop, the RAM skip, never freeing a frame's RAM, the backlog skip, its 25%
limit taken as exclusive, the flag, its wake-up, clearing it at finish, the reconciliation with what
`index.json` holds, counting the frame just written as backlog, the wait for ffmpeg to spawn, the guard
around starting TDMS, the backlog wiring and its Output count; and, from its third round, a single wait
instead of waiting until the backlog clears, not recovering a dead worker's series, recovering after the
deadline, bounds from a stream with no frame, waiting again while finishing, a writer that keeps its
read-back buffer, not journaling a frame, keeping the frames of a split number taken again, keeping a
closed split of another size, an index shorter than journaled, frames whose pixels do not read back, a
record of no known kind, reading a last line without its newline, changing a file after recovery is
stopped, keeping the split files left out, keeping the journal,
touching the folder the journal names, listing splits in journal order, the ring not reporting its
backlog as frames arrive or as they leave it, a listener error stopping the ring, a second Capture while
one starts, the starting guard never cleared, no failed beacon, and the ring's backlog wiring; and, from its
fourth round, leaving the frame's journal line out of the free-space check, the pace before the index
fsync, taking a closed split that cannot be read for a missing one, leaving out an open split for any
error, failing recovery on an open split that does not read back or is missing, taking an `index.json` or
a journal that cannot be read for a missing or empty one, publishing the frame or split paths the journal
names instead of where the series is, a change with no stop check before it or one check for all of them,
cutting a split or its index, removing a stray, writing `index.json` or removing the journal without its
stop check, naming `images-00001.tdms` instead of the first split kept in `tdms.json` or the Output,
writing `tdms.json` past the deadline, a Capture while the last one stops, the stopping guard never set or
never cleared, and a second Stop's message; and, from its fifth round, recovering a dead worker whose
shutdown never ends or fails, no free-space check
after a wait, checking a frame's full size after a wait instead of what it has left, the worker not saying
it waited, closing a split's index only when the split's close succeeds, dropping a split whose close
fails, ignoring a close failure at rollover or at finish (in the writer or in the worker), keeping a closed
split whose index is not at its journaled length, and a `stat`, read-back open or read-back chunk with no
stop check before it or no stop handed to the read-back; and, from its sixth round, no free-space check
before the journal line or one checked as a new frame, an unpaced journal line or read-back, a paced split
line, closing a failed split header's file outside its own step or dropping the cleanup failures from the
error, removing the journal or dropping the error when `index.json` cannot be written, listing the folder,
reading `index.json` or reading the journal with no stop check before it, replaying a record that is not
checked, a frame line without its pixel SHA-256, a whole byte length or the index length, a split line
without its SHA-256, the worker not listing a stream it could not publish or listing it only while TDMS
runs, the sink dropping that list, the Output not naming it, a GPU series that cannot be finished failing
Stop, and dropping its warning; and, from its seventh round, reading split names with POSIX separators
only, replaying a record that names a file that is not a split or replaying past one, taking a split file
with another name or a closed split that is not the series' own, following a link to a closed or an open
split, keeping an open split replaced while it was opened, no stop check before opening a split, not
listing a series whose recovery failed or listing one with no folder or one
only read, the sink dropping that list, a start that fails after the recorder started not being caught,
not stopping the recorder, not finishing the ring or not failing the start then, and not finishing TDMS
when a start fails; and, from its eighth round, Stop's deadlines on the wall clock, no listener for an
`EPIPE` on ffmpeg's stdin or for a LabVIEW launch `error`, not waiting for the resource sampler to start,
and letting its start `error` pass; and, from its ninth round, writing `index.json` in place at finish or
in recovery, keeping the temporary file after a failed write at finish or in recovery, keeping a temporary
file an earlier write left, renaming `index.json` into place without its stop check, no stop check before
checking an opened split, keeping a `tdms.json` failure only as the reason TDMS stopped or not naming it in
the Output, an unhandled failure to write `gpu.json` at start, losing a Stop asked for while starting, not
recording it or not honouring it, and offering a Stop for a capture already asked to stop; and, from its
tenth round, opening a split, its index or the journal through a file already at its name, removing an
index file the writer did not create, taking a folder at `index.json` for a missing one, reading `index.json` by its path or through a handle not checked to
be the file checked, reading it with no stop check before its check, open, handle check or read, writing or
syncing the temporary `index.json` with no stop check before it, removing split files before `index.json`
is in place, failing a recovery whose `index.json` is in place when its clean-up fails, writing `tdms.json`
in place or keeping its new file after a failed write, throwing a frame that cannot be copied or posted to
the ring, keeping its place or not counting it, and copying a frame that wraps the ring outside the drain's
failure handling; and, from its eleventh round, publishing `index.json` after meeting a file at a split's,
index's or journal's name before a frame was journaled, not recording that file or the journal's
creation, reading the journal by its path, taking one that is not the series' own for a missing one,
removing a split file the journal does not name or one kept, removing another process's temporary
`index.json`, letting a finish that cannot be posted to the worker throw, reading a published
`index.json` with no stop at the deadline, not checking that a frame fits an empty split, checking it
without the stream header or as exclusive, and taking an `index.json` whose frame or split entries are
not whole; and, from its twelfth round, writing an empty `index.json` for a writer that committed no frame,
creating a series or `tdms` folder, or recovering a series, without checking that it is a folder of its own,
following a link in either check or no stop check before it, Stop not checking the `tdms` or a stream
folder, not naming a linked `tdms` folder or naming one that is missing or was not recovered, not recovering the series of a worker that could not be told to
finish or not recording that, reading `index.json` or the journal whole, in chunks larger than 64 KiB or with
one stop check for all its chunks, no limit on the streams or one stream too many, not listing a close failure
or listing it only while TDMS runs, the sink or `tdms.json` dropping that list, and the Output naming the
close failure or the `tdms.json` failure that stopped TDMS a second time; and, from its thirteenth round,
taking a writer whose first journal line was cut short as having journaled a frame, keeping the journal it
created, taking an `index.json` with a frame outside the splits it lists (with no such check, its split not
listed, its bytes past the split's size, or a frame ending at that size taken as past it), dropping the close
failure of a split left out or not saying that it is left out, a torn split's close failure not refusing the
next frame, and replaying the journal with no stop check between batches, without letting timers run or
letting only immediates run, or batching from the wrong record; and, from its fourteenth round, taking an
`index.json` whose splits are named only by their file name or not checked at all, replacing an `index.json`
not taken with an empty series when there is no journal, keeping a closed split shorter than a frame in it
(or one that a frame ends exactly at), throwing when a series or `tdms` folder's name is a file instead of
naming it, not saying that a kept split stays in `index.json` or the Output adding the old suffix, reading
the journal on past its first line that is not a record, only its first chunk, or dropping a line that
spans two chunks; and, from its fifteenth round, making a series folder in a `tdms` folder replaced since it
was made (no check before or after, or no folder handed to the writer), creating a split, index or journal
file through a series folder replaced meanwhile (no check before or after, or leaving the refused file open),
removing a file or publishing `index.json` through one (each of the four checks), taking a journal line of
both kinds, a split path through `..`, holding a line over 1 MiB, whole in a chunk or torn across chunks, or
refusing one of exactly 1 MiB, checking an open split against every frame, keeping the frames of a split left out, and the
Output telling close failures apart by their text or the reason not naming its folder; and, from its sixteenth round, a
writer not checking the `tdms` folder before each file it creates, publishes or removes, taking a series folder that
already holds an `index.json`, refusing one that holds a folder there, recovery returning a whole `index.json` beside a journal instead of replaying it, not
failing on a folder at `index.json` beside a journal before any change, changing a file without checking both folders
first, not checking the `tdms` folder at all, taking a folder at either name by its kind alone, dropping a replaced
folder's failure in the clean-up, removing the temporary `index.json` through a replaced folder, a refused rollover not
naming its folder, and the worker dropping `TDMS_VERIFY` as the finish code or the sink ignoring it or keeping any code; and,
from its seventeenth round, salvaging a stream whose only frame could not be posted to the worker, replaying a frame
line whose split length does not end at its pixels, removing a file put at the name of one the writer created or not
keeping the identity of each file it creates, a writer reporting a series published whose folder was found replaced
once its `index.json` was in place, checking for a folder at `index.json` only when the listing named it, keeping an
open split whose index is not checked against its segments, ends past its last entry, holds an entry without its `TDSh`
lead-in or one whose metadata is not its segment's, writing the temporary `index.json` with no folder check once it is
open, and the worker taking a series' failure to publish as the reason ahead of its split's close failure; and, from
its eighteenth round, a writer not naming its capture in `index.owner.json`, naming it before its journal is created
(so a series it was refused is claimed), naming it again on its next frame or keeping the file after a failed write,
a series taken as this capture's whatever capture its owner file names or with no owner file, the worker or the sink
dropping the token, Stop reading or recovering a series without checking its owner, publishing `index.json` without
checking its splits (finish not handing the check over or the write not running it), checking a split but not its index or only its
kind or device, taking a short read of an open split or its index for its end, returning no series for a folder
with neither `index.json` nor a journal, refusing an `index.json` not taken only when the listing named it, and
removing the journal by its name, by its device alone or with no stop check before it. Two older
mutants the seventeenth round's checks shadowed, a frame line of any byte length and an open split's index of any
size, are killed by a frame line whose negative byte length its split length matches and by a short index that leaves
its split out before the split is read back. Recording a stream as posted before its post, which the owner check
shadows, is killed by a file at the stream folder's name whose post fails. One more mutant, from the fifth round, starting another stream's recovery after the deadline, is
equivalent since the eleventh round: each read or recovery of a stream now checks the deadline before its first
step on the drive, so without the loop's own check no file is touched and the result is the same.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-110]]

## CodeRef

src/tdms.ts; src/tdmsWorker.ts; src/captureTdms.ts; src/captureRing.ts; src/extension.ts; package.json; test/capture-tdms.mjs; test/extension-activation.mjs

## RTM Status

Proven
