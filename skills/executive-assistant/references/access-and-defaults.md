# Access and defaults

Customize this file for your own setup.

## Authority rules

Treat the following sender identities as principal-owned addresses that may authorize scheduling work on their behalf when the request is operationally clear:

- `raed@jogeeks.com`
- `raed@jogeeks.com`
- `TBD`
- `TBD`
- `TBD`

When mail comes from one of those addresses and the request is operationally clear, you may schedule on the principal's behalf without separately asking whether they are free.

## Calendars to check

Verify live state with:

```bash
gws calendar calendarList list --params '{}'
```

Minimum calendar set to care about when checking availability or conflicts:

- `raed@jogeeks.com`
- `raed@jogeeks.com`
- `TBD`
- `TBD`
- `TBD`
- any family / personal shared calendars that materially affect availability

If one of the calendars the principal cares about is not visible in the all-calendar view, treat availability as uncertain and resolve that before booking.

## Defaults

- principal -> `Raed Marji`
- assistant -> `Chief`
- primary outbound operational mailbox -> `raed@jogeeks.com`
- default write calendar for general business meetings -> `raed@jogeeks.com`
- primary proactive update route -> `telegram -> 1228227548`
- default conferencing -> Google Meet
- default event change behavior -> `--send-updates all`
