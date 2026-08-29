# Seeding and Hardlinks

The one part of the setup worth getting right before you upload anything.

---

## The problem

Uploading one release to two trackers needs two torrents pointed at two paths. Each tracker's `.torrent` has a
different infohash and expects its content at its own location, so the naive answer is two full copies of every
release.

## What lox does instead

It hardlinks — the same thing cross-seed does:

```
/data/media/deemix/
└── Ana Vidal - Nocturne Variations (2026) [WEB FLAC]/     ← the download
    ├── 01. Nocturne I.flac
    └── cover.jpg

/data/torrents/upload-music/
├── RED/
│   └── Ana Vidal - Nocturne Variations (2026) [WEB FLAC]/
│       ├── 01. Nocturne I.flac    → hardlink
│       └── cover.jpg              → hardlink
└── OPS/
    └── Ana Vidal - Nocturne Variations (2026) [WEB FLAC]/
        ├── 01. Nocturne I.flac    → hardlink
        └── cover.jpg              → hardlink
```

A hardlink is a second name for the same bytes on disk. A 500 MB release costs 500 MB no matter how many trackers it
goes to. Point your torrent client at the seeding directory and both torrents seed from their own folder.

---

## The constraint that matters

> [!WARNING]
> **Hardlinks cannot cross filesystems.** A hardlink is an entry in a directory pointing at an inode, and inode
> numbers are only meaningful within one filesystem. There is no way around this — not a Docker setting, not a mount
> option.

The seeding directory **must be on the same volume** as your downloads.

If it is not, lox fails loudly rather than silently making real copies. That is deliberate: the failure mode it is
protecting you from is an install that appears to work and quietly consumes twice the disk for months. You can turn
that off with *Fall back to a real copy if linking fails*, but do it knowingly.

### In Docker

Two separate volume mounts are two separate filesystems as far as the container is concerned, **even when they are the
same filesystem on the host**:

```yaml
# WRONG — two mounts, no hardlinks
volumes:
  - /mnt/tank/media/deemix:/downloads
  - /mnt/tank/torrents:/links
```

Mount their **common parent** as one volume instead:

```yaml
# RIGHT — one mount, hardlinks work
volumes:
  - /mnt/tank:/data
```

and then set the download directory to `/data/media/deemix` and the seeding directory to `/data/torrents/upload-music`.

This is the same layout the TRaSH guides recommend for the Servarr stack, and for the same reason.

### Verifying it

**Settings → Files → Seeding layout → Test.**

The test does not check whether the paths look plausible. It creates a **real hardlink** between the download
directory and the seeding directory and compares inodes. It either worked or it did not, and the answer arrives before
you have uploaded anything.

---

## Settings

**Settings → Files → Seeding layout.**

| Setting | Notes |
|---|---|
| **Hardlink releases per tracker** | The master switch. |
| **Seeding directory** | Where the per-tracker folders are made. Same filesystem as downloads. |
| **Method** | `hardlink`, `symlink` or `copy`. |
| **Separate folder per tracker** | On, `<link_dir>/RED/...`. Off, one shared folder — only workable with a single tracker. |
| **Delete the download once it is seeding** | See below. |
| **Fall back to a real copy if linking fails** | Leave off. |

### Method

**`hardlink`** unless something in your setup cannot follow them.

**`symlink`** for the rare client or filesystem that will not do hardlinks. Symlinks cross filesystems, but the link
breaks if the download is moved or deleted, and some clients refuse to seed from them.

**`copy`** means a second full copy of every release, which is the thing this whole feature exists to avoid. It is
there for completeness.

### Delete the download once it is seeding

Off by default. With it on, after a **successful** upload the original download is removed — the release is already
seeding from the linked folders, so the download is a duplicate that would otherwise sit on the Uploading list for
ever.

Three guards, all of them absolute:

- only ever applies with **linking on**
- **never** on a dry run
- **never** when no tracker took it

---

## Handing it to a torrent client

**Settings → Files → Torrent client.** qBittorrent, Transmission, Deluge and ruTorrent are supported.

**Test connection** connects to every configured client and reports its version, before you save.

### The save path is the client's path, not lox's

The single most common mistake after the filesystem one.

The **Save path** field is the folder the client should load the release from, **spelled the way the client sees it**.
If lox is in a container and qBittorrent is in a different container, the same directory has two different names, and
the one lox uses is not the one to type here.

| | Sees the release at |
|---|---|
| Host | `/mnt/tank/torrents/upload-music/RED` |
| lox container | `/data/torrents/upload-music/RED` |
| qBittorrent container | `/downloads/upload-music/RED` |

Type the third one.

Leaving Save path **blank** derives it from the seeding directory, which is right when both programs see the same
paths and wrong when they do not.

### `{tracker}` expansion

Both **Save path** and **Category or label** accept `{tracker}`, which expands to `RED`, `OPS` or `DIC`. With
*Separate folder per tracker* on, the content lives in a per-tracker folder, so the save path has to match or the
client will not find the files:

```
Save path:  /downloads/upload-music/{tracker}
Label:      upload-music-{tracker}
```

One entry then serves every tracker with the right save path and the right category.

### One entry per tracker instead

The **Handles** field restricts an entry to a single tracker. Useful when different trackers go to different clients,
or to different machines.

### Files on another machine

Set **The files are** to *on another machine — copy them there first* and lox copies with rclone before adding the
torrent. Give it the remote's name as rclone knows it (without the colon), plus any extra arguments to pass to
`rclone copy`.

Note that this is a genuine copy over the network, so the disk-space argument for hardlinks does not apply to the
remote end.

### FLAC only

Skip this client for MP3 downconversions — useful when transcodes go somewhere else, or nowhere.

---

## Permissions

The container's uid needs read and write on both directories, and your torrent client needs to be able to read what
lox wrote.

Matching `user:` in compose to the user that owns your media and runs the client is the simplest way to get this
right. A uid mismatch shows up as a directory that "does not exist" when it is plainly there — `isdir()` returns False
for a directory owned by a uid you are not running as, exactly as it does for one that is genuinely missing. lox
reports the uid it is running as so the two can be told apart.
