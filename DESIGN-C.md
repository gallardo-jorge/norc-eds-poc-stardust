---
_provenance:
  writtenBy: stardust:direct (via stardust:uplift)
  writtenAt: 2026-06-18T16:46:00.000Z
  mode: Mode A (brand-faithful) — palette and typography pinned to captured surface
  variant: C
  variantRole: "What if motion was part of the brand's authority?"
  whatIfCandidate: "Photography re-foregrounding (candidate #2)"
  cinematicRegister: arrival
  registerSource: auto-picked (PRODUCT.md Brand Personality — civic-formal + institutional + brand register)
  capturedTraitAmplified: "fieldwork photography (banner_5.jpg, 1200×500) — currently a carousel background strip"
  againstInput: https://gss.norc.org/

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
  heroScrim: "rgba(53,52,53,0.68)"

typography:
  headingFont: "Open Sans"
  bodyFont: "Open Sans"
  h1: { size: "52px", weight: "700", lineHeight: "1.1", color: "#ffffff" }
  h2: { size: "32px", weight: "600", lineHeight: "1.25", color: "#353435" }
  h3: { size: "22px", weight: "500", lineHeight: "1.35", color: "#353435" }
  body: { size: "16px", weight: "400", lineHeight: "1.65", color: "#333333" }
  eyebrow: { size: "11px", weight: "700", letterSpacing: "0.12em", textTransform: "uppercase", color: "#f3901d" }

rounded: "4px"

spacing:
  sectionPadding:
    desktop: "64px"
    mobile: "40px"
  contentMaxWidth: "1200px"

components:
  hero:
    style: "full-viewport-photography"
    height: "85vh"
    minHeight: "600px"
    photo: "stardust/current/assets/media/banner_5.jpg"
    objectFit: "cover"
    overlayGradient: "linear-gradient(to right, rgba(53,52,53,0.72) 50%, rgba(53,52,53,0.2) 100%)"
    parallax: true
    parallelTranslate: "-35vh"
  button:
    background: "#f3901d"
    color: "#ffffff"
    borderRadius: "4px"
    padding: "12px 28px"
    fontWeight: "600"
    textTransform: "uppercase"
  card:
    background: "#ffffff"
    shadow: "0 1px 3px rgba(0,0,0,0.08)"
    borderRadius: "4px"
  nav:
    background: "rgba(53,52,53,0.95)"
    linkColor: "#ffffff"
    height: "56px"
  statBand:
    background: "#353435"
    color: "#ffffff"
    accentColor: "#f3901d"
---

# Design — Variant C (What if motion was part of the brand's authority?)

## Atmosphere

The same structural improvements as Variant A, but the hero becomes a full-viewport fieldwork photograph with a deliberate arrival choreography. The motion register is `arrival` — civic, institutional, brand-led. Photography is the protagonist: it builds into view, parallaxes on scroll, and the post-hero content rises to cover it. The experience reads like the opening of a serious documentary — authoritative, unhurried, purposeful.

## The motion bet

Variant C bets entirely on **motion**, not on layout restructuring. The IA is identical to Variant A. The bet: when the GSS's fieldwork photography arrives at full-viewport scale with the `arrival` choreography, it transforms the brand from "competent institutional website" to "living record of American social history." The photography is the argument for the institution's credibility.

## Color character

Identical to Variant A. The scrim (`rgba(53,52,53,0.68)`) on the hero photograph allows the H1 and CTA to read clearly against the photograph.

## Typography

Identical to Variant A. On the hero: H1 white on dark scrim, eyebrow ("General Social Survey · Since 1972") in orange caps above the H1.

## Motion choreography (arrival register)

- **Hero load sequence**: eyebrow → H1 → body → CTA reveals with `enterUp` keyframes, 90ms stagger. Duration: 700ms per element.
- **Hero parallax**: banner_5.jpg translates `−35vh` as scroll progresses from 0% to 80% viewport height. `easeOut3` easing. `[data-parallax]` attribute.
- **Scrim deepens** as hero exits: `--parallax-progress` drives gradient opacity from 0.68 to 0.85.
- **Rising plate**: the post-hero content block rises faster than the hero on scroll, covering it cleanly.
- **Section entrances**: each section fades in + `translateY(40px → 0)` on IO trigger, staggered 90ms across peer elements.
- **Stat countups**: each of the 4 stats in the stat band counts up from 0 → target on IO trigger. `[data-countup]` attribute.
- **Reduced motion**: all transforms removed, all countups disabled, all transitions set to `0ms` under `@media (prefers-reduced-motion: reduce)`.

## Spacing

Section padding: 64px desktop. Content max-width: 1200px.
