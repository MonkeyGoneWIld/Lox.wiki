# Requests

Search open requests on a tracker, look each one up on Deezer, and fill the ones that genuinely match.

---

## The flow

1. **Find requests** — search RED or OPS with that tracker's own filters, or paste request IDs and URLs directly.
2. **Deezer lookup** — for each request, lox searches Deezer, scores the candidates, and applies the gates below.
3. **Read the outcome** — every lookup is kept with its verdict and the reason for it.
4. **Fill** — a matched release goes through the normal pipeline, and the request is attached to the upload.

Only step 1 costs tracker budget. Everything after the request has been fetched — the Deezer search, the scoring, the
track-count cross-check — is free.

---

## Finding requests

![Per-tracker request filters](https://raw.githubusercontent.com/MonkeyGoneWIld/Lox/upgrade/docs/screenshots/requests.png)

The filter form is **built from whichever tracker is selected**, because the two do not agree.

Both run Gazelle and both search pages look identical. They are not. The parameter names differ, and — the part that
quietly ruins a search — so do the numeric IDs behind the labels:

| Label | RED | OPS |
|---|---|---|
| Media `WEB` | 7 | 1 |
| Encoding `Lossless` | 8 | 0 |
| Encoding `320` | 7 | 5 |
| Release type `Demo` | 17 | 10 |
| Tag mode | `tags_type=0\|1` | `tag_mode=any\|all` |

A single shared table would not fail on one of them. It would **succeed with the wrong filter**: ask OPS for WEB using
RED's ID and you get DAT, with no error anywhere.

So `lox/checker/request_filters.py` holds one vocabulary per tracker, transcribed from their live search pages rather
than from the Gazelle source, so it matches what those sites are actually running.

The differences go further than IDs, and the form mirrors them:

- **RED alone** offers *include old* and *search descriptions*
- **OPS alone** offers a *bounty range*
- RED calls the group **Bitrates**; OPS calls it **Encoding** — the page says whatever the site you are searching says
- RED orders the groups formats, bitrates, media; OPS orders them media, formats, encoding
- RED's category row has no *All* and starts clear; OPS's ticks them. On RED, leaving them clear *is* how you ask for
  everything
- A tracker with no entry in that table — DIC — gets only the filters that need no IDs, and the UI says so rather
  than offering options that would search for the wrong thing

### Pages, not results

Each page of results is one tracker call and holds **25 requests**. Neither site takes a page-size parameter, so the
fetch size is chosen in **pages** — the unit the cost is actually measured in — with that cost shown next to the
button.

### Pasting specific requests

Under *Or paste specific requests*, give it request IDs, request URLs, or a `.txt` file of them. Each one is fetched
individually.

---

## The gates

For each request, lox searches Deezer, scores the candidates, and then rejects the best one unless it clears **every**
gate independently:

| Gate | Rule |
|---|---|
| **Artist score** | ≥ 0.50 |
| **Title score** | ≥ 0.40 |
| **Combined** | ≥ minimum match confidence (0.70 by default) |
| **Track count** | Exact match, when it can be determined |
| **Availability** | Every track streamable in your region |
| **FLAC** | All tracks lossless, when the request is FLAC-only |
| **External sources** | Discogs, MusicBrainz, Bandcamp, Beatport, Qobuz, Tidal, Apple Music and Metal-Archives must agree on the track count |

The combined score weights artist at 0.60 and title at 0.40, but the two floors are checked **first and separately**.

That is the design decision worth understanding: **a great artist score cannot rescue a poor title score.** A weighted
average alone would happily match "Ana Vidal — Nocturne Variations" against "Ana Vidal — Nocturnes" on the strength of
the artist being perfect. Filling a request with the wrong edition is worse than not filling it, so each dimension has
to stand on its own.

### Why the external sources matter

Deezer's track count for a release is Deezer's. A deluxe edition with three bonus tracks, a regional edition missing
one, a single-disc rip of a double album — all of them look like plausible matches on artist and title alone.

Cross-checking the count against sources that had nothing to do with the request is what catches those. The more
verification sources you configure under **Settings → Accounts → Verification sources**, the fewer wrong editions get
through. None of them is used as a metadata *source*; they are consulted for the count and nothing else.

---

## Reading the outcomes

![Request lookup history](https://raw.githubusercontent.com/MonkeyGoneWIld/Lox/upgrade/docs/screenshots/requests-history.png)

Every request lox has looked up is kept with its result, filterable by tracker, outcome, year, bounty and age.

| Outcome | Meaning |
|---|---|
| **Can be filled** | A Deezer release cleared every gate. Ready to download and upload. |
| **Uploaded to RED, OPS** | Already done, with the trackers that took it. |
| **Nothing usable — no Deezer results** | The search found nothing at all. Usually something Deezer does not carry. |
| **Nothing usable — no confident Deezer match** | Candidates existed; none cleared the gates. The best score is shown. |
| **Nothing usable — you said this release does not fill this request** | You rejected the match by hand, and the answer is remembered. |

The tracker badges say what each tracker's state is for the matched release — `RED missing`, `OPS has it`,
`already on tracker` — so a fillable request that is already on the tracker you would upload to is visible as such.

### How long an answer is trusted

**Look up a request again after** — on the Requests tab, default 6 months. Anything checked more recently is skipped;
anything older is looked up again. `0` keeps an answer for good.

Nothing in the queue consults this, and a queue row you re-check by hand is always re-checked.

---

## Filling a request

A matched release goes through the normal pipeline — download, tag, spectrals, upload — and the request is attached
to the upload rather than filled as a separate step.

Two related settings under **Settings → Uploading → Requests and duplicates**:

- **Offer to fill a request** (on) — during any upload, searches the tracker for open requests this release would
  fill, and offers to attach one. This applies to every upload, not just ones that started from the Requests tab.
- **Ask even when nothing matched** (off) — so a request the search missed can still be filled by pasting its id.

A request search that finds nothing does not stop the upload.

On a **dry run** the fill is skipped along with the post it rides on, and the upload history records which request it
would have filled.

---

## Tuning the confidence threshold

**Settings → Uploading → Requests and duplicates → Minimum request match confidence**, default `0.70`.

Raising it means fewer fills and more manual review. Lowering it means more fills and more chances to attach the wrong
edition to somebody's request.

The two per-dimension floors (0.50 artist, 0.40 title) are not configurable, because they are what stops one strong
dimension from carrying a weak one — which is the failure this whole scheme exists to prevent.
