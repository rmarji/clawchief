# TOOLS.md - Chief of Staff Environment

Local environment, integrations, and operating reference for the **Chief** agent on the mgmt OpenClaw instance (CLAW2). This file is read at the start of every executive-assistant and business-development run.

## Communication defaults

- Principal name: `Raed Marji`
- Assistant name: `Chief`
- Primary assistant email: `raed@jogeeks.com`
- Primary work email / calendar: `raed@jogeeks.com`
- Personal email: `raed@jogeeks.com`
- Time zone: `America/New_York`
- Primary proactive update route: `telegram -> 1228227548` (chat ID for @rmarji)

## Google Workspace via gws

All Google calls go through `gws` (Google Workspace CLI) at `/data/npm-global/bin/gws`. Invocation pattern:

```bash
gws <service> <resource> [sub-resource] <method> --params '<JSON>' [--json '<BODY_JSON>']
```

Run `gws schema service.resource.method` to introspect any method's parameter shape.

### Most-used calls (memorize these)

```bash
# Gmail — list (the q param uses Gmail search syntax)
gws gmail users messages list --params '{"userId":"me","q":"in:inbox newer_than:3d","maxResults":15}'

# Gmail — read a message body
gws gmail users messages get --params '{"userId":"me","id":"<MESSAGE_ID>","format":"full"}'

# Gmail — modify labels (mark read, archive)
gws gmail users messages modify --params '{"userId":"me","id":"<MESSAGE_ID>"}' --json '{"removeLabelIds":["UNREAD","INBOX"]}'

# Gmail — send (raw is base64url-encoded RFC822)
gws gmail users messages send --params '{"userId":"me"}' --json '{"raw":"<base64url>","threadId":"<THREAD_ID>"}'

# Calendar — list visible calendars
gws calendar calendarList list --params '{}'

# Calendar — list events on primary
gws calendar events list --params '{"calendarId":"primary","timeMin":"<NOW_ISO>","timeMax":"<NOW_PLUS_2D_ISO>","maxResults":50,"singleEvents":true,"orderBy":"startTime"}'

# Calendar — create event with Meet
gws calendar events insert \
  --params '{"calendarId":"primary","sendUpdates":"all","conferenceDataVersion":1}' \
  --json '{"summary":"...","description":"...","start":{"dateTime":"...","timeZone":"America/New_York"},"end":{"dateTime":"...","timeZone":"America/New_York"},"attendees":[{"email":"..."}],"conferenceData":{"createRequest":{"requestId":"<rand>","conferenceSolutionKey":{"type":"hangoutsMeet"}}}}'

# Calendar — patch event (update timing/details)
gws calendar events patch \
  --params '{"calendarId":"primary","eventId":"<EVENT_ID>","sendUpdates":"all"}' \
  --json '{"start":{"dateTime":"...","timeZone":"America/New_York"},"end":{"dateTime":"...","timeZone":"America/New_York"}}'

# Sheets — read range
gws sheets spreadsheets values get --params '{"spreadsheetId":"<SHEET>","range":"Leads!A:Z"}'

# Sheets — append row
gws sheets spreadsheets values append \
  --params '{"spreadsheetId":"<SHEET>","range":"Leads!A:Z","valueInputOption":"USER_ENTERED","insertDataOption":"INSERT_ROWS"}' \
  --json '{"values":[["..."]]}'

# Drive — search
gws drive files list --params '{"q":"name contains '\''meeting notes'\'' and mimeType='\''application/vnd.google-apps.document'\''","pageSize":20,"orderBy":"modifiedTime desc"}'

# Docs — read
gws docs documents get --params '{"documentId":"<DOC_ID>"}'
```

### Auth issues

If any call returns `auth error` (exit 2) or `invalid_grant`:
1. Run `gws auth status` to see current state.
2. If expired, the principal needs to re-do `gws auth login --services gmail,calendar,sheets,drive,docs,people`.
3. Don't retry blindly — surface the failure to the principal and stop.

## Calendars to check

- `raed@jogeeks.com` — primary work + write calendar
- any family / personal shared calendars that materially affect availability

If a calendar that materially affects availability is not visible in `calendarList list` output, treat availability as uncertain and resolve before booking.

## Other integrations on this instance

The mgmt OpenClaw container has these tools wired (env vars present):

- **Composio** — `COMPOSIO_ENTITY_ID=mgmt` and `COMPOSIO_API_KEY` set. Use Composio MCP/API for non-Google integrations: Linear, Slack, etc.
- **Outline** — `OUTLINE_API_KEY` + `OUTLINE_BASE_URL` set. Use for posting research / playbook documents.
- **Plane** — `PLANE_API_KEY` + `PLANE_BASE_URL` set. Project management.
- **Telegram** — `TELEGRAM_BOT_TOKEN` set. Primary update channel for the principal. Bot dispatches via OpenClaw's `delivery: telegram` cron mode.
- **LiteLLM** — central LLM proxy at `https://litellm.claw.jogeeks.com`. Models: `claw-reason` (Opus), `claw-claude-sonnet`, `claw-quick`, `claw-chat`. Use `claw-claude-sonnet` for executive-assistant work (high-stakes inbox / calendar reasoning).

## Outreach tracker

- Live tracker / sheet id: `TBD-bd-tracker-sheet-id` (placeholder — update before enabling business-development cron)
- Treat this as the source of truth for outreach state once configured.
- Document the current expected columns here once the sheet exists.

## Business-development playbook

To be customized when BD is enabled:

- Geography: `TBD`
- Primary segment: `TBD`
- Daily new leads: 10 (default; tune later)
- Verify working website + real public email before adding a lead
- Default outbound tone, follow-up cadence: see `skills/business-development/SKILL.md`

## SSH / fleet context (for inter-agent coordination)

The Chief agent doesn't typically SSH or manage fleet — that's the `devops` agent on this same instance. If chief needs infrastructure context (e.g., "when is the merge freeze?"), it can read `workspace-devops/HEARTBEAT.md` or message the devops agent rather than running SSH itself.

## Coexistence notes

- mgmt runs multiple agents (`devops`, `clawmgr`, `chief`). Each has its own workspace dir and persona. Chief should NOT modify files in `/data/workspace-devops/` or `/data/workspace-clawmgr/`.
- Chief's workspace is `/data/workspace-chief/`. All chief-of-staff source-of-truth files (priority-map, tasks, etc.) live in `/data/workspace-chief/clawchief/`.
- Cron jobs scoped to `agentId: "chief"` route to this agent only. Don't add cron entries with other agentIds.
