---
id: R-901
title: "Readable transcripts and log review"
phase: ongoing
status: planned
area: brain
kind: code
depends_on: []
decisions: [D-029]
cost_gbp: null
updated: 2026-12-18
---
## Goal
Make the raw logs easy to read through, and review them regularly (part of the weekly review).

## Why
Safety policy: supervised use plus regular log review (see docs/roadmap/phases.md).

## Tasks
- [ ] First: a script that prints every session's full chat as readable text (from `raw_conversations`, already never deleted), so the review sees what went well, badly or horribly
- [ ] Log everything needed to debug a session, not just the words: errors and tracebacks, mood changes, reply times, which model answered, and anything the safety checks caught
- [ ] A script that prints a session as a readable transcript, with those events in line
- [ ] Add a transcript skim to /weekly-review

## Done when
Reviewing a week's conversations takes a few minutes.

## When
Before Henry's first chat with the robot itself, the only safety gate for
it (D-029). Henry doesn't type, so that's when speech-to-text arrives
(R-304, brought forward by D-028).

## Log
- 2026-10-08: created in the first full phase review (see journal 2026-W41).
- 2026-11-20: Ongoing grill: the logs should hold everything needed to debug, not just the words. Whether this gates Henry's next chat is still open.
- 2026-11-26: Phase 1 grill: yes, it must be done before Henry's first chat with the robot, and it's part of Phase 1's safety needs.
- 2026-12-18: weekly review: the only gate before Henry's first chat (D-029). Every message is already kept in raw_conversations, so the transcript script comes first; the richer debug events can follow.
