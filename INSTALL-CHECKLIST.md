# Install Checklist

The install is good only if every item below passes.

## GWS (Google Workspace CLI)

- [ ] `gws auth status` shows the correct authenticated account
- [ ] `gws gmail users getProfile --params '{"userId":"me"}'` returns the principal's profile
- [ ] `gws calendar calendarList list --params '{}'` returns the visible calendars
- [ ] `gws sheets spreadsheets get --params '{"spreadsheetId":"..."}'` works on the BD tracker
- [ ] `gws docs documents get --params '{"documentId":"..."}'` works if meeting-notes ingestion is enabled

## Skills

- [ ] `executive-assistant` is installed in `~/.openclaw/skills/`
- [ ] `business-development` is installed in `~/.openclaw/skills/`
- [ ] `daily-task-manager` is installed in `~/.openclaw/skills/`
- [ ] `daily-task-prep` is installed in `~/.openclaw/skills/`

## Workspace

- [ ] `clawchief/priority-map.md` is installed
- [ ] `clawchief/auto-resolver.md` is installed
- [ ] `clawchief/meeting-notes.md` is installed
- [ ] `clawchief/tasks.md` is installed
- [ ] `clawchief/tasks-completed.md` is installed
- [ ] `workspace/HEARTBEAT.md` is installed
- [ ] `workspace/TOOLS.md` is installed
- [ ] `workspace/memory/meeting-notes-state.json` is installed
- [ ] private workspace files have been authored if your setup depends on them
- [ ] all placeholders are replaced

## Behavior

- [ ] heartbeat reads the source-of-truth files instead of duplicating workflow logic
- [ ] proactive updates route to the intended channel + target
- [ ] inbox sweeps use *message-level* Gmail search
- [ ] scheduling checks all relevant calendars before booking
- [ ] the task system uses `clawchief/tasks.md` as the live source of truth
- [ ] prior-day completed tasks archive into `clawchief/tasks-completed.md`
- [ ] meeting notes are treated as a live signal source if enabled
- [ ] business-development work treats the outreach sheet as the live source of truth
- [ ] daily task prep promotes due-today items into `## Today`

## Cron

- [ ] executive assistant sweep exists
- [ ] daily task prep exists
- [ ] daily business-development sourcing exists
- [ ] optional nightly backup is configured only if desired
- [ ] optional self-update is enabled only if explicitly desired

If any box is unchecked, the install is not done.
