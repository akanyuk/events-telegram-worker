# events-telegram-worker

Pull worker for the Telegram notification outbox of [events.retroscene.org](https://github.com/akanyuk/events).

The site never calls `api.telegram.org`: it only renders notifications into its
`telegram_posts` table and exposes a signed server-to-server endpoint. This worker
polls that endpoint over HTTPS, sends the posts to the Telegram Bot API and acks the
result. It lives on a host that can reach Telegram; the bot token never leaves that
host.

## Installation

For a Debian server see [INSTALL.md](INSTALL.md); the systemd unit and the
environment file template live in [`deploy/`](deploy).

## Requirements

- Go 1.22
- Network access to the events site and `https://api.telegram.org`
- The site's `telegram.worker_secret` and the bot token

## Configuration

All configuration comes from the environment:

| Variable | Required | Default | Meaning |
|---|---|---|---|
| `EVENTS_SITE_URL` | yes | — | Base URL of the site, e.g. `https://events.retroscene.org` |
| `TELEGRAM_WORKER_SECRET` | yes | — | HMAC secret shared with the site (`telegram.worker_secret`) |
| `TELEGRAM_BOT_TOKEN` | yes | — | Telegram Bot API token |
| `TELEGRAM_POLL_INTERVAL` | no | `5s` | Pull period |
| `TELEGRAM_BATCH` | no | `10` | Posts per pull, clamped to `1..50` |
| `TELEGRAM_WORKER_ID` | no | `telegram-worker` | Worker id sent with each pull |
| `TELEGRAM_API_BASE` | no | `https://api.telegram.org` | Bot API base URL |
| `TELEGRAM_HTTP_TIMEOUT` | no | `10s` | HTTP timeout |
| `TELEGRAM_LOG_FILE` | no | — | Append logs to this file; stderr is always written too |

Explicit environment variables take priority over a `-env-file` file.

## Build and run

```bash
go build -o telegram-worker .
./telegram-worker                    # pull/send/ack loop
./telegram-worker -once              # one cycle and exit
./telegram-worker -verbose           # log cycles and successful sends
./telegram-worker -env-file .env     # load env vars from a file
./telegram-worker -test -chat-id -1001234567890 -text "hello"
```

`-test` sends one message directly to the Bot API, bypassing the outbox.

## Behaviour

- `pull` returns pending posts with `expires_at`; expired posts are dropped.
- `sendMessage` posts JSON to the Bot API. `sendPhoto` first downloads the photo
  from the site and uploads it as `multipart/form-data`, so Telegram never has to
  reach the site itself. If the download fails or Telegram answers `400/413`, the
  worker retries as `sendMessage` with `caption` as `text`.
- Network errors are not acked: the lease stays and the post is delivered again.
  `429` retries after `retry_after`; permanent `400/401/403/404/413` become
  `failed`; other errors back off until `expires_at`.
- Logs contain errors only unless `-verbose` is set. The token, the worker secret
  and message texts are never logged.

The wire protocol, notification kinds and the PHP side live in the
[events repository](https://github.com/akanyuk/events) (`AGENTS.md`, section
"Telegram notifications").

## Checks

```bash
go vet ./...
go test ./...
go build ./...
```

CI runs the same three commands on pushes and pull requests.
