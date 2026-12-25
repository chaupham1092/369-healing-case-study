# 369 Healing Frequency Sounds — Case Study

Small, polished iOS wellness app: frequency-sound sessions with a weekly schedule synced to OS notifications.

[App Store](https://apps.apple.com/app/369-healing-frequency-sounds/id6814667581)

## Problem

Wellness listeners want structured daily sessions without friction: pick a schedule once, get reminded at the right time, press play.

## Architecture

```mermaid
flowchart LR
  U[Weekly schedule] --> A[Expo app]
  A --> N[OS notifications sync]
  A --> AU[expo-audio sessions with caps]
```

A typed weekly-schedule model is the single source of truth; OS notifications are regenerated from it so reminders never drift from the plan.

## Key engineering decisions

- **Schedule as data:** typed model drives both UI and notification scheduling.
- **Permission sequencing:** App Tracking Transparency and notification prompts ordered so neither blocks the other — a common iOS rejection/UX trap.
- **Session caps:** audio sessions enforce healthy listening limits.

## Stack

Expo · React Native · TypeScript · expo-audio · local notifications

## What I'd do next

Android release, more sound libraries, and sleep-timer polish.

---
*Case study only: this repository contains documentation, not source code. The product code is private (commercial app). Architecture is described at a high level; a code walkthrough is available in interviews.*
