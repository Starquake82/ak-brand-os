<p align="center">
  <img src="assets/logo/AK_logo_orange.png" alt="AK logo" width="160">
</p>

<h1 align="center">AK Brand OS</h1>
<p align="center"><em>Structured Diagnosis for Business, Systems &amp; AI.</em></p>

## 1. Overview

AK Brand OS is my personal design system — one token set and one component language that I apply across every artefact I produce: business requirements documents, strategy memos, research reports, my resume, slide decks, a dashboard, and my portfolio site. It's deliberately narrow: one accent colour, one serif, one sans, one mono, a warm paper canvas, and 1px hairlines everywhere. It's currently at V4.

## 2. Problem

Before this existed, every document I produced was designed independently, from scratch. A BRD looked nothing like my resume, which looked nothing like a slide deck, which looked nothing like my portfolio site. Each new artefact meant redeciding type, colour, and layout from zero — inconsistent output, and real time lost to work that wasn't the actual analysis. I needed one system that could flex across formats (print, screen, slide) while staying visually cohesive, with ATS-compliance as one specific requirement for the resume — not the whole problem.

## 3. Skills demonstrated

| Area | Evidence |
| --- | --- |
| **Design** | A narrow, disciplined token system — 1 accent colour, 3 type families, a 4px spacing grid — applied consistently across 5 working UI kits (resume, BRD/memo, dashboard, portfolio, social). |
| **AI engineering** | Claude Design used to extract a shared token/pattern language from real working documents (not designed top-down); a portable Claude Code Skill (`SKILL.md`) packages the system for reuse via `/design-sync`, which keeps a local implementation incrementally in sync with the source project — never a wholesale replace; an auto-generated adherence lint config (`_adherence.oxlintrc.json`) programmatically blocks raw hex/px values and unauthorized fonts in code. |
| **BA / Product** | The "Structured Diagnosis" methodology — 5 governing principles — built to standardize real BA artefact types (BRD, strategy memo, research report); the system was formalized from documents I already use in practice, not invented from a mood board. |

## 4. Design direction & process

**The premise:** the UI should feel like a Bloomberg terminal typeset by an academic press — precise, calm, instrumented.

**Five governing principles**, lifted from an "Artefact Standards" spec sheet I'd already put together before any of this was digitized:

1. Structured Diagnosis — always lead with thinking, not conclusions.
2. Show Thinking — use frameworks, not paragraphs.
3. One Insight Per Block — clarity over quantity.
4. Metadata Always Visible — context builds credibility.
5. Consistency in Elements — repetition builds recognition.

The direction wasn't invented from a mood board — it was formalized from a reference I already used in practice. That's also why it's deliberately narrow: one signal colour (orange), one serif (Fraunces), one sans (Geist), one mono (JetBrains Mono), a warm paper canvas, 1px hairlines, a 4px spacing grid, and 0px radius by default. Constraint, not limitation — when in doubt, the rule is to remove, not add.

**How it was actually built:** real working documents — a BRD template, a strategy memo, a research report, a presentation deck, a learning-notes system — were run through Claude Design, which extracted a shared token and component language directly from what already existed in practice, cross-checked against the spec sheet. That output was then packaged as a portable Claude Code Skill (`SKILL.md`), kept in sync with the source Claude Design project via `/design-sync` — incrementally, one component at a time, never a wholesale replace. An auto-generated adherence lint config (`_adherence.oxlintrc.json`) enforces the tokens in code: it blocks raw hex colours, raw px values, and any font outside the approved five.

## 5. Repository structure

```
ak-brand-os/
├─ README.md               — this file
├─ LICENSE                 — MIT
├─ docs/
│  ├─ design-tokens.md     — full token reference tables (colors, type, spacing, radii, shadows, motion)
│  └─ gallery.md           — every token-preview card + all 5 UI kits, in full
├─ assets/
│  ├─ logo/                — the AK lockup (3 variants: light, dark, hero tile)
│  ├─ color-swatches/      — curated color highlights used below
│  ├─ type-specimens/      — curated type/spacing highlights used below
│  └─ components/          — the full component set, referenced from gallery.md
└─ examples/
   ├─ resume-ui-kit.png    — the system applied to a resume
   └─ brd-ui-kit.png       — the system applied to a BRD
```

`docs/` holds the reference material, `assets/` holds every image asset, `examples/` holds the two applications featured below.

## 6. Design tokens

A few highlights — the full reference lives in [`docs/design-tokens.md`](docs/design-tokens.md), and every token/component rendered is in [`docs/gallery.md`](docs/gallery.md).

**Color** — one neutral canvas, one signal:

![Paper canvas](assets/color-swatches/colors-paper.png)
![Signal orange](assets/color-swatches/colors-signal.png)

**Type** — three families, no more:

![Type families](assets/type-specimens/type-families.png)

**Spacing** — 4px base unit:

![Spacing scale](assets/type-specimens/spacing-scale.png)

**Logo** — the ABHI/SHEK lockup, light and dark:

<img src="assets/logo/AK_logo_orange.png" alt="Logo, light" height="70"> &nbsp; <img src="assets/logo/AK_logo_orange_dark.png" alt="Logo, dark" height="70"> &nbsp; <img src="assets/logo/AK_logo_orangefill.png" alt="Logo, hero tile" height="70">

## 7. Applications

**Resume / CV** — single-page, print-ready, ATS-compliant:

![Resume UI kit](examples/resume-ui-kit.png)

**BRD / strategy memo** — the "Universal Document" template, applied to a Business Requirements Document:

![BRD UI kit](examples/brd-ui-kit.png)

The same token set also runs my [portfolio site](https://abhishekak.site) and a broader UI-kit family (a BI dashboard, a slide deck, and social carousel formats) — see [`docs/gallery.md`](docs/gallery.md) for all of them. All content shown above is fictional placeholder data from the design system's own reference kits, not real client or employer material.

## 8. Issues & solutions

- **Problem:** the live portfolio site shipped a dark-canvas theme that was never reconciled with the V4 paper-canvas spec documented here. **Status:** open — flagged here rather than silently ignored; the next revision either brings the site to the paper-canvas default or documents the dark theme as an intentional, separate variant.
- **Problem:** the original spec sheet named IBM Plex Mono for metadata typography, but IBM Plex Serif is what actually shipped, as an alternate display serif. **Solution:** `DESIGN.md` now documents the substitution explicitly, so it reads as a deliberate decision instead of a silent inconsistency.
- **Problem:** the icon library (Lucide) was never specified in any source document — it was a best-guess substitution based on stroke weight in the spec sheet. **Solution:** flagged directly for confirmation in the system's own documentation rather than assumed and left undocumented.
- **Problem:** versioning was informal — "V4" externally, `alpha` in the file's own frontmatter. **Learning:** adopt one consistent version identifier from the start next time; a design system is itself a versioned artefact.
- **What's next:** the system currently lives as CSS custom properties plus HTML/JSX exports, with no visual editing surface. A future phase is a Figma file/project mirroring these tokens and components, for faster iteration and easier stakeholder review outside of code.

---

MIT licensed. See [`LICENSE`](LICENSE).
