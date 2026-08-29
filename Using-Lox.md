# Using Lox

The sidebar has two groups, and only one of them is in order.

**Find work** — Search, Browse, Scan, Requests. Four different ways to arrive at "this release might be worth
uploading". Any of them can start you off.

**Pipeline** — Queue, Downloading, Uploading. Three stages one release passes through, in order, with their counts
always on screen. Nothing reaches 3 without passing 2.

Below them, always visible: the Deezer status dot and the remaining tracker budget per tracker.

---

## The rule underneath everything

**Trackers are only contacted when you press a button that says so.**

Search, Browse, album metadata, FLAC checks and downloads never touch a tracker. Only a check, a scan, a request
fetch, an upload, and background re-confirmation of stale queue rows do. See
[what costs budget](Tracker-Setup#what-costs-budget-and-what-does-not).

---

# Find work

## Search

![Deezer search results](https://raw.githubusercontent.com/MonkeyGoneWIld/Lox/upgrade/docs/screenshots/search.jpg)

Deezer search for an album, track or artist. The All/Albums/Tracks/Artists control is a **filter, not a mode** —
searching a name and being shown only albums hides the thing you wanted when it was an artist.

Open any album for its track listing, and check it against your trackers from there. Tick several releases across
search, browse and artist pages and a batch bar appears for acting on all of them at once.

## Browse

![Deezer channels and genres](https://raw.githubusercontent.com/MonkeyGoneWIld/Lox/upgrade/docs/screenshots/browse.jpg)

Deezer's own channels, charts by genre, and editorial new releases.

Channels are read out of the page's `__DZR_APP_STATE__` — the surface deemix never exposed. Any channel module can be
sent to the Scan tab with one click, which is how a browse turns into a saved routine.

## Scan

![Saved searches and scan filters](https://raw.githubusercontent.com/MonkeyGoneWIld/Lox/upgrade/docs/screenshots/scan.png)

The Scan tab takes Deezer links — a playlist, a channel module, an artist, an album — one per line, expands each into
the albums it holds, and checks every album against the trackers you picked.

**Saved searches** keep those links so a scan becomes a one-click routine. Set one up for new releases in your genre,
press **Scan**, and it works through everything that comes out without stopping to ask you to confirm a list you did
not choose. Scanning several saved searches at once is one scan over all of them.

**Scan filters** rule releases out *before* any tracker is contacted, so they cost nothing and save budget:

- **Fewer tracks than** — `0` checks every album, singles included
- **Released before / after** — a window, defaulting to `2025-01-01` onwards, which rolls forward
- **Looked up more than** — anything checked more recently is skipped; anything older is looked up again

These apply to **scanning only**. Requests, searches and anything you check by hand ignore them.

A scan that would overdraw the tracker budget **stops early and keeps its place**. Re-run it later and it continues.

## Requests

![Per-tracker request filters](https://raw.githubusercontent.com/MonkeyGoneWIld/Lox/upgrade/docs/screenshots/requests.png)

Search open requests on a tracker, then look each one up on Deezer automatically. Covered in full in
[Requests](Requests).

---

# What a check tells you

A check searches the tracker, opens each candidate torrent group, and reports what it found — **including the groups
it rejected and why**:

```
RED · not on tracker · 4 call(s), 2 search(es) · artist page
  ├─ Ana Vidal — Nocturne Variations (Remixes) (2026)   title mismatch (0.81)     WEB FLAC Lossless
  └─ Anna Vidale — Nocturnes (2019)                     artist mismatch           CD FLAC Lossless
OPS · not on tracker · 2 call(s), 1 search(es)
  └─ Ana Vidal — Nocturne Variations (2026)             no WEB FLAC in group      CD MP3 320
```

Every group is a link. Open them, confirm the checker got it right, then act.

The near misses are the point. A "missing" verdict is only trustworthy if you can see what it looked at — and the
three rejections above are three genuinely different situations: a different release by the same artist, a different
artist entirely, and the right release in the wrong format.

The call count is shown because it is what you are spending.

---

# The pipeline

## 1. Queue

![The upload queue](https://raw.githubusercontent.com/MonkeyGoneWIld/Lox/upgrade/docs/screenshots/queue.png)

Everything a check found to be missing, with per-tracker badges saying which trackers want it and where the row came
from.

**Everything a check found is kept.** The queue rule decides which of it is worth showing — missing from any tracker,
from every tracker, from one named tracker, or missing from one and already on the others. The rule is applied when
the queue is drawn, so **widening it brings rows straight back**: nothing was re-checked and nothing was thrown away.

Actions on the queue:

- **Download & upload selected** — the whole pipeline
- **Download selected** — stop after the download and decide later
- **Re-check on trackers** — spends budget to confirm a row is still missing
- **Remove** — drop the row; a future scan can find it again
- **Blacklist** — drop it *and* remember the decision, so it does not come back on the next scan. The Blacklist tab
  lists what is on it and what each entry actually was.

Rows past the configured age are re-confirmed in the background, one at a time, only while nothing else is running —
because a queue row asserts nobody has uploaded the release yet, and that stops being true without anyone telling you.

## 2. Downloading

With an ARL set, downloads happen in-process: stream URLs resolved through Deezer's media API, the Blowfish-striped
payload decrypted as it streams, tags and cover art written from the Deezer metadata.

The result is a plain release folder the upload flow already understands, so nothing about the upload path depends on
the download having come from lox.

A download that came back below your preferred quality stops and asks whether to keep it or throw the folder away —
unless you turned that off. A failed download's folder can be deleted from the UI.

## 3. Uploading

![Spectrals and a prompt in the upload console](https://raw.githubusercontent.com/MonkeyGoneWIld/Lox/upgrade/docs/screenshots/uploading.jpg)

The Uploading tab lists release folders that are ready to go, filterable by name, track count, size and age.

Pick which trackers to upload to, tick **Dry run** to rehearse, and press **Upload**. The console streams everything
the pipeline prints, and prompts that need a human — the lossy-master question, the metadata form — appear there and
are answered there.

Covered in full in [Uploading](Uploading).

### Upload history

![Upload history](https://raw.githubusercontent.com/MonkeyGoneWIld/Lox/upgrade/docs/screenshots/upload-history.png)

Every upload this install has run: what it posted as, which trackers took it, which request it filled, and everything
it printed on the way.

Kept because **an upload cannot be run again to find out what it did**. Dry runs are in here too, marked as such.

---

# A typical session

1. **Scan** a saved search for new releases in a genre you upload.
2. Read the results, including the rejections, and let the queue rule filter them.
3. On the **Queue**, blacklist the things you do not want so they stop coming back.
4. Select the rest and **Download & upload**.
5. Answer the lossy-master prompt on the **Uploading** tab when it appears.
6. Check **Upload history** for anything that failed on one tracker but not another.
