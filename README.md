<h1 align="left">AK Brand OS</h1>
<p align="left"><em>Unified Design System, Built with AI — From Docs &amp; Dashboards to Web</em></p>

[![License](https://img.shields.io/badge/License-MIT-blue)](LICENSE)
[![Version](https://img.shields.io/badge/Design%20System-V4-FF5A00)](docs/design-tokens.md)

---

## 01 / Overview

AK Brand OS is my personal design system — one token set and one component language applied across every artefact I produce.

| | |
| --- | --- |
| **Applied across** | BRDs · strategy memos · research reports · resume · slide decks · dashboard · portfolio site |
| **Deliberately narrow** | 1 accent colour · 1 serif · 1 sans · 1 mono · warm paper canvas · 1px hairlines |
| **Current version** | V4 |

---

## 02 / Problem

- Every document I produced was designed independently, from scratch — no shared visual language.
- A BRD looked nothing like my resume, which looked nothing like a slide deck.
- Each new artefact meant redeciding type, colour, and layout from zero — inconsistent output and time lost to work that wasn't the actual analysis.
- Needed one system that flexes across formats (print, screen, slide) while staying visually cohesive.
- ATS-compliance is one specific requirement (for the resume) — not the whole problem.

---

## 03 / Skills Demonstrated

| Area | Evidence |
| --- | --- |
| **Design** | A narrow, disciplined token system — 1 accent colour, 3 type families, a 4px spacing grid — applied consistently across 5 working UI kits (resume, BRD/memo, dashboard, portfolio, social). |
| **AI Engineering** | Claude Design used to extract a shared token/pattern language from real working documents; a portable Claude Code Skill (`SKILL.md`) packages the system for reuse via `/design-sync`, keeping a local implementation incrementally in sync with the source project; an auto-generated adherence lint config (`_adherence.oxlintrc.json`) blocks raw hex/px values and unauthorized fonts in code. |
| **BA / Product** | The "Structured Diagnosis" methodology — 5 governing principles — built to standardize real BA artefact types (BRD, strategy memo, research report); formalized from documents I already use in practice, not invented from a mood board. |

---

## 04 / Delivery Methodology

**AI role (Claude Design + Claude Code):**
- Extracted tokens and component patterns from real source documents (BRD template, strategy memo, research report, presentation deck, learning-notes system).
- Built the rendered token-preview cards and all 5 applied UI kits (resume, document system, dashboard, portfolio, social carousel).
- Generated the adherence lint config and the portable Claude Code Skill (`SKILL.md`).

**My role (Abhishek Kininge):**
- Defined the brand premise and the five governing principles, sourced from my own Artefact Standards spec sheet.
- Supplied every source document the system was extracted from.
- Reviewed every token, component, and substitution (e.g. catching the IBM Plex Mono → Serif swap) against the original spec.
- Directed scope: what's in V4, what's flagged open, what's next.

---

## 05 / Design Direction & Process

> The UI should feel like a Bloomberg terminal typeset by an academic press — precise, calm, instrumented.

**Five governing principles**, from an "Artefact Standards" spec sheet I'd already written before any of this was digitized:

1. Structured Diagnosis — lead with thinking, not conclusions.
2. Show Thinking — frameworks, not paragraphs.
3. One Insight Per Block — clarity over quantity.
4. Metadata Always Visible — context builds credibility.
5. Consistency in Elements — repetition builds recognition.

**Why narrow:** one signal colour (orange) · one serif (Fraunces) · one sans (Geist) · one mono (JetBrains Mono) · warm paper canvas · 1px hairlines · 4px grid · 0px radius by default. Constraint, not limitation — when in doubt, remove.

**How it was built:**
- Real working documents (BRD template, strategy memo, research report, presentation deck, learning-notes system) run through Claude Design.
- Claude Design extracted a shared token/component language from what already existed in practice, cross-checked against the spec sheet.
- Packaged as a portable Claude Code Skill (`SKILL.md`), kept in sync via `/design-sync` — incremental, never a wholesale replace.
- An auto-generated adherence lint config (`_adherence.oxlintrc.json`) enforces the tokens in code.

---

## 06 / Technology Stack

| Category | Technology |
| --- | --- |
| Design tool | Claude Design (claude.ai/design) |
| Fonts | Fraunces, Geist, JetBrains Mono, IBM Plex Serif — variable TTFs, locally hosted |
| Styling | CSS custom properties (`colors_and_type.css`) |
| Component prototypes | React 18 + Babel Standalone (browser-run JSX, no build step) |
| Icons | Lucide — outline, 1.5px stroke |
| Governance | oxlint adherence config (`_adherence.oxlintrc.json`) — blocks raw hex/px values and unauthorized fonts |
| Sync workflow | Claude Code Skill (`SKILL.md`) + `/design-sync` |

---

## 07 / Repository Structure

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

---

## 08 / Design Tokens

Full reference: [`docs/design-tokens.md`](docs/design-tokens.md) · Full visual set: [`docs/gallery.md`](docs/gallery.md)

**Color** — one neutral canvas, one signal:

![Paper canvas](assets/color-swatches/colors-paper.png)
![Signal orange](assets/color-swatches/colors-signal.png)

**Type** — three families, no more:

![Type families](assets/type-specimens/type-families.png)

**Spacing** — 4px base unit:

![Spacing scale](assets/type-specimens/spacing-scale.png)

---

## 09 / Applications

**Resume / CV** — single-page, print-ready, ATS-compliant:

![Resume UI kit](examples/resume-ui-kit.png)

**BRD / strategy memo** — the "Universal Document" template, applied to a Business Requirements Document:

![BRD UI kit](examples/brd-ui-kit.png)

Also runs my [portfolio site](https://abhishekak.site) and a broader UI-kit family (BI dashboard, slide deck, social carousel) — see [`docs/gallery.md`](docs/gallery.md) for all of them. All content shown above is fictional placeholder data from the design system's own reference kits, not real client or employer material.

---

## 10 / Issues & Solutions

| Problem | Status / Solution |
| --- | --- |
| Live portfolio site shipped a dark-canvas theme, never reconciled with the V4 paper-canvas spec documented here. | Open — flagged rather than ignored; next revision either matches the site to paper-canvas or documents dark as an intentional variant. |
| Spec sheet named IBM Plex Mono for metadata type; IBM Plex Serif shipped instead. | `DESIGN.md` now documents the substitution explicitly. |
| Icon library (Lucide) was a best-guess substitution — no source doc specified one. | Flagged for confirmation rather than silently assumed. |
| Versioning was informal — "V4" externally, `alpha` in the file's own frontmatter. | Learning: adopt one consistent version identifier from the start. |
| System currently lives as CSS + HTML/JSX exports, no visual editing surface. | Next phase: mirror into a Figma file/project for easier collaboration and review. |

---

## 11 / Author

**Abhishek Anil Kininge** — Business Analyst & Business Intelligence Analyst

- **Website:** [abhishekak.site](https://abhishekak.site)
- **GitHub:** [github.com/Starquake82](https://github.com/Starquake82)
- **LinkedIn:** [linkedin.com/in/abhishekkininge](https://www.linkedin.com/in/abhishekkininge)

*Structured Diagnosis for Business, Systems &amp; AI.*
