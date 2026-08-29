# Command Line

Everything the UI does started as a CLI, and the CLI still works. Every upstream smoked-salmon command is unchanged.

---

## Running it

**Installed with uv:**

```bash
lox ui
```

**In Docker**, the entrypoint is already `lox`, so pass the subcommand:

```bash
docker exec -it lox lox health
```

The container's `command:` is `["ui"]`, which is why it starts the web UI.

---

## `lox ui`

Start the web UI — Deezer search, browse, download, check and upload.

```bash
lox ui
```

On the way up it applies any pending database migrations (there is no shell in a container to run `lox migrate` in),
prints the address, and warns about two things worth knowing:

- **Bound to a non-loopback address with no auth token.** Anyone who can reach the port can spend your tracker budget,
  read your Deezer session and start uploads.
- **No Deezer ARL configured.** Search and charts will work; downloads, channels and availability checks will not.

Then: `Trackers are only contacted when you press a check button.`

---

## `lox up`

Upload a release folder. The command the whole pipeline hangs off.

```bash
lox up "/music/Ana Vidal - Nocturne Variations (2026) [WEB FLAC]"
```

| Option | Short | What it does |
|---|---|---|
| `--dry-run` | `-n` | Everything except the irreversible steps. See [Uploading](Uploading#dry-run). |
| `--group-id ID` | `-g` | Upload into an existing torrent group. |
| `--source SOURCE` | `-s` | Source of the files — WEB, CD, Vinyl and so on. |
| `--lossy` / `--not-lossy` | `-l` / `-L` | Answer the lossy-master question up front. |
| `--spectrals N` | `-sp` | Track numbers whose spectrals go in the torrent description. Repeatable. |
| `--overwrite` | `-ow` | Use the original metadata rather than re-scraping. |
| `--encoding ENC` | `-e` | Required for non-lossless files. |

A dry run here behaves exactly as it does in the UI, including keeping the downconversion output for inspection.

---

## `lox health`

Check the config files and command-line dependencies.

```bash
lox health
```

Reports which config path was found and whether `sox`, `flac`, `lame` and `mp3val` are on PATH. The first thing to run
when something behaves oddly outside Docker.

Not to be confused with the container healthcheck, which hits `/api/health` over HTTP.

---

## `lox checkconf`

Test credentials and connections from the terminal.

```bash
lox checkconf                    # everything
lox checkconf -t RED             # one tracker
lox checkconf --metadata         # metadata sources
lox checkconf --seedbox          # torrent clients
lox checkconf --reset            # back up the config and start fresh
```

The same checks the Test buttons run, for when the UI is not reachable. `--reset` renames the existing config to
`config.py.bak.N` first, so nothing is lost.

---

## `lox specs`

Generate and open spectrals for a folder.

```bash
lox specs "/music/Some Release"
```

| Option | Short | What it does |
|---|---|---|
| `--no-delete-specs` | `-nd` | Keep the generated images. |
| `--format-output` | `-f` | Formatted output. |

---

## `lox checkspecs`

Check spectrals of a torrent **from local files**, and optionally add them to its description or report it as lossy
web.

```bash
lox checkspecs -i 123456 -t RED "/music/Some Release"
```

| Option | Short | What it does |
|---|---|---|
| `--torrent-id ID` | `-i` | The torrent to attach to. Prompted for if omitted. |
| `--tracker NAME` | `-t` | Which tracker. |

Defaults to the folder it is run from. Based on your local files, not the ones on the tracker.

---

## `lox compress`

Recompress a directory of FLACs to compression level 8.

```bash
lox compress "/music/Some Release"
```

Lossless, and usually worth a few percent. Walks the directory recursively.

---

## `lox descgen`

Generate a description from metadata sources.

```bash
lox descgen https://www.deezer.com/album/123456
```

Takes one or more URLs.

---

## `lox migrate`

Migrate the database to the newest version.

```bash
lox migrate
lox migrate --list      # list migrations instead of applying them
```

`lox ui` does this automatically on startup, so you rarely need it by hand.

---

## `lox web-cmd`

Start the web server without the UI's startup checks and migrations. `lox ui` is what you want.

---

## Scripting against the API

With `LOX_AUTH_TOKEN` set, the HTTP API accepts it as a header or a query parameter:

```bash
curl -H "X-Auth-Token: $LOX_AUTH_TOKEN" http://127.0.0.1:5015/api/health
```

`/api/health` needs no credentials at all and reveals nothing, which is what makes it usable as a healthcheck whether
or not a token is set.

A `?token=` link also works, and is upgraded to a cookie on first use so the token does not stay in your browser
history for every subsequent request.
