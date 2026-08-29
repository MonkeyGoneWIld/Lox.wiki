# Settings Reference

Every setting, what it does, and when you would change it.

**82 settings across 16 sections** live on the settings page, grouped into four categories — Accounts, Uploading,
Files and Maintenance. Five more are declared the same way but edited on the tab they govern: four on
[Scan](#scan-filters-on-the-scan-tab) and one on [Requests](#request-lookups-on-the-requests-tab). A setting that
governs one screen belongs on that screen.

Everything here is applied **without a restart** and stored in `settings.toml` on the config volume. Nothing ever
rewrites `config.toml`, and deleting `settings.toml` reverts to whatever the bootstrap says.

The three bootstrap values — host, port and auth token — are not here, because they are read before a web server
exists. See [Environment Variables](Environment-Variables).

---

## Test buttons

Sixteen things can be tested against the **real service** rather than checked for being non-empty: eight whole
sections, and eight individual credentials that stand on their own.

| Test | What it actually proves |
|---|---|
| **Deezer** | Logs in with the ARL, reports the account, and whether it holds a streaming licence — a valid ARL without one cannot download |
| **RED / OPS / DIC** | Calls `index`, reports your username and whether it authenticated by API key or session cookie |
| **Seeding layout** | Creates a real hardlink between the download and seeding directories and compares inodes |
| **Torrent client** | Connects to every configured client and reports its version |
| **Discord** | Posts a test message |
| **Paths** | Checks every directory exists and is writable |
| **ptscreens / OnlyImage / imgbb** | Each key against its own host. Nothing is uploaded — a settings test should not put a real file on a public host |
| **Discogs / Apple Music / Qobuz / Tidal** | Each token against its own API, with a known lookup |

A section holding four independent image-host keys cannot be answered by one button at the top: it can only ever
report on one of them. So each key gets its own.

---

# Accounts

## Deezer

The ARL is a full session credential — anyone holding it is logged into your account. Deezer → devtools →
Application → Cookies → deezer.com → `arl`. Full walkthrough: [Deezer Setup](Deezer-Setup).

| Setting | Type | Notes |
|---|---|---|
| **ARL cookie** | secret | Required for downloads, channels and FLAC checks. Search and charts work without it. |
| **Download directory** | path | Where Deezer downloads land. Blank uses the main download directory. |
| **Preferred quality** | `FLAC` / `MP3_320` / `MP3_128` | FLAC needs a lossless-tier account. |
| **Accept lower quality if unavailable** | bool | Off, a release Deezer will not serve as FLAC fails instead of downloading something else. |
| **Ask before keeping a lower-quality download** | bool | A download that came back below your preferred quality stops and asks: keep it, or throw the folder away. Off, it is kept silently. |
| **Simultaneous track downloads** | 1–8 | Higher is faster until Deezer starts refusing. |

## RED / OPS

| Setting | Type | Notes |
|---|---|---|
| **Session cookie** | secret | Works, but expires when you sign out of the browser it came from. |
| **API key** | secret | Preferred. Needs upload privileges. |
| **Torrent output directory** | path | Only if this tracker's `.torrent` files should go somewhere of their own. Blank uses Paths. |

## DIC

Same, minus the API key — DIC does not support API key authentication.

## Image hosting

Where cover art and spectrals are uploaded. Whichever host you pick for **cover art** has to still be serving it years
from now, so pick for longevity rather than convenience.

| Setting | Type | Notes |
|---|---|---|
| **General images** | choice | Anything that is neither the cover nor a spectral. |
| **Cover art** | choice | The image the group is created with. |
| **Spectrals** | choice | Linked from the torrent description as proof of what was checked. |
| **ptscreens key** | secret | Own test button. |
| **OnlyImage key** | secret | onlyimage.org — the key is under your profile there. Own test button. |
| **imgbb key** | secret | Own test button. |
| **Compress covers automatically** | bool | For hosts that refuse a large file. |
| **Delete covers lox downloaded** | bool | When a release arrives with no cover, one is fetched to upload with. This removes it again afterwards instead of leaving it in the release folder. |

Host choices: `ptscreens`, `oeimg`, `catbox`, `imgbb`, `imgbox`.

## Verification sources

Used **only** to cross-check track counts when deciding whether a Deezer release can fill a request. None of these is
a metadata *source* — lox is Deezer-only for that. More sources configured means fewer wrong editions get through.

| Setting | Type | Notes |
|---|---|---|
| **Discogs token** | secret | discogs.com → Settings → Developers. Own test. |
| **Apple Music developer token** | secret | Own test. |
| **Qobuz app ID** | text | Tested together with the auth token. |
| **Qobuz auth token** | secret | Own test. |
| **Tidal token** | secret | Own test. |

Bandcamp, Beatport, MusicBrainz and Metal-Archives are also consulted for track counts and need no credentials.

## Notifications

| Setting | Type | Notes |
|---|---|---|
| **Send notifications** | bool | Master switch. |
| **Discord webhook URL** | secret | Redacted from logs like any other secret. |
| **Post when a scan finds a missing album** | bool | A scan finding fifty albums fires fifty webhooks. |
| **Post when a request can be filled** | bool | Usually the more interesting of the two. |

## Tracker budget

How much lox is allowed to ask a tracker for, and how fast. These bound what one press of a check button can cost, and
they bound background re-confirmation of stale queue rows the same way.

| Setting | Default | Notes |
|---|---|---|
| **Calls allowed per window** | 120 | Hard ceiling. A check refuses to start rather than overdraw it, and stops mid-scan rather than exceed it. |
| **Window length (seconds)** | 600 | The rolling window the ceiling applies over. |
| **Minimum gap between calls (seconds)** | 2.0 | Spacing between two calls to the same tracker. |
| **Pause when switching tracker (seconds)** | 5.0 | Applied when a scan moves between trackers. |
| **Failures before a tracker is benched** | 3 | Consecutive failures that open the circuit breaker. |
| **Bench duration (seconds)** | 300 | How long a benched tracker is left alone. |

> [!WARNING]
> **The defaults are conservative guesses, not measured limits.** Tune them to what your trackers actually allow. See
> [Tracker Setup](Tracker-Setup#the-tracker-budget).

## What reaches the queue

Everything a check found is kept. This decides which of it is worth acting on. The rule is applied **when the queue is
drawn**, so widening it brings rows straight back — nothing is re-checked and nothing was thrown away.

### Queue a release when it is

One dropdown, whose every option is a whole sentence about a situation:

| Option | Meaning |
|---|---|
| Missing from at least one tracker | The permissive default. |
| Missing from every tracker | Only genuinely new-to-you releases. |
| Missing from RED / OPS / DIC | One named tracker, ignoring the others. |
| Missing from RED, and already on the others | Cross-posting: fill the gap on one tracker for something already proven elsewhere. |

Only trackers you have actually configured are offered.

### Also queue anything that fills an open request

Even when it does not match the rule above. An open request is a reason to upload on its own.

### Confirm a queue row again after

Days. A queue row says nobody has uploaded the release yet, and that stops being true without anyone telling you. Rows
older than this are confirmed again in the background — one at a time, and only while nothing else is running. `0`
turns it off.

---

# Uploading

## Uploading

How the pipeline behaves while it works through a release.

| Setting | Default | Notes |
|---|---|---|
| **Dry run** | off | Everything except posting to the tracker and handing over to the download client. See [Uploading](Uploading#dry-run). |
| **Auto-answer prompts** | off | Answers yes to questions during an upload. **The lossy-master question always asks regardless.** |
| **Hand finished uploads to a torrent client** | on | The switch for the whole feature. Off, nothing reaches a client whatever is configured under Files → Torrent client. |
| **Files worked on at once** | 3 (1–16) | How many tracks are read, hashed or drawn as spectrals in parallel. Higher is faster until the disk becomes the limit. |
| **FLAC compression level** | 8 (0–8) | 8 is smallest and slowest, 0 the reverse. Lossless either way, and it only applies where lox re-encodes — recompressing a release, or repairing a corrupt track. |
| **Compress spectrals before upload** | on | Smaller images to the host. Turn off if compression is costing detail you need to see. |
| **Use the barcode as the catalogue number** | on | When the release has no catalogue number of its own. |
| **Genres to drop** | list | Genres removed from every scrape before the metadata form reaches you. One per line. |

## Requests and duplicates

What the pipeline checks against the tracker while uploading.

| Setting | Default | Notes |
|---|---|---|
| **Minimum request match confidence** | 0.70 | How closely a Deezer release must match a request before it counts as a fill. Artist and title must **also** clear their own thresholds — see [Requests](Requests#the-gates). |
| **Offer to fill a request** | on | Searches the tracker for open requests this release would fill, and offers to attach one. |
| **Ask even when nothing matched** | off | So a request the search missed can still be filled by pasting its id. |
| **Re-check for duplicates before posting** | off | One more search immediately before the upload, for races with another uploader. Costs a tracker call per upload. |

## Naming

How release folders and files are named.

| Setting | Default | Notes |
|---|---|---|
| **Folder template** | `{artists} - {title} ({year}) [{source} {format}]` | Takes `{artists}`, `{title}`, `{year}`, `{source}`, `{format}`, `{encoding}`, `{label}`. A field the release does not have is dropped along with the brackets around it. |
| **File template** | `{tracknumber}. {artist} - {title}` | Takes `{tracknumber}`, `{artist}`, `{title}`, `{album}`, `{date}` — the **track's** own tags, not the release's. |
| **File template, single artist** | `{tracknumber}. {title}` | Used instead of the above when the whole release is by one artist. |
| **Drop the artist from filenames when there is only one** | on | Switches between the two templates above. |
| **Artists before a release is Various** | 4 | Minimum 2. |
| **Various Artists label** | `Various Artists` | What that turns into. |
| **Strip redundant version suffixes** | on | Removes "(Deluxe Edition)"-style noise that the edition field already carries. |
| **Lowercase the cover filename** | on | `cover.jpg` rather than `Cover.jpg`. |
| **Replace illegal characters with** | `_` | What stands in for characters a filesystem will not accept. |

## Descriptions

What goes in the torrent and group descriptions.

| Setting | Default | Notes |
|---|---|---|
| **Source icons** | on | Icons point at `img.onlyimage.org` rather than upstream's `ptpimg.me`. |
| **Tracklist in the torrent description** | off | |
| **Per-track bitrates** | off | |
| **Lossy-master notes** | off | Includes the approval comment when a release is flagged as lossy mastered. |
| **Full-width lookalikes for illegal characters** | off | Uses `：` and `？` instead of dropping a colon or a question mark. |

The "Uploaded with smoked-salmon" footer is removed from torrent and transcode descriptions and is not configurable.

> `copy_uploaded_url_to_clipboard` deliberately has no UI field: it copies to the clipboard of the machine the
> **server** runs on, which for anyone using the web UI is not the machine they are sitting at. It still works from
> `config.toml` for command-line use.

---

# Files

## Seeding layout

Hardlinked per-tracker folders, cross-seed style. Full detail: [Seeding and Hardlinks](Seeding-and-Hardlinks).

| Setting | Default | Notes |
|---|---|---|
| **Hardlink releases per tracker** | on | The master switch. |
| **Seeding directory** | — | **Must share a filesystem with downloads.** |
| **Method** | `hardlink` | `hardlink`, `symlink` or `copy`. Hardlink unless your client cannot follow them; copy means a second full copy of every release. |
| **Separate folder per tracker** | on | `<link_dir>/RED/...` and `<link_dir>/OPS/...`. Off, they share one folder — which only works if one tracker is involved. |
| **Delete the download once it is seeding** | off | After a successful upload the release seeds from the linked folders and the original download is a duplicate that stays on the Uploading list for ever. Only ever applies with linking on, **never** to a dry run, and **never** when no tracker took it. |
| **Fall back to a real copy if linking fails** | off | Leave off so a cross-filesystem mistake fails loudly instead of silently doubling disk usage. |

**Test:** creates a real hardlink between the two directories and compares inodes.

## Torrent client

Where a finished upload is handed over to start seeding. The entries themselves are declared in `config.toml`; this
section renders them, and **Test connection** connects to every configured client and reports its version — before you
save it.

Supported: **qBittorrent**, **Transmission**, **Deluge**, **ruTorrent**.

| Field | Notes |
|---|---|
| **Name** | What this client is called on this page. |
| **Send uploads here** | Per-entry enable. |
| **Save path** | The folder the client should load the release from, **spelled the way the client sees it** — which is not the way lox sees it if either of you is in a container. Blank derives it from the seeding directory. `{tracker}` becomes RED, OPS or DIC. |
| **Category or label** | A category in qBittorrent, a label everywhere else. `{tracker}` works here too. |
| **Handles** | Restrict this entry to one tracker, or every tracker. |
| **FLAC only** | Skip this client for MP3 downconversions. |
| **Add paused** | For when you would rather check the files before it starts announcing. |
| **The files are** | *Already where this client can read them* (`local`), or *on another machine — copy them there first* (`rclone`). |
| **rclone remote** | The remote's name as rclone knows it, without the colon. Only shown for rclone. |
| **Extra rclone arguments** | Passed straight to `rclone copy`. Only shown for rclone. |

Connection URL forms, for `config.toml`:

```
qbittorrent+http://username:password@127.0.0.1:8080
transmission+http://username:password@127.0.0.1:9091
deluge://username:password@127.0.0.1:58664
rutorrent+http://ADDRESS:9380/plugins/rpc/rpc.php
```

## Paths

Where lox reads releases from and writes its own files to. Bootstrapped from the environment, but **anything set here
wins** — so a wrong mount is fixable without editing compose.

| Setting | Env | Notes |
|---|---|---|
| **Download directory** | `LOX_DOWNLOAD_DIR` | Where releases live. Created if missing. |
| **Torrent output directory** | `LOX_TORRENTS_DIR` | Where `.torrent` files are written. Created if missing. |
| **Spectral scratch directory** | `LOX_TMP_DIR` | Working space for spectral images. Each upload clears its own when it finishes. |
| **Empty the scratch directory at startup** | — | Clears anything an interrupted run left behind. |
| **Scan history directory** | `LOX_STATE_DIR` | What lox has already looked up, and the saved searches on the Scan tab. Defaults to `<download_directory>/.lox-checker`. |

**Test:** checks every directory exists and is writable, and reports the uid lox is running as — because `isdir()`
returns False for a volume mounted from the wrong host path, a volume mounted but empty, *and* a directory that is
right there but owned by a different uid.

---

# Maintenance

## Debug

Verbose logging and a diagnostics bundle. Credentials are never written.

| Setting | Default | Notes |
|---|---|---|
| **Debug mode** | off | Verbose logging, tailed live below the setting. |
| **Also log tracker requests and responses** | off | Noisy. |
| **Log directory** | — | Defaults to a `logs` folder beside `settings.toml`. Env: `LOX_LOG_DIR`. |
| **Maximum size per log file** | 8 MB | A log is rotated when it reaches this size. Minimum 64 KB. |
| **Maximum total log size** | 1 GB | Older files are deleted to stay under it. Minimum 1 MB. |

Everything is redacted **at the formatter**, so ARLs, session cookies, API keys and webhook URLs never reach disk —
the log is safe to share. This section also offers the log file and a diagnostics bundle for download.

---

# Settings edited elsewhere

Five settings are declared, validated and saved exactly like the rest, but appear on the screen they govern rather
than on the settings page. They read as rules the whole app obeys when they sit next to the tracker budget, and that
is precisely how they came to be misunderstood.

## Scan filters, on the Scan tab

What a scan will even **look at**. A release ruled out here is never looked up at all — so these cost nothing and save
budget. They apply to **scanning only**: requests, searches and anything you check by hand ignore them.

| Setting | Default | Notes |
|---|---|---|
| **Ignore albums with fewer tracks than** | 0 | `0` checks every album, singles included. |
| **Ignore releases before** | `2025-01-01` | The default, and it rolls forward. |
| **Ignore releases after** | — | Also rolls forward. |
| **Look up an album again after** | 1 year | Anything checked more recently is skipped for free; anything older is looked up again. |

## Request lookups, on the Requests tab

| Setting | Default | Notes |
|---|---|---|
| **Look up a request again after** | 6 months | How long a request lookup stays trusted. `0` keeps an answer for good. |

Nothing in the queue consults this, and a queue row you re-check by hand is always re-checked.
