---
_provenance:
  writtenBy: stardust:extract
  writtenAt: 2026-06-18T16:42:00.000Z
  againstInput: https://gss.norc.org/
  readArtifacts:
    - stardust/current/_brand-extraction.json
    - stardust/current/pages/home.json
  note: Descriptive — captures what the site looks like TODAY. Not the redesign target.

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
  secondaryFont: "Roboto"
  scale: "ad-hoc — only H3 (24px/500) consistently in DOM; H1/H2 absent or embedded in media"
  baseSize: "16px"

rounded: "4px"

spacing:
  sectionPadding:
    desktop: "24–40px (packed, data-dense)"
  contentMaxWidth: "1200px"

components:
  button:
    background: "#f3901d"
    color: "#ffffff"
    borderRadius: "4px"
    textTransform: uppercase
    style: flat-filled
  card:
    background: "#f2f0ee"
    shadow: none
    borderRadius: "0px"
  nav:
    background: "#353435"
    linkColor: "#ffffff"
    style: horizontal-plain
  hero:
    style: full-width-carousel
    overlayColor: "#f3901d"
---

# Design

## Atmosphere

Utilitarian and functional. The warm off-white background (#f2f0ee) gives a slightly aged-paper quality against the sharp GSS Orange (#f3901d). The palette creates a clear hierarchy: orange for calls to action and featured content, white/off-white for the content field, near-black for navigation. The overall impression is a well-organized institutional site that hasn't been significantly refreshed in a decade — competent but not distinctive.

## Color

- **#f2f0ee** — page background; warm, slightly parchment-toned. Conveys institutional heritage.
- **#f3901d** — GSS Orange; the dominant accent. Applied to: banner backgrounds, button fills, active-state text. Warm and energetic but applied too broadly.
- **#74a391** — Muted Teal; appears on select decorative elements. Underused — a strong complementary note that the current layout barely surfaces.
- **#333333** — Body text; reliable, neutral.
- **#353435** — Near-black; header/nav background.
- **#985100** — Burnt orange; link hover state. Coherent with the orange family.
- **#ffffff** — White; card and content area surfaces.

## Typography

**Primary: Open Sans** — used for all visible headings and body copy. Clean, neutral sans-serif. No display variant in use; the site doesn't lean into typographic hierarchy.

**Secondary: Roboto** — appears in utility/UI contexts.

The current scale is flat: only H3 at 24px/500 is consistently rendered in the DOM. There are no large display headings driving visual hierarchy on the page.

## Layout

Two-column layout: main content column left (~65%), sidebar widgets right (~35%). The carousel hero spans full width above. Navigation is a horizontal flat bar at top. Footer is a simple row with logos and links.

The layout is structurally sound but has a strong AEM/CMS-template feel — modular widgets stacked vertically, no spatial rhythm or designed flow between sections.

## Components

- **Hero carousel**: Full-width rotating banner (1200×500) with an orange "50th Anniversary" panel at top-left. Functional but dated — the light-box/carousel pattern reads as early 2010s.
- **Sidebar widgets**: H3-headed sections with link lists and short text blocks. Dense but well-organized.
- **Announcement cards**: Simple headline + body + CTA button blocks on the off-white background.
- **CTA buttons**: Flat orange fill, uppercase label, 4px radius. Direct and functional.
- **Nav bar**: Dark horizontal bar with white text. Standard institutional header.
