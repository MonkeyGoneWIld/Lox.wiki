# Uploading

What the pipeline does, what a dry run does instead, and how to answer the questions it asks.

---

## The Uploading tab

Two tabs: **Ready to upload** and **Upload History**.

*Ready to upload* lists the release folders under your download directory, with track count, size and how long ago
they finished, each column filterable. Pick the trackers, tick the options, press **Upload**.

| Control | Notes |
|---|---|
| **Upload to** | Which trackers this goes to. Numbered, and the order is the order they are posted in. |
| **Drag to reorder** | Change which tracker gets it first. |
| **Dry run** | Rehearse the whole thing. See below. |
| **Auto-answer prompts** | Answers yes to questions during the upload. The lossy-master question asks anyway. |
| **Refresh folders** | Re-read the download directory. |
| **Delete selected** | Remove a release folder you have decided against. |

The line under the buttons tells you whether linking is on and where the per-tracker folders are going.

---

## What the pipeline does

For one release, in order:

1. **Read the files** — tags, audio properties, track listing, integrity
2. **Metadata form** — Deezer's metadata, presented for you to correct
3. **Rename** — folder and files, per the [naming templates](Settings-Reference#naming)
4. **Spectrals** — generated with SoX, and shown to you
5. **The lossy-master question** — see below
6. **Cover art** — fetched if the release has none, then uploaded to your image host
7. **Descriptions** — torrent and group descriptions assembled
8. **Hardlinks** — per-tracker folders created, see [Seeding and Hardlinks](Seeding-and-Hardlinks)
9. **`.torrent` creation** — one per tracker, each with that tracker's announce URL
10. **Duplicate check** — optionally, one more search immediately before posting
11. **Post** — to each tracker in turn
12. **Fill the request** — if one was matched and attached
13. **Hand to the torrent client** — with the right save path and category per tracker

### Prepared once, offered to every tracker

A release is prepared **once** and offered to each tracker that wants it: one transcode, one set of spectrals, one
metadata form, one set of descriptions. Only the `.torrent` and the post itself are per-tracker.

A tracker refusing the post does not stop the others. The upload history records what each one did separately.

---

## Prompts

Some steps need a human. In the web UI the question appears in the upload console and you answer it there — the same
prompts the CLI asks, bridged to the browser.

![The lossy-master prompt with spectrals](https://raw.githubusercontent.com/MonkeyGoneWIld/Lox/upgrade/docs/screenshots/uploading.jpg)

### The lossy-master question

> Is this release lossy mastered? `[y]es, [N]o, [r]eopen spectrals, [a]bort, [d]elete music folder`

The spectrals are rendered above it — full view and zoomed — so the question is answerable from the same screen.

**This one always asks, even with auto-answer on.** Auto-answering "no" would assert something about a release nobody
looked at, to a tracker that takes lossy-master reports seriously. If you genuinely cannot tell, `[a]bort` is a better
answer than a guess.

Answering yes files a lossy-master report as part of the upload — skipped on a dry run.

### The metadata form

Deezer's metadata, presented for correction before anything is posted: artists and their roles, edition, year, label,
catalogue number, tags. Errors it can detect are shown inline, and answerable from the form itself.

Genres listed under **Genres to drop** are removed from every scrape before the form reaches you.

---

## Dry run

```bash
lox up "/music/Ana Vidal - Nocturne Variations" --dry-run
```

Or tick **Dry run** on the Uploading tab, or turn it on permanently under Settings → Uploading.

**Everything runs** — tagging, renaming, spectral generation, cover handling, description assembly, hardlinking,
`.torrent` creation — **except the steps you cannot take back**:

| Step | Dry run |
|---|---|
| Post the torrent to the tracker | skipped, prints the payload it would have sent |
| Fill a request | skipped — it rides along with the upload |
| File a lossy-master report | skipped |
| Edit a torrent description | skipped |
| Transfer to seedbox / add to download client | skipped, prints the save path and category it would have used |
| Upload cover art and spectrals to an image host | skipped, stand-in links on `dry-run.invalid` |
| Copy the URL to your clipboard | skipped |

Everything else happens **for real**, because those are the parts worth checking before a real run:

- The files are tagged and the folder is renamed.
- The downconversion runs and its output is **kept** — listed on the result with a Delete button, rather than removed
  before you can look at it.
- The descriptions are **printed in full**, not summarised as a character count. Reading them is the point of
  rehearsing.
- The `.torrent` is written so you can inspect it, but its comment is left blank rather than stamped with a URL
  containing a placeholder torrent ID.

Dry runs appear in the upload history marked as such.

> [!TIP]
> Do your first upload as a dry run, and do one again after changing naming templates or description settings.

---

## Downconversion

A FLAC release can be transcoded to MP3 and uploaded alongside the lossless version. The transcode runs once and is
offered to every tracker that wants it — the FLAC-only flag on a torrent-client entry is what stops MP3 versions
reaching a client that should not get them.

`upload.compression.flac_compression_level` only applies where lox **re-encodes** a file: recompressing a release, or
repairing a corrupt track. It does not touch files that are passed through.

---

## Upload history

![Upload history](https://raw.githubusercontent.com/MonkeyGoneWIld/Lox/upgrade/docs/screenshots/upload-history.png)

Every upload this install has run: what it posted as, which trackers took it, which request it filled, and everything
it printed on the way. Filterable by release, tracker, result and age.

It is kept because **an upload cannot be run again to find out what it did.** A failed post, a tracker that rejected a
duplicate, a description that came out wrong — the only record is what it printed at the time.

Rows are expandable for the full console output. Results are per-tracker: `2 posted`, `1 posted`, `OPS failed / RED
failed`, `nothing posted`, and `dry run` where it applies. A filled request shows the request number it went to.

---

## After the upload

With linking on, the release is seeding from the per-tracker folders and the original download is a duplicate. Turn on
**Delete the download once it is seeding** to have it removed automatically — it never applies to a dry run, and never
when no tracker took it.

Without that, the folder stays on the *Ready to upload* list, where **Delete selected** removes it.
