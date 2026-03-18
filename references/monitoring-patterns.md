# Bugsnag Monitoring Patterns

## Pattern 1: Poll for new errors since last check

Store a timestamp after each run, query errors since that timestamp next run.

```bash
#!/usr/bin/env bash
# bugsnag-monitor.sh
# Checks for new production errors since last run

STATE_FILE="${HOME}/.bugsnag-monitor-last-run"
PROJECT_ID="${BUGSNAG_PROJECT_ID}"
TOKEN="${BUGSNAG_AUTH_TOKEN}"
BASE="https://api.bugsnag.com"
HEADERS=(-H "Authorization: token $TOKEN" -H "X-Version: 2")

# Get last run time (default: 1 hour ago)
if [[ -f "$STATE_FILE" ]]; then
  SINCE=$(cat "$STATE_FILE")
else
  SINCE=$(date -u -v-1H +"%Y-%m-%dT%H:%M:%SZ")  # macOS
fi

NOW=$(date -u +"%Y-%m-%dT%H:%M:%SZ")

ERRORS=$(curl -s "${HEADERS[@]}" \
  "${BASE}/projects/${PROJECT_ID}/errors?\
filters[app.release_stage][][type]=eq&filters[app.release_stage][][value]=production&\
filters[event.since][][type]=eq&filters[event.since][][value]=${SINCE}&\
filters[error.status][][type]=eq&filters[error.status][][value]=open&\
sort=last_seen&direction=desc&per_page=50")

COUNT=$(echo "$ERRORS" | jq 'length')

if [[ "$COUNT" -gt 0 ]]; then
  echo "⚠️ $COUNT new/updated Bugsnag errors since $SINCE"
  echo "$ERRORS" | jq -r '.[] | "  - \(.exceptions[0].message // "unknown") (last seen: \(.last_seen), events: \(.events))"'
else
  echo "✅ No new errors since $SINCE"
fi

# Save current time for next run
echo "$NOW" > "$STATE_FILE"
```

## Pattern 2: Filter by specific error class (e.g., EmbeddedFinancing)

```bash
curl -s -H "Authorization: token $BUGSNAG_AUTH_TOKEN" -H "X-Version: 2" \
  "https://api.bugsnag.com/projects/${PROJECT_ID}/errors?\
filters[app.release_stage][][type]=eq&filters[app.release_stage][][value]=production&\
filters[error.message][][type]=eq&filters[error.message][][value]=EmbeddedFinancing&\
filters[error.status][][type]=eq&filters[error.status][][value]=open" \
  | jq '.[] | {message: .exceptions[0].message, last_seen, events_count: .events, error_id: .id}'
```

## Pattern 3: Alert threshold (error count > N in last hour)

```bash
SINCE=$(date -u -v-1H +"%Y-%m-%dT%H:%M:%SZ")
COUNT=$(curl -s -H "Authorization: token $BUGSNAG_AUTH_TOKEN" -H "X-Version: 2" \
  "https://api.bugsnag.com/projects/${PROJECT_ID}/errors?\
filters[app.release_stage][][type]=eq&filters[app.release_stage][][value]=production&\
filters[event.since][][type]=eq&filters[event.since][][value]=${SINCE}" | jq 'length')

THRESHOLD=5
if [[ "$COUNT" -gt "$THRESHOLD" ]]; then
  echo "🚨 ALERT: $COUNT errors in the last hour (threshold: $THRESHOLD)"
fi
```

## Pattern 4: DoorLoop EmbeddedFinancing / Flow-of-Funds monitoring

Specific error messages to watch after DLD-24130 logger migration:

```bash
KEYWORDS=(
  "EmbeddedFinancingBalanceProcess"
  "Flow of funds tracking failed"
  "Error confirming connected to financial"
  "Error getting feature flag for banking"
  "createStripeWebhook"
)

for KW in "${KEYWORDS[@]}"; do
  COUNT=$(curl -s -H "Authorization: token $BUGSNAG_AUTH_TOKEN" -H "X-Version: 2" \
    "https://api.bugsnag.com/projects/${PROJECT_ID}/errors?\
filters[app.release_stage][][type]=eq&filters[app.release_stage][][value]=production&\
filters[error.message][][type]=eq&filters[error.message][][value]=${KW}&\
filters[error.status][][type]=eq&filters[error.status][][value]=open" | jq 'length')
  
  if [[ "$COUNT" -gt 0 ]]; then
    echo "⚠️ Found $COUNT open errors matching: '$KW'"
  fi
done
```

## OpenClaw Cron Integration

To set this up as an OpenClaw cron job, add to your OpenClaw config:

```yaml
cron:
  - name: bugsnag-monitor
    schedule: "*/30 * * * *"   # every 30 min
    command: bash /path/to/bugsnag-monitor.sh
    notify: slack  # or telegram, signal, etc.
```

Or use the OpenClaw heartbeat approach — add the check to `HEARTBEAT.md`.
