# German Roadmap

A static study page for German from December 2026 through July 2027, on the Joyce brand with a German palette. The page is one document with six sections — Overview, Plan, Phrases & Reference, Resources, Business & Daily, and Long-Term Reading — opened from a menu. The address hash is the section (`#plan`, `#phrases`, `#domain`, and the same for the others). A link to a heading, such as `#aim`, opens the section that contains it. The last section is remembered in this browser. Ticks and study notes are stored separately. There are 30 milestones: `m1` to `m25`, plus five Business & Daily items (`dom1` to `dom5`). Those five items are listed again on Business & Daily and stay in step with the plan.

## Local view

```bash
python3 -m http.server 4173
```

Open `http://127.0.0.1:4173/`.

## Pages

Published at [https://gojohn-1-1.github.io/german-roadmap/](https://gojohn-1-1.github.io/german-roadmap/). `.github/workflows/pages.yml` deploys on pushes to `main`. The Pages source is GitHub Actions.

## Brand

The page follows the Joyce sister-sites design (the same structure as irish-roadmap) with a German theme. Its styles are in `css/styles.css`, with the shared design layer in `css/design.css` loaded after it.

- **Header:** one bar. On the left are the menu button, the gold double-headed eagle (Reichsadler), a thin gold divider and the current section. On the right is the Joyce logo followed by “German Roadmap” in UnifrakturMaguntia, sized to the logo's x-height. The site name is hidden at 760px and below.
- **Menu:** opens from the left. On touch screens a clearly sideways swipe to the right from anywhere opens it, and a swipe to the left on the open menu closes it. Areas that already scroll sideways keep their own swipe.
- **Ornaments:** a Gothic tracery band (Vierpassfries) under the header and across the top of the menu, a small oak wreath at each section break, a cross patonce before Prayer Texts and at the last break, an oak wreath around the current-phase ring, and a small quatrefoil inside set-apart cards.
- **Cards:** one style, a thin rule line with no shadow. Set-apart cards (the takeaway, the level callout, prayer cards and long-term reading cards) carry the small quatrefoil inside the top centre.
- **Type:** UnifrakturMaguntia for the wordmark, section titles and “The takeaway”; Playfair Display Lining for body headings and figures; Montserrat for body and interface text. Joyce Symbols supplies the list tuft, the open tuft, and the KPI cross. Licenses are in `assets/fonts/`.

The palette keeps the Joyce roles: Prussian blue `#16324F` for the header and dark panels, deep blue `#0B1A2B`, gold `#D4AF37` for ornaments and text on the blues, ornament ink `#7A5F16` for ornaments on parchment and cream, and brass `#C59B27` on light grounds only for progress (ring arcs, bars and the current-phase badge). Rhine blue `#7EC4E0` marks today on the phase strip. Parchment `#f7f1e6`, cream `#fffdf8`, rule `#d8cbb4` and ink `#241c1e` stay close to the Joyce values.


Sourced artwork lives in `assets/sourced/`, with each file's source and licence in `assets/sourced/SOURCES.md`. The oak wreath on the progress ring and at the section breaks is an 1890 *Meyers Konversations-Lexikon* engraving (public domain).
## CEFR

A1 to C2 name the Common European Framework of Reference (Council of Europe). The lines on Level Definitions paraphrase Table 1, the global scale, at [coe.int](https://www.coe.int/en/web/common-european-framework-reference-languages/table-1-cefr-3.3-common-reference-levels-global-scale). They were checked against that page in December 2026. They are not the official sentences, and they are not a rating of this plan. The “Meaning here” table is this plan’s own use of the levels: A1 through Phase 2, A2 as the Phase 3–4 target, B1 only with more hours, and B2 to C1 as the long-term reading aim.

## Sources

Nicos Weg unit titles are taken from the Deutsche Welle A1 course page as read on December 12, 2026. DW can change that layout, so every citation on the page says so. The sample week is about 5 hours. Duolingo is a short vocabulary and pattern warm-up that feeds Hanz speaking practice and Nicos Weg. It does not set the phase order. The German course address was checked on December 13, 2026. The plan’s own estimate is low A2 by July 2027. That estimate is not a test result.

The three prayer texts are the common Catholic wordings in German, checked in December 2026 against Vatican News, the Diocese of Regensburg, kathpress, and a Deutsche Bischofskonferenz statement. The Gotteslob book was not opened, so the page does not print hymn numbers. Phrase and prayer audio is a synthetic voice, `de-DE-ConradNeural`, in Standarddeutsch. No phonetic spelling is printed.

Business & Daily covers a short industry vocabulary, company releases, and gym and daily-routine German. DACH varieties are a selector on Phrases & Reference. This plan teaches Standarddeutsch. The long-term reading — German Scripture, Joseph Ratzinger / Benedict XVI in German, and the German business press — sits after July 2027 and outside the 30 milestones.

## Standing Rules

- **Cloudflare Workers First:** Delegate tasks to Cloudflare Workers whenever possible. AI bots and agents should take on only the tasks that Cloudflare Workers cannot handle.
- **Always Work From Latest:** Before editing, committing, pushing, or merging, fetch/pull and verify you are working off the latest commit on the target branch (re-checking remote HEAD right before pushing or merging). Never force-push or overwrite newer remote commits.
