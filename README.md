# openclaw-fastmail-tools

Small Python CLI tools to use **Fastmail** with OpenClaw (IMAP / SMTP / CalDAV).

These are designed for local automation:

- check unread mail (IMAP)
- send mail (SMTP)
- list events for a day (CalDAV)
- create and delete CalDAV events

## What’s included

Scripts live in `./bin/`:

- `fastmail_imap_check` — list unread emails in INBOX
- `fastmail_smtp_send` — send an email
- `fastmail_caldav_list_events` — list events for a date from a named calendar (JSON output supported)
- `fastmail_caldav_event_create` — create an event (simple PUT of an ICS)
- `fastmail_caldav_event_delete` — delete an event by URL

## Setup

### 1) Create a Fastmail app password

In Fastmail settings, create an **app password** with permissions for mail/calendar.

### 2) Create credentials file (local)

These scripts read credentials from:

- `~/.config/fastmail/credentials.json`

Create it from the template:

```bash
mkdir -p ~/.config/fastmail
cp examples/credentials.template.json ~/.config/fastmail/credentials.json
$EDITOR ~/.config/fastmail/credentials.json
chmod 600 ~/.config/fastmail/credentials.json
```

⚠️ Do **not** commit your real credentials.

## Requirements

- Python 3.10+ (standard library only)

No external dependencies.

## Usage

### IMAP: list unread

```bash
./bin/fastmail_imap_check --limit 20 --json
```

### SMTP: send mail

```bash
./bin/fastmail_smtp_send \
  --to someone@example.com \
  --subject "Hello" \
  --body "Test from OpenClaw"
```

### CalDAV: list events for a day

```bash
./bin/fastmail_caldav_list_events --calendar "Work" --date 2026-02-03 --tz Europe/London --json
```

### CalDAV: create event

```bash
./bin/fastmail_caldav_event_create \
  --start "2026-02-03T10:00+00:00" \
  --end   "2026-02-03T10:30+00:00" \
  --summary "Test meeting" \
  --json
```

### CalDAV: delete event

```bash
./bin/fastmail_caldav_event_delete --url "https://caldav.fastmail.com/dav/.../<UID>.ics" --json
```

## Using with OpenClaw

Typical patterns:

- **Agents / cron jobs** call these scripts via the OpenClaw `exec` tool.
- Parse the `--json` output and then decide what to do (send messages, schedule reminders, etc.).

Example (conceptual):

1. `fastmail_caldav_list_events --json`
2. for each event, schedule a reminder job in OpenClaw
3. when the reminder fires, send a Telegram message

## Security notes

- These tools use a local credentials file. Keep it `chmod 600`.
- Don’t paste app passwords into chat logs or commit them to git.

## License

Unlicensed for now (internal tooling). Add a license if you plan to share widely.
