# Stella Serene — site rules

Portfolio site for **Stella Serene**, the photography studio of **Harry Crisp** (stellaserene.com). The site is centred on Harry and the services he offers.
One static `index.html`, no build step. Hosted on Netlify, deployed automatically from the `main` branch of this repo.

## Brand (do not change without asking Harry)

- **Logo:** Direction C, the "stacked crest": a gold Cinzel `S` over a black Cinzel `S`, split by a short black rule, inside a gold outer frame and a black hairline inner frame. Built in CSS (`.crest`) in `index.html`; favicon is `assets/favicon.svg`.
- **Colours:** white `#FFFFFF` background · black `#111111` text and accents · gold `#B8954F` for the logo, frames, rules and focus rings only, never text (2.8:1 on white) · darker gold `#8C6A2F` for all gold lettering (5.0:1).
- **Type:** Cinzel (headings, nav, labels, uppercase with wide letter-spacing) · Cormorant Garamond (body; italic for emphasis words in headings).
- **Major design changes** (logo, colours, fonts, layout, new sections) must be run past the owner before you make them. Adding or reordering photos is not a major change.

Full brand book: the "Stella Serene" design system artifact (https://claude.ai/artifact/9diXKVLUSVcPxYG94giRJY).

## Collections and tab order

Tabs come from the `COLLECTIONS` list in `index.html`, in that order:

1. `fashion-brand`: Fashion & Brand (first tab, opens by default when someone visits the site; Harry's request)
2. `selected`: Selected work (built from photos with a `selected` rank; order set by Harry via arrange.html, Montmartre artist `street-night-013` at #1).
3. `portrait-lifestyle`: Portrait & Lifestyle
4. `architecture`: Architecture
5. `landscape-travel`: Landscape & Travel
6. `street-night`: Street & Night
7. `events-motorsport`: Events & Motorsport

To add a collection, add an entry to `COLLECTIONS` (id in kebab-case), a matching folder under `images/` and a matching subfolder in Desktop/Stella. A collection with no photos is hidden automatically. A new collection is a major change, so ask first.

## Adding a new batch of photos

1. **Sort.** Look at each photo and put it in the collection that best serves a client browsing that service:
   - Portrait & Lifestyle: a person is the subject; portraits, candid and lifestyle moments.
   - Fashion & Brand: the outfit, styling, product or a campaign look is the point.
   - Architecture: buildings, landmarks, interiors, canals and city views where the built place is the subject.
   - Landscape & Travel: mountains, coastlines, sunsets, harbours and nature.
   - Street & Night: neon, night streets, crowds in passing, graffiti, chance moments and texture.
   - Events & Motorsport: race weekends, festivals, cars and crowds at an event.
   - Not on site: personal snaps (selfies, friends' group shots, memes), near-duplicates and test frames. Ask if unsure.
   Also move the original into the matching subfolder of Desktop/Stella (`<collection-id>/`, or `not-on-site/`), keeping its original filename. A loose file whose name (ignoring extension and a trailing " 2") matches a photo already sorted is a duplicate: compare resolution, and if it is no larger, move it to `duplicates/`.
2. **Size.** Long edge **1800 px**, JPEG quality **82**, progressive, sRGB. **Strip all metadata** (EXIF/GPS) and apply the EXIF rotation before saving. Aim for under 500 KB each (hard limit 800 KB).
3. **Name.** `images/<collection-id>/<collection-id>-NNN.jpg`, numbered with three digits and continuing from the last number in that folder (e.g. `fashion-brand-005.jpg`). Lower case, no spaces. Never reuse or renumber existing files.
4. **List.** Add one line per photo to `PHOTOS` in `index.html`; the list order is the display order within each collection:
   ```js
   { file: "fashion-brand/fashion-brand-014.jpg", c: "fashion-brand", selected: false, ar: 1.5, alt: "Short plain description of the photo" },
   ```
   `ar` = height ÷ width of the web copy (the masonry layout uses it). Every photo needs a real `alt` description.
   **Order within a collection:** the 3 strongest photos first (they fill the top row, left to right). Then the rest grouped by colour: colourful groups first (warm reds/oranges, gold/yellow, green, blue), each group ordered lighter and more colourful first; then neutral and black-and-white; then dark and night shots last. Measure it: mean lightness L, colourfulness C (mean saturation × value), chroma-weighted mean hue. Dark = L < 0.26, or L < 0.30 with C < 0.15. Neutral = C < 0.12. Score = L + 1.5 × C.
5. **Selected work.** Give **6–9** photos a rank, `selected: 1` … `selected: 9` (1 = the strongest, shown first), with at least one from each collection, favouring the strongest, most varied frames. All others are `selected: false`. If the new batch has a stronger frame, rank it in and tell Harry which one dropped out.
6. **Hero.** The hero image is `landscape-travel/landscape-travel-011.jpg` (Venice flag at sunset). Only change it when asked. The About photo is Harry's black-and-white profile photo, `images/about/harry-crisp-bw.jpg`; it is never part of a gallery.
   Phone-app black frames: crop them off before resizing (never auto-trim dark night photos).
7. Commit (`Add <n> photos to <collection>`) and push to `main`; Netlify publishes within a minute.

## Originals

Full-resolution originals stay on Harry's Mac in Desktop/Stella, sorted into one subfolder per collection (`portrait-lifestyle/`, `fashion-brand/`, `architecture/`, `landscape-travel/`, `street-night/`, `events-motorsport/`) plus `not-on-site/`, `about/` (Harry's own profile photos, never in a gallery) and `duplicates/` (extra copies of photos already sorted, safe for Harry to delete). New, unsorted photos are dropped loose at the top of Desktop/Stella. They never go in this repo; only resized web copies go in `images/`.

**7 Dec 2026 (evening): site rebuilt from photos Harry chose.** Everything else was taken down earlier that day at his request; only add photos he sends or asks for. 48 photos live: fashion-brand 014–034 (in Harry's manual order), portrait-lifestyle 023–027 and 029 (028, the Venice golden-hour portrait, removed at Harry's request on 8 Dec; don't re-add), architecture 013–020, landscape-travel 011–017, street-night 013–016, events-motorsport 006–007. Selected work ranks 1–9 (Harry's manual order, 7 Dec 22:00): street-night-013, fashion-brand-014, fashion-brand-026, events-motorsport-007, fashion-brand-017, fashion-brand-031, fashion-brand-032, fashion-brand-018, fashion-brand-021. About photo: `images/about/harry-crisp-bw.jpg`. Hero: `landscape-travel/landscape-travel-011.jpg` (Venice flag).
Next free numbers: fashion-brand-035, portrait-lifestyle-030, architecture-021, landscape-travel-018, street-night-017, events-motorsport-008. Never reuse a lower number in any collection (retired: portrait-lifestyle 001–022, fashion-brand 001–013, architecture 001–012, landscape-travel 001–010, street-night 001–012, events-motorsport 001–005, architecture-travel 001–005).
fashion-brand 026–034 are the Elegante Fashion "Tutto Passa" tee shoot in the Milan Galleria (030–034 converted from Sony RAW with a light auto-contrast). Sony RAW (.ARW) files convert fine with ImageMagick: `convert in.ARW -auto-orient -resize 1800x1800 out.jpg`.
Harry has explicitly chosen some photos the sorting rules would normally leave off (friends' group shots, photos of himself); keep them unless he says otherwise.

## Harry's manual order (arrange.html)

`stellaserene.com/arrange.html` is Harry's private arranging page (noindex, not linked from the site). It reads `PHOTOS` and `COLLECTIONS` straight from `index.html`, lets him drag photos within each tab and star/unstar photos for Selected work, then gives him a text block to paste to Claude:

```
STELLA SERENE PHOTO ORDER
selected: street-night-013, fashion-brand-014, …
fashion-brand: fashion-brand-014, fashion-brand-026, …
```

When Harry pastes one: reorder the `PHOTOS` lines so each collection appears in exactly that order, set `selected` to each photo's 1-based position in the `selected:` line (everything else `selected: false`), keep every photo, check no file is missing or invented, push, and confirm. **Harry's manual order always wins** over the automatic ordering rules (best-3-then-colour, 6–9 Selected limit, "fashion ranked by quality"); only re-sort a collection automatically when he adds new photos to it, and then append new photos where they fit without disturbing his arranged order unless he asks. If `arrange.html` and `index.html` drift (e.g. a new field), keep the page's regex (`const PHOTOS = [` … `\n];`) working.

## Page order

Hero (studio name + "Photography by Harry Crisp") → Work (Fashion & Brand tab open first) → About Harry → Services → Process → Book a shoot.

## About

Bio (Harry's words, 8 Dec): "Hello, my name is Harry Crisp, a photographer based out of Nashville Tennessee. My passion is capturing life in motion, honest moments seen in natural light. Through photography I love to try and tell the stories of people and places. When I am not behind the camera I serve as a U.S. Marine." (Marine line added 11 Dec; keep it to that one plain line: no rank, unit, base, uniform photos or military emblems.) Based: Nashville, Tennessee. The hero no longer has the list of service categories or the *serena* definition line (removed at Harry's request).

## Contact

Booking email `hcrispiv@gmail.com`, WhatsApp +39 352 267 0018 (`CONTACT` near the top of the script in `index.html`; `whatsapp` is digits only).

## Prices

All four services show "From $150 per shoot" (Harry, 11 Dec).

## Inquiry form

The "Book a shoot" section has an inquiry form (`#inq`, Netlify Forms, form name `inquiry`, honeypot `company_website`; fields name, email, service, when_where, message). It submits in the background and shows a thank-you line. Submissions are collected by Netlify; form detection and the email notification to hcrispiv@gmail.com are set in the Netlify dashboard (Harry signs in). The Email / WhatsApp / Copy email buttons stay below it.

## Email outreach

Templates live in the "Stella Serene — Email outreach templates" doc (https://claude.ai/artifact/HjxrxUhqRchehjL3d1v8gy): 1 brand/business, 2 individual, 3 reply to website inquiry, 4 follow-up (same thread, once), 5 thank-you + gallery. Send from Harry's Gmail (hcrispiv@gmail.com, connected) **only when Harry names the person and says "send" or "draft"**: one recipient per email, a real personal line (ask if he gave none), under 150 words, no attachments on a first email, never email anyone who declined. No military details in outreach. Report what was sent and to whom.

## Pierre (photo editor) and his learning

Pierre is Harry's photo-editing skill (Cinematic European Romanticism; pixel edits only). His memory of Harry's choices lives in `pierre/` (blocked from the website by `_redirects`, as is this file):
- When editing, run Pierre with `--prefs pierre/preferences.json` and `--log pierre/logs/<date>-<pass>.jsonl`, then commit the log.
- Review pages save Harry's choices automatically to the page's database (collection `decisions`, one document per photo: `{id, use, pass, at}`); read them with `db_list` when he says he's done, write them as a decisions block in `pierre/decisions/<pass>.txt`, run `--record <file> --log <that pass's log> --prefs pierre/preferences.json`, commit, then apply the approved edits. A pasted `PIERRE PASS DECISIONS` block is handled the same way.
- **14 Dec 2026, second pass:** Harry reviewed 37 proposed edits on the "Pierre's second pass" page (https://claude.ai/artifact/XY2b19i1kbGAKgB3cSe8kn) and approved 29; the approved edits replaced the web copies under the same file names (order and Selected work unchanged). Kept as originals: fashion-brand-017, 020, 027, 029, 032, portrait-lifestyle-025, architecture-014, architecture-019. The 11 reference photos were not edited. Decisions in `pierre/decisions/2026-12-14-second-pass.txt`, recorded in `pierre/preferences.json`.
