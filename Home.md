# Lox

A Deezer-to-Gazelle upload pipeline with a web UI. Find a release on Deezer, check whether RED and OPS already have
it, download it in FLAC, and upload it to whichever trackers are missing it — without leaving the browser.

![The Deezer search results that start every upload](https://raw.githubusercontent.com/MonkeyGoneWIld/Lox/upgrade/docs/screenshots/search.jpg)

---

## I want to…

| | |
|---|---|
| **…set this up for the first time** | Start at [Requirements](Requirements), then [Installation](Installation). Budget half an hour, most of it spent getting credentials out of browsers. |
| **…know what a setting does** | [Settings Reference](Settings-Reference) documents all 87 of them, section by section. |
| **…get hardlinking working** | [Seeding and Hardlinks](Seeding-and-Hardlinks) — the one thing that is worth getting right before you upload anything. |
| **…just use it** | [Using Lox](Using-Lox) walks through Search, Browse, Scan, Requests and the three pipeline stages. |
| **…fill requests** | [Requests](Requests) covers the matching gates, the per-tracker filters, and why a match gets rejected. |
| **…fix something** | [Troubleshooting](Troubleshooting), then the [FAQ](FAQ). |

---

## What it does

**Four ways to find work, one pipeline.** Search, Browse, Scan and Requests all feed the same three stages — **Queue →
Downloading → Uploading**. A release is prepared once and offered to every tracker that is missing it.

**Checking that shows its work.** A check reports the torrent groups it *rejected* and why, each one a link you can
open. A "missing" verdict is only worth trusting if you can see what it looked at.

**Downloading in-process.** With an ARL set, stream URLs are resolved through Deezer's media API, the Blowfish-striped
payload is decrypted as it streams, and tags and cover art are written from the Deezer metadata.

**The full upload pipeline.** Tagging, renaming, spectrals, descriptions, `.torrent` creation, request filling,
lossy-master reporting, torrent-client injection — inherited from smoked-salmon, driven from a browser.

**Hardlinked per-tracker folders.** One release, two trackers, two save paths, one copy of the bytes.

**Everything configured in the UI.** No config file to write. 82 settings on the settings page, 16 of which can be
tested against the real service rather than checked for being non-empty.

---

## Before you get excited

> [!WARNING]
> **This project was built with AI.** Most of the codebase was written with heavy help from an LLM and has had no
> external review. It holds a Deezer session credential, spends your tracker API budget, and posts to your tracker
> accounts. Read the code before you point it at an account you care about.

Three limits are worth knowing before you invest an evening:

1. **Downloads need a paid Deezer account.** An ARL from a free account authenticates fine and downloads nothing. The
   Deezer test under Settings reports whether the account holds a streaming licence, precisely because a valid ARL
   without one looks identical until you try.
2. **Hardlinks cannot cross filesystems.** If your downloads and your seeding directory are on different volumes, you
   get a second full copy of every release or a loud failure — your choice, but not a third option. See
   [Seeding and Hardlinks](Seeding-and-Hardlinks).
3. **Parts of this have never run against the real thing.** The download chain, the channel scraping and live tracker
   calls under real rate limits are the untested surfaces. Expect the download path to break first when Deezer changes
   something.

---

## Do not expose this to the internet

The UI can spend your tracker API budget, read your authenticated Deezer session, and start uploads to your tracker
accounts. The shipped compose binds to `127.0.0.1` for that reason. Reach it over a VPN or an SSH tunnel rather than a
port forward.

---

## Credit and licence

Built on [smoked-salmon](https://github.com/smokin-salmon/smoked-salmon) `0.10.0`, whose tagging, spectral,
transcoding and Gazelle upload machinery this uses under
[Apache-2.0](https://github.com/MonkeyGoneWIld/Lox/blob/main/LICENSE). Lox is not affiliated with that project and is
not maintained by it — please do not take problems here to them.

Everything Deezer-shaped, the web UI, the tracker budget, the checker and the per-tracker seeding layout are Lox's.
