# 🎂 Birthday page — maintenance guide

The birthday page (`birthday-page.html`) is a standalone page that tells a story through scrolling: a newspaper cover, a letter, time capsules, an old photograph that regains its colour, a mixtape, voice notes, clippings, telegrams, a record with a special song, numbers and a cake with a wish.

All of its media lives in **one folder called `birthday`**, in the **root of the repository**, right next to `index.html`. This guide explains the folder layout, naming rules, where the text lives, how to test and how to publish.

**Contents**

1. [Folder layout](#1-folder-layout)
2. [Page map: which file shows up where](#2-page-map-which-file-shows-up-where)
3. [Naming rules](#3-naming-rules)
4. [Photos and clips (random, no repeats)](#4-photos-and-clips-random-no-repeats)
5. [Songs, music and voice notes](#5-songs-music-and-voice-notes)
6. [Text messages and GIFs](#6-text-messages-and-gifs)
7. [The special song](#7-the-special-song)
8. [Where the text lives](#8-where-the-text-lives)
9. [Size tips](#9-size-tips)
10. [Uploading to GitHub](#10-uploading-to-github)
11. [Testing before the real date](#11-testing-before-the-real-date)
12. [Link with the main site](#12-link-with-the-main-site)
13. [Troubleshooting](#13-troubleshooting)

---

## 1. Folder layout

```
repo-root/
├── index.html                      main site
├── birthday-page.html              the birthday page
└── birthday/
    ├── cover/      matty.<ext>                      big cut-out on the cover and the record sleeve (lowercase name)
    ├── photos/     any names, any formats           pictures AND video clips, shown at random behind the messages
    ├── special/    scrolling.<ext>                  opening clip of the special song (first 7 seconds)
    ├── restore/    old.<ext>                        the "old photograph" that regains colour
    ├── voices/     <file>.mp3                       voice notes (names set in CONFIG.voices)
    ├── gifs/       <Name>.gif                       GIFs used by the text messages (names set in CONFIG.telegrams)
    ├── songs/      <file>.mp3                       mixtape songs + matty-song.mp3 (the special song)
    └── music/      theme.mp3                        background music that starts when the page opens
```

Nothing is required: whatever is missing falls back to a built-in sample picture or a short demo sound, so files can be added one at a time.

---

## 2. Page map: which file shows up where

Sections are listed **in the order they appear on the page**.

| # | Section | File location | Used for | Text to edit in `CONFIG` |
|---|---|---|---|---|
| 0 | **Newspaper cover** | `birthday/cover/matty.<ext>` | Big cut-out | `headline`, `tagline`, `ticker` |
| 1 | **Letter + contents** | — (text only) | — | `letter` |
| 2 | **Time capsules** (two envelopes) | — (text only) | — | `capsule.now`, `capsule.next` |
| 3 | **An old photograph** (turns to colour while scrolling) | `birthday/restore/old.<ext>` | The photo that regains colour | `restore.caption` |
| 4 | **Mixtape** (the cassette is a real song player) | `birthday/songs/<file>.mp3` | Play / pause / stop / next / wind; the reels turn and the tape moves | `mixtape.tracks` (`t` title, `by` who dedicates it, `file`, `n` note) |
| 5 | **Voices** (envelopes) | `birthday/voices/<file>.mp3` | Voice notes | `voices` (`from`, `file`, `len`, `note`) |
| 6 | **Said about him** (newspaper clippings) | — (text only) | — | `clippings` |
| 7 | **Telegrams / text messages** | `birthday/gifs/<Name>.gif` (optional) | Messages, optionally with a GIF | `telegrams` |
| 8 | **Wishes on vinyl** (record) | `birthday/cover/matty.<ext>`, `birthday/songs/matty-song.mp3` | The sleeve picture and **the special song** (own player; the disc spins; the cassette pauses when it starts). The tracklist under the record is **written wishes**, not audio | `vinylSong`, `vinylTitle`, `tracks`, `liner` |
| 9 | **Special part** (projector screen + messages over photos and clips) | `birthday/special/scrolling.<ext>`, `birthday/photos/*` | See section 7 | `wishes` |
| 10 | **In numbers** | — (text only) | — | `stats` |
| 11 | **Make a wish** (cake + countdown) | — (text only) | — | `wishDone`, `candles` |
| 🎵 | **Background music** (whole page) | `birthday/music/theme.mp3` | Starts on the first tap; fades out while a song or voice note plays and fades back in after | `music` (`file`, `volume`, `fadeInMs`, `fadeOutMs`, `enabled`) |

### Let the page tell what is missing

Open the page with **`?map=1`** at the end of the link (or tick **🛠 SAMPLE TOOLS → 📍 show file map**). Every slot gets a small tag:

- 🟩 **green ✓** — the file was found and is used
- 🟧 **orange ✗ add `<path>`** — nothing found; the built-in sample is shown. Put a file with exactly that path and name there.

The 🛠 panel also prints a one-line summary, for example `photos: 12 · cover ✓ · restore ✗ · voices 4/4`.

---

## 3. Naming rules

1. **Image formats:** jpg, jpeg, png, webp, avif, gif, svg, bmp. They can be mixed. **HEIC is not supported** (export iPhone photos as JPG first).
2. **Video formats (photos folder and special clip):** mp4 (H.264), webm, mov, m4v, ogv. mp4 is the safest.
3. **Use lowercase file names and extensions** unless a name must match the code exactly (see below). GitHub is case-sensitive.
4. **Avoid spaces and non-Latin letters** in names that the code refers to. Use `a-z`, `0-9`, `-`, `_`.
5. **Names the code looks for exactly** (capitals included):
   - songs: the `file` value of each `CONFIG.mixtape.tracks` entry (currently `Birthday_By_Anne_Marie`, `Bruno_Mars_24K_Magic`, `ABBA_Dancing_Queen`, `Wannabe`) → `birthday/songs/<file>.mp3`
   - the special song: `birthday/songs/matty-song.mp3`
   - GIFs: the `gif` value of each text message (currently `Moudir`, `Cosmo`) → `birthday/gifs/<gif>.gif`
   - voices: the `file` value of each `CONFIG.voices` entry → `birthday/voices/<file>.mp3`
   - cover: `birthday/cover/matty.<ext>` (lowercase)
6. **The extension does not matter** for pictures the code looks for by name: `matty.png` or `matty.webp` are the same thing to the page.

---

## 4. Photos and clips (random, no repeats)

`birthday/photos/` is read **at random**:

- Put any pictures and video clips there, with **any file name and any format**. No numbering and no gaps are needed.
- The folder is listed with **one request** to GitHub (repository `mateovvg/Matty`, branch `main` — set in the page's `GH` constant); the result is cached for 10 minutes in the browser session. Files that are not pictures or videos (text files, for example) are ignored, and so is a file named `scrolling.*`, which is reserved for the opening clip.
- **Order:** the list is shuffled on every visit. Behind the messages of the special part the page shows every item **once before any item repeats**; when all have been shown a new shuffled round starts, and it never starts with the item that was shown last.
- A video clip plays muted for its own length (about 5–14 s), then cross-fades to the next item.
- If GitHub cannot be reached, the page falls back to numbered names (`1, 2, 3 …`, up to `CONFIG.maxPhotos`, any extension) and shuffles those the same way.
- If the repository or branch changes, update `GH = { repo, branch }` in `birthday-page.html`.

---

## 5. Songs, music and voice notes

### Songs (cassette)

- Each entry of `CONFIG.mixtape.tracks` has `t` (title), `by` (who dedicates it), `file` and `n` (dedication note).
- To add a song: copy one line, change the four values, upload `birthday/songs/<file>.mp3`.
- No file yet = a short demo tune plays, so the tape can still be seen moving.
- Format: mp3, 128 kbps, **under 5 MB each**.

### Background music

- One file: `birthday/music/theme.mp3` (the name is `CONFIG.music.file`). Calm and loop-friendly, **under 3 MB**. No file = a soft demo pad.
- **Browsers block sound until the visitor touches the page.** The music therefore starts on the first tap or key press; a small hint ("Tap anywhere to start the music") shows until then. The 🎵 button (bottom-left) switches it on or off and remembers the choice.
- **Fading:** while any song or voice note plays the music fades out and fades back in when it stops. On iPhone and iPad (volume cannot be changed from a page) it pauses and resumes instead.

### Voice notes

- File names come from `CONFIG.voices[].file`.
- Formats: mp3, m4a, ogg, wav. **Best: mp3, mono, up to 300 KB, 10–15 seconds.**
- To add a voice: copy one line in `CONFIG.voices`, change `from`, `file`, `note`, `len` (seconds), then upload `birthday/voices/<file>.mp3`.
- Until the file exists the play button only rings a demo chime.
- Voices never start by themselves — browsers allow sound only after a tap.

---

## 6. Text messages and GIFs

Each message in `CONFIG.telegrams` can carry a GIF: set `gif: 'Name'` and upload `birthday/gifs/Name.gif` (webp, png or jpg also work). The name must match the file exactly, capitals included. `note: true` turns a card into a long handwritten note. All messages are dated on the birthday; there is no "send a telegram" form.

---

## 7. The special song

The special song (`birthday/songs/matty-song.mp3`, about six minutes) plays on an old projector screen below the record.

1. The first **7 seconds** show the clip `birthday/special/scrolling.<ext>` (any video format, or a gif/png) inside the screen, then it fades away.
2. About 85 short messages follow one after another with no pauses (faster and faster), each word blooming in with its own animation, **over the photos and clips from `birthday/photos/`** (see section 4 for the rotation).
3. Balloons float up, more and more as the song builds; tapping one pops it. One long message sits alone in the middle.
4. The song fades in and out, and a "Happy birthday" card with a burst of balloons closes it.
5. Before the song starts, the screen shows the instruction "Click ▶ Play the song on the left to begin."

Edit the messages in `CONFIG.wishes` (or in the editor, 💿 section) and the closing line in `liner`.

---

## 8. Where the text lives

Everything that is not a picture or a sound is plain text at the top of `birthday-page.html`, inside `const CONFIG = { … }`. Lines meant to be personalised carry a **✏️**. The sample texts are placeholders — replace them with real memories and wishes.

Other settings in `CONFIG`: `birthYear` and `secretCode` (the code that unlocks the sample, see section 11), `maxPhotos` (the numbered fallback limit), `music`, `mixtape`, `voices`, `telegrams`, `wishes`.

---

## 9. Size tips

| Item | Recommended |
|---|---|
| Photos | JPG or WebP, width up to 1200 px, **under 300 KB** each |
| Video clips | mp4 (H.264), **under 10 MB** each |
| Cover cut-out | PNG or WebP with a transparent background, about 900×1200 |
| Voice notes | mp3, mono, 64 kbps, under 300 KB |
| Songs / music | mp3, 128 kbps, up to 5 MB each (the music loop up to 3 MB) |
| Whole `birthday/` folder | try to stay **under 40 MB** (GitHub Pages allows 1 GB, but visitors' data matters) |

---

## 10. Uploading to GitHub

**From the website (no tools needed):**

1. Open the repository on github.com → **Add file → Upload files**.
2. **Drag the whole `birthday` folder** into the page (GitHub keeps the sub-folders). On a phone, open the folder level that is needed, then *Add file → Upload files* and upload one level at a time.
3. Scroll down → **Commit changes**.
4. Wait one to two minutes for GitHub Pages to update, then reload with **Ctrl/Cmd + Shift + R** to skip the cache.

**Adding more later:** open the right folder (for example `birthday/photos`) → *Add file → Upload files* → commit.
**Replacing a file:** upload a file with the same name; GitHub overwrites it.

> GitHub does not keep empty folders, so a folder only exists once a file is in it.

---

## 11. Testing before the real date

- **`?map=1`** shows the file map described in section 2.
- **🛠 SAMPLE TOOLS** (bottom-right; hidden from normal visitors — open the page with `?dev=1` or `?map=1` to see it):
  - **simulate real rules** — shows the "Not yet…" screen outside the 3-day window (29 December + 2 days, **Qatar time**);
  - **fake date** (for example `2026-12-29`) — pretend today is that day;
  - the sample's **secret code** is `CONFIG.secretCode`; once unlocked it is remembered for 7 days.
- On the real site, `index.html?birthday=1` previews the birthday style and `index.html?bdaypage=1` jumps to this page.

---

## 12. Link with the main site

- On **29 December, Qatar time** and for `BDAY_PAGE.days` days in total (default 2: the birthday plus one extra day), `index.html` sends each visitor to `birthday-page.html` first (once per browser tab). `CONFIG.daysOpen` in `birthday-page.html` is how long the page itself stays open (default 2, until 30 December) — keep it equal to or larger than `days`. Skip with `?nobday=1`. The page name and date are set at the top of `index.html` (`window.BDAY_PAGE`).
- On the main site's TV, tuner code **2001** opens this page.
- The page's **"Go to the main site"** button returns to `index.html?birthday=1&nobday=1` (the real site in its birthday theme).
- Files that must be in the repository root: `index.html`, `birthday-page.html` and the `birthday/` folder.

---

## 13. Troubleshooting

| Problem | Most likely reason |
|---|---|
| Orange ✗ tag stays orange | The file name or folder differs from the tag (spelling, lowercase, spaces) |
| Photos from the folder do not show | HEIC format, or the file was not committed yet |
| Photos repeat in a fixed order | GitHub's listing could not be read (rate limit) → the numbered fallback is in use |
| A picture shows locally but not online | Upper-case letters in the name or the file was not committed |
| Voice button just chimes | File not found (name differs from `file` in `CONFIG.voices`) or the format is not supported |
| Cassette plays a short demo tune | `birthday/songs/<file>.mp3` not found (check the name against `CONFIG.mixtape.tracks`) |
| No background music at all | No tap yet (browsers wait for a tap), `birthday/music/theme.*` is missing, or the 🎵 button is off |
| A GIF does not appear on a message | The `gif` name differs from the file name (capitals count) |
| The page still shows old pictures | Browser cache → hard refresh, or wait a minute |
