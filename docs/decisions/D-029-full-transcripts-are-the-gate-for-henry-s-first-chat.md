---
id: D-029
title: A readable transcript of every session is the only safety gate before Henry's first chat
status: accepted
date: 2026-12-18
area: brain
---
## Context
Phase 1's safety needs said two things had to be done before Henry's first
chat with the robot itself: checking what goes back into memory (R-109) and
readable logs for the weekly review (R-901). Henry is eager to talk to
Qbot, and use is supervised.

## Decision
- **Before Henry's first chat:** every session's full chat is recorded and
  can be read as text, so the weekly review can see what's going well, badly
  or horribly (R-901). The words are already saved in full
  (`raw_conversations` in `storage/robot.db`, never deleted), so this needs
  a script that prints a session as a transcript.
- **R-109 stays planned** but is no longer a gate for the first chat.
  It's still part of Phase 1's done.

## Alternatives considered
- **Keep both gates** (R-109 and R-901). Safer for memory, but it holds up
  Henry's first chats for a check whose need isn't shown yet. The
  transcripts will show if bad things are being remembered.
- **No gate, read the database by hand.** Too slow to do weekly.

## Consequences
- phases.md: Phase 1's safety needs reworded.
- R-901's first task is the transcript script; the richer debug events
  (errors, mood changes, reply times) can follow.
