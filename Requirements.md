# Requirements

What you need before starting [Installation](Installation).

---

## Accounts

### Deezer, with an active subscription

Downloads, channel browsing and FLAC availability checks all authenticate with an **ARL** — a cookie from a logged-in
Deezer session.

A free account produces a perfectly valid ARL that downloads nothing. What matters is whether the account holds a
**streaming licence**, which is what the Deezer test under Settings reports alongside the account name. Deezer HiFi is
what gets you FLAC; a lower tier authenticates and serves MP3.

See [Deezer Setup](Deezer-Setup).

### At least one Gazelle tracker

RED, OPS or DIC, with **upload privileges**. An API key with upload rights is preferred over a session cookie on RED
and OPS, because a session cookie expires whenever you sign out of the browser it came from. DIC does not support API
key authentication, so it is session-cookie only.

You do not need all three. Everything works with one, and the queue rules exist precisely so that "missing from RED,
already on OPS" is a situation you can decide about.

See [Tracker Setup](Tracker-Setup).

### An image host account

Cover art and spectrals have to be hosted somewhere the tracker can load them from, for as long as the torrent lives.
Pick one of ptscreens, OnlyImage, imgbb, imgbox or catbox and get a key. OnlyImage and ptscreens are the usual choices
for this kind of work.

---

## Infrastructure

### Docker

Any recent Docker with Compose v2. The image is `ghcr.io/monkeygonewild/lox:latest`, built for `linux/amd64` and
`linux/arm64`.

Three tags are published: `latest` and a version tag such as `v1.0.0` on each release, and `alpha`, which is
rebuilt on every push to `main`. Use `latest` unless you want the unreleased branch.

Running without Docker is supported — see [Installation](Installation#without-docker) — and needs Python 3.11+ with
`sox`, `flac`, `lame` and `mp3val` on PATH. ffmpeg is *not* required: audio processing moved to PyAV, which ships as a
Python package.

### Storage on one filesystem

The download directory and the seeding directory must be on the **same filesystem**, because that is what hardlinks
require. In Docker terms this normally means mounting their common parent as a single volume rather than mounting each
one separately.

This is the single most common setup mistake, and the one with the most annoying symptom: it appears to work, and
silently costs twice the disk. [Seeding and Hardlinks](Seeding-and-Hardlinks) covers how to lay it out and how to
verify it.

### Disk

Enough for whatever you are downloading, plus scratch space for spectral images during an upload. Spectrals are
cleaned up per upload, but a release being worked on needs room for its own PNGs, and a downconversion to MP3 needs
room for the transcode.

### A torrent client (optional but expected)

qBittorrent, Transmission, Deluge or ruTorrent, reachable from the container. Uploads can be handed straight to it
with the right save path and category per tracker. Without one, lox writes the `.torrent` files and you load them
yourself.

---

## Permissions

The container runs as a uid you choose with `user: "1000:1000"`. That uid needs:

- **read and write** on the download directory and the seeding directory
- **write** on the config volume

Match it to the user that owns your media and runs your torrent client. A uid mismatch here is the second most common
setup problem, and it shows up as a directory that "does not exist" when it is right there — `isdir()` returns False
for a directory owned by a uid the container is not running as, exactly as it does for one that is genuinely missing.
lox reports the uid it is running as for that reason.

---

## Network

Outbound HTTPS to Deezer, your trackers, your image host and (optionally) Discord.

Inbound: nothing. Do not port-forward the UI. Bind it to `127.0.0.1` and reach it over a VPN or an SSH tunnel.
