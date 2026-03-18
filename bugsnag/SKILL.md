---
name: bugsnag
description: Query Bugsnag errors and events via the Bugsnag Data Access API. Use when searching for production errors, filtering by release stage or time range, checking error trends, monitoring specific error types, or building Bugsnag-based alerting/cron workflows. Triggers on phrases like "check bugsnag", "search bugsnag errors", "any new errors in production", "bugsnag alert", "monitor bugsnag".
---

# Bugsnag Skill

Query and monitor Bugsnag errors using the Data Access API v2.

## Setup

Requires a Bugsnag Personal Auth Token. Generate one at:
**Bugsnag Dashboard → My account → Personal auth tokens**

Store it as env var:
```bash
export BUGSNAG_AUTH_TOKEN="your_token_here"
```

Or pass it directly. You also need your **Organization slug** and **Project ID**.

## Quick Reference

Base URL: `https://api.bugsnag.com`
Auth header: `Authorization: token $BUGSNAG_AUTH_TOKEN`
Version header: `X-Version: 2`

### Find your org and projects
```bash
# List organizations
curl -s -H "Authorization: token $BUGSNAG_AUTH_TOKEN" -H "X-Version: 2" \
  https://api.bugsnag.com/user/organizations | jq '.[].slug'

# List projects in org
curl -s -H "Authorization: token $BUGSNAG_AUTH_TOKEN" -H "X-Version: 2" \
  https://api.bugsnag.com/organizations/{org_slug}/projects | jq '.[] | {id, name, slug}'
```

### List errors — production, unresolved
```bash
curl -s -H "Authorization: token $BUGSNAG_AUTH_TOKEN" -H "X-Version: 2" \
  "https://api.bugsnag.com/projects/{project_id}/errors?\
filters[app.release_stage][][type]=eq&filters[app.release_stage][][value]=production&\
filters[error.status][][type]=eq&filters[error.status][][value]=open&\
sort=last_seen&direction=desc&per_page=20" | jq '.[] | {id, message: .exceptions[0].message, last_seen, events_count: .events}'
```

### Filter by time (last N hours)
Use `filters[event.since]` with ISO 8601 timestamp:
```bash
SINCE=$(date -u -v-24H +"%Y-%m-%dT%H:%M:%SZ")  # macOS
# SINCE=$(date -u -d '24 hours ago' +"%Y-%m-%dT%H:%M:%SZ")  # Linux

curl -s -H "Authorization: token $BUGSNAG_AUTH_TOKEN" -H "X-Version: 2" \
  "https://api.bugsnag.com/projects/{project_id}/errors?\
filters[app.release_stage][][type]=eq&filters[app.release_stage][][value]=production&\
filters[event.since][][type]=eq&filters[event.since][][value]=${SINCE}" \
  | jq 'length'
```

### Filter by error message substring
```bash
curl -s -H "Authorization: token $BUGSNAG_AUTH_TOKEN" -H "X-Version: 2" \
  "https://api.bugsnag.com/projects/{project_id}/errors?\
filters[error.message][][type]=eq&filters[error.message][][value]=EmbeddedFinancing" \
  | jq '.[] | {message: .exceptions[0].message, last_seen, events_count: .events}'
```

### Get events for a specific error
```bash
curl -s -H "Authorization: token $BUGSNAG_AUTH_TOKEN" -H "X-Version: 2" \
  "https://api.bugsnag.com/errors/{error_id}/events?per_page=10" \
  | jq '.[] | {received_at, app: .app, user: .user, metaData: .metaData}'
```

## Useful Filters

| Field | Example value | Notes |
|---|---|---|
| `app.release_stage` | `production`, `staging` | |
| `error.status` | `open`, `fixed`, `ignored` | |
| `error.assigned_to` | user account ID | |
| `event.since` | ISO 8601 datetime | Lower bound |
| `event.before` | ISO 8601 datetime | Upper bound |
| `error.message` | substring | Case-sensitive |
| `user.email` | email address | |

Filter format: `filters[field][][type]=eq&filters[field][][value]=VALUE`

## Pagination

Responses include `Link` headers for pagination. Use `per_page` (max 100) and `offset` params.

## Rate Limits

Check `X-RateLimit-Remaining` header. On 429, respect `Retry-After`.

## For Cron/Monitoring Workflows

See `references/monitoring-patterns.md` for:
- Polling for new errors since last check
- Alerting on error count thresholds
- Filtering by specific error classes (e.g., EmbeddedFinancing)
