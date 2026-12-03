# LBA-REQ-111: Capture frames are separated into streams, each announced by a short header

## Status

Proven

## Area

Actor / run-result (capture storage)

## Statement

The extension shall separate the frames of every desktop and LabVIEW-launch capture into streams by PNG format and announce each stream with a short header before its first frame, in `frames.jsonl` and at the start of every TDMS split of that stream.

## Rationale

Allocated from LBA-SYS-REQ-007 and LBA-SYS-REQ-008 of the SyRS ([[System-Requirements-Specification]]).
A capture can change resolution while it runs (a display mode change, a window that is
resized, another monitor). The operator asked that each resolution travel as its own stream with its own
short-packet metadata header, so tooling that depends on the resolution for display (Measurement Data
Viewer, wei05 `pull`) learns it from the header instead of from each image. Frames still reach RAM first
([[LBA-REQ-109]]); the stream is decided from the IHDR the splitter already walks, so it costs no extra copy.

## Acceptance Criteria

- `PngStreamSplitter` reads the 13-byte IHDR at the start of every frame, whatever the read sizes, and
  returns its width, height, bit depth, colour type and interlace with the frame's last piece. A frame
  whose first chunk is not a 13-byte IHDR is not PNG: as for any bad byte ([[LBA-REQ-109]]), the ring stops
  taking frames, keeps the whole frames before it and fails stop, naming the chunk, its length and its byte.
- The ring numbers streams from 0 in order of first appearance; a change in any of the five fields starts
  a new stream, and a format seen before rejoins its stream. Each short packet carries `stream`. A capture
  takes at most 1,024 formats (`CAPTURE_MAX_STREAMS`), as each stream's key, header and counts stay in RAM
  until Stop: a frame in a new format past that stops the ring taking frames, as the metadata budget does
  ([[LBA-REQ-109]]), its bytes leave the ring, and the frames before it are still written.
  `frames.jsonl` holds each stream's header (`"record": "stream"`, the stream number, the five fields,
  `firstFrameIndex` and `firstEpochMs`) just before the first packet of that stream, appended with that
  packet while the capture runs, and `ring.json` lists every stream with the frames it received and wrote.
- TDMS ([[LBA-REQ-110]]) keeps the first frame of each second of each stream, and each stream has its own
  series in `tdms/stream-<n>-<W>x<H>/` with its own `index.json` (a wei05 series manifest). Every split of
  a stream, and its `.tdms_index`, starts with a metadata-only header segment (ToC 0x6, no raw data) that
  sets group `/'Images'` properties `Stream`, `Width` and `Height` (U32), `PixelFormat`
  (`XRGB U32 LE (0x00RRGGBB)`) and `SourceFormat` (for example `PNG 8-bit RGBA`). After it, the image
  segments are byte for byte what wei05 `build` writes, and the `index.json` offsets and split sizes count
  the header.
- The split cap and the free-space check count the header of a split about to open; a stream's writer
  refuses a frame of another size; a split whose header cannot be written is removed with its index and
  its number is used again; a split that holds only its header takes the next frame and is removed at
  finish if none comes.
- `tdms.json` lists each stream's folder, size, frames, splits and bytes. The Output channel names the
  `images-00001.tdms` of each stream with a frame, with its stream number and size, to open in
  Measurement Data Viewer.

## Verification

`node test/capture-tdms.mjs` and `node test/extension-activation.mjs` ([[T-111]]). Twenty-eight
mutants each fail a check: leaving any of the five fields out of the stream key, never writing a stream
header, counting a deferred frame as written, accepting an IHDR of the wrong length, accepting any first
chunk, not resetting the IHDR copy or the chunk count between frames, sharing the one-per-second
selection across streams, giving the header the ToC of an image segment, rolling over a split that holds
only its header, leaving the header out of the free-space check, not counting a split's frames, keeping a
split that holds only its header, ignoring a width or a height mismatch, writing the wrong stream number,
leaving the header out of the index, keeping a split whose header failed, leaving the header out of the
split hash, opening a new series for every frame, dropping the whole frames before a bad first chunk, and
taking any number of formats or keeping a refused frame's bytes or place in the ring. Checked once by hand on a synthetic two-stream
capture: npTDMS 1.14.0, the Measurement Data Viewer 0.6.0 reader (commit `32b6302c`) and wei05 `pull` read
the five properties and every image, and the pulled pixels equal the source frames.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-111]]

## CodeRef

src/captureRing.ts; src/tdms.ts; src/tdmsWorker.ts; src/captureTdms.ts; src/extension.ts; test/capture-tdms.mjs; test/extension-activation.mjs

## RTM Status

Proven
