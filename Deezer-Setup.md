# Deezer Setup

Everything Deezer-shaped runs off one credential: the **ARL**.

---

## What the ARL is

A cookie from a logged-in Deezer session. It is a **full session credential** — anyone holding it is logged into your
account, can see your library, and can change your settings. Treat it exactly as you would the password.

It is what lox uses for:

- **Downloads** — resolving stream URLs through Deezer's media API
- **Channel browsing** — the Browse tab reads channels out of the page's `__DZR_APP_STATE__`
- **FLAC and availability checks** — whether every track of a release is lossless and streamable in your region

Without one, Search and the charts still work. Everything above does not.

---

## Getting it

1. Log into [deezer.com](https://www.deezer.com) in a browser.
2. Open developer tools (F12).
3. **Application** (Chrome) or **Storage** (Firefox) → **Cookies** → `https://www.deezer.com`.
4. Find the row named `arl` and copy its **value** — a long hex string, not the name.

Paste it into **Settings → Accounts → Deezer → ARL cookie** and press **Test**.

> [!TIP]
> Copy it from a browser profile you are not going to sign out of. Signing out invalidates the ARL, and so does
> changing the account password.

---

## What the test tells you

The Deezer test logs in with the ARL and reports two things:

1. **The account name** — proof the credential works at all.
2. **Whether the account holds a streaming licence** — proof it can actually download.

The second one is the point. A free Deezer account produces a completely valid ARL that authenticates perfectly and
downloads nothing. The two failure modes look identical until you try to download, so the test separates them for you.

For FLAC you need a tier that includes lossless streaming. A lower paid tier authenticates and serves MP3, which is
what the quality settings below are about.

The sidebar shows a Deezer status dot at all times, with the account region beside it.

---

## Download settings

All under **Settings → Accounts → Deezer**.

### Preferred quality

`FLAC`, `MP3_320` or `MP3_128`. FLAC unless you have a reason.

### Accept lower quality if unavailable

Off by default. With it off, a release Deezer will not serve as FLAC **fails** rather than downloading something else.
With it on, lox takes what it can get.

Either way you are asked before a lower-quality download is kept — see the next setting.

### Ask before keeping a lower-quality download

On by default. A download that came back below your preferred quality stops and asks: keep it, or throw the folder
away.

This matters because a FLAC-shaped upload that is silently MP3 underneath is the sort of thing that gets an account
looked at. Turning it off keeps the download without asking.

### Simultaneous track downloads

1–8. Higher is faster until Deezer starts refusing, which it does under load. The default is a reasonable place to
stay.

### Download directory

Optional. Blank means downloads land in the main download directory from **Settings → Files → Paths**, which is what
you want unless Deezer downloads specifically need to go somewhere else.

---

## Region and availability

Deezer's catalogue differs by region, and a track that is not streamable in yours cannot be downloaded from your
account.

This is why **every track streamable in your region** is one of the gates a release must clear before it counts as a
request fill — a release that looks complete on the album page and turns out to be half-unavailable at download time
would otherwise fill a request with a broken upload. The check is free: it costs no tracker budget.

---

## When it stops working

An ARL expires when you sign out of the browser it came from, when the account password changes, and sometimes for no
reason Deezer will explain. The symptom is downloads failing and the Browse tab going empty while Search still works.

Fix: get a fresh ARL by the same route and paste it in. Nothing else needs to change.

If downloads specifically are failing while the test passes, see
[Troubleshooting → Downloads fail](Troubleshooting#downloads-fail-but-the-deezer-test-passes). The download chain is
the least-exercised part of this project and the first thing to break when Deezer changes its media API.
