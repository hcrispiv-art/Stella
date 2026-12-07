# Stella Serene — site rules

Portfolio site for **Stella Serene Photography** (stellaserene.com).
One static `index.html`, no build step. Hosted on Netlify, deployed automatically from the `main` branch of this repo.

## Brand (do not change without asking Stella/Harry)

- **Logo:** Direction C, the "stacked crest": a gold Cinzel `S` over a black Cinzel `S`, split by a short black rule, inside a gold outer frame and a black hairline inner frame. Built in CSS (`.crest`) in `index.html`; favicon is `assets/favicon.svg`.
- **Colours:** white `#FFFFFF` background · black `#111111` text and accents · gold `#B8954F` for the logo, frames, rules and focus rings only, never text (2.8:1 on white) · darker gold `#8C6A2F` for all gold lettering (5.0:1).
- **Type:** Cinzel (headings, nav, labels, uppercase with wide letter-spacing) · Cormorant Garamond (body; italic for emphasis words in headings).
- **Major design changes** (logo, colours, fonts, layout, new sections) must be run past the owner before you make them. Adding or reordering photos is not a major change.

Full brand book: the "Stella Serene" design system artifact (https://claude.ai/artifact/9diXKVLUSVcPxYG94giRJY).

## Collections and tab order

Tabs come from the `COLLECTIONS` list in `index.html`, in that order:

1. `selected`: Selected work (always first; built from photos marked `selected: true`)
2. `portrait-lifestyle`: Portrait & Lifestyle
3. `fashion-brand`: Fashion & Brand
4. `architecture-travel`: Architecture & Travel

To add a collection, add an entry to `COLLECTIONS` (id in kebab-case) and a matching folder under `images/`. A collection with no photos is hidden automatically.

## Adding a new batch of photos

1. **Sort.** Look at each photo and put it in the collection that best serves a client browsing that service:
   - Portrait & Lifestyle: a person is the subject; personal, candid or couple shots.
   - Fashion & Brand: styling, outfit, product or a campaign look is the point.
   - Architecture & Travel: buildings, interiors, city texture, landscapes, places.
   - Leave out personal snaps (selfies, friends, blurry or test frames). Ask if unsure.
2. **Size.** Long edge **1800 px**, JPEG quality **82**, progressive, sRGB. **Strip all metadata** (EXIF/GPS) and apply the EXIF rotation before saving. Aim for under 500 KB each (hard limit 800 KB).
3. **Name.** `images/<collection-id>/<collection-id>-NNN.jpg`, numbered with three digits and continuing from the last number in that folder (e.g. `fashion-brand-005.jpg`). Lower case, no spaces. Never reuse or renumber existing files.
4. **List.** Add one line per photo to `PHOTOS` in `index.html`, in the order it should appear in its collection:
   ```js
   { file: "fashion-brand/fashion-brand-005.jpg", c: "fashion-brand", selected: false, alt: "Short plain description of the photo" },
   ```
   Every photo needs a real `alt` description.
5. **Selected work.** Keep **6–9** photos marked `selected: true`, with at least one from each collection, favouring the strongest, most varied frames. If the new batch has a stronger frame, swap it in and tell the owner which one you replaced.
6. **Hero.** The hero image is `fashion-brand-001.jpg` (landscape). Only change it when asked.
7. Commit (`Add <n> photos to <collection>`) and push to `main`; Netlify publishes within a minute.

## Originals

Full-resolution originals stay on Stella's Mac (Desktop/Stella), never in this repo. Only resized web copies go in `images/`.

## Placeholders still to fill

- `CONTACT.email` (currently `hello@stellaserene.com`; confirm it exists) and `CONTACT.whatsapp` (empty = button hidden), near the top of the script in `index.html`.
- About bio: `[BIO …]` paragraph.
- Service prices: `[YOUR PRICE]`.
