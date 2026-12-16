---
name: trip-itinerary-site
description: Quizzes the user about a trip, builds a Claude Doc itinerary from the answers, renders it as a mobile-first itinerary website from the template in this repo, and keeps doc and site in sync on every change. Use for planning or editing a multi-day trip itinerary.
---

# Trip itinerary: doc + website

The Claude Doc is the source of truth. The website (`template/index.html`) is a rendering of it. Every change goes doc first, then site, then GitHub, then republish.

## Requirements (check before starting, say what is missing)
- Claude Docs connector (create/read/update docs). Call its `guide` (topic.instructions, then topic.index) before the first doc call.
- Claude artifacts publishing (`publish_files`) for the live page.
- Git push access to the user's own GitHub repo (Pages enabled). If none, deliver the site as a file only.

## 1. Quiz (use AskUserQuestion, MCQ, batch 2-4 questions per call, skip what the user already said)
Round 1, basics: destination(s); dates; number of travellers and their names; arrival and departure transport.
Round 2, structure: hotels (name, dates, check-in/out, breakfast, rooms); intercity legs (train/flight times); must-do places; pace (packed / relaxed); food interests; mobility or kid constraints.
Round 3, extras: which tabs to keep (Itinerary, Transport, Places, Prep, Hotels); prep topics (eSIM, payments, maps, translation, packing).
Never invent booking codes, prices, opening hours or times. If unknown, write "to confirm" and ask. Research places with search first; cite what is verified.

## 2. Create the Claude Doc
One doc, title "<Destination> Itinerary", sections as H1 in this order. Create the skeleton first, then fill.
1. **Itinerary**: table with columns `Date / Day | Activities | Notes | Accommodations`. One row per day.
   - Activities cell: bold time heading per stop (`~9am: Place name`), a one-line description paragraph under it. Travel legs get their own stop (`~9:45am: Didi to X`) with duration plus a 15 min buffer for calling and waiting.
   - Notes cell: bullets: `Pax`, dinner options (2), tickets and booking steps, `Try today` foods, packing list when the day needs one.
   - Accommodations cell: hotel chip plus room count.
2. **Transport** (rail or flights): table `Leg | From -> To | Time / fare | Notes`.
3. **Places**: table `City | Place | Chinese/local name | What it is | Links | Social`.
4. **Preparations**: H2 per topic (connectivity, payments, maps, packing).
5. **Hotels**: table `Hotel | Nights | Address / phone | Gym | Other facilities | Check-in / out | Breakfast`.
Use doc chips (dropdown enums) for places, hotels, cities, people and countries so the same entity is spelled once. Keep booking confirmation codes and phone numbers in the doc only, never on the website.

## 3. Build the website from the template
1. Copy `template/index.html` to the user's repo (root or a folder). Keep all CSS and JS unchanged; the look is the product.
2. Replace the sample content, keeping the markup patterns in `reference.md`: day cards, the calendar array `E`, place cards, hotel cards, rail cards, prep section.
3. Set the Refresh URL: search the file for `YOUR-USER` and put the real GitHub Pages URL.
4. Remove or replace the sample travellers, flight codes and any sample place not on the trip. Photos are not included; only add images the user owns or that are licensed.
5. Strip anything private (codes, phone numbers) from the repo copy. If a private copy with booking data is wanted, keep it only as an unshared artifact.
6. Check the page loads with no console errors at 390px width (playwright or a browser), and that today's date opens the right day card.

## 4. Publish
- Push to GitHub (`git push`), confirm the Pages URL resolves.
- Republish the artifact version (publish_files with the current base_version). Pages: the page must work as a single self-contained file.

## 5. Keep in sync (every later change)
Order is fixed: 1) edit the doc, 2) edit the site (timeline HTML and the `E` array together; update notes and places if affected), 3) commit and push, 4) republish. Edit by exact string replacement with an assertion that each target string occurs once, so a stale edit fails loudly. After edits, diff the doc text against the site text for the touched days.
Time gaps between stops (`tg` items) and calendar rows must agree with the headings; recompute them whenever a time changes.

## 6. Finish
Reply with what changed, one line per surface (doc, site, GitHub, published page), what was not verified, and an MCQ of next directions.
