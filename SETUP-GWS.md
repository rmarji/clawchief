# GWS Setup

This pack uses [Google Workspace CLI](https://github.com/googleworkspace/cli) (`gws`) for all Gmail / Calendar / Sheets / Drive / Docs / People access. On the mgmt OpenClaw instance the binary is already at `/data/npm-global/bin/gws`.

## 1. Verify the binary

Inside the mgmt container:

```bash
which gws
gws --help
gws schema gmail.users.messages.list
```

If the binary isn't there, install it: `npm i -g @googleworkspace/cli`.

## 2. Authenticate

`gws` stores credentials in `$GOOGLE_WORKSPACE_CLI_CONFIG_DIR` (or `~/.config/gws`) using a keyring backend.

```bash
gws auth login --services gmail,calendar,sheets,drive,docs,people
```

That prints a URL — open it in a browser, complete the OAuth consent for the assistant Google account, and paste the returned code back. Note that the host running `gws` is headless; you can do the browser flow on your laptop and then move credentials by setting `GOOGLE_WORKSPACE_CLI_KEYRING_BACKEND=file` and `GOOGLE_WORKSPACE_CLI_CONFIG_DIR=/some/path` so the credentials live on disk and can be `scp`'d.

To use a pre-obtained access token instead (short-lived, no browser):

```bash
export GOOGLE_WORKSPACE_CLI_TOKEN='ya29...'
```

To use a long-lived OAuth client + refresh token via env (one-time setup with `gcloud`):

```bash
gws auth setup --project YOUR_GCP_PROJECT --login
```

## 3. Confirm scopes

```bash
gws auth status
```

The output should list all 6 services (gmail, calendar, sheets, drive, docs, people). If a scope is missing, re-run `gws auth login --services <missing>` to add it.

## 4. Smoke tests

```bash
# Profile (also confirms auth works)
gws gmail users getProfile --params '{"userId":"me"}'

# Inbox search
gws gmail users messages list --params '{"userId":"me","q":"in:inbox newer_than:7d","maxResults":5}'

# Visible calendars
gws calendar calendarList list --params '{}'

# Next 2 days of events on the primary calendar
gws calendar events list --params '{"calendarId":"primary","timeMin":"<NOW_ISO>","timeMax":"<NOW_PLUS_2D_ISO>","maxResults":20,"singleEvents":true,"orderBy":"startTime"}'

# BD tracker sheet metadata (only after the BD sheet ID is filled in workspace/TOOLS.md)
gws sheets spreadsheets get --params '{"spreadsheetId":"TBD-bd-tracker-sheet-id"}'
```

If any of these return an `auth error` (exit code 2) or `invalid_grant`, re-run `gws auth login` — the refresh token has likely expired.

## 5. Notes for the chief-of-staff agent

- The agent invokes `gws` via shell from inside the OpenClaw container — no API keys needed in the agent prompt.
- All services are accessed as the authenticated user. There's no per-call `-a EMAIL` like `gog` had — `userId:"me"` resolves to the logged-in identity.
- For multi-account access (e.g., reading personal calendar in addition to work), authenticate as a delegated account with the right scopes, OR run a second `gws` config dir per identity and switch via `GOOGLE_WORKSPACE_CLI_CONFIG_DIR`.
- Use `gws schema service.resource.method` whenever you're unsure of param shape — it returns the canonical Google Discovery doc for that method.
