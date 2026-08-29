# Updating and Backups

---

## What to back up

Everything that matters is in the **config volume** — `/config` in the shipped compose.

| File | What it holds |
|---|---|
| `settings.toml` | Every setting from the UI, including the ARL, tracker credentials and image-host keys |
| `accounts.toml` | Your sign-in — username and an scrypt hash |
| `lox.db` | Upload history, queue, blacklist, lookup history |
| `state/` | What has already been looked up, and your saved searches |
| `torrents/` | Generated `.torrent` files |
| `logs/` | Rolling log, bounded and redacted |
| `spectrals/` | Scratch. Not worth backing up. |

Backing up that one directory is the whole job.

> [!WARNING]
> `settings.toml` contains your **Deezer ARL** — a full session credential — plus tracker API keys and session
> cookies, in plain text. Encrypt the backup, or at least keep it somewhere you would keep a password file.

The scan state directory is set by `LOX_STATE_DIR`, and defaults to `<download_directory>/.lox-checker` if you leave
it unset — on the media volume, where it will not be picked up by a config backup. Putting it on the config volume,
as the shipped compose does, is worth doing for that reason alone.

---

## Updating

### Portainer

Stacks → your stack → tick **Re-pull image** → **Update the stack**.

### Dockge

Open the stack → **Update**. Dockge pulls and recreates.

### Compose

```bash
docker compose pull
```

Then recreate:

```bash
docker compose up -d
```

### Built from source

```bash
git pull
```

Then rebuild:

```bash
docker compose up -d --build
```

### Installed with uv

```bash
uv tool upgrade lox
```

---

## What happens on the way up

**Database migrations run automatically** when `lox ui` starts — there is no shell in a container to run
`lox migrate` in, and the database is only lox's own bookkeeping. If any were applied it says so.

**Settings are not touched.** `settings.toml` is read, not rewritten, and a new version adding settings simply picks
up their defaults for keys you do not have.

**Nothing ever writes to `config.toml`.**

---

## Rolling back

The `alpha` tag moves. To pin a specific build, replace it with a digest:

```yaml
image: ghcr.io/monkeygonewild/lox@sha256:...
```

Restoring is: stop the container, restore the config directory, start it again. Downgrading across a database
migration is not supported — restore the `lox.db` that matches the version you are going back to.

---

## Moving to another machine

1. Stop the container.
2. Copy the config directory across.
3. Deploy with the same compose, adjusting the volume paths.
4. Check **Settings → Paths** — the container paths are probably still right, but the host mounts behind them are not.
5. Run the **Seeding layout** test. This is the step people skip, and the new machine's filesystem layout is exactly
   the thing that breaks hardlinking.

The ARL and tracker credentials come across with `settings.toml`. Your sign-in comes across with `accounts.toml`.

---

## Resetting

**Settings back to defaults:** delete `settings.toml`. lox reverts to whatever the bootstrap environment says. It is
never rewritten by anything other than the settings page.

**Sign-in forgotten:** delete `accounts.toml`. The next person to open the UI is asked to create an account, which
means anyone who can reach the port at that moment. Do it with the port closed.

**Scan history:** clear the state directory. Everything gets looked up again from scratch, which costs tracker budget
proportional to how much you had.

**Everything:** delete the config directory.
