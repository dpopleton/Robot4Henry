---
week: 2026-W52
written: 2026-12-18
---
# Suggestions for next week (2026-W52)

This is a menu to pick from, not a plan. What actually happened goes in the
journal. It's Christmas, and no hours were given, so it's kept short.
Nothing is planned to buy.

The priority is the whole Qbot working together: in the virtual robot
first, then on the real head (D-028). The path is R-106 → R-209 → R-207 →
R-208 → R-307 → R-901 → R-304.

## If you only do one thing
**Build the prompt from the personality sheet**
([R-106](roadmap/items/planning/R-106-qbot-s-personality-sheet.md)).
It's been the next code job since November, it's small, and it means
Henry's first chat is with the real Qbot character:
- `_personality()` built from `brain/personality.md`.
- A scenario test that Qbot calls Henry "Popplas" and remembers he
  crash-landed from the sun.

## Code
- **Virtual robot as its own process**
  ([R-209](roadmap/items/in_progress/R-209-virtual-robot.md)): the window
  process and a `VirtualTransport`, so `QBOT_EYES_PORT=virtual` works. It
  unblocks the router demo (R-207) and everything after it.
- **Transcript script**
  ([R-901](roadmap/items/programming/R-901-readable-transcripts-and-log-review.md)):
  if you want something small. It prints a session from
  `raw_conversations` as text, and it's the one gate before Henry talks to
  Qbot (D-029).

## Physical
- **Crown, wake button and antenna mount**
  ([R-302](roadmap/items/physical/R-302-crown-design-and-print.md)): carry
  on with the CAD. The top plate (R-212) waits on all three.
- **Hub mount**
  ([R-213](roadmap/items/physical/R-213-head-power-and-usb-hub.md)): a
  bolted mount along the right-hand side. It's a quick print, and it
  tidies the head ready for the real-head test.

## With Henry
- **Photograph his crown picture** into `anatomy/crown/images/`
  ([R-302](roadmap/items/physical/R-302-crown-design-and-print.md)), and
  show him the half-done CAD next to it.
- **Let him hear the head speak:** play one of Qbot's lines in his chosen
  voice through the fitted speakers. It's a taste of what's coming while
  the software catches up.
