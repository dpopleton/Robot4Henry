---
id: R-307
title: "Text-to-speech and Qbot's voice"
phase: 3
status: planned
area: organs/voice
kind: code
depends_on: []
decisions: [D-012, D-027, D-028]
cost_gbp: null
updated: 2026-12-18
---
## Goal
Local text-to-speech (e.g. Piper) on the brain computer, with a voice Henry picks.

## Why
Qbot talks back.

## Tasks
- [x] Shortlist voices (docs/henry/voices/)
- [ ] Check the chosen voice is fast enough on the robot laptop
- [x] Henry picks the voice: **`en_GB-northern_english_male-medium`**, Piper defaults, no effects (preset below)
- [ ] Tell the router while speaking (mute direction, mouth waves)
- [ ] Play through the head's Waveshare sound card by name (`plughw:CARD=Device,DEV=0`, pinned by USB ID, D-027), with a software volume scaled in Python (or ALSA softvol) and clamped at a maximum; the hardware ceiling is set in R-306
- [ ] Works in the virtual robot (D-012): speaks through the machine's own speakers, so it's built before the head's speakers exist (R-306)

## Voice preset
| Setting | Value |
|---|---|
| Model | `en_GB-northern_english_male-medium` (in `storage/voices/`) |
| Speaker | 0 (single-speaker model) |
| Length / noise / noise-w scale | Piper defaults |
| Filters | none |

## Done when
Qbot speaks its replies in Henry's chosen voice.

## Log
- 2026-10-08: created in the first full phase review (see journal 2026-W41).
- 2026-10-12: added the virtual-robot task (D-012).
- 2026-10-14: Phase 3 grill: no longer waits for the speakers — the virtual robot plays through the machine's own speakers.
- 2026-10-15: shortlist of 7 Piper voices plus 2 robot-effect variants in docs/henry/voices/ for Henry to pick on 21 Oct.
- 2026-10-15: Piper installed in .venv (voice extra); models incl. two multi-speaker ones in storage/voices/. Voice is chosen live with Henry on 21 Oct. ~0.7s per short line on the dev machine — robot laptop untested.
- 2026-10-22: Henry firmly chose voice 2, en_GB-northern_english_male-medium, as soon as he heard it. No tuning needed.
- 2026-10-28: the head's sound card is the salvaged soundbar board (D-017): the host can't set its volume, so playback scales samples in software up to a clamped maximum.
- 2026-11-05: early pieces built for the mouth bench (R-210): `virtual_robot/voice.py` speaks with
  Piper through the dev machine's speakers, and `organs/mouth/levels.py` turns the audio into mouth
  levels (D-024). Found: Piper sometimes puts ~1.6 s of silence before a sentence ("Shall we build
  something amazing today?"); the virtual voice trims each sentence and adds a 0.2 s pause. The
  real text-to-speech will need the same.
- 2026-11-26: the head's sound card is now the Waveshare USB TO AUDIO (D-027): the laptop sets its volume, and it's addressed as `CARD=Device`.
- 2026-12-18: weekly review: brought forward from Phase 3: built in the virtual robot after R-208, then on the head's speakers, which are now fitted (D-028).
