# WoundSight brand identity

The single source of truth for WoundSight's visual identity. The marketing
site (this repo) and the product app (`Aethl/woundsight-app`) both derive
from these tokens.

## Story

**"Beyond the visible."** WoundSight sees what the eye can't — six
near-infrared wavelengths (660–970 nm) and structure hiding in unstructured
documentation. The mark is an iris built from six spectral blades (one per
band) around a clinical-teal aperture with a measurement tick.

## Color

| Token | Hex | Use |
|---|---|---|
| Paper | `#FAF7F2` | Light backgrounds |
| Paper-2 | `#F1ECE3` | Alternate bands |
| Ink | `#14161A` | Text, dark sections |
| Ink-2 | `#3D4149` | Secondary text |
| Teal 600 (primary) | `#0E6E63` | CTAs, links, brand accent |
| Teal 700 | `#0B574E` | Hover, headings on light |
| Teal 50 | `#EDF7F5` | Tints, chips |
| Ember | `#C33149` | Warnings-adjacent accent, sparingly |
| Spectrum gradient | `#E4572E → #D14140 → #C33149 → #A63565 → #8D3B72 → #4B3B8F` | Thin accents only: rules, the mark, the wavelength band |

Rules: the gradient is decoration, never text or large fills on light
backgrounds. Reds are never used near clinical imagery. Primary actions are
always teal.

## Type

- Display: **Fraunces** (weights 480/600), fallback Georgia/serif.
- Text/UI: **Inter**, fallback system-ui. The product app self-hosts Inter
  (`@fontsource-variable/inter`) because its CSP forbids third-party origins;
  the marketing site may load Google Fonts.

## Voice

Confident, clinical, plain. Lead with what the product does for the record,
not adjectives. **Regulatory discipline:** measurements are "documentation
aids, not intended for diagnosis"; the NIR device is always "investigational /
in development / not available for sale"; no healing-outcome or diagnostic
claims anywhere.
