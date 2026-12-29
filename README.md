# Matty — The Cute and the Only Cute

A playful, retro-cartoon-poster fan site for **Matty** (Mateo), built as a **single self-contained `index.html`** — HTML, CSS and vanilla JavaScript in one file. There is no build step and no framework to install: upload the files and it runs.

This document is a maintenance guide. It describes how the site is organised, where every editable value lives, and the rules to follow when adding content. A second guide, `birthday/README.md`, covers the separate birthday page.

**Contents**

1. [What the site contains](#1-what-the-site-contains)
2. [Project structure](#2-project-structure)
3. [Running and publishing](#3-running-and-publishing)
4. [Editing the content](#4-editing-the-content)
5. [Pictures: folders, names and formats](#5-pictures-folders-names-and-formats)
6. [Looks: styles, palettes, birthday theme](#6-looks-styles-palettes-birthday-theme)
7. [Interactive features](#7-interactive-features)
8. [Secrets and the TV](#8-secrets-and-the-tv)
9. [Backend-free services](#9-backend-free-services)
10. [Performance, accessibility, browsers](#10-performance-accessibility-browsers)
11. [Testing checklist](#11-testing-checklist)
12. [Troubleshooting](#12-troubleshooting)

---

## 1. What the site contains

The page is an "episode" in five acts, each opened by a full-width colour strip (`.act-bar`, ids `act-meet` … `act-crowd`). The top navigation links to the five acts.

| Act | Sections |
|---|---|
| 1 · Meet Matty | Magazine-cover hero, welcome poster, The Character, Best Traits, Social Signal Room (TV) |
| 2 · See Him | Matty Vibes, Best Moments, Random Choices gallery with lightbox |
| 3 · The World | Matty's Safaris world map, birthday countdown |
| 4 · Playground | Discover Truth mission, Mini Games, Matty Garden, Make a Card |
| 5 · The Crowd | VIP Supporters, Notes Wall, visitor counter |

Other building blocks: loading screen, "What's new" window with a guided tour, floating style/palette button, photo mode, a printable site-album card, hidden TV secrets and the birthday page.

To retitle an act, edit its `.act-bar` block; to recolour it, change `--a`.

---

## 2. Project structure

```
/
├── index.html                  the whole site
├── birthday-page.html          the separate birthday page
├── guestbook.gs                Google Apps Script for the Notes Wall (paste into Apps Script; not served)
├── README.md                   this guide
├── images/
│   ├── *.jpg / *.webp …        ROOT pictures: the Random Choices gallery reads this folder
│   ├── cover/                  matty-cutout.*, matty-poster.*, matty-gazette.* (hero, welcome, birthday cover)
│   ├── characters/             character cut-outs — any file name, any image format (see section 5)
│   └── <place>/                one folder per Safaris stop (1.jpg, 2.jpg …)
├── videos/
│   ├── memories.mp4            secret channel 99
│   └── <code>.mp4              one video per TV video code, named exactly like the code (e.g. 2600.mp4)
├── whatsnew/                   short looping clips for the "What's new" window (webm + mp4)
├── songs/                      audio used by supporter cards
└── birthday/                   files for birthday-page.html (see birthday/README.md)
```

All paths are **relative**, so keep the layout. File names are **case-sensitive** on GitHub Pages: use lowercase names and extensions unless a section below says the name must match something in the code.

---

## 3. Running and publishing

- **Locally:** open `index.html` in a browser (an internet connection is needed for the CDN libraries).
- **GitHub Pages:** push the files to the repository, then *Settings → Pages* → deploy from the `main` branch, root folder. A custom domain works.
- **Uploading through the GitHub website:** *Add file → Upload files*, drag folders in (GitHub keeps the structure; about 100 files per upload), write a short message, **Commit changes**. Wait about a minute for Pages to rebuild.
- After publishing, do a **hard refresh** (Ctrl/Cmd + Shift + R) or open a private tab to skip the browser cache.
- GitHub does not keep empty folders; a folder exists only once a file is inside it.

### External libraries (CDN)

| Library | Used for |
|---|---|
| Alpine.js 3 | all interactivity |
| GSAP 3 | cursor and small animations |
| canvas-confetti | confetti |
| AOS | scroll reveal |
| Font Awesome 6 | icons |
| Google Fonts | typography |

Tailwind is **pre-built and inlined** (`<style id="tw-prebuilt">`). If brand-new Tailwind utility classes are added to the HTML, rebuild that block with `npx tailwindcss --content index.html --minify`.

---

## 4. Editing the content

Everything editable is marked with **✏️** in the code. Most settings are constants in the `<script>` blocks near the end of `index.html`. Search for the constant name.

### Basic values

| Constant | Purpose |
|---|---|
| `SITE.birthYear`, `SITE.fakeAge`, `SITE.realAge` | Ages used by the age card and the Discover Truth mission. The real age is computed from `birthYear` and `BIRTHDAY`, so it rises by itself every year |
| `BIRTHDAY = { month, day }` | Birthday date (month 1–12). The countdown always targets the next occurrence |
| `window.BDAY_PAGE` | Page name and date handling for the birthday-page redirect |
| CSS variables at the top of `<style>` | `--purple`, `--pink`, `--orange`, `--yellow`, `--teal`, `--ink`, `--cream` … |

Marquee words, titles and body copy are plain text in the HTML.

### Random Choices gallery — `GALLERY`

The gallery shows **six pictures chosen at random on every visit** from the **root of `images/`** (files placed directly in that folder; sub-folders are ignored).

- Any file name and any web image format works (jpg, jpeg, png, webp, avif, gif). The real size of each picture is read when it loads, so nothing is cropped or stretched.
- `GALLERY_EXCLUDE` is a pattern for root files that must never appear (default: names starting with `nef`, `victory`, `logo`, `favicon`, `icon`, `og`, `qr`, `filename`). Add a word there to keep a file in the folder but out of the gallery.
- `GALLERY_TEXT` holds the six short, general captions that are paired with the pictures. Edit the wording freely; keep the captions generic so they suit any picture.
- `GALLERY_POOL` is the built-in fallback list used when the folder cannot be read (for example when GitHub's API is rate-limited). Each entry: `{ url, title, desc, w, h }`.
- The folder listing comes from `MattyGH` (see section 9).

### Characters and speech bubbles — `CHAR_DATA`

```js
'lean': { img: 'images/characters/…', title: 'Welcome! 👋', text: "Hey, I'm Matty! …" },
```

The keys (`lean`, `point-up`, `lookdown`, `toast`, `shoulder`, `point-side`, `heart`) match the characters' CSS classes. Edit `title` and `text` freely. Each key's confetti and synthesised sound live in `CHAR_FX`.

**The pictures themselves are never listed by name.** See section 5.

### VIP supporters — `SUPPORTERS`

```js
{ name: 'Name', desc: 'Short description', img: 'images/photo.jpg', theme: 'auto', badge: '⭐' },
```

- Order in the list = order on the page. The first entry becomes the big full-width card; visitors can also drag cards to reorder them.
- `img: ''` shows a circle with the first letter of the name.
- Put `// ` in front of a line to hide a supporter without deleting it.
- `theme` picks the card style (`goat`, `cosmo`, `chad`, `honda`, `moudir`, `bandar`, `lobo`, `carlos`, `aiden`, `christopher`, `shawn`, `nef`) or `auto`. Each theme has its own size in its CSS block (`--c4` / `--c6` columns on tablet / desktop, `--r` rows, `--mh` minimum height).
- To invent a new look, copy any `.sup-<theme>` CSS block, rename it and use the new name as `theme`.
- Add new supporters above the "paste new supporters ABOVE this line" comment and keep the commas.

### Greeting cards — `CARD_OCCASIONS`

Each occasion has an `id`, a button `label`, a big `head` title (one or two lines) and a ready-made `line`. The card is drawn on a 1080×1350 canvas using the site fonts and the characters from the characters folder. Visitors can add *To* / *From* names and a message (up to 200 characters, auto-shrunk), then save a PNG or use the share sheet.

Poster designs (such as "Movie poster") place the character above the title so it never covers the text; adjust the sizes in `proPoster` / `proChar` if a design changes.

### Safaris stops — `JOURNEYS`

One entry per stop, in travel order:

```js
{ place, country, flag, folder, pin: [lat, lon], note, caps, by: 'car' | 'plane' }
```

- Photos for a stop go in `images/<folder>/1.jpg, 2.jpg, 3.jpg …`, numbered **without gaps** (loading stops at the first missing number). Use about 1000–1200 px JPEGs. They load only when the visitor reaches the stop.
- Between countries a plane flies an arc; between places inside one country a car drives a dashed road. `FLIGHT_MS` sets the flight time.
- Controls: Next / Back buttons, the stop picker, Auto tour, arrow keys, swipe. Reduced-motion users get instant jumps.
- `JOURNEY_ROOTS`, `GH_REPO` and `GH_BRANCH` tell the GitHub folder reader where the pictures live.

### Visitor counter — `VISITOR_COUNTER`

```js
const VISITOR_COUNTER = { enabled: true, namespace: 'unique-name', key: 'visitors' };
```

- Uses the free Abacus counting service; no account needed.
- Set `namespace` to a name only this site uses (3–64 letters, numbers, `-`, `_`, `.`) so no one else shares the counter.
- Each browser is counted once (kept in local storage). If the service is unreachable the section shows a friendly message instead of a fake number. `enabled: false` hides the section.
- Privacy: loading the counter sends a request to a third-party service, which sees the visitor's IP address.

### Notes Wall — `GUESTBOOK` + `guestbook.gs`

```js
const GUESTBOOK = { url: '<web app URL ending in /exec>', cooldownDays: 7, rejectedShowHours: 24, pageSize: 24 };
```

**Never clear or replace `GUESTBOOK.url` when editing other things** — without it the wall shows a "still being set up" message and the form is disabled.

How it works:

1. A visitor writes a note (name + message, no links). Only they see it, as a preview marked "pending review".
2. The note is saved in a Google Sheet with the status **Pending** and an e-mail is sent to `NOTIFY_EMAIL` (set in `guestbook.gs`).
3. Changing the status in column E to **Approved** publishes it. **Rejected** shows the sender "wasn't approved" for `rejectedShowHours`, then it disappears from their device.
4. One note per device every `cooldownDays` (keep it equal to `COOLDOWN_DAYS` in the script).

Setup (about ten minutes):

1. Create a Google Sheet → *Extensions → Apps Script* → paste all of `guestbook.gs` → save.
2. Run the function `setup` once (grant permissions). It builds the `Messages` tab with a status drop-down.
3. *Deploy → New deployment → Web app*, Execute as **Me**, access **Anyone** → copy the URL ending in `/exec`.
4. Paste it into `GUESTBOOK.url`.

After editing the script later: *Deploy → Manage deployments → Edit → Version: New version → Deploy* (the URL stays the same).

Notes: text is shown as plain text, links are blocked, a honeypot field and a site-wide rate limit stop most bots. The weekly limit is tied to browser storage plus a device id saved in the sheet (hidden column F), so it can be bypassed by clearing storage. Names and notes are stored in the sheet — mention that in a privacy notice if the site is promoted widely.

### Social channels — `SOCIALS`

Each account is one channel on the Signal Room TV. Add a line to `const SOCIALS = [ … ]` (a template is commented under `✏️ ADD MORE`). Fields: `id, name, handle, url, icon (Font Awesome class), a / b (brand colours), fx ('glitch' or ''), blurb, cta`.

### "What's new" window — `WHATS_NEW`

`const WHATS_NEW = { enabled, version, delayMs, autoMs, items: [...] }`.

- Shows once per visitor, about 1.4 s after the loading screen. Each item has `id, emoji, tag ('NEW' / 'UPDATED' / 'SOON'), title, text, tip, media, sel, a / b`; `sel` is what the guided tour highlights.
- To show it again to **everyone** after an update, change `version` (for example `'2026-12'`).
- Query strings: `?whatsnew=1` forces it, `?nowhatsnew` hides it. A footer button reopens it at any time.
- Clips live in `whatsnew/` (`cover`, `tv`, `map`, `garden`, `games`, `styles`, `photo`, `birthday`, each as `.webm` and `.mp4`, 640×400, muted, constant frame rate). A missing clip falls back to the item's emoji on a gradient.
- Do not mention hidden secrets (channel 99, tuner codes) in the items.

---

## 5. Pictures: folders, names and formats

| Folder | Content | Naming rule |
|---|---|---|
| `images/` (root) | Random Choices gallery | Any name, any web format. Sub-folders and names matching `GALLERY_EXCLUDE` are ignored |
| `images/characters/` | Transparent cut-outs of Matty | **Any name, any format** (webp, png, jpg, jpeg, avif, gif) |
| `images/cover/` | `matty-cutout.*`, `matty-poster.*`, `matty-gazette.*` | Fixed base names; the extension may be any image format |
| `images/<place>/` | Safaris photos | `1.jpg, 2.jpg …` numbered without gaps |
| `birthday/…` | Birthday page | See `birthday/README.md` |

### Characters folder

- The Memory game, the seven characters around the page, Make a Card, the poster designs and the "Secret Found!" window all pick from this folder **at random**.
- The same picture saved in two formats counts **once**; WEBP wins.
- iPhone HEIC files are not displayed by browsers — export them as JPG, PNG or WEBP first.
- If GitHub's file list cannot be read, the site falls back to numbered names (`1.webp, 2.webp …`, then `.png`), stopping after three missing numbers in a row. Keeping a numbered, consecutive set is the safest way to guarantee that fallback works.
- Best: transparent background, about 900 px tall, under 150 KB each.

### Cover pictures

Upload a file named `images/cover/matty-cutout.<ext>`, `matty-poster.<ext>` or `matty-gazette.<ext>` (`webp`, `png`, `jpg`, `jpeg`, `avif`, `gif`, `svg`). No code change is needed; the page tries each extension until one loads. Cut-outs work best as transparent PNG/WebP/AVIF in a 3:4 ratio (about 840×1120). The gazette falls back to the cut-out when missing. To use another file name, change `src` and `data-img-base` on the `<img>` inside `.cv-hero`.

### Size recommendations

- Gallery / general photos: about 1080 px wide, JPEG quality ~80 %, **under 300 KB**. Very large originals (3000 px+) are the main cause of scroll stutter on phones.
- Supporter photos: square-ish, about 400 px.
- Videos: MP4 (H.264 + AAC) so every browser can play them.

---

## 6. Looks: styles, palettes, birthday theme

### Styles

A floating 🎨 button (bottom-right) opens a sheet with a **Style** choice and the palettes.

- **Matty style** — the retro cartoon poster look (default).
- **Garden style** ("Midnight Roses") — ink-blue and velvet red, serif titles, a living garden (vines, flowers, butterflies, birds, a rising moon, stars, drifting petals), numbered navigation, botanical "plates", a tarot-style Vibes deck and framed prints for Best Moments. Needs `color-mix()`; older browsers stay in Matty style.
- **Birthday style** — see below.

The choice is remembered (`matty-style`, `matty-theme`, `matty-theme-garden` in local storage).

### Palettes

Eighteen palettes (the 8 "Matty Bloom" and 10 "Midnight Roses" palettes) plus "Surprise me". They live in `window.MattyPalettes` (= the Garden's `NOIR` / `BLOOM` arrays); edit a palette there and the Garden and the page theme both change.

A palette only re-points CSS variables (`--purple`, `--pink`, `--orange`, `--red`, `--yellow`, `--teal`, `--sky`, `--cream`, `--ink`, `--on-bg`, `--g1…g4`). Contrast is adjusted automatically so ink text stays readable on every accent. The default (Poster Purple) applies no overrides. Supporter card designs, character art and the map keep fixed colours.

Code: CSS block "PAGE THEMES", the `#th-fab` / `#th-sheet` markup, and the "PAGE THEMES" script at the very bottom.

### Birthday theme

On the birthday (visitor's local date), or any day with `index.html?birthday=1`, the site becomes a party: hot-pink wall, golden sunburst, spotlight beams, glitter, confetti, balloons, a letter bunting, polka-dot act bars, a welcome pop-up and scroll "wishes" (edit them in `initBirthdayWishes()` → `WISHES`). The hero turns into a vintage newspaper cover, "The Matty Gazette" (`.gz`, picture `images/cover/matty-gazette.*`).

- A secret TV code unlocks a longer **Birthday style** for several days (see section 8).
- On **29 December, Qatar time**, and for as many days as `window.BDAY_PAGE.days` says (default 2 = the birthday plus one extra day), the site sends each visitor once per tab to `birthday-page.html`. Test: `index.html?bdaypage=1`. Skip: `?nobday=1`. Keep `daysOpen` in `birthday-page.html` (how long the page itself stays open) equal to or larger than `days`.
- Reduced-motion visitors get no beams or glitter. Nothing at all renders on normal days.

### Magazine-cover hero

The top of the page is a magazine cover: sunburst, 3D "MATTY." masthead, the cut-out standing in front, cover-story cards, "Top 5 traits", a "100% CUTE" burst, mascots and a barcode strip. To go back to the older hero, change `data-hero="cover"` to `data-hero="classic"` on `<section id="top" class="hero">`.

On phones (under 768 px) the cut-out is large and its bottom edge sits on the top edge of the welcome card; adjust `.hero[data-hero="cover"] .cv-hero` in the small-screen media query.

### 3D hero title

The `<h1 id="hero-title">` becomes real 3D type on hover, drag or tap (script "HERO 3D"). At rest it is the flat title, so it costs nothing; the 3D layers wake on interaction and settle by themselves. It adapts its layer count to the device speed. With reduced motion or without JS the flat title stays. Screen readers read it through `aria-label="MATTY."`.

---

## 7. Interactive features

### Discover Truth (mission)

Three hidden secrets, one in each third of the page, placed away from buttons and links. Finding all three reveals the real age on the age card and opens the **"Secret Found!"** window.

- **Guide arrow:** a floating arrow always points **at the current secret**. While the secret is off-screen the arrow sits on the edge of the screen along the exact line toward it and is updated every scroll frame; once the secret is on screen the arrow hovers above it (below it if there is no room) and a pulsing ring marks it. When a secret is found, the guide switches immediately to the nearest remaining one. It never blocks taps and is hidden in photo mode and while the win window is open.
- **Radar bar** (bottom centre, all screens): a small arrow plus a COLD / COOL / WARM / HOT label (light vibration on phones when hot) and a **Hint 💡** button that appears after about 20 s without a find, scrolls to the current secret and lights it.
- **Desktop:** a flashlight reveals secrets near the pointer; **touch:** secrets glow while on screen.
- **Win window:** shows a random picture from the characters folder (falls back to the cover cut-out), confetti and stats. It fits the screen without a scroll bar on every size.
- Code in `gameSystem()`: `_pickTargets`, `_gemCenter`, `_goal`, `updateRadar`, `useHint`, `hitTarget`, `targetOpacity`. Markup/CSS: `.truth-guide`, `.truth-ring`, `.radar-hud`, `.hidden-target`; the win window uses the `.wc-*` CSS and `pickWinChar()`. The guide keeps clear of the top bar and the radar bar through the `mt` / `mb` margins inside `updateRadar`.

### Mini Games

Snake, Memory and Matty's Escape in a pop-up menu.

- While the window is open the page behind it is locked (no scroll, clicks or focus) and its animation loops sleep.
- **Snake:** collect `SNAKE_GOAL` stars (default 25); keyboard, swipe and on-screen pad.
- **Memory:** eight pictures from the characters folder (`MATTY_PICS` is the built-in fallback), 3D flip cards, peek, moves / pairs / timer.
- **Escape:** 20 levels, from 2 moves up to 24; free the cube by sliding pieces; stars compare the player's moves with the best possible number.
- Win celebrations share one card (random portrait, stars, stats). The windows follow the active style and palette.

### Matty Garden (tool)

Type a word and it grows a garden. Two skins (**Midnight Roses**, **Matty Bloom**), seven motions (Breathe, Grow & wither, Typed, Gust, Mood, Scatter, Visitor), four poster sizes. Exports: PNG, real vector SVG (fonts embedded) and MP4/WebM video.

- Video is rendered frame by frame with WebCodecs (H.264 first, then VP9-in-MP4) at 30 / 60 / 120 fps and Standard (1080 px) or Ultra (4K) quality, starting from an empty page; browsers without WebCodecs use a real-time recorder.
- Edit palettes in `NOIR` / `BLOOM`, motions in `MOTIONS`, skins in `STYLES` (script "MATTY GARDEN").
- It animates only while visible and respects reduced motion.

### Photo mode

The yellow camera button (bottom-left) hides the interface and shows a poster frame (Story 9:16, Portrait 4:5, Square 1:1, Wide 16:9, Banner 3:1). Scroll to compose, press the shutter to save a framed PNG or open the share sheet on phones.

### Site-album card (`MattyCard`)

Tap the **MATTY** logo five times quickly: a printer prints a two-sided card (front = cover; back = statistics, the five acts as links, TV codes and the birthday date). Flip with a tap, ↻ or the arrow keys. Shrink (⌄, Esc, tap outside) docks it to a screen edge; drag it along the edge; tap to bring it back; ✕ puts it away.

- Settings: `const CFG = { showCodes, sound, stats, acts, … }` at the top of the "MATTY SITE-ALBUM CARD" script. `showCodes: true` prints the TV codes on the back; `false` shows only hints. `stats` is the list of `[number, label]` pairs shown on the back (a leading `+` is part of the number text).
- Phones in portrait get a portrait layout. Pictures are embedded. Reduced motion = simple fade, no sound.
- A printable postcard (PDF/PNG) is produced separately from the site; its QR code must point to the live site address, and its numbers must be kept in step with `CFG.stats`.

### Other pieces

- **Gallery lightbox:** tap a photo, browse with arrows, swipe or ← →; wraps around, shows a counter.
- **Birthday countdown:** counts to the next birthday; on the day it shows a "Happy Birthday" screen with confetti.
- **Character spotlights:** tap a cut-out to blow it up with a speech bubble.
- **Loading screen:** waits until the gallery and character images are loaded and decoded, then slides away.

---

## 8. Secrets and the TV

### Social Signal Room (TV)

Each account in `SOCIALS` is a channel. The TV **starts switched off** (`TV_POWER = { startOff, sound }`); turning it on plays a CRT flash and a small synthesised sound (no files). Channels rotate on their own only while the TV is on and visible. Ways to wake it: the big button, the ⏻ pill, the knob, a channel in the guide, the **T** key.

### Channel 99 — Memories

Press the TV knob **five times in a row** (each press within 2 s of the last). The TV shakes, flashes and then plays `videos/memories.mp4`. Once found, a "Memories (CH 99)" chip stays in the channel guide (key `matty-ch99`). Settings: `const CH99 = { enabled, video, presses, window }`; `enabled: false` removes the secret.

### Tuner and codes

**Press and hold the knob (~0.65 s)** or focus the TV and press **T** to open the tuner: a number pad (a physical keyboard works too). A wrong number shows static; after five wrong tries the pad locks for a few seconds.

Current codes (`TV_SECRETS`):

| Code | Result |
|---|---|
| `2020` | Birthday style for several days (once per device) |
| `2001` | Opens the birthday page |
| `2600` | Plays `videos/2600.mp4` |
| `1234` | Plays `videos/1234.mp4` |

**Video codes are named exactly like the code:** `videos/<code>.mp4`.

Adding a secret: edit `const TV_SECRETS = [ … ]`, one entry each: `{ id, code: '2026', type, title, text, src }`. Types:

- `text` — a card; `image`, `video`, `file` (download button), `link` (button, never auto-opens)
- `html` — a page in a sandboxed frame; `js` — a file defining `window.MattySecretRun = function (ctx) {…}`; `css` — restyles the whole site

Use `hash:` instead of `code:` to keep a code out of the source (compute it with `MattyTV.hash('2468')` in the console). This hides only the code; anyone can still open a file path they find in the source.

Quick test without editing: `MattyTV.add({ code: '555', type: 'text', title: 'Hi', text: 'It works' })` in the console.

Settings: `const TV_TUNER = { enabled, holdMs, maxDigits, maxFails, lockSec, showCount, hint }`. Found secrets are remembered per visitor (`matty-tv-found`). Helper hints near the TV live in `TV_HINTS`.

---

## 9. Backend-free services

- **`MattyGH`** reads GitHub folders through the public API (one request per folder tree, cached, paused when the rate limit — 60 requests per hour per IP — is reached). `MattyGH.list('images', ttl)` returns the files directly inside a folder. Configure it with `GH_REPO` and `GH_BRANCH`. When GitHub cannot be reached, each feature falls back to built-in lists or numbered names, and Safaris shows a friendly "try again" message.
- **Abacus** — the visitor counter (section 4).
- **Google Apps Script** — the Notes Wall (section 4).

---

## 10. Performance, accessibility, browsers

**Performance**

- Tailwind is inlined; fonts, icons and AOS CSS load without blocking; scripts use `defer` (Alpine last on purpose).
- Images are preloaded and decoded behind the loading screen; gallery tags carry `width` / `height`; the lightbox opens full-size originals only on demand.
- Every section pauses its looping animations while off-screen (`.sec-off`); background motion uses `transform`; scroll handlers run once per frame; heavy effects are simplified on small screens.
- The 3D title is flat at rest; the Garden canvas runs at about 30 fps on idle phones.

**Accessibility**

- Semantic sections with `aria-labelledby`, a "Skip to content" link, visible focus styles, real buttons with labels; `Esc` closes pop-ups.
- Decorative art is `aria-hidden`; the guide arrow and ring are decorative, while the radar bar's text label is readable.
- `prefers-reduced-motion` disables motion, skips confetti and replaces flights with instant jumps.

**Browsers**

Current Chrome, Edge, Safari and Firefox on desktop and mobile. Features degrade gracefully where something is missing (emoji confetti falls back to stars, Garden style stays in Matty style without `color-mix()`, video export falls back to a real-time recorder).

---

## 11. Testing checklist

After any change, test at least a phone width (about 390 px), a tablet and a desktop, in both styles and with one dark and one light palette.

- Open the site with `?birthday=1` and with `?bdaypage=1` / `?nobday=1`.
- Start Discover Truth and scroll the whole page: the arrow must point at the secret at every position; find a secret and check that the arrow moves on to the next.
- Open Mini Games, the card (five taps on the logo), the TV tuner, photo mode and the "What's new" window.
- Open the lightbox and the Safaris map; turn **reduced motion** on in the system and check that nothing loops.
- Check the browser console for errors; a failing request to GitHub's API is normal when the rate limit is reached.
- Sandboxes without internet cannot load CDN files; serve local copies of the libraries when testing offline, and test sounds, video and touch on a real phone.

---

## 12. Troubleshooting

| Symptom | Likely reason |
|---|---|
| Old version still shows | Browser cache → hard refresh or private tab; wait a minute after committing |
| A picture works locally but not online | Upper-case letters or spaces in the name, or the file was not committed |
| A Safaris stop shows fewer photos than uploaded | A number is missing in the sequence (`1,2,3,5` shows three) |
| Random pictures do not change | GitHub's file list could not be read (rate limit) and the fallback list is in use |
| A picture is missing from Random Choices | It is inside a sub-folder, matches `GALLERY_EXCLUDE`, or is HEIC |
| A character picture does not appear | HEIC format, or the file is not in `images/characters/` |
| TV code does nothing | The code is not in `TV_SECRETS`, or the video file is not named exactly like the code |
| Channel 99 says "warming up" | `videos/memories.mp4` is missing |
| Notes Wall says "still being set up" | `GUESTBOOK.url` is empty or was overwritten |
| Counter shows a "nap" message | The counting service is unreachable or `namespace` is invalid |
| A Tailwind class has no effect | The class is not in the pre-built block → rebuild it (section 3) |

---

Character art and photos belong to their respective owners. Audio used on the site (for example the supporter card song) is © its rights holders — replace it with material you have the right to use before publishing the site widely.
