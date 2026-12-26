# 🎂 Birthday page — the complete GitHub guide

Everything (photos, voice notes, …) lives in **one folder called `birthday`** in the **root** of the repo,
right next to `index.html`.

```
your-repo/
├── index.html
├── birthday-page.html             ← the birthday page (opens on the birthday, or with TV code 2001)
└── birthday/
    ├── cover/      matty.png
    ├── photos/     1.jpg  2.png  3.mp4  4 …   (photos AND clips)
    ├── special/    scrolling.mp4              (plays the first 7 s of the special song)
    ├── restore/    old.jpg
    ├── voices/     nef.mp3
    ├── gifs/       Moudir.gif   Cosmo.gif   (names must match CONFIG.telegrams, capitals included)
    ├── songs/      song1.mp3  song2.mp3 …   (the songs dedicated to Matty — played by the cassette)
    └── music/      theme.mp3                (background music that plays when the page opens)
```

---

## 1 · Page map: which file shows up where

Sections are listed **in the order they appear on the page**.

| # | Section on the page | Put the file here | Used for | Text you edit in `CONFIG` |
|---|---|---|---|---|
| 0 | **Newspaper cover** (top) | `birthday/cover/matty.png` | Big cut-out of Matty | `headline`, `tagline`, `ticker` |
| 1 | **Letter + contents** | — (text only) | — | `letter` |
| 2 | **Time capsules** (two envelopes) | — (text only) | — | `capsule.now`, `capsule.next` |
| 3 | *(the home movie was merged into the Special part — see below)* | | | |
| 4 | **An old photograph** (turns to colour) | `birthday/restore/old.jpg` | The photo that regains colour while scrolling | `restore.caption` |
| 5 | **Mixtape** (cassette = **real song player**) | `birthday/songs/song1.mp3` … | The songs dedicated to Matty. Play / pause / stop / next / wind the tape; the reels turn and the tape moves from one reel to the other | `mixtape.tracks` (`t` title, `by` who dedicates it, `file`, `n` dedication note) |
| 6 | **Voices** (4 envelopes) | `birthday/voices/nef.mp3` | The voice notes | `voices` (`from`, `file`, `len`, `note`) |
| 7 | **Said about him** (newspaper clippings) | — (text only) | — | `clippings` |
| 8 | **Telegrams** | `birthday/photos/…` | The little postage stamps reuse your photos | `telegrams` |
| 9 | **Wishes on vinyl** (record) | `birthday/cover/matty.png` | The picture on the sleeve + **THE song** `birthday/songs/matty-song.mp3` (own player, the disc spins while it plays; the cassette pauses when it starts). The tracklist below it is **written wishes to read**, not audio | `vinylSong`, `vinylTitle`, `tracks`, `liner` |
| 10 | **In numbers** | — (text only) | — | `stats` |
| 11 | **Make a wish** (cake + countdown) | — (text only) | — | `wishDone`, `candles` |
| 🎵 | **Background music** (whole page) | `birthday/music/theme.mp3` | Starts when the page opens; fades out while a song or voice note plays and fades back in after | `music` (`file`, `volume`, `fadeInMs`, `fadeOutMs`, `enabled`) |

### 👉 Don't guess — let the page tell you
Open the sample with **`?map=1`** at the end of the link (or tick **🛠 SAMPLE TOOLS → 📍 show file map**).
Every picture / voice slot gets a small tag:

- 🟩 **green ✓ `birthday/photos/1.*`** → your file was found and is being used
- 🟧 **orange ✗ add `birthday/photos/2.*`** → nothing found; the built-in sample picture is shown. Put a file with exactly that name in that folder.

The 🛠 panel also prints a one-line summary, e.g. `photos: 12 · cover ✓ · restore ✗ · voices 4/4`.

---

## 2 · The naming rules (this is what makes it work)

1. **Any image format works**: jpg, jpeg, png, webp, avif, gif, svg, bmp. You may mix them. **Not HEIC** (iPhone default → export as JPG first).
2. **The name matters, the extension doesn't.** `photos/1.jpg` or `photos/1.png` are the same thing to the page.
3. **`photos/` is numbered `1, 2, 3 …` with no gaps.** The page stops at the first missing number (so `1,2,3,5` shows only 3 photos). Up to 40 (`maxPhotos` in `CONFIG`).
4. **Use lowercase names and extensions** (`mom.mp3`, not `Mom.MP3`). GitHub is case-sensitive.
5. **No spaces or Arabic letters in file names.** Use `a-z`, `0-9`, `-`.
6. **Nothing is required.** Whatever is missing falls back to a built-in sample picture, so you can add things one at a time.

### Songs (cassette) and background music
- **Songs:** `birthday/songs/<file>.mp3`, where `<file>` is the `file` value of each entry in `CONFIG.mixtape.tracks` (`song1`, `song2` …). Add a song = copy one line, change `t`, `by`, `file`, `n`, upload the mp3. No file yet = a short demo tune plays so you can see the tape move.
- **Background music:** one file, `birthday/music/theme.mp3` (change the name in `CONFIG.music.file`). Loop-friendly, calm, **under 3 MB**. No file = a soft demo pad.
- **Browsers block sound until the visitor touches the page.** So the music starts on the *first tap / key press*, and a small hint "Tap anywhere to start the music" shows until then. The 🎵 button (bottom-left) switches it on/off and remembers the choice.
- **Fading:** while any song or voice note plays the music fades out, and fades back in when it stops. On iPhone/iPad (Apple blocks volume control from pages) it simply pauses and resumes instead of fading.
- Songs: mp3, 128 kbps is plenty, **under 5 MB each**.

### The 4 voice notes
- File names come from `CONFIG.voices[].file`. Default: one voice note, `nef` → `birthday/voices/nef.mp3`
- Formats: `mp3`, `m4a`, `ogg`, `wav`. **Best: mp3, mono, ≤ 300 KB, 10–15 seconds.**
- To add a person: copy one line in `CONFIG.voices`, change `from`, `file`, `note`, `len` (length in seconds), then upload `birthday/voices/<file>.mp3`.
- Until a file exists, the play button only rings a demo chime.

---

## 3 · Size tips (keeps the page fast)

| Item | Recommended |
|---|---|
| Photos | JPG or WebP, **width ≤ 1200 px, under 300 KB** each (squoosh.app is easy) |
| Cover cut-out | PNG/WebP with transparent background, ~900×1200 |
| Voice notes | mp3, mono, 64 kbps, under 300 KB |
| Songs / music | mp3, 128 kbps, ≤ 5 MB each (music loop ≤ 3 MB) |
| Whole `birthday/` folder | try to stay **under 40 MB** (GitHub Pages limit is 1 GB, but visitors' data matters) |

---

## 4 · Uploading to GitHub (step by step)

**From the website (no tools needed):**
1. Open your repo on github.com → **Add file → Upload files**.
2. **Drag the whole `birthday` folder** from your computer into the page (GitHub keeps the sub-folders).
   - Can't drag folders on your phone? Open the folder level you need, then **Add file → Upload files**, and upload the files one level at a time.
3. Scroll down → **Commit changes**.
4. Wait **1–2 minutes** for GitHub Pages to update, then reload (use **Ctrl/Cmd + Shift + R** to skip the cache).

**Adding more later:** go inside the right folder (e.g. `birthday/photos`) → **Add file → Upload files** → commit.
**Replacing a file:** upload a file with the same name; GitHub overwrites it.

> Empty folders are not kept by GitHub. That's why each folder in the zip has a `_put-files-here.txt` — delete it once real files are inside.

---

## 5 · Quick checks when something doesn't show

| Problem | Most likely reason |
|---|---|
| Orange ✗ tag stays orange | The file name or folder is different from the tag (check spelling, lowercase, no spaces) |
| Only 3 photos show instead of 12 | A number is missing in `photos/` (e.g. no `4`) → rename so it is `1,2,3,4,5…` |
| Picture shows on my computer but not on GitHub | Upper-case letters in the name, or the file wasn't committed yet |
| Voice button just chimes | File not found (name ≠ `file` in `CONFIG.voices`) or format not supported |
| Cassette plays a little demo tune | `birthday/songs/<file>.mp3` not found (check the name matches `file` in `CONFIG.mixtape.tracks`) |
| No background music at all | No tap yet (browsers wait for a tap) — or `birthday/music/theme.*` missing — or the 🎵 button was switched off |
| Voice doesn't start by itself | Normal — browsers only play sound after a tap |
| An iPhone photo doesn't appear | It's HEIC → export as JPG |
| Page still shows old pictures | Browser cache → hard refresh, or wait a minute |

---

## 6 · Testing before the real date

- **`?map=1`** → shows the file map described above.
- **🛠 SAMPLE TOOLS** (bottom-right of the sample page):
  - **simulate real rules** → shows the "Not yet…" screen outside the 3-day window (29 Dec + 2 days, **Qatar time**);
  - **fake date** (e.g. `2026-12-29`) → pretend today is that day;
  - the **secret code is `2000`** (his birth year); once unlocked it is remembered for 7 days.
- In the real site (after the merge): `?birthday=1` previews the birthday style.

## 7 · Where the text lives

Everything that is not a picture or a sound is plain text at the top of the file, inside `const CONFIG = { … }`.
Every line you should personalise has a **✏️** next to it. The sample's texts are placeholders written by me — replace them with real memories and wishes.


## GIFs on the text messages
Each message in `CONFIG.telegrams` can carry a GIF: set `gif: 'name'` and upload `birthday/gifs/name.gif` (or webp/png/jpg). Current: `Moudir`, `Cosmo` (the name must match the file exactly, capitals included). `note: true` turns a card into a long handwritten note (used for Nef's message).


## Update · Dec 7 (what changed)
- **Photos + video clips** (`birthday/photos/1, 2, 3 …`, mix freely: jpg/png/webp/avif/gif or mp4/webm/mov/m4v/ogv) now play **behind the messages** of the Special part (the old Home-movie section was merged into it). A clip plays muted for its own length (5–14 s), then it cross-fades to the next. Best: **mp4 (H.264), under 10 MB each**.
- **GIF names must match exactly (capitals count):** `gifs/Moudir.gif`, `gifs/Cosmo.gif`.
- **Songs on the cassette** are named exactly as written in `CONFIG.mixtape.tracks[].file` (now `Birthday_By_Anne_Marie`, `Bruno_Mars_24K_Magic`, `ABBA_Dancing_Queen`, `Wannabe`) → `birthday/songs/Birthday_By_Anne_Marie.mp3` …
- **The special song** (`birthday/songs/matty-song.mp3`, ~6 min), shown on an old projector screen under the record: the first **7 seconds** play the clip `birthday/special/scrolling.mp4` (any video format, or a gif/png) inside the screen, then it fades away and ~85 kind messages follow one after another with no pauses (faster and faster), each word blooming in with its own animation, over your photos and clips; balloons float up (more and more as the song builds — tap one to pop it); Nef's message sits alone in the middle; the song fades in/out and a 'Happy birthday' card with a burst of balloons closes it. Edit the texts in `CONFIG.wishes` (or in the editor, 💿 section).
- Telegrams are all dated on Matty's birthday and the "send a telegram" form is gone.

---
## 🔗 Linked to the main site (Dec 9)
- On **29 December, Qatar time**, `index.html` sends the visitor to `birthday-page.html` first (once per browser tab). Test any day: `index.html?bdaypage=1` · skip: `?nobday=1`.
- On the TV, tuner code **2001** opens the same page.
- The page's **"Go to the main site"** button returns to `index.html?birthday=1&nobday=1` (the real site in its birthday theme).
- Files that must be in the repo root: `index.html`, `birthday-page.html` (+ the `birthday/` folder). Change the page name or date at the top of `index.html` (`window.BDAY_PAGE`).
- The 🛠 SAMPLE TOOLS pill is hidden for visitors; open the page with `?dev=1` (or `?map=1`) to see it.
- (Dec 24) TV codes now: **2020** = birthday style (5 days) · **2001** = this page · **2600** = a separate secret video (`videos/secret-2600.mp4`, not this page). The site-album card (5 taps on the MATTY logo) lists them on its back.

- (Dec 26) `photos/` is now read AT RANDOM: put any pictures/videos there with any file name and format (webp, jpg, png, gif, mp4…); the order changes on every visit. `special/scrolling.*` stays the opening clip (a file named scrolling.* inside photos/ is not used as a photo). TV codes: 2600 → `videos/2600.mp4`, 1234 → `videos/1234.mp4` in the main site.
