---
name: release-guide-book
description: >-
  Creates aesthetic, magazine-grade A4 PDF release guides ("advertising book
  guides" and release lookbooks) for rich commits, plans, migrations, or
  multi-layer milestones tailored for mid-technical readers. Automatically
  discovers and adopts each project's own visual identity, tokens, fonts, and
  taste before authoring, selects distinct feature-matched visual patterns per
  chapter (never repeating one template), renders offline to A4 PDF, and runs a
  mandatory page-by-page raster visual QA audit. Use whenever the user asks to
  document a commit, release, plan, or milestone as a visual PDF guide, release
  lookbook, or executive walkthrough in any repository.
---

# release-guide-book

Generate a print-editorial A4 PDF lookbook for any repository that explains a
rich commit or milestone to mid-technical readers while adopting the target
project's own visual identity and choosing a distinct, feature-matched visual
pattern for every chapter.

## When to Use

- Documenting a rich commit, completed plan, database migration, or multi-layer
  milestone before or after shipping.
- Creating an aesthetic "advertising book guide" or visual release walkthrough
  that product leads, operators, and cross-functional engineers can grasp in
  minutes.
- Building a reusable release-guide series inside any repository without
  imposing another project's brand palette or repetitive diagram templates.

## Phase 0: Project Taste and Identity Discovery

Never impose a foreign brand palette on a repository. Before designing a single
page, inspect the target repository in priority order to synthesize a concise
**Project Theme Contract**:

1. **Explicit design specs (highest priority):** Read `DESIGN.md`, `BRAND.md`,
   or `docs/design*` if present. Treat them as the single source of truth for
   colors, typography, brand-mark rules, and component taste.
2. **Code theme tokens:** Inspect `:root` CSS variables (`styles.css`,
   `globals.css`, `tokens.css`), `tailwind.config.*`, or theme files.
3. **Typography, language, and brand assets:** Check `index.html`, `layout.tsx`,
   font folders (`public/fonts/`, `assets/fonts/`), brand marks (`assets/brand/`,
   favicons, logos), and `dir="rtl"` or bilingual conventions.
4. **Signature UI motifs:** Skim 1 to 2 primary routes or components to observe
   corner-radius discipline (sharp vs. rounded), border weight, dark/light
   contrast anchors, and badge or status styling.

Lock a compact print palette from what you find: 1 canvas, 1 card surface, 1
primary ink, 1 muted copy tone, 1 hairline border rule, 1 primary accent, and
at most 2 semantic accents. Cap accents strictly so messy Tailwind repos never
produce noisy pages. Only fall back to a neutral warm-paper editorial theme if
the repository has no UI or visual identity (such as a pure CLI or backend
library).

## Phase 1: Milestone Inventory and Feature-to-Visual Plan

1. Collect ground-truth facts from `git status --short`, `git diff --stat`,
   recent `plans/*.md`, migrations, and verified test or lint runs. Never
   fabricate counts, diff totals, or test results.
2. Group changes into 4 to 7 focused chapters plus Cover, Executive Overview,
   and Verification Ledger / Closing (typically 8 to 12 A4 pages).
3. Assign **one distinct visual pattern per chapter** using the matrix below so
   no two chapters repeat the same diagram or illustration archetype:

| Change Type | Visual Pattern to Build |
| :--- | :--- |
| **Cover (p. 1)** | Project-native editorial split hero pairing copy with a schematic visual stage inspired by the project's own UI motifs, plus a 4-tile KPI strip and a verified TOC. |
| **Executive Overview (p. 2)** | `BEFORE` vs. `AFTER` comparison cards plus one **Dual-Panel Codebase Footprint Chart** (left: lines added per layer; right: modified vs. new files). Use this bar chart once per book. |
| **UI, Catalog, or Route Changes** | Real live screenshots when the local app is running, OR a high-fidelity annotated UI anatomy specimen built in the project's own tokens with numbered callout pins and domain handoff cards. |
| **Database Guards or CRUD Safety** | Relational table-guard blueprint naming the actual tables and branching outcomes, paired with a dark-contrast live error or JSON response payload card (such as a `409 Conflict` guard). |
| **Search, NLP, or Indexing** | Concrete 3-stage input-to-index dissection showing real sample strings, exact normalization or folding rules, and literal index tokens (such as PostgreSQL `pg_trgm` trigrams). |
| **Queues, Jobs, or Mutations** | Horizontal state-transition machine strip (`Queued -> Running -> Failed -> Retry -> Ready`) paired with a non-destructive JSON or config diff card. |
| **Design System, Maps, or Auth** | Live color swatches and print-safe epistemic or status glyph legend paired with a request-gate sequence diagram (such as loopback-only `200` vs. non-loopback `404`). |
| **Verification and Closing** | Pre-commit file delivery ledger, 5 non-negotiable project guardrails, acceptance-gate commands, and a single-line archival colophon. |

## Phase 2: Taste, Art Direction, and Local Asset Staging

High editorial taste is non-negotiable: a release lookbook must feel like an
art-directed monograph (*Monocle* / architectural print), never a dry spec sheet
of plain CSS boxes. Combine **bespoke art-directed plates** with
**feature-matched engineering specimens and real UI screenshots**:

1. **Stage local fonts and brand marks:** Stage every `@font-face` file locally
   so rendering is 100% offline and never shifts print pagination due to CDN
   timeouts. Copy the project's official brand mark into `<guide-dir>/assets/`
   and follow any light/dark container rule in the project's design spec.
2. **Commission bespoke art-directed plates (1 Cover Hero + 2 to 3 Chapter Plates):**
   - **Cover Hero Artwork:** A tactile, gallery-grade physical or architectural
     centerpiece tuned strictly to the project's `DESIGN.md` materials and
     palette (e.g., smoked glass and obsidian with a Press Red laser edge for a
     Newsprint & Red Dark Room identity; warm cream paper-craft or brass-and-ink
     engraving for an archival manuscript identity) with generous negative space
     for crisp typography.
   - **2 to 3 Editorial Chapter Plates (Zero Repetition Rule):** For the 2 to 3
     most architecturally rich chapters, generate or reuse bespoke print plates
     (`21:9` or `16:9`, zero embedded text, strictly locked to the project's ink
     + paper + single accent). **Every plate must use a completely different
     visual metaphor and composition** matched to its chapter (e.g., isometric
     architectural drafting engraving for routing/mesh, fine-line acoustic
     oscilloscope blueprint for audio/time pipelines, circular scientific
     calibration dial for ML/decision engines, topographical contour or folded
     archival folio for knowledge graphs). Never repeat the same template or
     motif across two chapters.
3. **Pair art plates with engineering proof:** Sit each editorial plate beside
   concise, feature-matched technical specimens (live screenshots, Dark Room
   JSON payloads, migration ledgers, source-key dissections, or probability
   bands) so every spread balances gallery taste with concrete verification.

## Phase 3: Author Print-Editorial HTML

Write `docs/release-guides/<NN>-<slug>/guide.html` with strict A4 geometry:

- Set `@page { size: A4 portrait; margin: 0; }` and lock every `.page` to
  `width: 210mm; height: 297mm; overflow: hidden; break-after: page;`
  (`break-after: auto` on the last `.page`).
- Use a flex column `.page-inner` (`padding: 12.5mm 14.5mm; height: 100%;`)
  with `flex-shrink: 0` running headers and footers so lower blocks never
  collide with the footer and tables never split across pages.
- Pace light pages with high-contrast dark anchor blocks (drawn from the
  project's primary ink) and muted semantic callout bands.
- Give every visual a numbered `Figure N.` caption directly beneath its frame.

## Phase 4: Render Exact A4 PDF

Render using the bundled Playwright renderer (`scripts/render-pdf.mjs`):

```bash
node scripts/render-pdf.mjs <guide-dir>/guide.html <guide-dir>/<Title>.pdf
```

If local Chromium or Playwright is unavailable in the environment, render with
WeasyPrint instead:

```bash
python3 -m weasyprint <guide-dir>/guide.html <guide-dir>/<Title>.pdf
```

Confirm exit code `0`, exact intended page count, and non-empty PDF output.

## Phase 5: Mandatory Page-by-Page Raster Visual QA

Never ship a PDF blind. Rasterize every page to a temporary scratch folder
outside the git repository:

```bash
mkdir -p /tmp/release-guide-qa && rm -f /tmp/release-guide-qa/page-*.png
pdftoppm -png -r 130 <guide-dir>/<Title>.pdf /tmp/release-guide-qa/page
ls /tmp/release-guide-qa/page-*.png | wc -l
```

Inspect every rendered PNG in batches of 4 and fix any defect before handoff:

- Text or cards colliding with the running footer or wrapping running headers.
- Split tables, orphan rows, or blank trailing pages.
- Cover TOC page numbers disagreeing with actual rasterized pages.
- Corrupted digits, reversed or disconnected Arabic/RTL text, or cropped
  screenshots.
- Two chapters repeating the same figure template.

## Gotchas

- **Arabic-subset display fonts corrupt ASCII digits in WeasyPrint:** Fonts
  like `@fontsource/noto-kufi-arabic` map ASCII `0-9` to Arabic glyphs because
  WeasyPrint ignores CSS `unicode-range`. Always set `--display` and `--sans`
  to a full Latin+Arabic font (such as `IBM Plex Sans Arabic`), and apply
  Arabic-only display fonts strictly on `<span class="ar">` elements containing
  pure Arabic text with no ASCII digits.
- **No Arabic inside `<svg><text>`:** PDF SVG engines skip HarfBuzz RTL
  shaping, producing reversed and disconnected letters. Keep `<svg><text>`
  Latin, monospace, or geometric symbols only; render all Arabic in HTML.
- **No mid-word `<span>` splits in Arabic:** Wrapping a single letter inside a
  connected Arabic word breaks cursive joining. Style the full unbroken word.
- **Running header wrapping:** Always set `white-space: nowrap` on brand titles
  inside running headers and cover mastheads.
- **Git hygiene:** Never commit raster QA PNGs, and never commit or push any
  repository changes unless explicitly requested by the user.
