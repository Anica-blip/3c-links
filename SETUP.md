<!-- Repo path: SETUP.md (3c-links) -->
# 3C Clubhouse Links — SETUP

Names only. No secret values are written in this file. Written to the Cooking Lab Standard, section G (v1.4).

---

## 1. What it is

Repo: `Anica-blip/3c-links`. The "link in bio" page of the 3C community: one static page with the welcome video, the Welcome Guide Book link, two link groups (3C Community Hubs, Social Media), a brand banner, a contact button, a QR code of the page address and a footer with the Privacy Policy link and the 3C watermark. It has no sign-in, no database and no Worker. A small link click counter keeps its numbers in the visitor's own browser (`localStorage`, keys starting `linkstat_`) and shows them in a "View Stats" window; the numbers never leave that browser.

## 2. Addresses

| What | Address |
|---|---|
| Public page | `https://anica-blip.github.io/3c-links/` |
| Admin | None. The page is changed by editing `index.html` in the repo |
| Share picture | `Aurion_sm.png` in the repo root (named in the page's `og:image` and `twitter:image`) |

## 3. External services

| Service | Used for |
|---|---|
| GitHub Pages | Hosts the page |
| 3C public library files address (`files.3c-public-library.org`) | Serves the welcome video `Aurion 3C Mascot Intro.mp4` |
| Heyzine | The Welcome Guide Book flip-book (a link only) |
| Outbound links | 3C websites, Dash Notes (`3C-Goal-Tracker` on GitHub Pages), Telegram, YouTube, TikTok, Pinterest: plain links the visitor clicks |
| Visitor's own mail app | The Contact Us button is a `mailto:` link to the 3C helpline mailbox; nothing is sent by the page itself |
| Privacy Policy | A link in the footer to `https://3c-innergrowth.com/privacy.html` (the main website's policy, kept in the `3c-innergrowth-com` repo) |
| Fonts | Self-hosted in `fonts/` (Inter 400/600/700, Arimo 700, Caveat 400; SIL Open Font License 1.1). Nothing is loaded from Google |
| QR library | Self-hosted copy `qrcode.min.js` (`qrcode` 1.5.3, MIT licence), exposes `window.QRCode` |

## 4. Supabase

None. This page does not use Supabase.

## 5. Workers

None. This page does not use a Cloudflare Worker.

## 6. Login

None. Visitors do not sign in and there is no owner area.

## 7. Deploy

Edit the files and commit to `main`. GitHub Pages rebuilds in about 1 to 2 minutes. The Pages source setting (branch `main`, folder root) was **not checked** (settings are not visible from here); the live site serves the root of the repo.

**Live check after a deploy:** open `https://anica-blip.github.io/3c-links/`. The QR code appears near the bottom, "View Stats" opens a window, and the tab shows the small logo.

To change links: edit the `<a class="link-btn" ...>` lines in `index.html`. To change the video: edit the `<source src=...>` line in `index.html`.

## 8. Tests

Run on 23.12.2026 in headless Chrome against a local copy of the repo, with the video address blocked (no test video):

| Check | Result |
|---|---|
| No page errors | Passed |
| QR code draws (not blank) | Passed |
| Nothing requested from Google fonts | Passed |
| All five font files load from the site | Passed |
| Favicon file is requested and found | Passed |
| View Stats opens and closes | Passed |
| A link click is counted in the browser | Passed |
| Stats window shows the count | Passed |
| The welcome video plays | **Not tested** (the video file is on another address and was blocked in the test) |
| The outbound links open the right pages | Not tested (read in the code only) |
| Looks right on a phone | Not tested |

## 9. Open points

- **The Privacy Policy does not name this page.** The policy on 3c-innergrowth.com says it applies to `3c-innergrowth.com`, `3c-public-library.org` and `3c-innergrowth.club`. This page lives on `anica-blip.github.io`, and the policy does not mention it or its click counter (stored only in the visitor's own browser). Whether the policy needs a sentence for it is Chef's decision; the policy repo is private and was not changed.
- The QR code is drawn when the whole page has finished loading (`window.onload`), so on a slow connection it appears a few seconds after the rest of the page. Left as it was written.
- `style.css` still holds the old styles for the removed newsletter box. They do nothing and were left alone.
- The welcome video address and the Heyzine link were not opened in this session.
- The Pages source setting was not checked.

## 10. Change log

| Date | Change | By |
|---|---|---|
| 23.12.2026 | SETUP.md added (section G). README brought to the full template, with its wrong file names and "how to use" steps replaced | Champ, on Chef's word (Chief's report 23.12) |
| 23.12.2026 | `script.js`: restored the missing line `window.onload = function () {` (the file had a syntax error, so none of it ran). `index.html`: favicon link now points to the real file; Google Fonts link removed and `fonts.css` added; QR library link (dead at unpkg) replaced by the self-hosted `qrcode.min.js` | Champ, on Chef's word |
| 23.12.2026 | Chef's label changes: "3C Active Thinking Hub" button renamed "3C Public Library"; Subscribe for Updates box removed (with its handler in `script.js`); Contact Us now opens a mail to the 3C helpline mailbox; footer year "2025–2026", Privacy Policy link and the 3C watermark added | Champ, on Chef's word |
| 23.12.2026 | "Scan to open this page:" line (above the QR code) set to light grey italic, on Chef's word (it was default black and read like page content) | Champ, on Chef's word |
| 23.12.2026 | Watermark heart coloured red; QR code background set to the same light grey as its caption (in the CSS and in the QR drawing options in `script.js`); the grey code was decoded with a QR reader and scans | Champ, on Chef's word |
| 23.12.2026 | Favicon: index.html now uses `favicon.png` (the new diamond icon Chef uploaded, 1080 x 1080); the old `Favicon image - GitHub Links.png` was deleted by Chef (commit 5af1281). The QR code background and its caption changed from #cfcfd6 (looked white on Chef's screen) to the neutral grey #a6a6a6, which is the website's own grey (`--grey: #a6a6a6` in `public/styles.css` of the `3c-innergrowth-com` repo, used for "Your" and "Starts" in the hero title); the code still decodes | Champ, on Chef's word |
| 23.12.2026 | Phone layout: the video box was 8 px wider than a 390 px screen (padding and border were added on top of `max-width: 99vw`), so the page could be pushed sideways. Fixed with `box-sizing: border-box` on `.video-glass-container` in style.css. The same overflow was present before today's changes | Champ, found in the phone check |
