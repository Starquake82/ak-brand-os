# Design Tokens — AK Brand OS V4

Every value below is pulled directly from `colors_and_type.css` (the CSS custom-property source of truth) and cross-checked against `DESIGN.md`. Nothing here is a placeholder.

## Colors

### Paper (backgrounds)

| Token | Hex | Usage |
| --- | --- | --- |
| `--ak-paper` | `#F5F5F2` | Canonical canvas. Every document, slide, and screen starts here. Warmer than white, cooler than newsprint. |
| `--ak-paper-2` | `#FFFFFF` | Pure-white card surfaces, lifts a sub-block off the paper canvas. Never a page background. |
| `--ak-paper-3` | `#FAFAF8` | Table header band. The only other background tint in the system. |

### Ink (text + lines)

| Token | Hex | Usage |
| --- | --- | --- |
| `--ak-ink` | `#0A0A0A` | Primary text. The "SHEK" half of the lockup. |
| `--ak-ink-2` | `#2A2A2A` | Secondary body text, table cells. |
| `--ak-ink-3` | `#6B6B6B` | Metadata, axis labels, footers, muted labels. |
| `--ak-ink-4` | `#A0A09C` | Placeholders, disabled controls, pipe separators. |

### Hairlines

| Token | Hex | Usage |
| --- | --- | --- |
| `--ak-line` | `#E4E4E4` | The system's most-used element — every table border, card border, divider. Always 1px solid. |
| `--ak-line-2` | `#EAEAE6` | An even softer hairline variant. |
| `--ak-line-strong` | `#1A1A1A` | The 2px section-opener rule under an H2. Used only in `.ak-section-head`. |

### Signal (used sparingly, never decorative)

| Token | Hex | Usage |
| --- | --- | --- |
| `--ak-orange` | `#FF5A00` | **The one signal.** Eyebrows, doc-ID badges, the "ABHI" half of the lockup, a single chart bar. Occupies <8% of pixel area per composition. |
| `--ak-orange-ink` | `#C44400` | Hover / pressed state for any orange control. |
| `--ak-orange-wash` | `#FFE9DC` | Callout background, rendered as a solid — never alpha, used once per artefact max. |
| `--ak-red` | `#ED1C24` | Alternate lockup colour. Alert / special-edition states only — never a general accent. |

### Night (dark mode — rare, hero slides and presentation insets only)

| Token | Hex | Usage |
| --- | --- | --- |
| `--ak-night` | `#0E0E0E` | The only dark background. Flat, not charcoal, not off-black. |
| `--ak-night-2` | `#1A1A1A` | Elevated surfaces on dark. |
| `--ak-night-ink` | `#F5F5F2` | Body text on night. |
| `--ak-night-line` | `#2A2A2A` | Hairlines on night surfaces. |

**Colour rules:** never use gradients; never add a colour not listed above; rule of three — any composition uses paper, ink, and at most one tint of orange.

## Typography

Three families, no more — each with a distinct job:

| Family | Role | Fallback stack | License |
| --- | --- | --- | --- |
| **Fraunces** | Display, headlines, callouts | `IBM Plex Serif, Georgia, serif` | Open source (SIL OFL), variable font |
| **Geist** | Body, UI, tables | `Inter, system-ui, -apple-system, Helvetica Neue, Arial, sans-serif` | Open source (Vercel), variable font |
| **JetBrains Mono** | Metadata, labels, code | `ui-monospace, Menlo, Consolas, monospace` | Open source (SIL OFL), variable font |
| IBM Plex Serif *(alt display)* | Secondary document type when Fraunces unavailable | `Georgia, serif` | Open source (SIL OFL), static weight matrix |

### Scale

| Role | Family | Size | Weight | Line-height | Letter-spacing |
| --- | --- | --- | --- | --- | --- |
| Display | Fraunces | 96px | 400 | 1.08 | −0.02em |
| H1 | Fraunces | 56px | 400 | 1.10 | −0.015em |
| H2 | Fraunces | 32px | 500 | 1.18 | −0.01em |
| H3 / UI title | Geist | 20px | 600 | 1.30 | −0.005em |
| Body LG | Geist | 18px | 400 | 1.45 | 0 |
| Body | Geist | 16px | 400 | 1.45 | 0 |
| Body SM / table | Geist | 14px | 400 | 1.45 | 0 |
| Callout | Fraunces italic | 24px | 400 | 1.30 | 0 |
| Stat | Fraunces | 40px | 500 | 1.00 | −0.02em |
| Eyebrow | JetBrains Mono | 12px | 400 | — | +0.14em |
| Metadata / meta | JetBrains Mono | 12px | 300 | — | +0.04em |
| Code (inline) | JetBrains Mono | 14px | 400 | — | 0 |

Fraunces uses the optical-size (`opsz`) variable axis — `144` for display, `72` for H1/stat, `36` for H2 — instead of bold weights for contrast. Never `font-weight: 700+` on Fraunces.

## Spacing

4px base unit. All spacing tokens are multiples of it:

| Token | Value | Token | Value |
| --- | --- | --- | --- |
| `--ak-s-1` | 4px | `--ak-s-8` | 32px |
| `--ak-s-2` | 8px | `--ak-s-10` | 40px |
| `--ak-s-3` | 12px | `--ak-s-12` | 48px |
| `--ak-s-4` | 16px | `--ak-s-16` | 64px |
| `--ak-s-5` | 20px | `--ak-s-20` | 80px |
| `--ak-s-6` | 24px | `--ak-s-24` | 96px |

Page gutters: 64px print/desktop, 24px mobile web, 80px slides.

## Radii

| Token | Value | Usage |
| --- | --- | --- |
| `--ak-r-0` | 0px | Default — documents, cards, tables, slide insets, badges, buttons. |
| `--ak-r-1` | 2px | Form fields, interactive chips only. |
| `--ak-r-2` | 4px | Rare — small secondary badges. |
| `--ak-r-pill` | 999px | Status pills only ("Active", "Draft", "Approved"). |

## Shadows

Flat by default — one exception:

| Token | Value | Usage |
| --- | --- | --- |
| `--ak-shadow-0` | `none` | Used ~99% of the time. |
| `--ak-shadow-1` | `0 1px 0 var(--ak-line)` | Divider. |
| `--ak-shadow-card` | `0 1px 0 rgba(0,0,0,0.04), 0 8px 24px rgba(20,20,20,0.06)` | The **only** drop shadow in the system — reserved for a card floating over a full-bleed image. Never on slides, never on documents. |

No blur, no frosted glass, no inner shadows, no glows, ever.

## Motion

| Token | Value |
| --- | --- |
| `--ak-ease` | `cubic-bezier(0.2, 0.6, 0.2, 1)` — the single easing curve used everywhere |
| `--ak-dur-1` | 120ms — hover states |
| `--ak-dur-2` | 200ms — default transition speed |
| `--ak-dur-3` | 320ms — page-load content fade-up (the only entrance animation) |

No bounce, no overshoot, no spring. Allowed transition properties: colour, opacity, transform (translate only) — never `box-shadow`.

---

See [gallery.md](gallery.md) for every token and component rendered visually, or the repo [README](../README.md) for the curated highlights and how this system was built.
