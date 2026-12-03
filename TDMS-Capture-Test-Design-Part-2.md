# TDMS capture test design ([[T-110]]) (part 2 of 2)

## 5. Links, folders, deadlines and streams

`node test/capture-tdms.mjs` also checks that

- the writer refuses (`EEXIST`) a file, a hard link or a symbolic link already at a split's, its index's or the journal's name without changing the file it names;
- that recovery does not take an `index.json` that is a hard or symbolic link or that is replaced between its check and its opening, and rebuilds the series from its journal;
- that `index.json` that cannot be read (EIO) fails recovery with every file kept;
- that the exact trace checks for a stop before the check, open, handle check and read of a published `index.json` with no journal, and before the temporary `index.json`'s open, write, fsync and rename, renames it into place before removing the split files not kept and then the journal, and a stop at each of those points changes no file after it (a stop after the rename returns the published series with the journal kept);
- that a published series whose clean-up fails is still returned;
- that a `tdms.json` that is a hard or symbolic link is replaced with a regular file without changing the file it names, and one that is a folder fails (`EISDIR`, or `EPERM` on Windows) with no temporary file left;
- that a frame whose copy or post to the worker fails stops TDMS once with `TDMS_OFFER`, counts it not written and frees its place and its share of the reserve;
- that a wrap copy that finds no RAM fails the ring's finish once, naming the frames not written;
- that a writer that meets a file at a split's, index's or journal's name before journaling a frame fails its finish without writing `index.json` and leaves the folder as it was, while one that meets it after journaling publishes the frames it committed;
- that recovery fails (`TDMS_VERIFY`) on a journal that is a hard or symbolic link and changes no file;
- that recovery keeps a split file its journal does not name and another process's temporary `index.json`;
- that an `index.json` with a frame or split entry that is not whole is not taken;
- that a frame too big for an empty split, with or without the stream header, is refused with no split left and one that fits exactly is taken;
- that a finish that cannot be posted to the worker stops TDMS with `TDMS_FINISH`, counts the frames not written, closes the worker, recovers the journaled series once it exited and writes `tdms.json`;
- that a read of `index.json` stopped at the deadline opens no `index.json`;
- that a writer that committed no frame (its first frame over the split cap, below the free-space minimum or with a journal line that fails, or none given) writes no `index.json`, removing a journal it created, and an unfinished series there is still recovered;
- that the writer, the worker and recovery refuse a series folder that is a junction or a file (`TDMS_VERIFY`) with the files behind it unchanged and one stop check before the folder check;
- that Stop lists a `tdms` folder that is a junction in `unpublished` when recovering and leaves a stream folder that is a junction out;
- that a journal of more than 64 KiB is read in chunks with a stop check before each, a stop after the first chunk changing no file;
- that the worker lists a split that fails to close at finish in `closeFailures`, also when a bad PNG already stopped TDMS, and the sink and `tdms.json` keep that list;
- that a 33rd stream stops TDMS with `TDMS_STREAMS` before its folder is created and finish publishes the 32 streams;
- that `tdmsFailureLines` names each unpublished folder, each close failure other than the reason TDMS stopped, and a summary error only when it is not that reason;
- that an `index.json` with a frame in a split it does not list, ending past that split's size or without its pixel SHA-256, or a split outside its folder, is not taken (with no journal, recovery fails and keeps it), while a frame ending at its split's size is;
- that recovery leaves out a closed split shorter than a frame in it;
- that a torn or header-only split whose close fails at finish sets `closeFailure` saying it is left out, and a torn split whose close fails refuses the next frame;
- that recovery checks for a stop between batches of 1,024 journal records (`TDMS_REPLAY_BATCH`), after a due deadline timer has run, replaying lines as chunks are read;
- that a `tdms` or series folder replaced since it was made gets no file, `index.json` or removal through it (`TDMS_VERIFY`);
- that replay stops at a record of both kinds or a line over 1 MiB, and a split path through `..` is not taken;
- and that a close failure that stops TDMS names its folder.


## 6. Sixteenth review round

`node test/capture-tdms.mjs` also checks that

- a writer refuses a folder that already holds a file at `index.json` (`TDMS_VERIFY`, naming the folder) before it writes a frame, and the series there is still read as it was; a folder at `index.json` holds no series, so a writer made beside it, like one that finds it there at finish, journals its frames and fails finish (`EISDIR` or `EPERM`) with the journal kept, from which recovery publishes the series once the folder is gone;
- a writer given the tdms folder it was made in checks that folder before the series folder: one moved away and replaced by a junction to it, before the first file or before `index.json`, gets no file and no `index.json` through it (`TDMS_VERIFY`, naming the tdms folder);
- recovery refuses a series folder in a tdms folder that is a junction (`TDMS_VERIFY`) after a stop check before each folder's check, changing no file behind it, and Stop's own folder check (`checkOwnFolder`, before it reads a published `index.json`) checks the time before it looks at the folder;
- recovery replays a journal beside a whole older `index.json` and publishes every frame journaled, and a folder at `index.json` fails it (`EISDIR`) before any file changes, with a journal too;
- the exact trace checks the series folder and the tdms folder again, each after a stop check, before each cut, the temporary `index.json`'s creation, its rename and each removal, and reads no `index.json` when there is a journal;
- a series folder or a tdms folder moved away and replaced by a junction to it before `index.json` is renamed into place fails recovery (`TDMS_VERIFY`, naming that folder) and leaves the temporary `index.json` and the journal in the moved folder, and a series folder replaced so once `index.json` is in place keeps its journal; a series folder replaced by a new, empty folder (which `lstat` finds to be a folder, so only its identity tells it apart) fails recovery the same way, and nothing is written into the new folder;
- a close failure at a rollover, and one after a torn split, names its folder;
- a worker whose series folder is found replaced at finish lists it in `unpublished` and keeps the check's `TDMS_VERIFY` code in its reply, which the sink and `tdms.json` keep, while a finish that failed with any other code is `TDMS_FINISH`.


## 7. Seventeenth review round

`node test/capture-tdms.mjs` also checks that

- a stream whose only frame could not be posted to the worker is not salvaged at Stop (`TDMS_OFFER`), so an earlier capture's journal in a folder of its name is left as it is, with no `index.json` written;
- replay stops at a frame line whose split length is one byte past or short of the end of its pixels, keeping the frames before it, and at one whose byte length is negative even with its split length to match;
- a split file replaced after the writer created it (another file now at its name) is not removed when the split's cleanup runs: the file at the name is kept, the writer's own index is removed, and the error says the split is no longer the file TDMS created;
- a writer whose series folder is replaced once `index.json` is in place fails finish (`TDMS_VERIFY`, naming the folder), with `index.json` in the folder moved and the journal at the name left as it is;
- a folder made at `index.json` after recovery listed the series folder fails recovery (`EISDIR`) with the split files and the journal unchanged;
- an open split whose index ends inside its last entry, runs past it over bytes of no entry, holds an entry whose metadata is not its segment's, or one without its `TDSh` lead-in, is left out with its frames, and one whose index is shorter than journaled is left out before its split is read back;
- the exact trace checks both folders again once the temporary `index.json` is open, and reads an open split and its index for the index check after a stop check before each block; a series folder replaced by a junction or another folder while the temporary `index.json` is opened gets nothing written to it, and the journal stays;
- a worker whose last split fails to close at finish, in a series folder then found replaced, reports the close failure with its folder as the reason TDMS stopped and still lists the series unpublished.


## 8. Eighteenth review round

`node test/capture-tdms.mjs` also checks that

- a writer refused by an earlier series' split or journal writes no `index.owner.json` and leaves that series' files as they were, and one whose owner file cannot be written (EIO) removes it and its journal and commits no frame;
- the worker handler's series names its capture in `index.owner.json` (`tdmsSeriesOwnedBy` is true for that capture, false for another), also after finish, and each sink series carries the capture's random token;
- recovery rechecks the owner token and file identity against the directory snapshot before each change; replacing a stream folder after the sink's initial owner check leaves both folders unchanged and publishes neither, and replacing the owner file after publication keeps the journal;
- a stream folder holding an earlier capture's series is neither recovered nor read at Stop when the worker dies or never closes, so no stream is counted, none is listed unpublished and every file is left as it was, and a file at a stream folder's name whose post fails is never salvaged;
- a closed split, a closed split's index or the open split moved away or replaced before finish fails finish (`TDMS_VERIFY`, naming the file) with no `index.json` or temporary file and the journal kept, from which recovery publishes the frames still in the splits;
- recovery of an open split whose split and index reads return at most 7 bytes at a time gives the same series as a normal recovery;
- with no journal, an invalid `index.json` made after the folder was listed fails recovery (`TDMS_VERIFY`) and is left as it was, and a folder with neither file recovers an empty series with nothing written;
- a journal replaced once `index.json` is in place fails recovery (`TDMS_VERIFY`, saying it is no longer the journal replayed) and the new journal is kept; the exact trace checks the journal with `lstat` and stops before removing it.

`node test/extension-activation.mjs` also checks that a Stop whose TDMS finish is held makes its gate before Stop starts and waits only for the hook to be entered, so a finish slower than the test's wait fails the test instead of leaving a gate nobody releases; cleanup bounds its Stop wait and restores the patched method even when that wait expires.

---

Generated from [docs/testing/tdms-capture-test-design.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/testing/tdms-capture-test-design.md) on `develop`. Edit the source in the repository, not this page.

