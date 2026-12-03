# LBA-REQ-107: Frames keep their numeric order past frame 99,999

## Status

Proven

## Area

Actor / run-result (capture frame order)

## Statement

The system shall order a capture's frames by the number in `frame-<n>.png`, never by the file name.

## Rationale

Captures name frames `frame-%05d.png`. ffmpeg treats the width as a minimum, so after
`frame-99999.png` (8,333.25 s at 12 fps) it writes `frame-100000.png`, and its image2 muxer has no wrap
option. A text sort puts `frame-100000.png` between `frame-10000.png` and `frame-10001.png`: in a
120,000-frame capture 110,000 frames get the wrong `index`, and the frames before the boundary get
negative `tMs` (#1).

## Acceptance Criteria

- `frameFilesInSequence` (src/captureAssemble.ts) keeps only `frame-<n>.png` names and orders them by n,
  comparing digits without leading zeros so no length overflows; equal numbers fall back to the name.
- `assembleCaptureFromDir` and the Wayland finalize step (which gives each frame, in order, the time ffmpeg
  listed for it) both use it.
- A capture folder holding `frame-99998.png` to `frame-100001.png` assembles in that order with `index`
  0 to 3 and `tMs` 0, 1000, 2000, 3000.
- A Wayland finalize whose recording decodes to `frame-99998.png` to `frame-100001.png`, listed at 0, 0.1,
  0.35 and 0.4 s, gives them those modification times in that order.

## Verification

`node test/extension-activation.mjs` ([[T-107]]). With the text sort restored, the same test
fails with `frame-100000.png@0, frame-100001.png@1000, frame-99998.png@-2000, frame-99999.png@-1000`,
and with the text sort restored in the Wayland finalize step frames 99,998 to 100,001 come out at
`0.0, 50.0, -350.0, -250.0` ms after the first instead of 0, 100, 350 and 400 ms.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-107]]

## CodeRef

src/captureAssemble.ts; src/extension.ts; test/extension-activation.mjs

## RTM Status

Proven
