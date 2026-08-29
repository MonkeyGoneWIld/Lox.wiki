# Troubleshooting

Start with **Settings → Debug**. Turn on Debug mode, reproduce the problem, and read the log — it tails live on that
page. Everything is redacted at the formatter, so the log is safe to paste into an issue.

---

## The container will not start

Only two things stop startup. Everything else lets lox come up and show you a banner.

### `upload.web_interface.auth_token must be at least 16 characters`

Set a longer one or leave it empty:

```bash
openssl rand -hex 32
```

### Bad bind address

`LOX_HOST` should be `0.0.0.0` inside a container. `127.0.0.1` binds to the container's own loopback, which Docker's
port mapping cannot reach — the container runs and the port answers nothing.

### The port bind fails at random

Keep the **host** port below 32768. Ports in the ephemeral range can be transiently taken by an outbound connection,
so the same compose file works four times and fails the fifth.

---

## A banner says a path is wrong

lox reports what it found at the **nearest existing parent**, and the **uid it is running as**, because three
different problems produce the same "directory does not exist":

| What it actually is | Tell |
|---|---|
| Volume mounted from the wrong host path | The nearest existing parent is a mount point with unexpected contents |
| Volume mounted but empty | The parent exists and is empty when it should not be |
| Right directory, wrong uid | The parent exists and looks correct — the uid is the problem |

For the third, match `user:` in compose to the user that owns the media.

Remember that `LOX_*` directories are paths **inside the container** and must sit under a mounted volume. A path
outside every mount is created in the container's writable layer and vanishes on restart.

Anything set under **Settings → Paths** overrides the environment, so a wrong mount is fixable without redeploying.

---

## Deezer

### The test fails

The ARL has expired. Get a fresh one — Deezer → devtools → Application → Cookies → `deezer.com` → `arl`. Signing out
of that browser invalidates it, and so does changing the account password.

### The test passes but says no streaming licence

The account cannot download. A free Deezer account produces a valid ARL that authenticates and downloads nothing.
FLAC needs a lossless tier.

### Downloads fail but the Deezer test passes

The download chain — Deezer's media token flow and the Blowfish stream decryption — is the least-exercised part of
this project and the first thing to break when Deezer changes something. Turn on Debug mode and read what the media
API returned.

Check first:

- The account holds a streaming licence (the test says so)
- The release is available in your **region** — every track has to be streamable for you
- **Preferred quality** is not asking for FLAC on an account that cannot serve it

### Browse is empty but Search works

Search is Deezer's public API; Browse reads the channel page. An expired ARL breaks the second and not the first.

---

## Trackers

### A tracker is benched

The circuit breaker opened after consecutive failures — by default 3 — and that tracker is left alone for the
cooldown, 300 seconds by default. The sidebar shows it.

Usually the underlying cause is an expired session cookie or a tracker having a bad day. Run the tracker's **Test**.

### Everything is slow

That is the budget doing its job. 120 calls per 600 seconds with a 2-second minimum gap is deliberately conservative —
they are guesses, not measured limits. Tune them to what your trackers actually allow, in
[Settings → Tracker budget](Settings-Reference#tracker-budget).

### A scan stopped halfway

It ran low on budget and **kept its place** rather than overdrawing. Re-run it later and it continues from where it
stopped.

### The check says missing and the tracker has it

Read the rejected groups the check printed — that is what they are for. Common causes:

- The group exists but has **no WEB FLAC** in it, which for your purposes is the same as missing
- The tracker's spelling of the artist or title is far enough from Deezer's to fail the match
- It was uploaded between your check and your look

If lox got it genuinely wrong, the release page link in the rejection line is the evidence worth including in an
issue.

---

## Hardlinks and seeding

### The seeding layout test fails

The two directories are on different filesystems. In Docker this is usually two separate volume mounts — which are
two filesystems to the container **even when they are one filesystem on the host**. Mount their common parent as a
single volume instead. See [Seeding and Hardlinks](Seeding-and-Hardlinks#in-docker).

### Disk usage doubled

*Fall back to a real copy if linking fails* is on, and linking is failing. Turn it off so the failure is loud, then
fix the filesystem layout.

### The torrent client says files are missing

The **Save path** is the folder as **the client** sees it, which is not how lox sees it when either of you is in a
container. With *Separate folder per tracker* on, the content is in a per-tracker subfolder, so the save path needs
`{tracker}` in it:

```
/downloads/upload-music/{tracker}
```

### The client cannot read the files

uid mismatch. lox writes as the uid in `user:`; the client reads as its own. Make them match, or make the group
permissions work.

---

## Uploads

### It posted to one tracker and not the other

Expected behaviour — a tracker refusing does not stop the others. The upload history records each tracker separately,
and the console output for the failed one says why.

### Rejected as a duplicate

Somebody uploaded it between your check and your post. Turn on **Re-check for duplicates before posting** to narrow
that window, at the cost of one tracker call per upload.

### The lossy-master prompt will not stop asking

It is meant to. Auto-answer does not apply to it, because answering "no" automatically asserts something about a
release nobody looked at. `[a]bort` is a legitimate answer.

### The descriptions came out wrong

Do a **dry run**. It prints the descriptions in full rather than summarising them as a character count, precisely so
you can read them before they are posted.

---

## The UI

### It redirects to a setup page

No account exists yet. The first person to open the UI creates one. If you had an account, `accounts.toml` is missing
— check the config volume is mounted and `LOX_SETTINGS_DIR` points at it.

### It asks for the token repeatedly

The cookie is httpOnly and lasts 30 days. Repeated prompts usually mean the browser is rejecting it — over plain HTTP
to a hostname some browsers treat differently, or with cookies blocked for that origin.

### I forgot the password

Delete `accounts.toml` from the config volume and restart. The next person to open the UI creates the account — so do
it with the port closed.

---

## Getting help

Open an issue at [MonkeyGoneWIld/Lox](https://github.com/MonkeyGoneWIld/Lox/issues) with:

- what you pressed and what happened
- the relevant part of the log with Debug mode on
- whether the matching **Test** button passes

Settings → Debug offers both the log file and a **diagnostics bundle** for download. Everything is redacted at the
formatter, so ARLs, session cookies, API keys and webhook URLs are not in either.

> Please do not take Lox's problems to the [smoked-salmon](https://github.com/smokin-salmon/smoked-salmon)
> maintainers. Lox is not affiliated with that project.
