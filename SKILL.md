---
name: pikarama
description: "Use when operating Pikarama from an agent or terminal: install and authenticate the official CLI, inspect groups/events/karma/schedules, create groups/events/polls, submit picks, vote, and automate safe JSON workflows for karma-weighted group decisions."
version: 1.0.0
author: Pikarama
license: MIT
metadata:
  hermes:
    tags: [pikarama, cli, voting, groups, polls, karma, schedules]
    related_skills: []
---

# Pikarama CLI Skill

## Overview

Pikarama is a karma-weighted group decision app for families, work teams, clubs, and other groups that care about fair repeated choices. The official CLI (`pikarama`) talks to `https://www.pikarama.com/api/v1` and manages groups, events, polls, submissions, votes, karma, and recurring schedules.

This skill is the agent wrapper around the CLI. Prefer the CLI for normal work: it handles token storage, request shape, interactive prompts, and machine-readable output. Do not call the REST API directly unless the CLI lacks the operation you need.

## When to Use

Use this skill when you need to:

- authenticate a terminal/agent against Pikarama;
- inspect the current Pikarama account, groups, events, submissions, or karma;
- create or join groups;
- create events or quick polls, including short descriptions for the event and poll options;
- submit picks with optional descriptions and vote in active events;
- advance events through phases;
- manage recurring schedules for Plus/Pro groups;
- script Pikarama workflows using JSON output.

Do not use this skill for unrelated voting apps, photo sharing, social posting, or direct database/admin work. Pikarama is a fair group-decision product, not a photo-sharing product.

## Install and Verify the Runtime CLI

Installing this skill gives an agent the workflow documentation. It does **not** install the `pikarama` binary. Install or verify the runtime CLI first:

```bash
command -v pikarama || npm install -g @pikarama/cli
pikarama --version
pikarama --help
```

If global npm installs are not appropriate in the current environment, use `npx` for one-off reads:

```bash
npx --yes @pikarama/cli@latest --help
```

The CLI requires Node.js 18 or newer:

```bash
node --version
npm --version
```

## Authentication

Create an API token in Pikarama web settings:

- App: `https://www.pikarama.com`
- Token settings: `https://www.pikarama.com/settings`
- API base: `https://www.pikarama.com/api/v1`
- OpenAPI docs: `https://www.pikarama.com/api-docs`

Then store it locally:

```bash
pikarama login
pikarama me --json
```

The token is stored in `~/.pikarama/config.json` with file mode `0600`. Never commit this file, paste token values into chat, or put real tokens in docs, PR bodies, screenshots, memories, or logs.

To remove the local token:

```bash
pikarama logout
```

## Output Modes

Most commands support these output flags:

- default: human-friendly tables, prompts, and status messages;
- `--json` / `-j`: raw JSON for scripts and agents;
- `--quiet` / `-q`: minimal output, usually IDs only.

For autonomous agents, prefer `--json` for reads and creates so you can parse IDs reliably. Use interactive mode only when a human is present or when you genuinely need guided selection.

Useful patterns:

```bash
pikarama me --json
pikarama groups --json
pikarama events --status submitting --json
pikarama events show <event-id> --json
pikarama karma <group-id> --json
```

## Command Reference

### Account

```bash
pikarama login
pikarama me --json
pikarama logout
```

`pikarama me --json` is the safest account check before making changes. It returns the current user plus basic counts for groups, API tokens, and webhooks.

### Groups

```bash
pikarama groups --json
pikarama groups show <group-id> --json
pikarama groups create "Friday Night Crew" --json
pikarama groups join <invite-code> --json
```

Group creation and joining are writes. Confirm the intended group name or invite code when the user has not supplied it.

### Events

```bash
pikarama events --json
pikarama events --status submitting --json
pikarama events --status voting --json
pikarama events --status completed --json
pikarama events show <event-id> --json
pikarama events create <topic-id> "Friday Movie Night" \
  --description "Pick a movie everyone can actually watch tonight" \
  --json
pikarama events submit <event-id> "The Grand Budapest Hotel" \
  --description "Fast, funny, and under two hours" \
  --json
pikarama events vote <event-id> <submission-id> --json
pikarama events advance <event-id> --json
```

Event phases matter:

- `submitting`: members can submit picks;
- `voting`: members vote on submitted picks;
- `completed`: winner/result phase.

Use `events show` before submitting, voting, or advancing if you did not just create or list the event. That prevents acting on the wrong event or stale status.

Use `--description` on event creation when the event title needs context, constraints, or selection criteria. Use `--description` on submissions when the pick title alone is too terse. Keep descriptions short and user-facing; do not stuff agent notes, private reasoning, or metadata into them.

### Quick Polls

```bash
pikarama poll <topic-id> "Where should we eat?" \
  --description "Somewhere close enough for lunch break" \
  --option "Pizza" \
  --option-description "Fast, cheap, easy for the kids" \
  --option "Sushi" \
  --option-description "Better food, slightly longer walk" \
  --json
```

Polls require at least two `--option` values. The CLI creates a poll-shaped event through the Pikarama API. Repeat `--option-description` in the same order as `--option`; omit or pass an empty description for options that do not need extra context.

### Karma

```bash
pikarama karma --json
pikarama karma <group-id> --json
```

Karma output helps explain why repeated decisions become fairer over time. Use it for inspection and reporting, not for manually overriding scores.

### Recurring Schedules

Recurring schedules require a Plus or Pro plan.

```bash
pikarama schedules list <group-id> --json
pikarama schedules create <group-id> \
  --topic <topic-id> \
  --name "Friday Lunch" \
  --rrule "FREQ=WEEKLY;BYDAY=FR;BYHOUR=10;BYMINUTE=0;BYSECOND=0" \
  --timezone Europe/Prague \
  --submission 60 \
  --voting 30 \
  --json
pikarama schedules delete <group-id> <schedule-id>
```

RRULE expressions must include a single `BYHOUR` and `BYMINUTE`. Add `--dtstart <isoDate>` when the schedule needs an explicit first-occurrence seed. The schedule create command also accepts the alias `pikarama schedule create ...`.

## Agent Workflows

### Safe read-only inventory

Use this when you need to understand the account without changing anything:

```bash
pikarama me --json
pikarama groups --json
pikarama events --json
pikarama karma --json
```

If a group ID is known, narrow follow-up reads:

```bash
pikarama groups show <group-id> --json
pikarama karma <group-id> --json
pikarama schedules list <group-id> --json
```

### Create a poll from a user request

1. Identify the target topic ID. If the user gave only a group name, list groups and inspect the group details first.
2. Confirm the exact question and options if any are missing or ambiguous.
3. Add concise event/poll/option descriptions when they help humans choose; skip them when they only repeat the title.
4. Create the poll with JSON output.
5. Report the poll ID and any returned link.

```bash
pikarama groups --json
pikarama groups show <group-id> --json
pikarama poll <topic-id> "Question?" \
  --description "Decision context" \
  --option "A" \
  --option-description "Why A might be good" \
  --option "B" \
  --option-description "Why B might be good" \
  --json
```

### Submit and vote safely

1. Read the event with `pikarama events show <event-id> --json`.
2. Confirm status is compatible with the action.
3. Submit or vote with explicit IDs, not names guessed from tables.
4. For submissions, include `--description` only when it adds user-facing context beyond the title.
5. Read the event again if the user wants confirmation.

```bash
pikarama events show <event-id> --json
pikarama events submit <event-id> "Pick title" --description "Why this pick fits" --json
pikarama events show <event-id> --json

pikarama events show <event-id> --json
pikarama events vote <event-id> <submission-id> --json
pikarama events show <event-id> --json
```

### Advance an event

Advancing an event changes state for everyone in the group. Do it only when the user clearly asked for it or when it is part of an explicitly approved workflow.

```bash
pikarama events show <event-id> --json
pikarama events advance <event-id> --json
pikarama events show <event-id> --json
```

## Safety Rules

- Reads are safe: `me`, `groups`, `events`, `events show`, `karma`, `schedules list`.
- Writes need clear intent: `groups create`, `groups join`, `events create`, `poll`, `events submit`, `events vote`, `events advance`, `schedules create`, `schedules delete`.
- Never invent group IDs, topic IDs, event IDs, submission IDs, or invite codes. Fetch them or ask.
- Never expose API tokens. Treat `~/.pikarama/config.json` as secret material.
- Prefer `--json` for agent automation and parse the response instead of scraping tables.
- Treat event, submission, and option descriptions as public group-facing copy. Do not put private notes, IDs, API traces, or implementation metadata there.
- Before votes, submissions, schedule deletes, or event advancement, inspect the target resource at HEAD/current API state.
- If the API returns `upgradeRequired` or `limitReached` for schedules, report it plainly. Do not work around plan limits.
- Do not frame Pikarama as photo sharing. It is karma-weighted group decision-making.

## Troubleshooting

### `pikarama: command not found`

Install the runtime CLI:

```bash
npm install -g @pikarama/cli
```

Or run a one-off command:

```bash
npx --yes @pikarama/cli@latest --help
```

### `You must log in first`

Run:

```bash
pikarama login
pikarama me --json
```

If running under automation, make sure the command executes as the same OS user that owns `~/.pikarama/config.json`.

### Token rejected or wrong account

Check the token in Pikarama settings and verify the account:

```bash
pikarama logout
pikarama login
pikarama me --json
```

### Missing IDs

Use JSON reads and inspect the returned structure:

```bash
pikarama groups --json
pikarama groups show <group-id> --json
pikarama events --json
pikarama events show <event-id> --json
```

### Schedule command says upgrade required

Recurring schedules are paid-plan functionality. Report the returned message and upgrade URL if present.

## Verification Checklist

- [ ] `node --version` is 18 or newer.
- [ ] `pikarama --version` or `npx --yes @pikarama/cli@latest --help` works.
- [ ] `pikarama me --json` confirms the intended account before writes.
- [ ] Reads use `--json` when an agent needs to parse IDs.
- [ ] Writes use explicit IDs and user-provided names/options.
- [ ] Descriptions, when used, are concise and safe for all group members to read.
- [ ] Event state is checked before submit, vote, or advance.
- [ ] Schedules are treated as Plus/Pro-only and not bypassed.
- [ ] No API tokens or `~/.pikarama/config.json` contents are logged or committed.
