# Tracker Setup

Credentials for RED, OPS and DIC, and the budget that stops lox from getting you rate-limited.

---

## Credentials

**Settings → Accounts → RED / OPS / DIC.**

### API key (preferred, RED and OPS)

Generate one in your tracker profile's settings with **upload privileges**. An API key does not expire when you sign
out of a browser, which is the entire argument for preferring it.

### Session cookie (fallback, and the only option on DIC)

From developer tools → Cookies on the tracker site. It stops working when you sign out or the session expires, at
which point uploads start failing with an auth error.

DIC does not support API key authentication, so it is session-cookie only.

### Test connection

Each tracker section has a **Test** button. It calls `index`, reports your username, and says **which credential
authenticated** — API key or session cookie. That last part matters: with both filled in, the test tells you which one
is actually being used, so a stale cookie masquerading as a working setup gets caught.

### Torrent output directory (optional)

Per tracker, if that tracker's `.torrent` files should go somewhere of their own. Blank uses the one under
**Settings → Files → Paths**.

---

## You do not need all three

Everything works with one tracker. The queue rules exist so that having two is a decision rather than a problem — see
[what reaches the queue](Settings-Reference#what-reaches-the-queue).

Sections for trackers you have not configured are hidden from the settings page, and the request filters adapt to
whichever tracker is selected.

---

## The tracker budget

**Settings → Accounts → Tracker budget.**

RED and OPS have small API budgets and punish bursts with hours-long lockouts. Every tracker call in lox goes through
one gateway that:

- spends from a **token bucket** — a hard ceiling of calls per rolling window
- **spaces calls apart** — a minimum gap between two calls to the same tracker
- **pauses when switching** between trackers
- opens a **circuit breaker** after repeated failures, benching that tracker for a cooldown

The remaining budget per tracker is shown in the sidebar at all times.

| Setting | Default | What it does |
|---|---|---|
| Calls allowed per window | 120 | Hard ceiling. A check refuses to start rather than overdraw it. |
| Window length | 600s | The rolling window the ceiling applies over. |
| Minimum gap between calls | 2.0s | Spacing between two calls to the same tracker. |
| Pause when switching tracker | 5.0s | Applied when a scan moves from RED to OPS or back. |
| Failures before a tracker is benched | 3 | Consecutive failures that trip the breaker. |
| Bench duration | 300s | How long a benched tracker is left alone. |

> [!IMPORTANT]
> **These defaults are conservative guesses, not measured limits.** Nobody published the real numbers. Tune them to
> what your trackers actually allow, and err low — the cost of being wrong in one direction is a slow scan, and in the
> other it is a lockout.

### What a scan does when the budget runs low

It **stops early and keeps its place** rather than blowing the limit. Re-run it later and it picks up from where it
stopped. A check that cannot start at all says so instead of failing halfway through.

---

## What costs budget, and what does not

This is the thing to internalise: **trackers are only contacted when you press a button that says so.**

**Free — no tracker call at all:**

- Deezer search, Browse, charts, channels
- Album metadata and track listings
- FLAC and availability checks
- Downloads
- Expanding a saved search into its albums
- Drawing the queue, filtering it, applying a queue rule
- Everything after a request has been fetched: the Deezer search, the scoring, the track-count cross-check

**Costs budget:**

- **Check RED / Check OPS / Check all** on an album — a search plus one call per candidate torrent group
- A **Scan**, which is that same check once per album that survived the scan filters
- **Fetching requests** — one call per page of 25
- The **upload itself**, and the duplicate check immediately before it
- **Background re-confirmation** of stale queue rows, one at a time, only while nothing else is running

The cost of a request fetch is shown next to the button in pages, because pages are the unit it is actually measured
in.

---

## Reducing what you spend

- **Scan filters** rule releases out before any tracker is contacted — minimum track count, a release date window, and
  how long an existing answer stays trusted. A release already looked up inside the recheck window is skipped for
  free.
- **Fewer trackers per scan.** The Scan tab lets you pick which trackers a scan checks against.
- **Longer recheck windows.** An album whose answer is a month old is usually still correct.
- **Turn down background re-confirmation** — or off, with 0 — if you would rather spend the budget on new work.
