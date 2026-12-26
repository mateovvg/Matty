# Matty — The Cute and the Only Cute

A playful, retro-cartoon-poster fan site for **Matty** (Mateo), built as a **single self-contained `index.html`** — HTML, CSS and vanilla JavaScript in one file. No build step, no framework to install: upload it and it runs.

Visual identity: purple checkerboard wall, pink floor, chunky stacked-shadow type, browser-window cards, mascots, sparkles and hand-made cartoon cutouts.

---

## Features

- **Hero** with mascots, floating clouds, sparkles and a scrolling marquee
- **About / Traits** cards styled as retro browser windows
- **Verified Identity Age** card + a hidden-secrets mission ("Discover Truth") that reveals Matty's real age
- **Mini Games** (Snake, memory cards, and *Matty's Escape*) in a pop-up menu. Escape has 20 levels that get steadily harder: level 1 takes 2 moves, the last one 24 moves; the game shows your moves next to the best possible number
- **Matty Vibes** and **Best Moments** — a pinned-polaroid photo wall where every photo keeps its own proportions (never cropped)
- **Gallery lightbox** — tap a photo, then browse with arrows, swipe, or the keyboard (← →); wraps around, shows a counter
- **Birthday countdown** to **December 29** — counts to the next birthday automatically every year; on the day it switches to a "Happy Birthday" screen with confetti
- **VIP Supporters** — circular photo cards, each with its own visual theme; cards can be **dragged to reorder**, and whoever sits in the first slot becomes the big featured card; **Nef**'s card plays "Everything Is Awesome" on tap
- **7 character cutouts** placed around the page, each interacting with a real element. Tap one to blow it up into a spotlight with a speech bubble; tap anywhere to close
- **Per-character effects**: every character has its own confetti style and synthesised sound (party poppers, golden stars, camera flash, champagne bubbles, peeking eyes, arcade pixels, falling hearts)
- **Easter egg**: tap the **MATTY** logo 5 times quickly → a printer prints **Matty's site-album card** (two-sided guide card, see *Update — Dec 24*). The old "Matty Party" only runs if the card script is missing
- **Greeting card maker** — visitors pick a character, an occasion (Birthday, Congrats, Thank you, Good luck, **Custom** with your own title, Just because), optionally add *To* / *From* names and their own message (up to 200 characters — the text automatically shrinks so it always fits the card), then **save the card as a PNG** or share it with the phone's native share sheet
- **Visitor counter** — an odometer-style "Matty Fans So Far" counter; each device is counted once
- **Notes Wall** — a moderated guestbook: visitors leave a note, see it as a private preview ("pending review"), and it goes public only after you approve it in a Google Sheet
- **Birthday theme** — on December 29 (the visitor's local date) the whole site switches to a party theme: berry-pink wall, golden hero, bunting, falling confetti, rising balloons and a welcome pop-up. Preview it any day by adding `?birthday=1` to the address (e.g. `index.html?birthday=1`)
- **Discover Truth game (mobile-friendly)** — 3 secrets, one in each third of the page, placed away from buttons/links. On touch screens: no dark overlay, secrets glow while on screen, and a bottom bar shows a radar arrow + COLD / COOL / WARM / HOT label (with a light vibration when hot). On desktop: the flashlight stays; scrolling with the wheel now updates what the light reveals. On all screens a **Hint 💡** button appears after ~20 s without a find and scrolls to the nearest secret. Code: `_pickTargets`, `updateRadar`, `useHint`, `targetOpacity` in `gameSystem()`.
- **📸 Photo mode** — yellow camera button (bottom-left). Hides the interface and shows a poster frame in 5 sizes (Story 9:16, Portrait 4:5, Square 1:1, Wide 16:9, Banner 3:1). Scroll to compose, press the shutter: saves a framed PNG (cream border + "MATTY ✦" caption + date), or opens the share sheet on phones. The picture is an exact snapshot of the page: the visible DOM is cloned with every computed style inlined, fonts/images are embedded, and the browser itself renders it through an SVG `foreignObject` (`_pmSvgShot`), so text, shadows, gradients and the checkerboard match the screen. If a browser can't do that, it falls back to html2canvas (lazy-loaded from cdnjs, with extra fixes). Fonts are embedded from the Google Fonts / Font Awesome CSS (latin subset). Code: `pm*` methods in `gameSystem()`, CSS block "PHOTO MODE". To remove the feature: delete the `.pm-fab` / `.pm-layer` HTML, the `pm*` methods and the CSS block.
- **🌱 Matty Garden** (`#garden`, nav link "Garden") — type a word and it grows a garden. Two looks, picked with the two cards on top:
  - **Midnight Roses** — a faithful take on the reference video: serif words on deep navy, blue vines, velvet roses, butterflies, 10 palettes (Rose noir, Paper, Midnight, Citrus, Orchid, Moss, Tomato, Butter, Blush, Mono).
  - **Matty Bloom** — the site's own poster-pop style: checkerboard + big pink disc, stacked-shadow letters, smiling daisies/puffs/stars, sparkles, hearts, a little sun pal as the visitor; 8 palettes taken from the site colours.
  - 7 motions: Breathe, Grow & wither, Typed, Gust, Mood, Scatter, Visitor. Poster sizes 1:1, 4:5, 9:16, 16:9. "Regrow garden" re-rolls the layout.
  - Exports: PNG, **real vector SVG** (fonts embedded), MP4 loop (H.264 where the browser can write it, otherwise WebM). **Every video starts from an empty page** (a short blank beat, then the words are typed from the very first letter, the garden growing with them, then the chosen motion plays; Typed / Grow / Scatter hold with a gentle sway). The two-choice control **How the video ends** ("Words erase · loops" / "Words stay") only decides the ending; it has no effect on the start. The recorder warms up the encoder on the blank first frame and waits for *real encoded data* (the recorder's first chunk is an empty 1-byte one, which used to end the warm-up too early on phones, especially at 9:16) so the first letters can't be swallowed. The panel shows the real video length. The old PNG-frames .zip was removed on request (too big, little use).
  - Layout: a simple 4-step panel (1 type a word · 2 pick colours · 3 pick a motion · 4 save) with "Save picture" right under the preview; poster size, the "How the video ends" choice, SVG export and the video size/info are folded into **More options**.
  - Edit: palettes in `NOIR` / `BLOOM`, motions in `MOTIONS`, look names in `STYLES` (script "MATTY GARDEN" at the bottom of the file). One drawing routine feeds a canvas pen and an SVG pen, so screen, PNG and SVG always match. It only animates while visible, caps canvas resolution, and respects reduced-motion (shows a still).
  - The Newsreader font is fetched lazily the first time the section comes into view.
- **Age card** — shows 22 with a playful hint until the secrets are found, then reveals the real age with a "Confirmed" stamp. The real age is calculated from `SITE.birthYear` and `BIRTHDAY`, so it goes up by itself every year
- **Matty's Safaris** — a poster-style world map card. 24 stops in travel order (the first is Ecuador, where Matty was born). Between **countries** a plane flies a big arc (it even crosses the Pacific the short way); between **places inside the same country** a little car drives a pink dashed road. Visited countries light up, pins drop, a stamped card shows the place with its photos, and tapping a photo opens a viewer with swipe / arrows.
  - **Stops** live in the `JOURNEYS` list in the script (`place`, `country`, `flag`, `folder`, `pin: [lat, lon]`, `note`, optional `caps` and `by: 'car' | 'plane'`).
  - **Photos** go in `images/<folder>/1.jpg, 2.jpg, 3.jpg …` — any number; the site finds them by itself (it stops at the first missing number). Folders: `ecuador, sao-paulo, las-vegas-grand-canyon, los-angeles, vietnam, hong-kong, shanghai, hanoi, kuala-lumpur, mauritius, antalya, cape-town, malaysia, el-nido, manila, qatar, turkey, cape-cod, miami, boston, new-york, michigan, chicago, cincinnati-detroit`. Photos load only when you reach a stop. Use ~1000–1200px JPEGs.
  - **Controls (no scroll tricks):** the map is a normal card. Move with the big **Next** button, **Back**, the stop picker (native dropdown), **Auto tour** (▶/⏸), the ← → arrow keys, or a swipe on the map. Tapping Next / Back while the plane is flying skips to the landing. Flight time is `FLIGHT_MS` in the script (plane between countries, car inside a country). Reduced-motion users get instant jumps.
  - The map opens directly on Ecuador. The world is drawn on a single window-sized canvas (light on memory — no black tiles on phones).
  - The map always fills its window, has no frozen scroll zones, and only shifts its focus to make room while a card is visible. The previous winding-line version is kept in `index-safaris-route-v1-backup.html`.
- **Single yellow loading screen** that waits until every gallery and character image is fully loaded and decoded, then slides away — so images simply *appear* while scrolling
- Responsive on phones, tablets and desktops; respects `prefers-reduced-motion`; keyboard accessible with ARIA labels

---

## Project structure

```
/
├── index.html                     ← the whole site
├── guestbook.gs                   ← Google Apps Script backend for the Notes Wall (paste into Apps Script, not uploaded to the site)
├── README.md
├── images/
│   ├── aura.jpg                   ← gallery photos (see GALLERY)
│   ├── artist-soul.jpg
│   ├── gym-life.jpg
│   ├── cute-essence.jpg
│   ├── model-vibes.jpg
│   ├── matcha-lover.jpg
│   ├── birthday-cake.jpg
│   ├── foodie-moment.jpg
│   ├── coffeeTime.jpg
│   ├── memoryWall.jpg
│   ├── shopping.jpg
│   ├── snipeTime.jpg
│   ├── nef.jpg                    ← supporter photo(s)
│   ├── victory.jpg                ← shown on the win screen
│   ├── cover/                     ← matty-cutout.webp, matty-gazette.webp, matty-poster.webp (hero + birthday cover)
│   └── characters/                ← NUMBERED pictures, no names needed: 1.webp, 2.webp, 3.webp … (WEBP preferred, PNG works; upload only WEBP)
│       ├── 1.webp                    transparent-background cutouts, ~900 px tall, < 150 KB each
│       ├── 2.webp                    used at random by: Memory game · the 7 characters around the site · "Make a Card"
│       └── …                         keep the numbers consecutive (1, 2, 3 …) so the site can find them even if GitHub's file list is blocked
├── videos/
│   ├── memories.mp4               ← channel 99 (5 fast knob taps)
│   └── 2600.mp4                   ← TV code 2600 (video named like its code)
│   └── 1234.mp4                   ← TV code 1234 (video named like its code)
├── birthday-page.html             ← the separate birthday page (opens on Dec 29 Qatar time / TV code 2001)
├── birthday/                      ← the birthday page's files: cover/ gifs/ photos/ songs/ music/ voices/ special/ (see birthday/README.md)
└── songs/
    └── everythingIsAwesome.mp3    ← played by Nef's card
```

All paths in `index.html` are **relative**, so the folder layout above must be kept exactly (file names are case-sensitive on GitHub Pages).

---

## Run it

- **Locally:** open `index.html` in a browser. (An internet connection is needed for the CDN libraries below.)
- **GitHub Pages:** push the files to your repository → *Settings → Pages* → deploy from the `main` branch (root). Works with a custom domain.
- After uploading a new `index.html`, do a **hard refresh** (or open a private tab) to bypass the browser cache.

### External libraries (loaded from CDNs)

| Library | Used for |
|---|---|
| Tailwind CSS (CDN build) | utility classes / layout |
| Alpine.js 3.13 | all interactivity (loader, games, lightbox, spotlight, supporters) |
| GSAP 3.12 | cursor + small animations |
| canvas-confetti 1.6 | confetti effects |
| AOS 2.3 | scroll-reveal animations |
| Font Awesome 6.4 | icons |

---

## Editing the content

Everything editable is marked with **✏️** in the code. The main settings live in the `<script>` at the bottom of `index.html`.

### Gallery photos — `GALLERY`

```js
{ url: 'images/aura.jpg', title: 'The Aura', desc: 'A presence that commands the room.', w: 1080, h: 1350 },
```

- `url` — path to the photo, `title` / `desc` — caption text.
- `w` / `h` — the photo's real pixel size. These reserve the right amount of space before the image loads, which prevents the page from jumping. Any aspect ratio works; photos are never cropped.

### Character pictures + speech bubbles — `CHAR_DATA`

**Pictures need no names (Dec 24):** put numbered files `1.webp`, `2.webp` … in `images/characters/` (WEBP preferred; PNG works too; upload only WEBP). The Memory game, the 7 characters around the site and "Make a Card" pick from the whole folder at random. Same number in two formats counts once, WEBP wins. If GitHub's file list can't be read the site tries `1.webp, 2.webp …` by number (stops after 3 missing numbers in a row), so keep numbers consecutive. The `char-*.png` files below are only an old fallback.


```js
'lean': { img: 'images/characters/char-lean.png', title: 'Welcome! 👋', text: "Hey, I'm Matty! ..." },
```

Keys (`lean`, `point-up`, `lookdown`, `toast`, `shoulder`, `point-side`, `heart`) match the character's CSS class. Edit `title` and `text` freely. Each key's confetti + sound style lives in `CHAR_FX`.

### Birthday — `BIRTHDAY`

```js
const BIRTHDAY = { month: 12, day: 29 };
```

Change the month (1–12) and day. It always counts down to the *next* occurrence, so it never needs updating.

### VIP supporters — `SUPPORTERS`

```js
{ name: 'Name', desc: 'Short description', img: 'images/photo.jpg', theme: 'auto', badge: '⭐' },
```

- **Order = order on the page.** The first entry becomes the big full-width card (visitors can also drag cards live).
- `img: ''` shows a circle with the first letter of the name instead of a photo.
- To hide a supporter without deleting them, put `// ` in front of their line (as done for `lobo`).
- `theme` picks the card style: `goat`, `cosmo`, `chad`, `honda`, `moudir`, `bandar`, `lobo`, `carlos`, `aiden`, `christopher`, `shawn`, `nef`, or `auto` (automatic colour).
- **Sizes:** the grid is a "bento" layout. Each theme has its own size set in its CSS block (`--c4` / `--c6` = columns on tablet / desktop, `--r` = rows, `--mh` = minimum height), so every card has its own shape. The first card is always the big full-width one.
- To hide a supporter without deleting them, put `// ` in front of their line (as done for `lobo`).
- To invent a new look, copy any `.sup-<theme>` CSS block, rename it, and use the new name as `theme`.
- Paste new supporters above the "paste new supporters ABOVE this line" comment, and keep the commas.

### Greeting cards — `CARD_OCCASIONS`

Each occasion has an `id`, a button `label`, a big `head` title (1–2 lines) and a ready-made `line` message. Add or edit entries freely; the card is drawn on a canvas (1080×1350) using the site's own fonts and character images from `CHAR_DATA`.

### Visitor counter — `VISITOR_COUNTER`

```js
const VISITOR_COUNTER = { enabled: true, namespace: 'mateo-matty-site', key: 'visitors' };
```

- Uses the free **Abacus** counting service (`abacus.jasoncameron.dev`); no account needed.
- **Change `namespace`** to your own domain or any name only you use (3–64 letters, numbers, `-`, `_`, `.`), so nobody else shares your counter.
- A device is counted once (remembered in the browser's local storage). If storage is blocked, the number is shown but not increased. If the service is unreachable, the counter shows a friendly "taking a nap" message instead of a fake number.
- Set `enabled: false` to hide the section completely.
- Privacy note: loading the counter sends a request to the Abacus service (like any third-party request, it sees the visitor's IP address).

### Notes Wall — `GUESTBOOK` + `guestbook.gs`

```js
const GUESTBOOK = { url: '', cooldownDays: 7, rejectedShowHours: 24, pageSize: 24 };
```

**How it works**

1. A visitor writes a note (name + message, no links). It appears **only to them** as a preview with a "pending review" badge.
2. The note is saved in your Google Sheet with the status **Pending**, and an email is sent to the address set in `guestbook.gs` (`NOTIFY_EMAIL`).
3. You change the status in column E to **Approved** — the note appears on the public wall right away. Set **Rejected** and the sender sees "wasn't approved" for 24 hours (`rejectedShowHours`), then the note disappears from their device.
4. One note per device every **7 days** (`COOLDOWN_DAYS` in the script and `cooldownDays` on the site).

**Setup (about 10 minutes)**

1. Create a new Google Sheet.
2. *Extensions → Apps Script*, paste the whole of `guestbook.gs`, save.
3. Pick the function `setup` and press **Run** (allow the permissions — Google calls it "unsafe" only because you wrote it). This builds the `Messages` tab with a status dropdown.
4. *Deploy → New deployment → Web app* — Execute as **Me**, access **Anyone** → Deploy → copy the URL ending in `/exec`.
5. Paste it into `GUESTBOOK.url` in `index.html`. Until you do, the section shows a friendly "still being set up" message and the form is disabled.

After editing the script later: *Deploy → Manage deployments → Edit → Version: New version → Deploy* (the URL stays the same).

**Good to know**

- Notes are shown as plain text (never HTML), links are blocked, and a hidden honeypot field plus a site-wide rate limit stop most bots.
- The one-note-per-week limit is tied to the device's browser storage and a device id saved in the sheet (hidden column F); a determined visitor could bypass it by clearing storage.
- Visitors' notes and names are stored in your sheet; mention it in your privacy notice if you publish the site widely.

### Other editable values

- **Real age:** set `SITE.birthYear` (currently 2000). It is combined with `BIRTHDAY` so the age updates automatically every December 29.

- **Ages** for the mission game: `SITE.fakeAge` / `SITE.realAge`.
- **TikTok link:** the `tiktok-inner` link in the About section (`✏️ EDIT: TikTok link`).
- **Marquee words, titles, copy:** plain text in the HTML.
- **Colours:** CSS variables at the top of the `<style>` block (`--purple`, `--pink`, `--orange`, `--yellow`, `--teal`, `--ink`, `--cream`…).

---

## Images — recommendations

- **Gallery photos:** about **1080 px wide**, JPEG quality ~80 %, ideally **under 300 KB each**. Very large originals (3000 px+) are the #1 cause of scroll stutter on phones.
- **Characters:** WEBP (or PNG) with transparent background, numbered `1.webp, 2.webp …`, ~900 px tall, under ~150 KB each.
- **Supporter photos:** square-ish, ~400 px is plenty (they are shown as small circles).

---

## Performance notes

The site is tuned for smooth scrolling on phones:

- The loading screen preloads **and decodes** every gallery/character image before revealing the page.
- The gallery shows small, screen-sized copies of the photos (created once during the loading screen); the full-size originals are only used in the pop-up view. Big originals are the #1 cause of scroll stutter.
- Gallery `<img>` tags carry `width`/`height` so no layout shift happens while photos load.
- Background animations (checkerboard, floor) move with `transform` instead of repainting.
- Supporter cards **pause their animations while off-screen**; the pulsing glows become static on touch devices.
- Scroll handlers are throttled to one update per frame and avoid forced layout reads.
- Heavy effects (backdrop blur, tilted/filtered photos, text-gradient animation) are simplified on small screens.
- `prefers-reduced-motion` disables motion and skips confetti.

---

## Accessibility

- Semantic sections with `aria-labelledby`, a "Skip to content" link, and visible focus styles.
- Characters, gallery items and lightbox controls are real buttons with labels; `Esc` closes pop-ups.
- Decorative art is marked `aria-hidden`.

---

## Browser support

Current versions of Chrome, Edge, Safari and Firefox on desktop and mobile. Effects degrade gracefully where a feature is missing (for example, emoji confetti falls back to stars on very old confetti builds).

---

## Credits

Made for **Matty**. Character art and photos belong to their respective owners. "Everything Is Awesome" is © its rights holders — replace `songs/everythingIsAwesome.mp3` with a track you have the right to use if you publish the site publicly.

## ⚡ Performance notes
- Tailwind is **pre-built and inlined** (`<style id="tw-prebuilt">`) instead of the 300KB in-browser compiler. If you add brand-new Tailwind classes to the HTML, the block must be rebuilt (ask me, or run `npx tailwindcss --content index.html --minify`).
- Google Fonts, Font Awesome and AOS CSS load without blocking the first paint; scripts use `defer` (Alpine is last on purpose, so everything it needs is ready).
- Every section and the footer pause all their looping animations while off-screen (`.sec-off`), so only what is visible animates.
- The world map moves with transforms only, and VIP cards, gallery thumbnails and the preloader were already tuned earlier.

## 📤 Uploading photos to GitHub
1. Open the repository on github.com → open the `images` folder → **Add file → Upload files**.
2. Drag the place folders (e.g. `los-angeles`, with `1.jpg`, `2.jpg`… inside) into the page — GitHub keeps the folder structure. Max ~100 files per upload, so do a few folders at a time.
3. Write a short message (e.g. "Add LA photos") → **Commit changes**.
4. Wait ~1 minute for GitHub Pages to rebuild, then refresh the site (hard refresh if the old version shows).
File names must be lowercase and numbered without gaps (`1.jpg, 2.jpg, 3.jpg …`) — the site stops at the first missing number.

### 🎬 Page order: 5 acts
The page is now an "episode" in five acts, each opened by a full-bleed colour strip (`.act-bar`, ids `act-meet` … `act-crowd`):
1. **Meet Matty** — The Character, Best Traits
2. **See Him** — Matty Vibes, Best Moments
3. **The World** — Safaris map, Birthday countdown
4. **Playground** — Ready to play, Matty Garden, Make a Card
5. **The Crowd** — VIP Supporters, Notes Wall, Fans counter

Nothing was removed — sections were only moved. The top nav now links to the five acts. To go back to the old order use `index_before_acts.html`; to retitle an act edit its `.act-bar` block, to recolour it change `--a`.

### 🎨 Page themes
A round 🎨 button (bottom-right) opens the theme picker: **18 themes** — the 8 *Matty Bloom* and 10 *Midnight Roses* palettes of the Garden — plus "Surprise me". The choice is remembered (localStorage).
- **One source of colours:** the picker reads `window.MattyPalettes` (= the Garden's `NOIR` / `BLOOM` arrays). Edit a palette there and both the Garden and the page theme change.
- **How it works:** a theme only re-points the site's CSS variables (`--purple`, `--pink`, `--orange`, `--red`, `--yellow`, `--teal`, `--sky`, `--cream`, `--ink`, `--on-bg`, `--g1…g4`). Colours are auto-adjusted so ink text stays readable on every accent, light themes switch page text to ink, and card headings are deepened to stay readable on cream cards.
- **Default** = *Poster Purple* (no overrides at all = the original look). The supporters' own card designs, the character art and the map keep their own fixed colours.
- Code: CSS block "PAGE THEMES", the `#th-fab` / `#th-sheet` markup, and the `<script>` "PAGE THEMES" at the very bottom.

### 🎂 Birthday party theme (Dec 29 / preview with `?birthday=1`)
On the birthday (visitor's local date) — or any day with `index.html?birthday=1` — the whole site turns into a party:
- Hot-pink party wall, golden sunburst behind the hero, sweeping spotlight beams, twinkling glitter, falling confetti and rising balloons.
- A **letter bunting** spelling HAPPY BIRTHDAY (MATTY on wide screens), polka-dot act bars, welcome pop-up with confetti.
- **Scroll wishes:** every time a new section scrolls into view a speech-bubble card pops up from a corner (alternating sides) with a birthday message and a small confetti burst — one at a time, never blocking taps. Edit the texts in `initBirthdayWishes()` (`WISHES` list).
- The 🎨 picker gets a first entry "Birthday Party 🎂"; a visitor's other choice is remembered for that visit only, so the party look is back next time.
- Reduced-motion users get no beams/rays/glitter and simple appearing bubbles. Nothing at all renders on normal days.

## Two styles (Matty / Garden)
The floating 🎨 button now opens a sheet with a **Style** choice at the top:
- **Matty style**: the original retro cartoon poster look (unchanged).
- **Garden style**: moody, soft and glowing. Serif titles, soft clay cards, glowing fireflies, paper-cut hills in the hero, a thin frame around the page.
All 18 palettes work in both styles, and each style remembers its own palette (`matty-style`, `matty-theme`, `matty-theme-garden` in localStorage).
Garden style needs `color-mix()` support; in older browsers the site simply stays in Matty style.
Also works together with the birthday theme (`?birthday=1`).

### Garden style = "Midnight Roses" (full redesign, v3)
The Garden style is the whole site in the look of the Midnight Roses garden: ink-blue, velvet red, quiet drama. It changes the structure, not just the colours:
- **Living garden (script `Flora` in the PAGE THEMES script):** ink vines grow along both edges as you scroll; roses, tulips, daisies, bluebells, blossoms and buds bloom on them; velvet hearts hang on strings; butterflies and birds fly to the hearts and flowers (the heart pulses and floats little hearts). Tap an empty spot to pop a flower; nearby butterflies fly to it. Colours come from the picked palette. With "reduce motion" nothing flies and the vines are static.
- **Living backdrop:** a slow drifting aurora of rose and ink-blue light, a moon that rises slowly as you scroll, twinkling stars, swaying silhouette plants (grass, ferns, bellflowers, small blooms) along the bottom that lean with the scroll speed, and rose petals drifting down.
- **Navigation:** numbered top links (01 About … 05 Crowd); a bottom dock of chapters on phones and tablets.
- **Acts:** a velvet wax-seal numeral between two flourishes, serif italic title.
- **Panels:** "botanical plates" with a thin double frame; "Matty Vibes" is a sideways deck of tarot-like cards; "Best Moments" is a wall of framed prints with numbered captions.
The Matty style is untouched. Previous Garden versions: `index_before_garden2.html` (colours only) and v2 "Night Atlas" (not kept as a file).

## 3D hero title ("MATTY." in the middle)
The hero `<h1 id="hero-title">` is turned into real 3D type by the **HERO 3D** script at the end of the page (CSS block "3D HERO TITLE" sits just before the reduced-motion rules).
- **At rest it looks identical to the flat title** in each style: Matty keeps the cream face, ink outline and the orange / orange-red / teal / ink stacked shadow; Garden keeps the serif italic with its lamp glow. Colours come from the palette variables, so every theme works.
- **Mouse:** the word tilts toward the pointer anywhere over the hero, the stacked shadow becomes real depth, and letters near the pointer lift out.
- **Drag (mouse or finger):** spin the whole word, release and it springs back (sideways drags only on touch, so page scrolling still works). **Tap/click a letter:** it hops and spins. Flipped over, each letter shows a cream/ink back face.
- Idle: a slow breathing sway. No CSS `perspective` is used on purpose (Chromium rasterises perspective text blurry); depth foreshortening is faked per letter instead.
- `prefers-reduced-motion` or no JS: the original flat `<h1>` stays untouched. Screen readers read it through `aria-label="MATTY."`.
- Backup before this change: `/tmp/index_before_3dtitle.html` (session only).
Tested in Chromium (desktop + phone viewports, both styles); not tested on Safari, Firefox or real phones.

## Discover Truth — fingerprint gems fix
- **Position bug (Garden style):** the 3 hidden gems were rendered inside `<main>` (`position: relative`) but placed with page coordinates. In the Garden layout `<main>` starts ~950px below the page top, so every gem was shifted and could land off the intended spot / out of view (and tapping them did not count). The gems' container now lives right after `</main>` (static body), so `left/top` are true page coordinates in every style and layout.
- **Colour bug (themes + Garden):** the gem used `--yellow` / `--ink`, which palettes and the Garden style remap (Garden turns `--ink` cream), so it turned into a dull gold disc and nearly vanished on some backgrounds (Tomato, Mint Pop, Butter...). It now uses fixed colours: yellow face, ink outline and fingerprint, plus a cream halo, so it reads on light and dark pages alike. Opacity rules (touch 0.4, flashlight 0.55, hint 1) are unchanged, so the difficulty is the same.
- Tested in Chromium: phone + desktop, Matty and Garden styles, all 18 palettes (close-ups reviewed), tap/click counts a find, no page errors. The test machine had no internet, so Font Awesome (which draws the fingerprint icon) was loaded from a local copy of the same 6.4.0 CSS; on the real site it comes from the CDN as before.

## 3D title — performance pass (same design, much lighter)
Why it lagged: each letter was built from 15 stacked text layers (90 in total) that the browser had to composite and depth-sort every frame, and a loop kept running even when nothing moved. Measured with the CPU throttled 6x (a slow phone): ~31 ms per frame, 38 slow frames in a 2 s drag.
What changed (the look is unchanged):
- **Rest = the original flat title.** The 3D layers are switched off and the original text is what you see, so the resting design is pixel-identical (0.00% difference in both styles, phone and desktop) and costs nothing. The 3D wakes only on hover / drag / tap and settles back by itself, stopping the animation loop completely.
- **Exact positions.** 3D letters are placed at the x each letter has in the original text (kerning included), so there is no jump when it wakes or settles.
- **Adaptive detail.** Layers per letter start at 15 (mouse) or 10 (touch) and the script drops to 10, then 5, by itself if it sees slow frames. The colour bands keep the same thickness at every level.
- **Fewer writes.** Per-frame style updates are skipped when a value did not change.
Result under the same throttled test: ~20 ms mean per frame and 12 slow frames (from 31 ms / 38), with zero cost at rest. Backups: `/tmp/index_before_perf3d.html` (session only).

## Mini Games v2

- **Frozen background**: opening Mini Games locks page scroll (scroll position is kept and restored), makes everything behind the window `inert` (no clicks / focus), pauses CSS animations behind it and sleeps the heavy loops (GSAP ticker, Garden flora canvas, 3D hero title, generator preview). Closing (X, Esc or click outside) restores everything.
- **Snake**: win by collecting `SNAKE_GOAL` stars (default 25, ✏️ editable near `MATTY_PICS`). The snake speeds up, has a progress bar, best score, queued inputs, keyboard (arrows/WASD), swipe and the on-screen pad. Crashing shows "Try again" (no silent restart).
- **Memory**: 8 Matty pictures (`MATTY_PICS`, embedded as tiny WebP so the site stays one file; swap any `src` for `images/your-photo.jpg`, portrait 4:5 works best). 3D flip cards, a 2-second memorise peek, moves / pairs / timer, combo chip, best moves, shake on mismatch and confetti on each match. NOTE: the 8th picture is a close-up crop of the first one because the upload held only 7 different pictures.
- **Escape**: the cube you must free is an animated palette gradient (orange → red → pink → purple, follows the active theme) with a glow, shine and spinning star; the gate is a marching striped bar. Pieces lift while dragged, the cube zips out of the gate, a "Level cleared" banner shows 1-3 stars (vs. the par), and the final win shows total moves + stars.
- **Win celebration** (all three games): confetti cannons + star bursts, rotating sunburst, a random Matty portrait with a trophy badge, 1-3 star rating, stat chips, Play again / Menu.
- Mafia is untouched.

### Mini Games in the Garden style
- The Mini Games window now follows the active style: in **Garden** it becomes a midnight "plate" (hairline borders, serif/mono type, lamp-gold glow) and every game uses the picked palette (tiles, chips, progress bar, memory cards, Escape board/pieces/gate, the glowing cube, win card, confetti, and the Snake board colours).
- Performance: the full-screen `backdrop-filter` blur behind the window was removed (it made dragging stutter, worst in Garden); the scrim is now solid. Escape pieces no longer scale/transition while dragged.

### Matty Garden tool · "Matty Bloom" skin inside the Garden site style
- Fix: with the whole site on Garden (rose) style and the Matty Garden tool on its Matty Bloom skin, the menus/options came out light-on-light and unreadable. The tool's panel and the two skin cards now keep the poster colours (cream panels, dark text) in that combination (one CSS rule, search for "Matty Garden tool with its").

## Matty Garden · video recording v2
- **Frame-by-frame render (WebCodecs + a tiny MP4 writer)**: every frame is drawn at its exact time by the *same* `drive()` + `paintTo()` the live preview uses, so the video is as smooth as the preview, at **60 fps by default**, at high bitrate (about 0.16 bit/pixel/frame, 6–40 Mbps), with **no warm-up delay** (the old real-time recorder waited up to 4 s before the first frame). H.264 is tried first, then VP9-in-MP4. The preview pauses while a video is being rendered so the render gets the whole CPU; a % counter shows on the button.
- **More options → Video smoothness**: 60 fps (default) or 30 fps (smaller file).
- **Follows the picked motion**: Breathe / Gust / Mood / Visitor type the words from the first letter, then play *that* motion for one full loop (end: words erase, or stay). Grow & wither / Typed / Scatter already start from nothing, so the video is exactly one full cycle of the motion (the "How the video ends" switch doesn't apply to them). Before, those three played a generic breathe instead of the chosen motion.
- Fallback: browsers without WebCodecs (or if the MP4 writer can't be loaded from jsdelivr) use the old real-time MediaRecorder, now with a much shorter warm-up.
- Fixed: the Save video button kept saying "Recording… 100%" after a save.
- Garden full check: all 7 motions × 4 sizes × palettes × both skins, odd texts (empty, emoji, accents, Arabic, very long), PNG + SVG export, phone layout — no errors found.
- Matty Bloom video: the moving checkerboard now runs on the video's own clock, so it moves from the very first frame (before, it stayed still until the motion started, a few seconds in).
- **More options** is now grouped: *Picture* (poster size, Save as SVG) · *Video* (Smoothness 30 / 60 / 120 fps, Ending) · a short summary of the video you will get. **120 fps** is optional (60 stays the default); if the device can't encode it the render falls back to 60 (then 30) and says so.
- **Quality** (More options): *Standard* = 1080 px (720 px on phones; the button shows the real number) or *Ultra · 4K* = 2160 px. It applies to Save picture (PNG) and Save video; the bitrate scales up (up to 80 Mbps at 4K). If a device can't encode 4K video it falls back to Standard and says so.

## Social Signal Room (new)
A dedicated social-media section (`#social`, between "Meet Matty" and ACT 02) built as a retro TV: every account is a **channel**.
- Screen with static/glitch channel switching, ON AIR light, floating brand icons, animated logo and a "Tune in" button (confetti burst).
- Channel guide beside/below the TV (click, arrow keys, or the TV knob). Auto-cycles while visible until the visitor interacts. A dashed "More soon" slot invites new channels. A scrolling tape repeats all handles.
- Channels now: TikTok `@mateo_vvg` and Instagram `@mateoovvg`. The old TikTok pill in the age card was removed (its CSS `.tiktok-inner` is kept).
- **To add a platform:** in the script, find `const SOCIALS = [` and paste one line (template is commented under `✏️ ADD MORE`). Fields: `id, name, handle, url, icon (Font Awesome class), a/b (brand colours), fx ('glitch' or ''), blurb, cta`.
- Styles: Matty (chunky orange TV, pink in birthday mode), Garden (midnight glass TV, serif/mono, lantern glow, follows every palette), phones (stacked, side sticker hidden), reduced motion (no loops, instant swap), pauses when off-screen / tab hidden / mini-games open.
- Tested in Chromium (desktop + 390px phone, Matty and Garden, Bloom/Noir palettes, birthday mode). Not tested: Safari, Firefox, real phones.

## Secret Channel 99 — "Memories" (new)
A hidden channel inside the Social Signal Room TV.
- **Unlock:** press the TV knob **5 times in a row** (each press within 2 s of the last). Presses 3–4 make the TV rumble as a hint. On the 5th the TV goes wild for ~3 s (shaking, flashing colours, hue-rotation, random emoji and explosions, a final big bang) and then channel 99 starts playing.
- **Channel 99:** a 30 s fast, gentle "memories" slideshow video (countdown 3-2-1, 44 photos, chapter captions, "Happy Birthday Matty" finale) with a soft music-box **Happy Birthday** tune. Play/pause and sound buttons sit on the screen. It pauses when the TV is off-screen, the tab is hidden, or the mini-games window is open.
- Once found, a **Memories (CH 99)** chip stays in the channel guide (remembered in the visitor's browser, key `matty-ch99`). The knob on channel 99 returns to channel 1.
- **Files:** upload the video to the repo as `videos/memories.mp4` (the file is in `videos/` here). If it is missing the screen shows "Channel 99 is warming up…".
- **Settings:** `const CH99 = { enabled, video, presses, window }` in the script (`✏️`). `enabled: false` removes the secret entirely.
- Styles: Matty (chunky), Garden (glass), all palettes, birthday mode, phones (video letterboxed so nothing is cropped). Reduced motion: no storm, short fade, and the video starts paused.
- The video was made with `memories-source/gen.py` (Python + OpenCV + ffmpeg) and the tune with `memories-source/music.py`; re-run them to add photos.
- Tested in Chromium with a VP9 copy of the video (headless Chromium has no H.264); the real file is H.264 + AAC, which every browser plays. Not tested on Safari/Firefox/real phones.

## Birthday countdown page — birthday.html (teaser)
A small standalone page (not linked from the main site yet): live countdown (days / hours / minutes / seconds) to Matty's birthday on **Dec 29**, in each visitor's local time, with a progress bar toward the next birthday, floating balloons, ticker and a confetti party screen on the day itself (then it counts down to next year).
- ✏️ Edit the date in `var BIRTHDAY = { month: 12, day: 29 }`; the back button is `href="index.html"`.
- Preview: `birthday.html?today=1` (party screen) or `birthday.html?date=2026-12-28T23:59:50` (any moment).
- Matty poster style (checkerboard, stacked shadows), responsive, reduced-motion safe, screen-reader friendly (updates once a minute). To add it to the site later, link to `birthday.html` from any button.

## Magazine Cover hero (new) + welcome block
The top of the site is now a **magazine cover**: yellow/orange sunburst, the big 3D "MATTY." masthead, the cartoon cut-out of Matty (castle + carousel) standing in front of it, cover-story cards, "Top 5 traits", an "100% CUTE" burst, the mascots and a barcode strip. It is the same hero section with extra layers, so every old hero feature (3D title drag, mascots, pills, tagline) is still there.
- **Switch back to the old hero:** in `<section id="top" class="hero" data-hero="cover">` change `cover` to `classic` (one word). Nothing was deleted.
- **Swap the picture — any format:** just upload a file named `images/cover/matty-cutout.webp`, `.png`, `.jpg`, `.jpeg`, `.avif`, `.gif` or `.svg` (no code change). The page tries each extension until one loads. Best: transparent PNG/WebP/AVIF, ratio 3:4 (e.g. 840×1120); a JPG works but keeps its background. Another file name? change `src` + `data-img-base` on the `<img>` inside `.cv-hero`.
- **Files:** `images/cover/matty-cutout.webp` (transparent cut-out, 840×1120) and `images/cover/matty-poster.webp` (full illustrated poster, 1500×1997) — upload the `images/cover/` folder with the site.
- **Welcome block:** under the hero, the full poster sits in a frame next to a short welcome ("Welcome to Matty's world"; edit the words in the `#poster` section). Click = full size in a new tab. Same any-format rule: `images/cover/matty-poster.(webp|png|jpg|jpeg|avif|gif|svg)`; the links follow the file that loaded.
- Styles: Matty (poster look), Garden ("night edition": glowing rays, glass cards, serif/mono), all 18 palettes, birthday mode (golden rays + "Happy Birthday, Matty!" / "IT'S TODAY!"), phones (single column flow), tablets and landscape.
- Tested in Chromium: desktop 1280/1920, tablet 820, phone 390, Matty + Garden + birthday. Not tested: Safari, Firefox, real phones.

## TV tuner + secret codes (new) — your easter-egg tool
Inside the Social Signal Room TV.
- **Open it:** press and **hold the knob ~0.65 s** (a ring fills, light vibration on phones) — or focus the TV and press **T**. A tap still switches channels as before.
- **Use it:** the screen becomes a tuner with a number pad (a physical keyboard works too: digits, Backspace, Enter, Esc). The antennas move as you type. A wrong number = static ("no signal"); after 5 wrong tries the keypad locks for 8 s. A right number "locks the signal" and shows the secret **inside the TV**.
- **Add a secret:** edit `const TV_SECRETS = [ … ]` in the script (✏️ examples are commented there). One line each: `{ id, code: '2026', type, title, text, src }`. Types: `text` (card), `image`, `video`, `file` (download button), `link` (button, never auto-opens), `html` (a page shown in a sandboxed frame — scripts allowed, no access to the site), `js` (a .js file defining `window.MattySecretRun = function (ctx) {…}` or inline `run`), `css` (restyles the whole site; enter the code again to remove it), `channel99` (jumps to the memories channel).
- **Hide a code from the source:** use `hash:` instead of `code:`; get the value with `MattyTV.hash('2468')` in the browser console. Honest note: this hides only the code — anyone can still open a file path they find in the source.
- **Quick test without editing:** console → `MattyTV.add({ code: '555', type: 'text', title: 'Hi', text: 'It works' })`.
- **Settings:** `const TV_TUNER = { enabled, holdMs, maxDigits, maxFails, lockSec, showCount, hint }`. `showCount` shows "found / total" in the tuner (found secrets are remembered per visitor, key `matty-tv-found`). `enabled:false` switches the whole thing off.
- A test secret (code **1234**, type `text`) is in the file — change or delete it.
- Works in Matty, Garden, every palette, birthday mode, phones (keypad fits the screen) and reduced motion (no antenna sway/flash). Decorative stickers never block taps. Pauses/stops with the same rules as the other channels.
- Tested in Chromium (desktop, 390px phone with real touch long-press, Matty + Garden, reduced motion): hold, wrong code, text/js/html/css secrets, keyboard open/Esc. Not tested: Safari, Firefox, real phones, video/file secrets with real files (none exist yet).

## TV power on/off (new)
The Social Signal Room TV now **starts switched off** (black glass + a "Tap to turn on" button, sticker says "Standby"). Turning it on plays a CRT flash and a tiny power-on sound; channels only auto-rotate while it is on.
- **Turn on:** the big button, the ⏻ pill under the TV, or simply the knob / a channel in the guide / `T` / the CH 99 chip (all of them wake the TV first, they don't skip a channel).
- **Turn off:** the ⏻ pill (CRT line collapse + soft blip). Switching off closes the tuner / secrets and leaves channel 99; the TV remembers the channel it was on.
- **Sound:** 🔔/🔕 pill mutes the power sounds (remembered per visitor, key `matty-tv-sfx`). Sounds are synthesized (no files) and only play after a tap.
- **Settings:** `const TV_POWER = { startOff: true, sound: true };` — `startOff:false` = TV is on from the start; `sound:false` removes the sounds.
- Works in Matty + Garden (glass/hairline skin), phones, reduced motion (no flash/collapse animation), all palettes. Tested in Chromium (desktop, 390px phone, reduced motion): off by default, no auto-rotation while off, on/off, knob/T/chip wake-up, channel 99 and tuner still work, power off inside channel 99. Not tested: Safari, Firefox, real phones, audibility of the sounds.

## ✨ "What's new" window + guided tour (new)
A small window that shows **once per visitor** (≈1.4 s after the loading screen) with 8 cards, each with a tiny looping clip: Magazine cover, Signal Room TV, World tour map, Matty Garden, Mini games, Styles & palettes, Photo mode, Birthday mode. The secret stuff (channel 99, tuner codes) is deliberately not mentioned.
- **Buttons:** "Take the tour ▶" (or "Show me ▸" on one card) starts a **guided tour**: the page scrolls by itself, a spotlight follows each feature, the TV is switched on for the TV step, a progress bar auto-advances every 6.5 s. The visitor can Pause/Auto, go Back/Next (also ← → keys), or Exit (✕ / Esc) at any time; scrolling by hand pauses the auto mode. "Got it" / ✕ / Esc / clicking outside close the window.
- **Once only:** remembered in the browser (`matty-wn-seen`). To show it again to EVERYONE after an update, change `version` in `WHATS_NEW` (e.g. `'2026-12'`). A "✨ What's new" button in the footer re-opens it any time. `?whatsnew=1` forces it, `?nowhatsnew` hides it.
- **Edit it:** the list lives in `const WHATS_NEW = { enabled, version, delayMs, autoMs, items: [...] }` (✏️ near the end of the file). Each item: `id, emoji, tag ('NEW'/'UPDATED'/'SOON'), title, text, tip, media, sel, a/b`. `sel` = what the tour highlights.
- **Clips:** folder `whatsnew/` — 8 clips × 2 formats (`cover.webm/.mp4`, `tv`, `map`, `garden`, `games`, `styles`, `photo`, `birthday`), 640×400 at 30 fps (constant frame rate), muted, ≈6.6 MB total for both formats; a visitor downloads only ONE format (~2.1 MB for MP4) and only when the window opens. If a clip is missing, the card shows its emoji on a colour gradient instead. Re-shot with the new hero image (`images/cover/matty-cutout.webp`); every clip shows a cursor, a click ripple, a pulsing highlight on the button to press, and a caption explaining the step. (The page itself runs ~20–60 distinct frames/s while recording, so the 30 fps is the file's frame rate, not extra detail.) To add a feature: add an item + a pair of clips named after its `media`.
- Plays only the clips that are on screen, pauses everything when closed, freezes the page animations behind it (same `matty-freeze` as the Mini Games), shows still frames (no autoplay, no auto-advance) under reduced motion.
- Matty + Garden skins, all palettes, birthday mode, phones (single column, tip card docks to the top when the highlighted button is at the bottom).
- Tested in Chromium (desktop 1280, phones 390 and 360, Matty + Garden, reduced motion): opens once, not again after reload, footer button reopens, tour steps through all 8, auto-advance works, clips load and play, no page errors. Not tested: Safari/Firefox/real phones, the MP4 files' playback (Chromium here used the WebM).

## Update — Nov 22 batch

- **TV hints**: floating helper hints near the TV (`TV_HINTS` array) for hidden things (5 clicks, long-press, the T key, tuner secret code). Power button is now an inline SVG.
- **Safari / GitHub photos**: `window.MattyGH.list(path)` reads GitHub folders (cached 6 h). Config: `GH_REPO`, `GH_BRANCH`, `JOURNEY_ROOTS` (`images/images/<place>`). The API allows 60 requests/h per IP; fallback only finds `1.jpg`-style names.
- **Auto character cards**: Make a Card scans the characters folder (`CARD_CHAR_DIR`, `CARD_CHAR_IGNORE`, `CARD_CHAR_AUTO`) and builds a card for every new image.
- **New looks**: Character / Best Traits (`MORE_TRAITS`, "there's much moreeeeee") / Nice Things (`NICE_MORE`) cards (`cx-` classes); Vibes v2 with varied shapes; lightbox v2 (fits every screen); Garden maker fits any screen with live preview visible.
- **Performance**: Garden Flora backdrop is throttled while the map flies (`matty-sf-busy`).
- **Contrast**: "legibility floor" CSS block + smarter `--on-bg` fallback in the theme engine.
- **TODO (later)**: re-shoot the What's-new videos after these updates and include the new things.

## Update — Nov 22 (batch 3)

- **Friendly failures**: Safari stops show "The photos wandered off for a snack 🍪 + Try again" when GitHub can't be reached (`failed` flag in `probe()`); gallery and Vibes pictures that fail to load get a "playing hide & seek 🙈" note (`.is-shy`).
- **Panama** added right after Ecuador in `JOURNEYS` (folder `images/images/panama`). Move the line to change its position in the trip.
- **TV**: the TV feet now live inside `.sr-body` so they sit under the TV, not under the hints.
- **Poem hint**: `TV_HINTS.poem` (title, lines, `secretId`) — a small rhyme pointing at code 1234; edit the lines freely or set `enabled:false`.
- **Performance**: Garden Flora canvas draws at ~30 fps on phones when idle (60 fps on desktop). CSS/JS idle audit: Matty style runs 0 rAF loops at rest; Garden runs only the Flora loop.
- Still to do later: re-shoot the What's-new videos.

## Update — Nov 23: Birthday cover "The Matty Gazette"

- The birthday theme (`html.bday-mode`, preview `?birthday=1`) now opens with a vintage-editorial newspaper cover: block `.gz` inside `<section id="top">`. On the birthday the normal hero pieces are hidden (not deleted); on other days `.gz` is `display:none`.
- Cover picture: `images/cover/matty-gazette.webp` (falls back to `matty-cutout.webp`). Replace the file to change it.
- Age text is filled from `SITE.realAge` (`[data-gz-age]`). Fonts (Abril Fatface, Playfair Display, Special Elite) load only on the birthday.
- Fixed print colours on purpose, so it is readable in Matty and Garden styles and with every palette.
- Layout: desktop/tablet = newspaper stage scaled with `cqw` units; phone = stacked, figure sits on the ticker strip.
- TODO (planned): a separate full birthday STYLE (3 days only, unlocked by a secret TV code, kept 1 week), timing in Qatar time; the countdown behaviour after the 3 days is to be discussed.

## Update — Dec 24: site-album card, code 2600, numbered characters

- **Site-album card** (`MattyCard`, script "MATTY SITE-ALBUM CARD" at the end of `index.html`): tap the MATTY logo 5× → a printer drops from the top and prints a two-sided card (front = cover, back = stats, the 5 acts as links, TV secrets, birthday date). Flip: tap the card / ↻ / arrow keys. Shrink (⌄, Esc, tap outside): it docks to a screen edge showing only a strip; drag it along the edge or to another edge; tap it to bring it back. ✕ puts it away (5 taps print it again). Phone portrait gets a portrait layout. Pictures are embedded (no upload). Reduced motion = simple fade, no sound.
- **Settings:** `const CFG = { showCodes, sound, stats, acts }` at the top of that script. `showCodes: true` (current) prints the four TV codes on the back; `false` shows only hints. `stats` = the numbers on the back.
- **TV codes:** `2020` birthday style (5 days, once per device) · `2001` birthday page · `2600` its **own** video `videos/2600.mp4` (and `1234` → `videos/1234.mp4`) (type `video`, no longer channel 99) · `1234` test text. 5 fast knob taps still open channel 99 with `videos/memories.mp4`.
- **Printed card:** 6×4 in postcard + 3 mm bleed (`Matty_card.pdf`, 2 pages, front/back PNGs) — the QR points to the site URL (confirm the URL before printing).
- **Characters:** all pictures are chosen by the folder, never by file name — see *Character pictures* above.


## Update — Dec 26
- TV secret videos are named exactly like their code: `videos/2600.mp4`, `videos/1234.mp4` (the old 1234 text message is gone).
- `birthday/photos/` is read at random: any file name, any picture/video format; the order is shuffled every visit (one GitHub request; falls back to numbered 1, 2, 3… if GitHub can't be reached).
- Site-album card: numbers show `+`, deployments +175, footer says SPECIAL CARD; Movie-poster card design: the character is smaller and sits above the title.

- Random Choices: 6 photos picked at random from the ROOT of images/ (any name/format; nef, victory, logo… excluded via GALLERY_EXCLUDE), fixed warm captions in GALLERY_TEXT.
