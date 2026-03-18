# bugsnag-skill

An [OpenClaw](https://openclaw.ai) skill for querying and monitoring Bugsnag errors via the Data Access API.

## Features
- Query production errors with filters (status, release stage, time range, message)
- Monitor specific error patterns (e.g., EmbeddedFinancing flow)
- Polling patterns for cron/heartbeat workflows
- Alert on error thresholds

## Install

```bash
npx clawhub@latest install bugsnag-skill
```

Or install locally from the `.skill` file.

## Setup

Generate a Personal Auth Token in Bugsnag: **My account → Personal auth tokens**

```bash
export BUGSNAG_AUTH_TOKEN="your_token"
export BUGSNAG_PROJECT_ID="your_project_id"
```

## Usage

Just ask your agent:
- "Check Bugsnag for new production errors"
- "Any EmbeddedFinancing errors in the last hour?"
- "Monitor Bugsnag for flow-of-funds errors"

## Contents

- `bugsnag/SKILL.md` — main skill file
- `bugsnag/references/monitoring-patterns.md` — cron/polling patterns
- `dist/bugsnag.skill` — packaged skill file
