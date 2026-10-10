# QST-0145 — Candle-lit grimoire: the dark book and the parchment leaf

- **Type:** feature / UI
- **Priority:** 🟠 high
- **Status:** Solved
- **Owner:** Claude
- **Route to:** Julio (live-run sign-off: Home → Generate → sheet)
- **Parent:** —
- **Sidequests:** —
- **Related:** PRODUCT.md (Brand Commitments, Accessibility) · `.impeccable/surfaces/app-static-site-index-html.md`

---

## 🔍 Diagnosis (what & where)

The beige UI read as ugly (session, 2026-10-10): one muddy parchment wash
behind everything, light ruled panels, Cinzel/Eagle Lake everywhere, a red
rectangle for a button. The ask: "it has to feel dark and old"; after a
first all-dark pass, "the parchment looked good" — keep the sheet on
parchment, improve the parchment, and make everything else as good as it can
look.

## 🛠️ What changed

- **Two grounds by view.** `app/slab/vellum.slab` → `<gl-vellum>` is the new
  black-dyed vellum for Home; `app/slab/parchment.slab` → `<gl-parchment>`
  stays the sheet's ground, refined: lighter, warmer body, calmer clouds and
  splotches, the grey mould turned to warm age stains, softer foxing, a
  deeper scorched rim. `app.js` sets `body[data-view]`; `index.html` shows one
  ground per view. A compositor-only candle pool (`.candle`) flickers on Home,
  still under `prefers-reduced-motion`.
- **Dark book chrome.** Header, footer, the Home forge and the reforge bar are
  soot/umber boards with gilt tooling (double rule), gold-leaf labels, bone
  ink, oxblood wax buttons.
- **Type.** Grenze Gotisch (titles, scores), Alegreya SC (labels, ledger
  values with lining figures), IM Fell English roman + italic (everything
  read). Self-hosted OFL files; Fell ships unmodified (Reserved Font Name);
  the Google Fonts request is gone.
- **Sheet.** Ink on parchment with deeper inks for AA on the darker mottle;
  ability scores became a ledger (the 3-column grid never laid out); name
  lists are panels; blackletter panel titles in title case
  (`Spell Slots` / `Pact Magic` from `app/components/spellbook.py`).
- **Controls.** Filter placeholder (`filter_hint`); 44u selector fields (also
  the outside-click geometry `app.js` relies on); phone selectors pair two a
  line so the name lands in the first screen; right-column dropdowns open
  `below-end`.
- **Print.** Prints only `<gl-sheetbody>`, dark ink on white.

## ✅ Proof

- `make slab-check`, `make smoke-player`, `scripts/verify_player_api.py` pass.
- Browser: Home → filter → pick → Generate → sheet → dropdown open/close on
  1440 and 390 viewports; print-media emulation of the sheet.

## Owed

- A real printer pass; Brand-Voice.md §5 still names Fell + Cinzel.
