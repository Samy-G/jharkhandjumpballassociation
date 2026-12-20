# Jharkhand Jumpball Association — Official Website

A fast, self-contained 10-page static website for the **Jharkhand Jumpball Association (JJA)**, affiliated to the **International Jumpball Federation (IJF)**.

It is built with plain **HTML5, CSS3 and vanilla JavaScript** — no framework, no build step, no npm packages, no jQuery, no icon fonts. Icons are inline SVG; photos are responsive WebP with JPEG fallbacks. Everything in this folder can be opened directly or uploaded to any static host.

> **Content status:** association names, designations, office address, phone numbers and Jumpball rules are real and taken from the supplied brief and the *IJF Rulebook — Corrected Draft Edition 1.1*. Programme figures, age bands, events, news dates, players, office-bearer photos and some secondary text are **clearly marked placeholders** (`[Add …]`, "to be announced", "Date to be added"). See [Placeholders to replace before launch](#placeholders-to-replace-before-launch).

---

## Quick start

**Option A — just open it**
Double-click `index.html`. All pages, styles, scripts and images work from `file://`. (Google Fonts and the optional map on the Contact page need an internet connection.)

**Option B — local web server (recommended for testing)**

```powershell
# from this folder
python -m http.server 8000
# then open http://localhost:8000/
```

**To publish:** upload the whole folder (all `*.html`, `assets/`, this `README.md` is optional) to any static host — GitHub Pages, Netlify, Cloudflare Pages, cPanel `public_html`, etc. No server-side runtime is required. See [Going live checklist](#going-live-checklist) for the recommended server settings.

---

## Pages at a glance

| Page | File | What it does |
|---|---|---|
| Home | `index.html` | Dark-green hero ("Jump. Shoot. Score." / झारखंड की उड़ान), animated counters, "What is Jumpball?" explainer, upcoming events strip, latest 3 news cards, photo gallery teaser, affiliation strip, final CTA band. |
| About | `about.html` | Association story, mission & vision, IJF affiliation, why Jumpball, short timeline (no invented years). |
| Organisation | `organisation.html` | Founder & President feature, office-bearer cards (General Secretary, Treasurer, Joint Secretary), reserved spots for Vice Presidents / Executive Members / District Units, office address block. |
| Gallery | `gallery.html` | Two tabs — **Photos** (9 static photo cards, filter chips for Tournaments / Officials / Awards / Training) and **Hand Signals** (24 static referee signal reference cards). No lightbox, no flip cards. |
| News | `news.html` | 6 story cards, category chips, client-side search, in-page **Read more** expansion (no invented dates — shows "Date to be added"). |
| Events | `events.html` | Event cards with status & category filters, live countdown to the next dated event, Register buttons. Placeholder events show "to be announced" until an ISO date is added. |
| Rules | `rules.html` | Interactive 30 × 15 m court diagram (keyboard / tap / hover) linked to a zone info panel, accordion covering the key Jumpball rules, and a **Download Official Rulebook** PDF link. |
| Players | `players.html` | Searchable / filterable player directory (district, age category, position) plus a "Top Performers" highlight strip — placeholder players only. |
| Registration | `registration.html` | 4-step registration form (Player details → Contact & district → Category & event → Review & submit) with validation, photo preview, printable acknowledgement, reference number and WhatsApp / email hand-off. Front-end only. |
| Contact | `contact.html` | Address, both phone numbers as `tel:` links, WhatsApp button, quick office-bearer contacts, enquiry form (WhatsApp / mailto hand-off) and a map that loads only when "Show map" is clicked. |

Every page shares the same header (utility top bar, sticky navbar, mobile slide-down menu) and the same footer — the markup is identical across all 10 files.

---

## Folder structure

```text
.
├── index.html            ← 10 pages, one per root-level HTML file
├── about.html
├── organisation.html
├── gallery.html
├── news.html
├── events.html
├── rules.html
├── players.html
├── registration.html
├── contact.html
├── README.md
└── assets/
    ├── css/
    │   └── style.css                    ← single stylesheet (design tokens in :root at the top)
    ├── js/
    │   ├── data.js                      ← site facts, stats, events, news, gallery, signals, zones
    │   ├── players.js                   ← placeholder player directory
    │   └── main.js                      ← all interactive behaviour (deferred, one IIFE)
    ├── docs/
    │   └── IJF-Rulebook-Corrected-Draft-1.1.pdf
    └── img/
        ├── logo/                        ← logo-96/192/512.webp, logo-96/192.png,
        │                                   favicon.ico, favicon-48.png, apple-touch-icon.png, og-image.jpg
        ├── hero/                        ← hero-team-800/1200/1600.webp + hero-team-1200.jpg
        ├── gallery/                     ← 8 photos: <name>-400.webp, -600.webp, -1200.webp, -800.jpg
        │                                   (award-felicitation is -400/-600/-960.webp + -800.jpg)
        ├── affiliation/                 ← ijf-logo-192.webp / .png
        ├── officials/                   ← official-placeholder-400.webp, -600.webp, -600.jpg
        ├── players/                     ← player-placeholder-400.webp, -600.webp, -600.jpg
        └── signals/                     ← signal-01 … signal-24 (.webp + .jpg), 300 × 400
```

Scripts load with `defer`; `data.js` and `players.js` publish their arrays on a single `window.JJA` namespace and `main.js` runs inside an IIFE (no globals leak, no inline event handlers). Do not reorder the script tags in the HTML.

---

## Editing content

Almost all day-to-day content lives in two JavaScript data files. The HTML pages contain the fixed structure and copy.

### `assets/js/data.js`

| Array / object | Used on | Notes |
|---|---|---|
| `JJA.site` | Header, footer, contact, registration, JSON-LD (JSON-LD itself is baked into each HTML `<head>`), WhatsApp / mail links | Association name, founder, office bearers, office address, phones, WhatsApp number, **`email`** (empty by default — see below), rulebook title & file path. |
| `JJA.stats` | Home counters | **Editable placeholders.** Update values to verified figures. `statsNote` is the visible note under the counters — replace it with a verified line or remove it once figures are confirmed. |
| `JJA.districts` | Registration district list, players filter | The 24 districts of Jharkhand. |
| `JJA.ageBands` | Registration category auto-derivation, notes | **Editable placeholders.** `maxAge: 14` → Sub-Junior, `17` → Junior, `null` → Senior. The rulebook names the three categories but does not state cut-off ages — confirm with the association. |
| `JJA.events` | Events page, home "Upcoming events" strip, registration event list, countdown | See [Events & countdown](#events--countdown). |
| `JJA.news` | News page, home "Latest news" | `id`, `title`, `category`, `date` (`null` or `'YYYY-MM-DD'`), `dateLabel`, `readTime`, `excerpt`, `visual` (`type: 'image'` with `base`/`widths`/`fallback`/`width`/`height`/`alt`, or `type: 'graphic'` with `theme: 'dark' | 'blue' | 'gold'`, `stat`, `kicker`, `label`), `body` (array of paragraphs), `cta` (`{ label, href }`). |
| `JJA.gallery` | Gallery Photos tab, News image visuals, home teaser (first 4) | `id`, `category`, `title`, `caption`, `alt`, `base`, `widths`, `large`, `fallback`, `fallbackWidth`, `width`, `height`. |
| `JJA.signals` | Gallery Hand Signals tab | 24 entries `{ n, name, desc }` (signal 18 also has `officialLabel`). Image files are `assets/img/signals/signal-NN.webp/.jpg`. |
| `JJA.zones` | Rules page court info panel | `id`, `index`, `name`, `value`, `short`, `summary`, `detail`, `note`. The SVG court geometry and its short labels are inline in `rules.html`; the panel text comes from this array. |

> After editing a data file, hard-refresh the browser (`Ctrl + F5`) because static hosts and browsers cache JS files.

### `assets/js/players.js`

`JJA.players` is a placeholder directory of 12 players. Each entry:

```js
{
  id: 'player-01',                 // unique slug
  name: '[Player name 01]',
  district: 'Ranchi',              // must match a name in JJA.districts
  category: 'Senior',              // 'Sub-Junior' | 'Junior' | 'Senior'
  position: 'Court Player',        // 'Goalkeeper' | 'Court Player'
  jersey: '07',                    // string; may be empty
  photo: 'assets/img/players/player-placeholder', // path prefix without -400 / -600 suffix
  featured: true,                  // true → shown in "Top Performers" (first 3 kept)
  spotlight: '[Add achievement — pending verification]'
}
```

Filter dropdown options are built automatically from the data. `JJA.playersNote` is the visible note under the directory — replace or remove it when real profiles are published.

### Photos & images

- Photos are served through `<picture>` (WebP `srcset` + JPEG fallback) with explicit `width`/`height` to prevent layout shift. Non-hero images are `loading="lazy" decoding="async"`; the hero image is eager with `fetchpriority="high"`.
- **Size targets:** hero ≤ 1600 px wide and under ~150 KB; gallery photos ≤ 1200 px and under ~150 KB; card thumbnails ≤ 600 px; list thumbnails ≤ 400 px; player/official portraits 4:5 (e.g. 600 × 750).
- **Gallery photo:** add `<name>-400.webp`, `<name>-600.webp`, `<name>-1200.webp` and `<name>-800.jpg` (fallback) under `assets/img/gallery/`, then append an object to `JJA.gallery` with the true intrinsic dimensions. Category chips are generated from the `category` values already present.
- **Hero photo:** replace `assets/img/hero/hero-team-*.webp` and `hero-team-1200.jpg` (referenced directly in `index.html`) and update the `alt` text there.
- **Placeholder art:** `assets/img/officials/official-placeholder-*`, `assets/img/players/player-placeholder-*` and `assets/img/gallery/training-placeholder-*` are branded stand-ins — replace them as real photos become available.
- Brand marks (`assets/img/logo/*`, `assets/img/affiliation/*`) were generated from the supplied association and IJF logos. `og-image.jpg` (1200 × 630) is the social sharing card.

### Rulebook PDF

The **Download Official Rulebook** button on `rules.html` and the news story link to:

```text
assets/docs/IJF-Rulebook-Corrected-Draft-1.1.pdf
```

The current file is ~23 MB. You can replace it with a smaller compressed copy **using the same filename**, or change the path in `rules.html` and `JJA.site.rulebookFile` in `data.js`. Compressing the PDF (for example with Ghostscript or a PDF optimiser) before launch is strongly recommended for mobile users.

### Header, footer and navigation

The header and footer markup is **identical in all 10 HTML files** (the mobile menu, active-link states and current year are handled by `main.js`). If you change a nav label, phone number, address or footer line, make the same edit in all 10 files — a find-and-replace across `*.html` is the simplest way. `JJA.site` in `data.js` feeds the JS-rendered parts (WhatsApp / mail links, registration details, contact text), so keep both in sync.

Active nav highlighting is driven by `<body data-page="…">` (`home`, `about`, `organisation`, `gallery`, `news`, `events`, `rules`, `players`, `registration`, `contact`). Keep that attribute if you duplicate a page.

---

## Placeholders to replace before launch

Search the project for `[` to find everything. The complete list at hand-over:

| Placeholder / dummy content | Where | Replace with |
|---|---|---|
| Home counters (24 districts, 500+ players, 10+ tournaments, 25+ coaches) and the visible note `Programme figures are editable placeholders…` | `JJA.stats`, `JJA.statsNote` in `data.js` | Verified association figures (or remove the note). |
| Age bands (Sub-Junior ≤ 14, Junior ≤ 17, Senior 18+) + `Age bands are editable placeholders…` | `JJA.ageBands`, `JJA.ageBandNote` in `data.js`, and the note in `registration.html` | Official eligibility cut-offs. **The rulebook does not give ages.** |
| Events: titles, dates, venues (`[Add venue]`, `[Add city]`, "to be announced", "Date to be added", "Completed · exact dates to be added") | `JJA.events` in `data.js` | Confirmed events. Add an ISO date to start the countdown (see below). |
| News dates (`Date to be added`) and the 6 editorial stories | `JJA.news` in `data.js` | Confirm or replace with official announcements, real dates and verified details. |
| `[Add social links]` and the 5 social icons (Facebook, Instagram, X, YouTube, WhatsApp) | Footer on all pages | Real profile URLs (icons are non-clickable placeholders with `role="img"` labels). |
| `[Add vice presidents]`, `[Add executive members]`, `[Add district units]` | `organisation.html` | Real names / district units. No invented office-bearers. |
| Office-bearer portraits (placeholder art reading "OFFICE BEARER / PORTRAIT TO BE ADDED") and `[Add photo]` labels | `organisation.html`, `assets/img/officials/` | 4:5 portraits of the General Secretary, Treasurer and Joint Secretary (and founder, if available). |
| `[Add sponsor logo]` / `[Add sponsor logos]` affiliation strip | `index.html` | Sponsor / partner logos (keep the IJF affiliation card). |
| Player names `[Player name 01…12]`, achievements `[Add achievement — pending verification]`, roster counts, `Player profiles are placeholder samples…` note | `assets/js/players.js` + `players.html` | Verified registered players and photos. |
| Training photo placeholder in the gallery | `assets/img/gallery/training-placeholder-*`, `JJA.gallery` | A real training photo. |
| Gallery captions and alt text | `JJA.gallery` | Check every caption/alt against the real photos. |
| `[Add venue]` in events, `[Add city]` | `JJA.events` | Real venue and city. |

Genuine facts already included and **not** placeholders: association name, affiliation to the IJF, Founder & President of Federation Mr. Ram Pravesh Kumar, General Secretary Rajesh Ranjan, Treasurer Rahul Kumar, Joint Secretary Manish Kumar Singh, the Jasidih office address, both phone numbers, the WhatsApp number, the official email **jharkhandjumpballassociation@gmail.com**, office hours **9:00 AM – 6:00 PM**, and all Jumpball rules/court measurements taken from IJF Rulebook 1.1.

---

## Registration & contact forms

### Registration (`registration.html`)

- **Steps:** 1 Player details (name, date of birth, optional photo) → 2 Contact and district (mobile, optional email, district, optional address) → 3 Category and event → 4 Review and submit (consent checkbox).
- **Category** is derived automatically from the date of birth using `JJA.ageBands` and shown on step 1 and step 3. Visitors can register general interest or pick an event listed in `JJA.events`.
- **Validation (inline, accessible `aria-invalid` + error messages, focus moves to the first invalid field):** full name ≥ 3 characters; valid past date of birth (age 5–100); 10-digit Indian mobile starting with 6–9 (spaces, `+91` and dashes accepted); optional email is validated if entered; district, event and consent are required.
- **Photo:** JPG / PNG / WebP up to 2 MB. It is shown as a local preview only — **the image is never uploaded or stored**; only the file name is kept in the registration record.
- **Reference number:** generated in the browser as `JJA-YYYY-XXXXXX`.
- **Demo submit:** `submitRegistration(payload)` in `assets/js/main.js` (search for `BACKEND HOOK`) saves the record to `localStorage` under `jja_registrations_v1` and resolves `{ ok, ref, stored }`. **Nothing is sent to the association.** The success screen tells the visitor this and provides a printable acknowledgement (print stylesheet prints only the acknowledgement block), plus pre-filled **WhatsApp** and **email** buttons (and a "Register another player" reset). If `localStorage` is unavailable, it still shows the acknowledgement and says the record was not stored.
- **Going live:** replace the body of `submitRegistration(payload)` with a `fetch('/api/registrations', …)` call (an example is in the comment) **and** update the wording of `#regStoredNote` in `registration.html` so the success screen no longer says "Saved in this browser only". The payload includes player, contact, category, chosen event info, consent, reference and `createdAt` timestamp. Do not enable photo uploads until you have a privacy policy and secure storage.
- **Prefill:** `registration.html?event=<event-id>&category=<Category>` preselects an event/category (the Events page buttons use `?event=<id>`).

### Contact (`contact.html`)

- The form validates name (≥ 2 characters), 10-digit Indian mobile (starting 6–9) and message (≥ 10 characters). Submitting does **not** send anything; it reveals two hand-off buttons: WhatsApp (to +91 92964 65161) and email (`mailto:`), both pre-filled with the visitor's name, phone and message. A status line explains that nothing was sent automatically.
- **Email:** the email button opens the visitor's mail app addressed to **jharkhandjumpballassociation@gmail.com**, pre-filled with their name, phone and message, with a status line confirming the recipient. The address is set in `JJA.site.email` (`assets/js/data.js`); changing it there updates the mailto links and notes automatically.
- **Map:** no third-party iframe is present on page load. Clicking **Show map** replaces the placeholder with a Google Maps embed pointing at "Sambhu Niwas, Raidih Railway Crossing, Rohini Road, Pagalbaba, Jasidih, 814152, Jharkhand". This keeps the initial page light and avoids third-party cookies until the visitor opts in. Swap the `q=` query for coordinates for a pin-exact map.

---

## Events & countdown

Each entry in `JJA.events` looks like:

```js
{
  id: 'sub-junior-open',
  title: 'Jharkhand Sub-Junior Open',
  category: 'Sub-Junior',                // Sub-Junior | Junior | Senior
  date: '2027-01-18T10:00:00+05:30',     // ISO 8601 with IST offset → activates the live countdown
  dateLabel: '18 January 2027',          // shown on the card
  venue: 'Indoor Stadium, Ranchi',
  city: 'Ranchi',
  status: 'upcoming',                    // 'upcoming' | 'past'
  registrationOpen: true,                // true → Register button; false → "Registration closed"
  description: 'One or two sentences.'
}
```

- The countdown at the top of `events.html` counts down (days / hours / minutes / seconds) to the **nearest upcoming event that has a valid `date`**. If no upcoming event has a date, it shows `--` and "Date to be announced". When the moment passes, the countdown automatically moves on to the next dated upcoming event, or returns to the "Date to be announced" state — remember to switch finished events to `status: 'past'` manually. To use the existing placeholder events, simply replace their `date: null` and `dateLabel` values.
- Past events can use `badgeTop` / `badgeBottom` (for example `'2026'` / `'E Zone'`) instead of a day/month badge. With `date: null`, an upcoming event shows "TBA" on its badge.
- Category options in the Events filter are static (`all | Sub-Junior | Junior | Senior`) and match the three categories used by the rulebook.
- The home "Upcoming events" strip and the registration event dropdown read the same array.

To close registration for an event, set `registrationOpen: false`. To move an event to the archive, set `status: 'past'`.

---

## Going live checklist

1. **Replace the placeholders** listed above (or hide those sections) — do a project-wide search for `[Add`, "to be announced", "Date to be added", "placeholder".
2. **Domain-dependent metadata.** Because no domain was supplied, social/SEO metadata uses **relative** paths and the JSON-LD has no `url`/`logo`. Once the site has its domain (e.g. `https://jjassociation.in/`):
   - change `og:image` and `twitter:image` in every HTML `<head>` to absolute URLs (`https://your-domain/assets/img/logo/og-image.jpg`) and add `<meta property="og:url" content="…">` (plus `<link rel="canonical">`) per page;
   - add `"url"` and `"logo"` (absolute image URL) to the `SportsOrganization` JSON-LD block in each page's `<head>`, and consider adding `sameAs` once social profiles exist.
3. **Email or office hours change** → update `JJA.site.email` / `JJA.site.officeHours` in `data.js`, then replace the matching static text in the header/footer of all 10 HTML files, the "Email & office hours" card in `contact.html` and the office block in `organisation.html`.
4. **PDF size** — compress `IJF-Rulebook-Corrected-Draft-1.1.pdf` (~23 MB) for mobile users.
5. **Enable compression and caching** on the host:
   - gzip or Brotli for `.html`, `.css`, `.js`, `.svg`, `.json` (the CSS alone drops from ~123 KB to roughly 20 KB on the wire);
   - long-lived `Cache-Control: public, max-age=31536000, immutable` for `/assets/img/`, `/assets/docs/`, and a shorter cache (or version query string) for `/assets/css/style.css`, `/assets/js/*.js`, `*.html` so updates reach visitors;
   - optional `Cache-Control: public, max-age=2592000` for the PDF.
   With compression, first-load weight on the home page is roughly 300–350 KB; even uncompressed it is around 480–520 KB including web fonts, and the initial viewport load measured ~425 KB without fonts.
6. **Real photos** — keep each under ~150 KB; add `loading="lazy"` (already done) and true dimensions in `data.js`.
7. **Backend for registration** (and optionally contact) — see [Registration & contact forms](#registration--contact-forms). Registration is not delivered to the association until this is connected.
8. **Verify the placeholder-dependent facts** — age categories, home counters, social links, vice presidents/executive members/district units, and the accuracy of every gallery caption.
9. **Test on a real phone** (Android Chrome mid-range) over 4G, including the mobile menu, rulebook download, registration flow and WhatsApp / phone links. WhatsApp links open the WhatsApp app or web on phones.

---

## Performance, accessibility & motion

- **Lighthouse (local audit via Chrome):** Accessibility **100**, Best Practices **100**, SEO **100** on all 10 pages, with no reported audit failures. (The available audit tool did not expose a Performance category; Core Web Vitals were checked directly: CLS **0**, first paint ~0.7 s on localhost, no render-blocking JS — all scripts deferred.)
- **JavaScript:** ~84 KB unminified single file + ~30 KB `data.js` + ~4.5 KB `players.js`; CSS ~123 KB unminified (~20 KB compressed). No libraries. All DOM output is inserted with escaped strings.
- **Images:** responsive `<picture>` WebP + JPEG fallback, explicit `width`/`height`, lazy loading below the fold, eager high-priority hero. Gallery photos ≤ 150 KB each; hand-signal images are 300 × 400 and small.
- **Semantics & ARIA:** every page has one `<h1>`, landmark regions (`header`, `nav`, `main`, `footer`), a skip link, labelled forms with error text tied through `aria-describedby`, `aria-expanded`/`aria-controls` on the menu, accordion, tabs, search toggles and "Read more" buttons. Visible `:focus-visible` outlines (deep green on light, gold on dark).
- **Keyboard operability:** mobile menu opens with Enter/Space, traps Tab, closes on Esc and on link click; gallery tabs use arrow keys / Home / End; the court zones are focusable elements toggled with Enter/Space; the rules accordion uses native `<button>`s with `aria-expanded`; everything interactive is reachable in DOM order.
- **Motion:** only `transform`, `opacity` and SVG `stroke-dashoffset` are animated. Reveal effects use one `IntersectionObserver` that unobserves after revealing once; counters animate with `requestAnimationFrame`; the hero badge float pauses when the tab is hidden or the hero is off-screen. `prefers-reduced-motion: reduce` disables animations, reveals, court draw-in, button sweeps and hover lifts in CSS, and the JS reads the same media query to switch counters, scrolling and reveal handling to immediate mode.
- **Print:** a print stylesheet prints only the registration acknowledgement block.
- **No-JS fallback:** a `<noscript>` note explains that interactive sections (events, news, gallery, players) need JavaScript; all static page copy, navigation and contact details remain readable without it.
- **Gallery by request:** static photo cards with visible captions, and 24 static signal cards (image + number + name + description). There is deliberately **no lightbox, zoom, or flip-card behaviour**, and no `#photo-…` deep links.

---

## Browser support & testing notes

- Built mobile-first and tested from **360 px to 1440 px** (360, 768, 1024, 1440): no horizontal overflow on any of the 10 pages. The rules court diagram becomes horizontally scrollable inside its card on small screens (< 720 px) so labels stay legible.
- Tested in current Chromium at desktop width and in narrow/mobile-width frames: navigation, mobile menu (open, focus trap, Esc, close on link), gallery tabs, hand signals, news search/chips/Read more, events filters and placeholder countdown state, court zone panel, accordion, players search/filters/empty state, full 4-step registration flow (validation errors, derived category, photo preview and remove, review, consent, submission, reference number, `localStorage` record, acknowledgement details, WhatsApp / mailto links, register-another reset), and contact form validation + WhatsApp / mailto + lazy map.
- Uses modern CSS (`clamp()`, custom properties, `aspect-ratio`, `:focus-visible`, `clip-path`) and ES5-compatible JS syntax (no modules, no optional chaining). Target browsers: current Chrome, Edge, Firefox, Safari (iOS 15+), Samsung Internet. Very old browsers will still show all content, with some decorative shapes simplified.
- External dependencies at runtime: **Google Fonts** (Barlow Condensed + Inter; falls back to system/condensed fonts when offline) and the **Google Maps embed** on the Contact page after a user click. Everything else is local.

---

## Content accuracy notes

- **Jumpball rules** throughout the site (court 30 × 15 m; goals 3.20 × 2.10 × 0.80 m; 5 players per side — 1 goalkeeper + 4 court players; the Jump Shot must be released airborne and land outside the Goalkeeper Area; 3.5-second hold; 3 steps; no dribbling, bouncing or kicking; non-contact defence; scoring 1 / 2 / 3 points by zone with an 8.75 m line release worth 1 point; Goalkeeper Area 5.75 m; Restart Circle 7.50 m; goalkeeper throw zone 2.90 m; 1.50 m centre circle; time-outs; cards; match durations of 20/10/20 for Sub-Junior and 25/10/25 for Junior/Senior) come from the supplied **IJF Rulebook — Corrected Draft Edition 1.1** and the hand-signal guide. If the federation issues a newer edition, update the rules copy, `data.js` (`JJA.zones`, `JJA.signals`) and replace the PDF together.
- **No invented facts:** no competition results, scores, medal tallies, dates, venue names, email addresses or social URLs were invented. The only real-world event referenced is the *1st Men's & Women's East Zone Jumpball Championship 2026*, which comes from the supplied photographs; its exact dates and venue are marked "to be added".
- **Player and office-bearer photos:** placeholder artwork is used where no photo was supplied.
- The home counters (24 / 500+ / 10+ / 25+) and age bands are illustrative samples, visibly labelled as editable placeholders.

---

## Credits & licences

- **Photographs:** supplied by the Jharkhand Jumpball Association (team, officials, felicitation and championship photos). Confirm consent before publishing additional player photographs.
- **Logos:** JJA crest and IJF affiliation mark derived from the supplied logo files.
- **Fonts:** Barlow Condensed and Inter via Google Fonts, licensed under the SIL Open Font License 1.1.
- **Icons:** hand-authored inline SVG in the HTML / `main.js` — no third-party icon library.
- **Code:** bespoke HTML, CSS and JavaScript written for this project; no third-party CSS/JS libraries.

© Jharkhand Jumpball Association. Affiliated to the International Jumpball Federation.
