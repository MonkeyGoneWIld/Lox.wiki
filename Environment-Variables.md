# Environment Variables

Every `LOX_*` variable, what it maps to, and why it is an environment variable rather than a setting on the settings
page.

For the 87 settings that *are* on the settings page (or on the tab they govern), see the
[Settings Reference](Settings-Reference).

---

## Why these exist at all

Three values are read before a web server exists, so they cannot come from a page the server has not started yet:
what to bind, what port, and who is allowed in.

The directories are bootstrapped the same way, but they are deliberately **not** in that category — the server does
not need them to serve a page, and a wrong path has to be fixable from the UI rather than only by editing compose.

**Precedence:** anything set under **Settings → Paths** wins over the environment. The environment wins over
`config.toml`. So a stale mounted config file cannot override a deployment, and with the environment set no config
file is needed at all.

---

## Bootstrap

Read before the settings page exists. These three live in `config.toml` or the environment and nowhere else.

### `LOX_HOST`

Config key: `upload.web_interface.host`

The **bind** address. `0.0.0.0` inside a container, so Docker's port mapping can reach it — the mapping in compose
(`127.0.0.1:5015:5015`) is what actually scopes it to one interface on the host.

A bad bind address is one of only two things that stop startup.

### `LOX_PORT`

Config key: `upload.web_interface.port`

Default `5015`.

> [!TIP]
> Keep the **host** port below 32768. Ports in the ephemeral range can be transiently taken by an outbound connection,
> which makes the bind fail at random and look like a bug in the app.

### `LOX_AUTH_TOKEN`

Config key: `upload.web_interface.auth_token`

**Optional.** A shared secret for scripts and the healthcheck, accepted as an `X-Auth-Token` header or a `?token=`
query parameter.

It is *not* how people sign in — that is a username and password created on first use. Leaving it empty is fine.

If set, it must be **at least 16 characters**, and a shorter one is the other thing that stops startup. Generate one
with:

```bash
openssl rand -hex 32
```

### `LOX_DISPLAY_HOST`

Config key: `upload.web_interface.display_host`

The address you actually reach the UI on, used for the links the UI prints. `LOX_HOST` is the bind address, which is
`0.0.0.0` in a container and useless in a link.

Set it to the LAN IP or hostname you type in your browser.

---

## Directories

All created if missing. All overridable under **Settings → Paths**, which is the point — a wrong mount should be
fixable without editing compose and redeploying.

> [!IMPORTANT]
> These are paths **inside the container**. They must sit under a volume you actually mounted. A path outside every
> mount is created inside the container's own writable layer and disappears on the next restart.

### `LOX_DOWNLOAD_DIR`

Config key: `directory.download_directory`

Where releases live. Must be on the **same filesystem** as the seeding directory — see
[Seeding and Hardlinks](Seeding-and-Hardlinks).

### `LOX_TORRENTS_DIR`

Config key: `directory.dottorrents_dir`

Where `.torrent` files are written. Individual trackers can override this with their own output directory.

### `LOX_TMP_DIR`

Config key: `directory.tmp_dir`

Optional. Working space for spectral images. Each upload clears its own when it finishes, and the whole directory can
be emptied at startup with *Empty the scratch directory at startup* under Paths.

### `LOX_STATE_DIR`

Config key: `checker.state_dir`

Optional. Where lox keeps what it has already looked up, and the saved searches on the Scan tab. Defaults to
`<download_directory>/.lox-checker`.

Worth putting on the config volume rather than the media volume, so it survives a media remount and gets backed up
with everything else.

### `LOX_LOG_DIR`

Config key: `logging.directory`

Optional. Defaults to a `logs` folder beside `settings.toml`.

Logs are bounded twice — 8 MB per file and 1 GB in total by default, both editable under Settings → Debug — and
everything is redacted at the formatter, so ARLs, session cookies, API keys and webhook URLs never reach disk.

### `LOX_SETTINGS_DIR`

Not a config key — it is where `settings.toml`, `accounts.toml` and the database go.

Falls back to the directory holding the user config file. In Docker, point it at the config volume (`/config`), and
back that directory up.

---

## Other

### `LOX_DEBUG`

Config key: `upload.debug`

Verbose logging. Also settable under Settings → Debug, which is the better place for it — the environment version
exists so a container can be started in debug mode without a working UI.

Credentials are redacted before anything is written, in debug mode as much as any other.

### `HOME`

Not a lox variable, but the compose sets it to `/config` so that anything writing to a home directory — caches, rclone
config — lands on the mounted volume rather than in the container's writable layer.

### `TZ`

Standard. Affects timestamps in the UI and the log.

### `PUID` / `PGID`

Not read by lox. They appear in the shipped `.env.example` because the bundled `docker-compose.yml` uses them to fill
in Docker's own `user:` field. In an inline compose, write `user: "1000:1000"` directly.

The uid needs read and write on the media volume and write on the config volume. Match it to the user that owns your
media and runs your torrent client, or hardlinking and the torrent client both break in ways that look unrelated.

---

## The compose-file variables

The `docker-compose.yml` in the repo reads a few values from `.env` for convenience. These are Compose's, not lox's:

| Variable | Used for |
|---|---|
| `CONFIG` | Host path mounted at `/config` |
| `NAS` | Host path mounted at `/data` |
| `PUID` / `PGID` | Docker's `user:` field |
| `TZ` | Passed through to the container |
| `LOX_AUTH_TOKEN` | Passed through to the container |

Deploying by pasting compose into Portainer or Dockge, write the values inline and skip `.env` entirely.
