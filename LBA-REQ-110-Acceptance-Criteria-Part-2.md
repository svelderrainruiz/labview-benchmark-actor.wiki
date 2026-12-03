# LBA-REQ-110 Acceptance Criteria (part 2 of 2)

<!-- page-kind: note -->

  own check is what refuses it. Through a folder replaced, nothing is written, published or removed, at most
  an empty file or folder is made, and a file created there is closed unwritten. A folder found replaced once
  `index.json` is in place, when the journal is to be removed, leaves no series at its name: the writer fails
  its finish (`TDMS_VERIFY`), so the series is listed unpublished, as recovery does. A file the writer created
  is removed only while its name still leads to it (the device and inode it had when it was created): a file
  put at its name since is left as it is, and the failure to remove the writer's says so.
  Recovery checks the series folder and the `tdms` folder it is in the same way before it reads anything,
  and fails (`TDMS_VERIFY`) on a link, a junction or a file. It keeps both folders' identity and checks both
  again before each change it makes (each cut, the temporary `index.json`'s creation and its rename into
  place, each removal, and the removal of that temporary file after a failed write), and once the temporary
  file is open, before it is written: one moved away and
  replaced since, by another folder, a link or a junction, fails recovery (`TDMS_VERIFY`), and nothing more
  is changed there, the temporary file and the journal included, also once `index.json` is in place.
  Split files are checked with `lstat`, never through a link, and an open split and its index are read back
  and cut through handles on the files checked (opened without following a link where the platform can, and
  checked to be the file seen): a split file that is a link or has another name is left out with its frames,
  and only its name in the series folder is removed, never the file it names. A read that returns fewer
  bytes than asked for is followed by more reads, each after a stop check, until the bytes are there or a
  read returns none, so a short read is never taken for the end of a split or its index. `index.json` and the journal
  are read 64 KiB at a time (`TDMS_TEXT_CHUNK_BYTES`), and each journal line is replayed as the chunk that
  ends it is read, so the journal is never held whole and is read no further than its first line that is
  not a record. Recovery checks whether it was
  stopped before each read (the checks of the series folder and the `tdms` folder, listing the folder, the
  check, open, check of the opened file and each chunk read of `index.json` and of the journal, the `lstat`
  of `index.json` beside a journal, each `lstat`, open, check of an opened split and read-back chunk, and each
  block of an open split and its index read to check the index's entries) and
  before each check of the two folders ahead of a change and each cut, removal and write (the temporary
  `index.json`'s open, write, fsync and rename included), and
  after every 1,024 journal records it replays (`TDMS_REPLAY_BATCH`), once it has let timers run, so that a
  day-long journal neither blocks the extension host nor outlives the deadline. A stopped recovery reads
  no further and leaves the journal for a later one.
- The first frame TDMS cannot take, a full drive or a worker that dies stops TDMS once, with a warning that
  the PNG capture goes on; the capture itself is unaffected. TDMS writes at most 32 streams in a capture
  (`TDMS_MAX_STREAMS`), as each keeps its split, its index and its journal open until Stop: a frame of a
  33rd stream stops TDMS (`TDMS_STREAMS`) before any file of it is created, and the series already written
  are still published. A recorder that cannot start, whether `spawn`
  throws or ffmpeg emits `error` (a missing ffmpeg), still finishes the worker and replaces the run's
  capturing beacon with a failed one (`capture-status.json`), and a worker that cannot start warns and leaves
  the PNG capture as it is. A step that fails after the recorder started (the resource sampler, whose `spawn`
  throws or which emits `error` before it starts, the GPU sampler or the status bar item) stops the recorder, finishes the ring and the worker with every frame it sent and fails
  the start the same way, so no capture is left running that Stop cannot reach. A GPU sampler that cannot
  write `gpu.json` when it starts is logged in the Output channel and the capture goes on without GPU
  samples. An `error` the resource
  sampler emits later, one a LabVIEW that cannot be run emits after `spawn` returns, and an `EPIPE` on
  ffmpeg's stdin when Stop asks an ffmpeg that stopped reading to quit are logged in the Output channel and
  never end the extension host; Stop then waits for ffmpeg to close as before. A second Capture command while one is starting or running is refused with a
  warning, so two captures never share the ring's RAM or a TDMS worker; so is a Capture while the last one
  is still stopping, with a warning of its own, and a second Stop then says the capture is already stopping.
  A Stop while the capture is starting says so and stops the capture as soon as it has started, without
  offering a Stop for it.
- Stop finishes TDMS after the ring (also when the ring fails, and also when the GPU series cannot be
  finished, which is a warning) and writes `tdms.json` (schema
  `labview-benchmark-actor/capture-tdms@1`: frames offered, selected, written, skipped while busy, skipped
  while PNG frames waited for the drive, skipped to stay within its RAM and not written, splits, bytes,
  first and last capture time, slowest decode and write, each stream in stream order with the frames, bytes,
  first and last capture time and first split its `index.json` holds, the streams whose `index.json` could not
  be written or recovered with their error, the streams whose last split failed to close at Stop with their
  error (`closeFailures`, also when TDMS had already stopped for another reason; each such split stays in
  its `index.json`), and why and with which code TDMS stopped, or
  null). The frames written, bytes, splits and capture times are those the streams' `index.json` files hold.
  A finish the worker cannot complete stops TDMS with its first failure, as `TDMS_VERIFY` when that is a
  check that failed (a series or `tdms` folder replaced while `index.json` was published, say) and as
  `TDMS_FINISH` otherwise. A split whose close failed at finish failed before its series could be published,
  so when both fail, the close failure (with its folder) is the reason and the series is still listed
  unpublished.
  A finish that cannot be posted to the worker fails like one the worker cannot complete (`TDMS_FINISH`,
  `the TDMS worker could not be told to finish:` and why): the worker is still closed, the frames it held
  are counted not written and `tdms.json` is written. Such a worker never wrote its `index.json` files: once
  its shutdown confirms that it exited, the series it journaled are recovered as for a worker that died.
  When the worker dies, Stop recovers the series of every stream it was handed a frame of (a frame whose post
  to the worker failed does not count, so a folder of that stream's name left by an earlier capture is not
  recovered as this capture's) from their journals, once
  the worker's shutdown confirms that it exited. A post that succeeded proves neither that the worker wrote a
  frame there nor that the folder is this capture's, so each capture also names itself to the worker with a
  random token: a writer that created its journal (and so met no earlier series' split, index or journal
  there) creates `index.owner.json` beside it (`{"Capture": token}`, created new and synced) before its first
  frame line, and a writer that cannot write it refuses the frame and removes the file. The file stays after
  finish and recovery. Stop reads or recovers a stream's series only when that file, read as `index.json` is
  (never through a link), names this capture: a series an earlier capture left, which the worker refused before
  it died, is left as it is with its journal and is neither counted nor listed. A series of this capture whose recovery fails is listed in `unpublished`
  (`recovery failed:` and why) with its journal kept, unless its folder is missing or the deadline stopped it.
  Nothing is read or recovered through a `tdms` or stream folder that is a symbolic link, a junction or a file:
  when recovering, such a `tdms` folder is listed in `unpublished` and such a stream folder fails its
  recovery; otherwise the series behind it is left out. The worker has 120 s to finish and exit: Stop waits for its
  shutdown only until then, also after a reply. A worker that has not finished, or whose shutdown has not
  confirmed that it exited, within 120 s is given up on: Stop does not wait for it to close, its later
  replies change nothing, and only the `index.json` files it has published count, while the other series
  and their journals are left as they are. Reading or recovering the series also stops after 120 s: no
  other stream is started then, and a recovery under way stops before its next read or change, as does a read of a published
  `index.json` before its next check, open or read. `tdms.json`
  is written without blocking the extension host within the same deadline, whole to a new file synced and
  renamed over it, so a hard or symbolic link at its name is replaced and the file it names is never written,
  and a failed write removes the new file (`TDMS_SUMMARY` when
  it is not, and a `tdms.json` that cannot be written is named in the Output channel also when TDMS had
  already stopped for another reason), so Stop waits at most 240 s for TDMS. These deadlines run on a monotonic clock, so a wall clock set
  back while Stop waits does not extend them. The Output channel gives the counts and, for each stream
  with a frame, the path of the first split its `index.json` lists, to open in Measurement Data Viewer; it
  names each series left unpublished (any journal there is left in place for recovery) and each close failure
  other than the one that stopped TDMS. A close failure that stops TDMS is the reason with its series folder,
  so the Output names its stream, and another stream's close failure with the same text is still listed.
