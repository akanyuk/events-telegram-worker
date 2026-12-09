# Installing the worker on Debian

The worker is a single static Go binary with no runtime dependencies. It needs
outbound HTTPS to the events site and to `https://api.telegram.org`, and nothing
inbound.

Written for Debian 12 (bookworm) and Debian 13 (trixie), amd64. For arm64 replace
`amd64` with `arm64` in the commands below.

## Before you start

- Debian with systemd, root or sudo.
- Outbound TCP 443 to `EVENTS_SITE_URL` and `https://api.telegram.org`. The host
  must be one that can actually reach Telegram — the site cannot.
- A synchronized clock: the site rejects worker requests whose timestamp is more
  than 300 seconds off. Check with `timedatectl` (`System clock synchronized:
  yes`).
- `telegram.worker_secret` from the site's `config.local.php` and the bot token.

## 1. Get the binary

### Option A — cross-compile on your workstation (recommended)

The server then needs no Go toolchain at all:

```bash
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -trimpath -o events-telegram-worker .
scp events-telegram-worker root@server:/tmp/
```

### Option B — build on the server

Debian 13 ships Go 1.24:

```bash
sudo apt update && sudo apt install -y git golang-go
git clone https://github.com/akanyuk/events-telegram-worker.git
cd events-telegram-worker
CGO_ENABLED=0 go build -trimpath -o events-telegram-worker .
```

Debian 12 ships Go 1.19, which is older than the `go.mod` requirement (1.22).
Install the official toolchain instead:

```bash
# Pick the latest 1.22+ release from https://go.dev/dl/
curl -fsSLO https://go.dev/dl/go1.24.4.linux-amd64.tar.gz
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.24.4.linux-amd64.tar.gz
export PATH=/usr/local/go/bin:$PATH
go version
```

On Debian 12 `apt install golang-go` is not enough; the build fails with
`go.mod requires go >= 1.22`.

## 2. Create the service user and install the binary

```bash
sudo useradd --system --no-create-home --home-dir /nonexistent \
  --shell /usr/sbin/nologin events-worker
sudo install -m 0755 events-telegram-worker /usr/local/bin/events-telegram-worker
```

## 3. Configure the environment

```bash
sudo install -d -m 0755 /etc/events-telegram-worker
sudo install -m 0600 deploy/env.example /etc/events-telegram-worker/env
sudoedit /etc/events-telegram-worker/env
```

Set at least:

```ini
EVENTS_SITE_URL=https://events.retroscene.org
TELEGRAM_WORKER_SECRET=<telegram.worker_secret from config.local.php>
TELEGRAM_BOT_TOKEN=<bot token>
```

The file must stay mode `0600` and owned by root. systemd reads it before
dropping privileges, so the service user never needs access to it.

### Editing the file without an editor

On a minimal VPS there may be no editor installed, or you may be pushing the
values from a script. The following commands do the job:

Write the whole file at once. The quoted `<<'EOF'` disables expansion, so `$`
and backticks in the values stay literal:

```bash
sudo tee /etc/events-telegram-worker/env >/dev/null <<'EOF'
EVENTS_SITE_URL=https://events.retroscene.org
TELEGRAM_WORKER_SECRET=0123abcd0123abcd0123abcd0123abcd
TELEGRAM_BOT_TOKEN=123456789:AAE-example-token
EOF
sudo chmod 0600 /etc/events-telegram-worker/env
sudo chown root:root /etc/events-telegram-worker/env
```

`tee` truncates the existing file, so the optional tuning lines from
`deploy/env.example` are gone after this; add them back into the same block if
you need them. The `chmod`/`chown` lines are a safety net in case the file did
not exist yet (`tee` would then create it with the shell umask).

Change a single value without touching the rest. `#` is the delimiter, so `/`
in a URL or token needs no escaping:

```bash
sudo sed -i 's#^TELEGRAM_BOT_TOKEN=.*#TELEGRAM_BOT_TOKEN=123456789:AAE-example-token#' \
  /etc/events-telegram-worker/env
```

If the value itself contains `#`, `&` or a backslash, escape it (`\#`, `\&`,
`\\`) or pick another delimiter, for example `s|^KEY=.*|KEY=value|`; when that
gets unwieldy, use the heredoc above instead.

Enable an optional setting that is commented out in the template:

```bash
sudo sed -i 's/^# TELEGRAM_LOG_FILE=/TELEGRAM_LOG_FILE=/' \
  /etc/events-telegram-worker/env
```

Check that the required variables are filled in without printing the secrets to
the terminal:

```bash
sudo awk -F= '/^(EVENTS_SITE_URL|TELEGRAM_WORKER_SECRET|TELEGRAM_BOT_TOKEN)=/ {
  print $1 (($2 == "" || $2 ~ /replace-with/) ? ": not set" : ": ok") }' \
  /etc/events-telegram-worker/env
sudo stat -c '%a %U:%G' /etc/events-telegram-worker/env
```

The last command must print `600 root:root`.

Keep the values in a form all three readers accept — the systemd
`EnvironmentFile=`, the worker's own `-env-file` parser and the
`sh`-based checks in step 5. Plain `KEY=value` lines are safest; if a value
contains spaces or `$`, wrap it in single quotes (`KEY='a value with $'`). Do
not use `export`: systemd does not accept it. On an already running service,
apply the change with `sudo systemctl restart events-telegram-worker`.

## 4. Install and start the unit

```bash
sudo install -m 0644 deploy/events-telegram-worker.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now events-telegram-worker
```

## 5. Verify

```bash
systemctl status events-telegram-worker
journalctl -u events-telegram-worker -n 50 --no-pager
```

Expected start line: `starting worker_id=... site=... interval=5s batch=10
mode=loop`. The service restarts automatically after a crash and starts on boot (`enable`).

Send one test message directly to Telegram (stop the service first so two
processes do not pull the queue at once):

```bash
sudo systemctl stop events-telegram-worker
sudo sh -c 'set -a; . /etc/events-telegram-worker/env; set +a; \
  /usr/local/bin/events-telegram-worker -test -chat-id -1001234567890 -text "install check"'
sudo systemctl start events-telegram-worker
```

Check the outbox round trip with a single cycle:

```bash
sudo systemctl stop events-telegram-worker
sudo sh -c 'set -a; . /etc/events-telegram-worker/env; set +a; \
  /usr/local/bin/events-telegram-worker -once -verbose'
sudo systemctl start events-telegram-worker
```

`pull: 0 post(s)` means the site is reachable and the signature is accepted; at
least one notification window has to be due before a post appears.

## Logs

By default the worker writes to stderr, so the journal is the log:

```bash
journalctl -u events-telegram-worker -f
```

Errors only, unless `-verbose` is in `ExecStart` (the shipped unit enables it).
The token, the worker secret and message texts are never logged.

To keep a separate file, uncomment `TELEGRAM_LOG_FILE` in the environment file.
The unit's `LogsDirectory=events-telegram-worker` creates
`/var/log/events-telegram-worker` and makes it writable under
`ProtectSystem=strict`. Rotate it with `copytruncate`, because the worker keeps
the file open:

```
/var/log/events-telegram-worker/*.log {
    weekly
    rotate 8
    compress
    missingok
    notifempty
    copytruncate
}
```

## Updating

```bash
# build a new binary as in step 1, then:
sudo systemctl stop events-telegram-worker
sudo install -m 0755 events-telegram-worker /usr/local/bin/events-telegram-worker
sudo systemctl start events-telegram-worker
```

The unit file rarely changes; if it does, install it again and run
`systemctl daemon-reload`.

## Troubleshooting

| Symptom | Cause |
|---|---|
| Service exits with code 2, `... is required` | A required variable is missing from `/etc/events-telegram-worker/env` |
| `env file: open ...` | Wrong `-env-file` path (the systemd unit uses `EnvironmentFile=`, not `-env-file`) |
| `pull failed: ... 403` | `TELEGRAM_WORKER_SECRET` does not match the site, or the clock is off by more than 300 s |
| `pull failed: ... 404` | Wrong `EVENTS_SITE_URL` |
| `pull failed: ... 503` | The site has no `telegram.worker_secret` configured |
| `post N: rejected sendMessage code=400` | Bot is not a member of the chat, or the chat id is wrong |
| `post N: rejected ... code=401/403` | Invalid bot token |
| Restart loop | Run the binary in the foreground to see the error: `sudo -u events-worker env ... -once` |
| No messages arrive | Check `telegram_channels` in `/admin/settings` and the notification windows; `telegram::sync()` runs on every pull |

## Uninstall

```bash
sudo systemctl disable --now events-telegram-worker
sudo rm -f /etc/systemd/system/events-telegram-worker.service
sudo systemctl daemon-reload
sudo rm -f /usr/local/bin/events-telegram-worker
sudo rm -rf /etc/events-telegram-worker /var/log/events-telegram-worker
sudo userdel events-worker
```
