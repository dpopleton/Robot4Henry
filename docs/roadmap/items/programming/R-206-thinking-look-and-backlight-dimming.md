---
id: R-206
title: "Thinking look"
phase: 2
status: idea
area: organs/eyes
kind: code
depends_on: [R-207]
decisions: []
cost_gbp: null
updated: 2026-12-18
---
## Goal
A "thinking" look while the LLM is working. (Backlight dimming was dropped 2026-12-18.)

## Why
chat() takes seconds — the eyes should show Qbot is thinking rather than freeze. The firmware already drives a PWM backlight on GP16 (moved from GP22, now the left eye CS), but the eyes are being wired without a backlight wire (BLK unconnected, so always full brightness). Dimming needs that wire added.

## Tasks
- [ ] Design the thinking look (glance up-and-aside? animated?)
- [x] ~~Wire BLK to GP16 and a backlight level per expression~~: dimming dropped 2026-12-18
- [ ] Activity 'thinking' sent by the router

## Done when
The eyes visibly think during a reply.

## Log
- 2026-10-08: created in the first full phase review (see journal 2026-W41).
- 2026-10-28: eyes wired without the backlight wire (anatomy/eyes/build.md), so dimming now needs BLK wired first.
- 2026-11-16: backlight PWM moved GP22 → GP16; left eye CS now uses GP22 (space when soldering).
- 2026-12-18: Phase 2 grill: backlight dimming dropped (it needed the BLK wire, which the eyes don't have). The thinking look is kept as an idea; it may be added later.
