---
id: D-028
title: The whole Qbot is built working in the virtual robot first, then on the real head
status: accepted
date: 2026-12-18
area: virtual_robot
---
## Context
By December the eyes, mouth and speakers are all in the head and each works
on its own, the router's code exists, and Henry is eager to talk to Qbot.
Dan's priority is the whole Qbot working together on the laptop: the brain,
its mood on the eyes, the mouth moving, spoken replies in Henry's chosen
voice, and Henry talking to it.

The router's last task (R-207) is a demo in the virtual robot, which waits
on R-209's unbuilt part: the virtual robot as its own process, with a
`VirtualTransport` the brain can send organ bytes to. Skipping that and
wiring everything straight onto the real Picos would have been quicker.

## Decision
- **The virtual robot comes first.** Dan doesn't want to develop on the
  robot itself, so a fully working virtual robot is needed for development,
  not just per-organ benches. R-209 (window process, `VirtualTransport`,
  `QBOT_<ORGAN>_PORT=virtual`, `python main.py` against it) is the first
  code job after R-106.
- **Then the real head.** The same chain is run on the real Picos and the
  head's speakers once it works virtually.
- Order: R-106 → R-209 → R-207 (demo) → R-208 (mood to the router) →
  R-307 (voice, plus mouth sync, R-210) → R-901 (transcripts, D-029) →
  R-304 (speech-to-text through the machine's own mic) → the real head.
  This brings R-307 and R-304 forward from Phase 3.

## Alternatives considered
- **Integrate straight onto the real Picos** and leave the virtual process
  for later. It would be quicker to a working head, but every change after
  that would need the robot at hand.
- **Treat the per-organ benches as enough** for D-012. They test one organ
  at a time, not the brain driving them.

## Consequences
- R-207 stays blocked on R-209; R-209 becomes the critical path.
- R-307 and R-304 are worked on before the rest of Phase 3 (crown, direction).
- Phase 3's done still needs the crown; until then the laptop's own mic stands in.
