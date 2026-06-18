---
name: telegram-bot-analytics
description: Design analytics for Telegram bots, including event taxonomy, funnels, retention, attribution, UTM/referral tracking, cohort analysis, admin dashboards, campaign metrics, support metrics, payment metrics, and privacy-aware logging.
---

# Telegram Bot Analytics

## Purpose

Use this skill to make bot performance measurable without over-collecting user data.

## Event Taxonomy

Track:

- Start source/deep link/referral.
- Onboarding completed.
- Button clicked.
- Funnel step completed.
- Lead submitted.
- Payment initiated/completed/failed.
- Support ticket opened/closed.
- Mini App opened.
- Content clicked.
- User unsubscribed or blocked bot.

## Output

Use:

`metric | event | properties | source | dashboard | decision it supports`

For funnels:

`stage | event | conversion | drop-off hypothesis | experiment`

## Rules

- Do not store full message text unless necessary and consented.
- Hash or minimize personal identifiers when possible.
- Keep attribution parameters controlled and sanitized.
- Route database design to `$telegram-bot-database-state`.
