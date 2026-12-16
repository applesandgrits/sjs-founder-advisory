# Steph Shyu

Personal site for Steph Shyu (Stephanie Shyu): one home page with two halves.

| Path | Page | Theme |
|------|------|-------|
| `/` | Home: who Steph is, both halves, ventures, selected writing | Gold |
| `/advisory/` | SJS Founder Advisory, the Founder Clarity Sprint, pricing, program design | Dusk plum |
| `/still-life/` | Still Life: Authentic Relating, writing, meditation (2027) | Sage |
| `/about/` | Story and career path | Gold |
| `/contact/` | How to get in touch, by audience | Gold |

Static HTML. No build step, no dependencies, no framework. Served by GitHub Pages
from the `main` branch.

**Live (until the domain moves):** https://applesandgrits.github.io/sjs-founder-advisory/

All internal links are relative, so the site works both under the GitHub Pages
project path and at the root of a custom domain.

---

## Before it goes to a real audience

1. **Contact address.** Every page uses `hello@sjscollective.com`, which is still a
   placeholder. Search for `sjscollective.com` and replace it, or swap the
   buttons for a Calendly / Tally link.
2. **Draft copy to review.** These lines were written for Steph and need her
   sign-off:
   - `about/`: the second paragraph ("the companies that struggled rarely failed
     on the product…"), and the photo note "usually outside, if I can be".
   - `still-life/`: the Authentic Relating description, the meditation heading,
     and the one-line essay summaries. (The hero, the list of practices and
     the Rilke line come from Steph's Instagram.)
   - `contact/`: the line about what to write in about.
   - `advisory/`: the Clarity Sprint is shortened from the earlier page (the full
     prework questions, the add-on session details and the logo strip were cut).
     The earlier version is in git history at commit `7ea75cc` if you want any
     of it back.
3. **Medium.** Featured essays all come from The Steph Press on WordPress.
   Medium posts were not reviewed.

---

## Moving to stephanieshyu.com

`stephanieshyu.com` may currently point at the WordPress blog (some posts link to
`stephanieshyu.com/2021/...`). Check before switching, or those essay links break.
If it does, map the blog to a subdomain such as `writing.stephanieshyu.com` in
WordPress first, then:

1. Repo **Settings → Pages → Custom domain**: enter `stephanieshyu.com`.
2. At the DNS registrar, point the apex at GitHub Pages (four `A` records:
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`)
   and add `CNAME www → applesandgrits.github.io`.
3. Tick **Enforce HTTPS** once the certificate is issued.
4. Find-and-replace `https://applesandgrits.github.io/sjs-founder-advisory` with
   `https://stephanieshyu.com` in every `.html` file, `robots.txt` and
   `sitemap.xml` (canonical URLs, social previews, structured data).
5. Redirect `sjscollective.com` and `thesjscollective.com` to
   `https://stephanieshyu.com/` at their registrar, and `stephshyu.yoga` to
   `https://stephanieshyu.com/still-life/` until it lapses.
6. Update the ART facilitator directory listing to link to stephanieshyu.com.

---

## Files

| File | Purpose |
|------|---------|
| `index.html`, `advisory/`, `still-life/`, `about/`, `contact/` | The five pages |
| `assets/site.css` | Shared design: colours, type, components |
| `fonts.css` + `fonts/` | Self-hosted Archivo (variable, with width axis) and Instrument Serif |
| `photos/` | Steph's own photos: portraits, workshops and places. Keep her face in no more than a third of the photos shown. Not yet used: the cloister, mural, panel, audience, palm-pond-wide and studio-adjacent shots |
| `logos/` | NYU Stern Berkley Center, AdmitSee, Pioneer Fund, The SJS Collective (not used on the pages right now) |
| `og-home.png`, `og.png`, `og-still-life.png` | 1200×630 link previews for home, Advisory, Still Life |
| `favicon.svg` | Tab icon |
| `404.html` | Not-found page; sets its own base so it works at any depth |
| `robots.txt`, `sitemap.xml` | Search indexing |
| `.nojekyll` | Tells Pages to serve files as-is |

## Design system

Option 3, "Evening Garden": dusk, after the workshop.

- **Colour:** night `#11140E`, deep `#181D14`, rule `#2E3528`, linen text `#EFE8DA`.
  Lamplight gold `#E3B661` for buttons and the one thing to look at. Dusk plum
  `#D9A6C6` marks Advisory, sage `#A8BC8B` marks Still Life. Dark in every theme.
- **Type:** Archivo Expanded (width 125, weight 700–800) in capitals for names and
  headings; Instrument Serif italic for the human voice; Archivo for reading.
- **Mark and glyphs:** a light bulb on a thread. Geometric line glyphs, one stroke
  weight, each with one lit gold dot: stacked bars (Advisory), sun on the horizon
  (Still Life), overlapping circles (relating), lines (writing), rings (meditation).
- **Photos:** full-bleed, faded into the night colour so text sits on dark, never
  on a face. Mostly places (the arch window, the yoga deck, trails, water); Steph's
  face appears in no more than a third of them. Only photos Steph owns.
- **Naming:** "Steph Shyu" everywhere visible; "Stephanie Shyu" in page titles and
  structured data so search connects the two.

The brand sheet with the full rationale is a separate published page, not part
of this repo.
