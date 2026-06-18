---
_provenance:
  writtenBy: stardust:direct (via stardust:uplift)
  writtenAt: 2026-06-18T16:46:00.000Z
  mode: Mode A (brand-faithful) — shared base spec

colors:
  background: "#f2f0ee"
  surface: "#ffffff"
  primary: "#f3901d"
  secondary: "#74a391"
  text: "#333333"
  textInverted: "#ffffff"
  surfaceDark: "#353435"
  linkHover: "#985100"
  muted: "#868797"

typography:
  headingFont: "Open Sans"
  bodyFont: "Open Sans"
  h1: { size: "52px", weight: "700", lineHeight: "1.1" }
  h2: { size: "32px", weight: "600", lineHeight: "1.25" }
  h3: { size: "22px", weight: "500", lineHeight: "1.35" }
  body: { size: "16px", weight: "400", lineHeight: "1.65" }

rounded: "4px"

spacing:
  sectionPadding:
    desktop: "64px"
    mobile: "40px"
  contentMaxWidth: "1200px"

components:
  button:
    background: "#f3901d"
    color: "#ffffff"
    borderRadius: "4px"
    textTransform: uppercase
  card:
    background: "#ffffff"
    shadow: "0 1px 3px rgba(0,0,0,0.08)"
    borderRadius: "4px"
  nav:
    background: "#353435"
    linkColor: "#ffffff"
---

# Design (shared base — Mode A, brand-faithful)

## Palette

Inherited from the captured GSS brand surface. Primary accent #f3901d (GSS Orange), used as accent-only in all variants. Warm off-white #f2f0ee as the base ground for variants A and C.

## Typography

Open Sans throughout. New hierarchy introduced: H1/52px, H2/32px, H3/22px — DOM elements, not embedded in images.

## Spacing

64px section padding (balanced tier). 1200px max-width.

## Per-variant divergence

See DESIGN-A, DESIGN-B, DESIGN-C for per-variant specifications. Variant C carries `extensions.motion.register = "arrival"`.
