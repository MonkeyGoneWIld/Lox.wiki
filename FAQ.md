# FAQ

---

### Is this safe to point at my tracker account?

It uploads to your account, spends your API budget and can file lossy-master reports. It was written mostly by an LLM
and has had no external review. Read the code, do your first uploads as dry runs, and decide for yourself.

The parts most likely to bite are the ones that talk to something outside the app — the download chain, the channel
scraping, and live tracker calls under real rate limits. None of those has been exercised against the real thing at
any length.

### Will it get me rate-limited?

Every tracker call goes through one gateway that spends from a token bucket, spaces calls apart, pauses when switching
trackers, and benches a tracker after repeated failures. A scan that would overdraw the budget stops early and keeps
its place.

The defaults are conservative **guesses**, not measured limits. Tune them to what your trackers actually allow.

### Does it contact trackers in the background?

Only one thing does: re-confirmation of queue rows past a configurable age, one at a time, and only while nothing else
is running. Set **Confirm a queue row again after** to `0` to turn it off entirely.

Nothing else runs on a timer. Everything else costs budget only when you press a button that says so.

### Can I use it with only one tracker?

Yes. Sections for trackers you have not configured are hidden, and the request filters adapt to whichever tracker is
selected.

### Do I need a paid Deezer account?

For downloads, yes. A free account's ARL authenticates perfectly and downloads nothing. For FLAC you need a lossless
tier. The Deezer test reports whether the account holds a streaming licence, because that is the difference you cannot
otherwise see until a download fails.

Search and charts work without an ARL at all.

### Is this a deemix fork?

No. deemix is GPL-3.0 and none of its code is used here — the UI resembles it, it does not reuse it.

Lox is built on [smoked-salmon](https://github.com/smokin-salmon/smoked-salmon) `0.10.0` (Apache-2.0), whose tagging,
spectral, transcoding and Gazelle upload machinery it uses. Everything Deezer-shaped, the web UI, the tracker budget,
the checker and the seeding layout are Lox's.

### Can I take Lox problems to the smoked-salmon maintainers?

Please do not. Lox is not affiliated with that project and is not maintained by it. If you want the supported,
reviewed thing, use [smokin-salmon/smoked-salmon](https://github.com/smokin-salmon/smoked-salmon).

### Why is metadata Deezer-only?

Because the pipeline starts from a Deezer release, and a metadata scrape from a different source describes a
different object. Bandcamp, Beatport, Discogs, iTunes, JunoDownload, MusicBrainz, Qobuz and Tidal are disabled as
*sources* — but several are still consulted to verify track counts when deciding whether a release can fill a request.

### Do I have to write a config file?

No. In Docker, the compose supplies the handful of bootstrap values and everything else is set in the UI and stored in
`settings.toml`. Outside Docker, a `config.toml` is read if present but never written to.

### Where do settings live, and what overrides what?

Settings page → `settings.toml`. Environment → bootstrap values. `config.toml` → everything the other two do not set.

Precedence: **Settings page wins over the environment, which wins over `config.toml`.** So a stale mounted config file
cannot override a deployment.

### Why did a wrong setting not stop it from starting?

Because the place to fix it is the settings page, and exiting on the way up means never reaching that page. lox starts,
shows a banner naming what is wrong, and refuses the operations that need it with a message pointing at the setting.

Only a bad bind address and an auth token under 16 characters stop startup.

### Why must downloads and seeding be on one filesystem?

Hardlinks cannot cross filesystems. A hardlink is a directory entry pointing at an inode, and inode numbers only mean
anything within one filesystem. There is no Docker setting or mount option that changes this.

See [Seeding and Hardlinks](Seeding-and-Hardlinks).

### Can I expose this to the internet?

Do not. It holds a Deezer session credential, can spend your tracker budget and can upload to your tracker accounts.
The shipped compose binds to `127.0.0.1`. Use a VPN or an SSH tunnel.

### What is `LOX_AUTH_TOKEN` for if I sign in with a password?

Scripts and the healthcheck. It is accepted as an `X-Auth-Token` header or a `?token=` query parameter. People sign in
with an account created on first use, and leaving the token empty is fine.

### Are my credentials in the logs?

No. Everything is redacted **at the formatter**, so ARLs, session cookies, API keys and webhook URLs never reach disk
— in debug mode as much as any other. The log and the diagnostics bundle are both safe to share.

They *are* in `settings.toml` in plain text, so encrypt your backups.

### Why does the lossy-master prompt ignore auto-answer?

Because auto-answering "no" asserts something about a release nobody looked at, to a tracker that takes lossy-master
reports seriously. The spectrals are rendered right above the question so it is answerable there, and `[a]bort` is a
legitimate answer.

### What does a dry run actually skip?

Posting to the tracker, filling a request, filing a lossy-master report, editing a description, handing over to a
torrent client, uploading images, and copying the URL to the clipboard.

Everything else happens for real — including the downconversion, whose output is **kept** so you can look at it. See
[Uploading → Dry run](Uploading#dry-run).

### Why does the queue show fewer rows than the check found?

The queue rule is a display filter, not a delete. Everything a check found is kept; the rule decides which of it is
worth acting on, and it is applied when the queue is drawn. Widen it and the rows come straight back — nothing is
re-checked and nothing was thrown away.

### What is the difference between Remove and Blacklist?

**Remove** drops the row; a future scan can find it again. **Blacklist** drops it and remembers the decision, so it
does not come back.

### Why are the request filters different on RED and OPS?

Because the two sites are different, despite looking identical. The parameter names differ and so do the numeric IDs
behind the labels — media `WEB` is 7 on RED and 1 on OPS. A shared table would not fail; it would succeed with the
wrong filter and report nothing unusual. See [Requests](Requests#finding-requests).

### Why is request fetching measured in pages?

Each page is one tracker call and holds 25 requests, and neither site takes a page-size parameter. Pages are the unit
the cost is actually measured in, so that is the unit the UI asks in — with the cost shown next to the button.

### Can I run it without Docker?

Yes. Python 3.11+, plus `sox`, `flac`, `lame` and `mp3val` on PATH. ffmpeg is not needed — audio processing uses PyAV,
which ships as a Python package.

```bash
uv tool install git+https://github.com/MonkeyGoneWIld/Lox
```

### Does the CLI still work?

Every upstream command is unchanged, and `lox up <path>` still uploads a folder. See [Command Line](Command-Line).

### Why is there no "copy uploaded URL to clipboard" setting?

It copies to the clipboard of the machine the **server** runs on, which for anyone using the web UI is not the machine
they are sitting at. It still works from `config.toml` for command-line use.
