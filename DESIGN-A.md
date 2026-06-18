---
_provenance:
  writtenBy: stardust:direct (via stardust:uplift)
  writtenAt: 2026-06-18T16:46:00.000Z
  mode: Mode A (brand-faithful) — palette and typography pinned to captured brand surface
  againstInput: https://gss.norc.org/
  readArtifacts:
    - stardust/current/_brand-extraction.json
    - stardust/direction.md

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
  statStrip: "#353435"

typography:
  headingFont: "Open Sans"
  bodyFont: "Open Sans"
  h1: { size: "52px", weight: "700", lineHeight: "1.1", color: "#353435" }
  h2: { size: "32px", weight: "600", lineHeight: "1.25", color: "#353435" }
  h3: { size: "22px", weight: "500", lineHeight: "1.35", color: "#353435" }
  body: { size: "16px", weight: "400", lineHeight: "1.65", color: "#333333" }
  small: { size: "13px", weight: "400", lineHeight: "1.5", color: "#666666" }

rounded: "4px"

spacing:
  sectionPadding:
    desktop: "64px"
    mobile: "40px"
  contentMaxWidth: "1200px"
  columnGap: "40px"

components:
  button:
    background: "#f3901d"
    color: "#ffffff"
    borderRadius: "4px"
    padding: "12px 28px"
    fontWeight: "600"
    textTransform: "uppercase"
    letterSpacing: "0.04em"
    fontSize: "14px"
  buttonSecondary:
    background: "transparent"
    color: "#f3901d"
    border: "2px solid #f3901d"
    borderRadius: "4px"
  card:
    background: "#ffffff"
    shadow: "0 1px 3px rgba(0,0,0,0.08)"
    borderRadius: "4px"
    padding: "28px"
  statBand:
    background: "#353435"
    color: "#ffffff"
    accentColor: "#f3901d"
  nav:
    background: "#353435"
    linkColor: "#ffffff"
    height: "56px"
  hero:
    style: "single-panel-photo-constrained"
    photoHeight: "480px"
    overlayGradient: "linear-gradient(to right, rgba(53,52,53,0.72) 40%, transparent)"
  researcherHub:
    background: "#f2f0ee"
    style: "4-item horizontal strip"
---

# Design — Variant A (Faithful + Improvements)

## Atmosphere

Contemporary institutional redesign of gss.norc.org. The warm off-white ground (#f2f0ee) and GSS Orange accent (#f3901d) are inherited from the captured brand surface. The improvements target structural problems — carousel removal, hierarchy introduction, sidebar consolidation — without touching the palette or type stack. The result reads as a confident, well-organized research publication rather than a CMS template from 2012.

## Color character

- **#f2f0ee** — warm off-white ground; parchment-like, trustworthy, institutional. Unchanged from capture.
- **#f3901d** — GSS Orange, now accent-only (was applied to 8 surface types; reduced to 2: primary CTA fills and one highlight element per section). When orange appears, it signals action or importance — not decoration.
- **#74a391** — teal, surfaces in the stat band and as a subtle section-divider accent. Quietly distinctive.
- **#353435** — near-black for nav, footer, and the stat band. Grounds the design.
- **#333333** — body text. Reliable, neutral.

## Typography

**Open Sans** (inherited). New additions:
- **H1 at 52px/700** introduced as a DOM element in the hero — "The General Social Survey" as a typographic anchor, not embedded in an image. This single change establishes a hierarchy the captured site entirely lacked.
- **H2 at 32px/600** for primary section headings (intro, news, explorer).
- **H3 at 22px/500** retained for secondary widgets (moved below the fold).

## Layout

**Above the fold:**
1. Nav bar (dark, 56px)
2. Hero: single-panel with constrained fieldwork photography (480px height), H1 in DOM, primary CTA, stat callout (50 years · etc.)
3. Researcher Hub strip: 4 high-priority destinations (Data, Explorer, Documentation, Questionnaires) as clean icon+label tiles in a horizontal strip.

**Below the fold:**
4. Section: The General Social Survey — H2 + description paragraph + 2024 data announcement
5. Section: GSS Data Explorer feature — image + copy + CTA
6. 2-column grid: Announcements (left) + GSS in the News (right)
7. For Journalists panel
8. Footer

**Eliminated from homepage**: 15-item Quick Links list (moved to a /resources index), Invited to Participate widget (moved to a dedicated /survey-participants section).

## Spacing

Section padding: 64px desktop. Content max-width: 1200px. Column gap: 40px.
