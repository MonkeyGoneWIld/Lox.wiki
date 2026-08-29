# Installation

From nothing to a working upload in about half an hour. Check [Requirements](Requirements) first.

The short version: deploy the container, create an account in the browser, fill in Settings, press the Test buttons.
**There is no config file to write.**

---

## 1. Deploy the container

Everything the server needs to start is in the compose below. Everything else — the Deezer ARL, tracker credentials,
image hosts, seeding layout, budgets, notifications — is set in the UI afterwards and stored in `settings.toml` on the
mounted volume.

### Portainer

**Stacks → Add stack → Web editor**, name it `lox`, paste the compose below, edit the two volume paths and
`LOX_DISPLAY_HOST`, then **Deploy the stack**.

### Dockge

**Compose → + Compose**, name it `lox`, paste the compose below into the editor, edit the paths, then **Save** and
**Start**. Dockge writes it into its stacks directory, so it stays editable from the UI.

### Plain Docker Compose

Save the compose below as `docker-compose.yml` and run:

```bash
docker compose up -d
```

### The compose file

```yaml
services:
  lox:
    image: ghcr.io/monkeygonewild/lox:latest
    container_name: lox
    restart: unless-stopped
    command: ["ui"]

    ports:
      # Scope this to one interface. The UI can spend your tracker API budget,
      # read your Deezer session and upload to your tracker accounts.
      # Keep the host port below 32768 — ports in the ephemeral range can be
      # transiently taken by an outbound connection, making the bind fail at random.
      - "127.0.0.1:5015:5015"

    environment:
      TZ: "Etc/UTC"

      # ── Bootstrap: read before the settings page exists ──────────────────
      LOX_HOST: "0.0.0.0"
      LOX_PORT: "5015"

      # The address you actually reach the UI on, for the links the UI prints.
      # LOX_HOST is the bind address, which is 0.0.0.0 here and useless in a link.
      LOX_DISPLAY_HOST: "192.168.1.25"

      # Optional shared secret for scripts and the healthcheck. People sign in
      # with an account created on first use, so leaving this empty is fine.
      # `openssl rand -hex 32` if you want one. Minimum 16 characters.
      LOX_AUTH_TOKEN: ""

      # ── Paths inside the container ──────────────────────────────────────
      LOX_DOWNLOAD_DIR: "/data/media/deemix"
      LOX_TORRENTS_DIR: "/config/torrents"
      LOX_TMP_DIR: "/config/spectrals"
      LOX_STATE_DIR: "/config/state"
      LOX_LOG_DIR: "/config/logs"
      LOX_SETTINGS_DIR: "/config"

      HOME: "/config"

    # Match the user that owns your media and runs your torrent client.
    user: "1000:1000"

    volumes:
      # settings.toml, the database, .torrent output and spectral scratch.
      - /path/to/appdata/lox:/config
      # One mount for media, so downloads and hardlink targets share a filesystem.
      - /path/to/nas/data:/data

    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request,sys; sys.exit(0 if urllib.request.urlopen('http://127.0.0.1:5015/api/health', timeout=5).status==200 else 1)"]
      interval: 60s
      timeout: 10s
      retries: 3
      start_period: 40s
```

Every one of those `LOX_*` variables is documented in [Environment Variables](Environment-Variables).

### Getting the volumes right

> [!IMPORTANT]
> **`LOX_DOWNLOAD_DIR` is a path inside the container.** With the mounts above, `/data/media/deemix` resolves to
> `/path/to/nas/data/media/deemix` on the host. It has to sit *under* a volume you actually mounted.

Directories are created if missing — but only the part below the mount point. If the volume itself is wrong, the
directory is created **inside the container** and vanishes on the next restart. lox reports what it found at the
nearest existing parent, and the uid it is running as, so you can tell "wrong mount" from "wrong permissions".

The single `/data` mount is what makes hardlinking possible: downloads at `/data/media/deemix` and the seeding
directory at, say, `/data/torrents/upload-music` are then on the same filesystem by construction. Two separate mounts
for those two paths is the setup that quietly costs double the disk. See
[Seeding and Hardlinks](Seeding-and-Hardlinks).

---

## 2. Create your account

Open `http://<host>:5015`.

The first person to open the UI is asked for a **username and a password** (minimum 10 characters). It is stored as an
scrypt hash in `accounts.toml` on the config volume. Until that account exists every route redirects to setup, so a
fresh instance is never briefly open to whoever finds the port.

Sign-in lasts 30 days in an httpOnly cookie. Sign out from Settings.

`LOX_AUTH_TOKEN` is separate and optional: it is a shared secret for scripts and the healthcheck, accepted as an
`X-Auth-Token` header or a `?token=` query parameter. It is not how people sign in.

---

## 3. Deezer

**Settings → Accounts → Deezer.** Paste your ARL and press **Test**.

The test reports the account name and, critically, whether it holds a streaming licence. An ARL from a free account
authenticates and downloads nothing.

Full walkthrough, including where the cookie lives and how long it lasts: [Deezer Setup](Deezer-Setup).

---

## 4. Trackers

**Settings → Accounts → RED / OPS / DIC.** An API key with upload privileges is preferred; a session cookie works.
Press **Test** — it calls `index` and reports your username and which credential authenticated.

Then look at **Tracker budget** in the same category. The defaults — 120 calls per 600 seconds, 2 seconds between
calls — are conservative guesses, not measured limits. See [Tracker Setup](Tracker-Setup).

---

## 5. Seeding layout

**Settings → Files → Seeding layout.** Turn on hardlinking, set the seeding directory, and press **Test**.

The test does not check whether the path looks plausible. It creates a real hardlink between the download directory
and the seeding directory and compares inodes, so it either worked or it did not.

Then **Settings → Files → Torrent client** to add qBittorrent, Transmission, Deluge or ruTorrent, and **Test
connection** to confirm it answers before you save it.

[Seeding and Hardlinks](Seeding-and-Hardlinks) covers save paths, `{tracker}` expansion and containerised clients.

---

## 6. Image hosting

**Settings → Accounts → Image hosting.** Pick a host for general images, cover art and spectrals, and paste the keys.

Each key has its own Test button, because one button at the top of four independent credentials can only ever report
on one of them. Nothing is uploaded during a test — a settings check should not put a real file on a public host.

---

## 7. Verification sources (optional, recommended)

**Settings → Accounts → Verification sources.** Discogs, Apple Music, Qobuz and Tidal tokens.

These are never used as metadata *sources* — lox is Deezer-only for that. They are used to cross-check track counts
when deciding whether a Deezer release can fill a request, so that a deluxe edition does not get posted against a
standard-edition request. More sources configured means fewer wrong editions get through.

---

## 8. First upload

Do the first one as a **dry run**.

1. **Search** for something small you know is missing from a tracker.
2. Press **Check all** and read what comes back, including the rejected groups.
3. Send it to the queue, then **Download & upload**.
4. On the Uploading tab, make sure **Dry run** is ticked.

The dry run does everything except the steps you cannot take back — it tags, renames, generates spectrals, assembles
descriptions, hardlinks and writes the `.torrent`, then prints the payload it *would* have posted. Read the
descriptions it prints; that is the point of rehearsing.

When that looks right, untick Dry run and do it again for real. [Uploading](Uploading) covers the whole flow.

---

## Build from source

```bash
git clone https://github.com/MonkeyGoneWIld/Lox.git
```

Copy `.env.example` to `.env`, fill in `CONFIG`, `NAS`, `PUID` and `PGID`, then:

```bash
docker compose up -d --build
```

The bundled `docker-compose.yml` reads its paths from `.env` rather than from inline values. Otherwise it is the same
deployment.

---

## Without Docker

Needs Python 3.11+, plus `sox`, `flac`, `lame` and `mp3val` on PATH.

```bash
uv tool install git+https://github.com/MonkeyGoneWIld/Lox
```

Then:

```bash
lox ui
```

The UI comes up on `http://127.0.0.1:5015`.

Outside Docker, `config.toml` is looked for at the repo root, then `~/.config/lox/`, then `~/.config/smoked-salmon/` —
upstream's location, still read so an existing smoked-salmon install keeps working. **Nothing is ever written there.**
UI settings go to `settings.toml` in the settings directory instead, and deleting that file reverts to whatever the
config file says.

`data/config.default.toml` in the repo documents every option, including the handful that have no UI field — the
torrent client entries and `copy_uploaded_url_to_clipboard`, which is deliberately absent from the settings page
because it copies to the clipboard of the machine the *server* runs on.

---

## Verify it came up

```bash
docker compose logs lox
```

A healthy start prints the UI address, whether auth is required, and `Trackers are only contacted when you press a
check button.` A missing ARL is called out as a warning rather than a failure — search and charts work without one.

The healthcheck hits `/api/health`, which needs no credentials and reveals nothing, so it keeps working whether or not
a shared token is set.

---

## When configuration is wrong

lox starts anyway. It shows a banner naming what is wrong, and the operations that need the setting refuse with a
message pointing at it.

Only two things stop startup: a bad bind address, and an auth token shorter than 16 characters. Everything else is
something you fix on the settings page — and exiting on the way up means never reaching that page. A container that
restart-loops over a path you could have corrected in the UI is worse than one that starts and tells you.
