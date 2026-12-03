# LBA-REQ-113: Captures record each GPU's dedicated memory use and temperature

## Status

Proven

## Area

Capture / agentic infrastructure (GPU samples, [[ADR-0095]])

## Statement

The extension shall record, in every GPU sample of a capture, each NVIDIA GPU's dedicated memory in use with the card's dedicated memory total and the card's temperature as the NVIDIA driver reports it, and say which of them a GPU or its driver did not give.

## Rationale

Allocated from LBA-SYS-REQ-010 of the SyRS ([[System-Requirements-Specification]]). [[LBA-REQ-105]] sampled utilization,
memory used and power. The operator reviews what a workload does to the card: how much of its dedicated
memory the workload fills, which needs the card's total beside the amount used, and how hot the card runs
as the NVIDIA driver reports it. He corrected an earlier draft that charted the memory temperature: the
indicators are the dedicated GPU memory usage and the card's temperature (#9). The operator's laptop
(NVIDIA RTX PRO 1000 Blackwell Generation Laptop GPU, driver 573.14) reported 43 °C and 0 of 8151 MiB on
2026-12-02 at 18:29, and `N/A` for `temperature.memory`
(`test/fixtures/gpu-indicators/rtx-pro-1000-laptop.json`).

## Acceptance Criteria

- Each one-shot sample runs
  `nvidia-smi --query-gpu=timestamp,utilization.gpu,memory.used,power.draw,temperature.gpu,memory.total --format=csv,noheader,nounits`
  and records `temperatureC` and `memoryTotalMb` beside `utilizationPct`, `memoryUsedMb` and `powerW`.
  `temperature.memory` is never asked for. A row with more or fewer columns than were asked for fails the
  sample, and `[N/A]` stays null, never 0.
- Until a sample succeeds, each sample asks the full query first. When nvidia-smi rejects a field of it
  (its `Field "<name>" is not a valid field to query.` line, or its exit code 2, "A supplied argument or
  flag is invalid") and then answers the base query (`timestamp,utilization.gpu,memory.used,power.draw`),
  that sample and every later one use the base query, the samples carry no `temperatureC` or
  `memoryTotalMb`, and `gpu.json` records `queryFallback: { fields: ["temperature.gpu", "memory.total"],
  reason }` with nvidia-smi's own words, or the meaning of exit code 2 when it printed none. The fallback
  is not a failed sample. Any other failure of the full query (a timeout, a missing nvidia-smi, output
  that does not parse), or a base query that fails too, counts once in `failedSamples`, and the next
  sample asks the full query again.
- At Stop, each GPU in `gpu.json` that never gave a number for one of the fields it was asked for lists
  those fields in `neverReported`. A field that was not asked for is not listed, and a GPU that reported
  every field, or an unavailable series, has no `neverReported`.
- `capture.json` carries `queryFallback` and each GPU's `neverReported`, and each frame's `gpus` carry the
  nearest sample's `temperatureC` and `memoryTotalMb`. The Output channel's `GPU series:` line includes
  `queryFallback`.
- The frame correlator labels each GPU's memory curve `GPU <n> dedicated memory MiB of <total>`, with the
  largest total above 0 that the GPU reported in any sample of the capture, and shows the share of the
  total beside the value (`402 (4.9%)`). The temperature is its own curve, `GPU <n> temperature °C`. A
  sampled field that a GPU reported in no sample reads "not reported by this GPU" (for the total, in the
  label); a field it reported only between frames shows `--` at a frame without it. The correlator model
  carries `gpuSeries`, what each GPU reported over all its samples; a model without it decides from the
  frames. A capture whose nvidia-smi rejected the fields reads "not sampled (nvidia-smi rejected
  temperature.gpu)" and "(total not sampled)" and draws no temperature curve. A capture recorded before
  LBA-REQ-113 charts utilization, memory and power as before. There is no memory-temperature indicator.

## Verification

`node test/correlated-capture.mjs` and `node test/extension-activation.mjs` ([[T-113]]); the
operator's laptop reading parses to its recorded values. Fifty-seven mutants each fail a check: asking
for no temperature or no total, asking for the memory temperature, asking the base query for the
temperature, recording the temperature as the total, accepting extra columns, parsing with the base
fields by default, writing `[N/A]` as 0, never falling back, not keeping the fallback or the full
query, recording no fallback, listing every field or a fixed reason in it, listing no never-reported
fields, listing fields that were not asked for, counting `[N/A]` as reported, sharing one GPU's
reports with another, leaving the fallback out of `capture.json`, the correlator model or the Output
channel, and in the correlator dropping or always drawing the temperature curve, dropping the total
from the label or the share from the value, a whole-percent share, saying nothing for an unreported
field, an unreported or unsampled total or an unsampled temperature, ignoring which fields the GPUs
reported or which fields nvidia-smi rejected, dropping the fallback from the page's model, and taking a
total of 0 or the first total. After the Copilot review of PR #12, also: falling back on any failure or
on none, ignoring exit code 2 or taking any exit code as a rejection, not reading nvidia-smi's refusal
line, dropping nvidia-smi's output from the runner's error, giving only the generic exit-2 reason or the
`Command failed:` line, a per-GPU report that exists without samples, counts `[N/A]`, takes a total not
above 0 or the first total, mixes up the GPUs or leaves their index order, leaving `gpuSeries` out of
the correlator model or the page's model, and in the correlator ignoring the series, not using it for
"not reported" or for the total, no longer deciding from the frames without it, and taking a series
entry without a reported list or a series total not above 0.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-113]]

## CodeRef

src/gpuSamples.ts; src/extension.ts; experiments/mprr-capture-ring/frame-correlator.mjs; test/correlated-capture.mjs; test/extension-activation.mjs; test/fixtures/gpu-indicators/rtx-pro-1000-laptop.json

## RTM Status

Proven
