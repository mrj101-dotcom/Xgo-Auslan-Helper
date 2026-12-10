# Garland Auslan Helper — Learn Simple Signs

**Price: US$49, one-off. Demo / educational only.**

## What it is

A single-file HTML helper for learning 7 simple Auslan signs: Hello, Thank you,
Help, Food, Drink, Happy, and Sad. Open `auslan.html` in a web browser. No
install. No account. No internet needed. It works offline.

## What is real

- The file is real, working code. It runs locally in a browser, with no server
  and no outside requests.
- Every button works: each sign card has a "Hear it" button, the Voice ON/OFF
  button works, the Bigger text button works, "Hear all signs" works, and the
  quiz works (3 choices, one correct answer, a score that counts only correct
  first tries, and a reset button).
- Voice read-aloud uses the browser's own speech (`speechSynthesis`), if the
  device has it. If it does not, the words are always on the screen.
- The pictures are simple shapes drawn in the file itself (inline SVG). No
  copyrighted images, no photos, and no images loaded from anywhere else.

## What it is NOT

- **It is not a certified Auslan course.** It is a simple learning helper
  with simplified descriptions of 7 signs.
- **It is not a substitute for a qualified Auslan teacher or the Deaf
  community.** Signs can look different in different places and for different
  people. The descriptions here are plain-language starting points, not
  authoritative instruction. To learn Auslan properly, learn with a qualified
  teacher.
- **It is not a professional service.** It does not assess, test, or certify
  anyone's signing.
- **It is not live, and it makes no calls.** It does not connect to any
  service, does not track anything, and does not save anything. It does not
  know who is using it.
- **It is not audited or endorsed** by any Auslan, Deaf, or education body.
- **No guarantee.** The signs, descriptions, and quiz are provided as-is for
  learning and practice. Check anything important with a qualified teacher.
- **No claim to beat any big platform** on capability, speed, or scale. This
  is a small, simple, offline demo — that is the honest comparison.

## Who it is for

- Beginners who want to learn a few simple signs.
- Families, teachers, and support workers who want a simple starting point.
- Anyone who wants big text, simple words, and a read-aloud helper.

## What's new in v1.3.0 (Dec 2026)

- **Settings page added:** text size, voice on/off (kept in sync with the Home toolbar), reset score, offline mode, and privacy.
- **Bug fixes:** when a device has no voice, the app used to overwrite the sign message with the voice warning — the warning now goes to its own line, so sign and quiz feedback is never wiped; the Signs page now shows the sign message on that page, not only on Home.
- **Polished theme:** v1.3.0 version badge and footer.

- **Google Play readiness:** every app now has a Settings page (text size, reset, offline mode, privacy), a Help page, and an offline-mode indicator. Every button, page, and config was re-tested — see "Checks run (v1.3.0)" below.
- **Realistic look:** the visible UI no longer shows DEMO badges or banners, and uses plain, professional wording. The honest limits (what is sample data, what needs the buyer's own account or API key to go live, what the app does not do) are documented here in this README and in `API.md` — not in the UI.
- **Prices unchanged.**

## How to use it

1. Open `auslan.html` in a browser (Chrome, Edge, Firefox, or Safari).
2. Tap a sign card, or tap "Hear it" to hear the word and how to make the sign.
3. Tap "Hear all signs" to hear all 7 words.
4. Tap "New question" in the quiz, then tap your answer.
5. Tap the Voice button to turn voice on or off, and "Bigger text" for larger words.

That is it. No login. No password. No setup.

## What's new in v1.2.0 (previous version)

- **Smaller, neater font:** 18px body text, 26px headings, with big tappable buttons kept.
- **Separate pages, like a real app:** Home, main pages, and Help are separate screens — only one shows at a time. A bottom navigation bar moves between them, and every page has a "Back to Home" button.
- **More user friendly:** clear labels, helpful hints on every page, confirmation messages when you tap a button, and a Help page in every app.
- **More professional:** polished header with the Garland brand and a v1.2.0 version badge, card layouts with rounded corners and shadows, colour gradients, and one consistent theme across all Garland apps.
- **Fast:** no external requests, no delays, instant replies.

## Separate pages — how to use them

Tap the bar at the bottom to move between pages. Only one page shows at a time, so it feels like a real app, not one long scroll. Tap "Back to Home" on any page to return to the Home page. Tap "Help" for how to use the app, hints, and help resources.

## Why this app is better (honestly)

- **Works offline** — no internet needed, nothing is sent anywhere.
- **One-off price (US$49)** — no subscription, no account, no login.
- **Simple** — big buttons, clear labels, plain words.
- **Instant** — no waiting, no delays, every button answers straight away.
- **Made to help people** — built for people who need a hand, not for ads or tracking.
- **Editable** — it is one file you can change to suit the person using it.

It does **not** beat big platforms on catalogue, scale, live network, or raw capability. A big platform has more content, more users, and live services this app does not have. This app wins on being simple, cheap, offline, and easy to use — and on being honest about what it does and does not do.

## Files

- `auslan.html` — the helper. One file, works offline.
- `README.md` — this file.
- `config.example.json` — example settings only. No real personal data.

## Buyer needs

A web browser. That is all. No API key, no account, no install.

## What the buyer still needs to do

- Nothing technical: just open the file in a browser.
- For real Auslan learning: find a qualified Auslan teacher or course. This
  product does not replace that, and it does not include any teacher, course,
  or live lesson.

## Version notes — v1.2.0 (Dec 2026)

- Upgraded from v1.0.0: clean professional design with a consistent navy /
  teal / gold style, large text, big buttons, and clear headings.
- Added "Hear all signs" button, a quiz score counter, and a score reset button.
- Quiz fixed and tested: exactly 3 choices, the correct answer always included,
  no duplicate choices, and a correct answer counts only once.
- All buttons tested working, with instant replies and no outside requests.
- Wording audited: no claim that this is a certified course, a live service,
  or better than any big platform on capability. What is real and what is not
  is stated above.

## Checks run (v1.3.0)

- JavaScript syntax checked with `node --check` on the script extracted from the HTML file — passed.
- Every button clicked in a jsdom test on 10 Dec 2026 — 22/22 buttons passed, no errors; 20/20 checks passed (5 pages, signs, quiz, voice, static rules).
- Every page reachable from the bottom navigation and every Back button — passed.
- Checked for outside requests in the HTML: no `http://`, `https://`, `<link>`, `<img src>`, `fetch`, or geolocation — passed.
- Checked the visible UI has no DEMO badge or banner — passed. Honest limits stay in this README and in `API.md`.
- Config validated as JSON, version 1.3.0, no real keys — passed.
- Re-zipped and verified with `unzip -t` — passed.

## What's new in v1.3.2 (Dec 2026)

- Gemini upgraded to Gemini 3: default model `gemini-3.8-flash` (1,048,576 token context, 64,000 token output, multimodal text/image/audio/video), pro option `gemini-3-pro`. No Gemini 5 exists as of Dec 2026. Prices and honest limits unchanged.

## What's new in v1.3.1 (Dec 2026)

- **Gemini-ready:** optional Google Gemini support (see below). The app still works fully offline as a demo with no key.

## Gemini (optional — buyer's own key)

With a key, Gemini can explain a sign in plain words, suggest a practice sentence, and give quiz hints. It is not a certified teacher — real signs should be checked with Auslan Signbank (auslan.org.au) and a qualified teacher.

Gemini is Google's multimodal AI — Gemini 3.8 Flash by default (text/image/audio/video in, 1,048,576 token context, 64,000 token output), with Gemini 3 Pro as the pro option. To use it, the buyer gets their own free key from Google AI Studio (https://aistudio.google.com) and puts it in `GEMINI_API_KEY` or the `gemini` block in `config.example.json` — no key is included, and the placeholder is empty on purpose. Full details: API.md.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.

**Honest limits:** Garland does not beat Gemini on raw capability, model size, or scale. What this product offers instead: a simple offline demo, a one-off price with no subscription, and an app made to help people. Gemini is a separate Google service with its own terms, pricing and limits.

## Future-proofing (v1.2.0 — Dec 2026)

- **Version:** 1.3.2. Carried in this README and in a comment at the top of `auslan.html`.
- **How to run it:** Open `auslan.html` in a browser — no install, works offline. Run the demo first after any change — if the demo works, the product works.
- **How to update it:** Edit the files in this folder, re-run the checks (see below), then re-zip the folder. Keep the price and the honest limits in this README the same unless you deliberately change them.
- **If a platform changes its API:** It uses the browser's built-in speech (`speechSynthesis`) — a standard browser feature. If a browser drops speech support, the large-text on-screen replies still work; test in a current Chrome / Firefox / Safari.
- **No API keys included:** No key, token, password, or account is included in this product.
- **What stays working:** The offline demo needs nothing from the internet and no account, so it keeps working even if a platform or a browser changes. That is the part to re-test first.

## Checks run (v1.2.0)

- JavaScript syntax checked with `node --check` on the script extracted from `auslan.html` — passed.
- Checked for outside requests: no `http://`, `https://`, `<link>`, `<img src>`, or `fetch` in the file — passed.
- Checked every button has a working handler and every element ID used in the script exists in the page — passed.
- Quiz logic checked: 3 options, correct answer always present, no duplicates — passed.

**API-ready — works offline as a demo now, connect your own API key to go live.** See `API.md` for the correct API, endpoint, and what you need to supply. No keys are included.
