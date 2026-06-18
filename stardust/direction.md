---
_provenance:
  writtenBy: stardust:uplift
  writtenAt: 2026-06-18T16:45:00.000Z
  againstInput: https://gss.norc.org/
  readArtifacts:
    - stardust/current/_brand-extraction.json
    - stardust/current/brand-review.html
    - stardust/uplift-improvements.md
    - stardust/uplift-questions.md
  mode: brand-faithful (Mode A — signal-strong)
  status: active
---

# Stardust Direction — gss.norc.org

## Signal classification

`signal-strong` — 7 distinct palette colors after clustering, named heading and body families (Open Sans/Roboto) present. Brand-faithful Mode A active. Palette and typography pinned to captured surface.

## Density

`balanced` (64px section padding, desktop) — brand register with researcher primary audience. Airy would lose the information density the audience expects; packed would undo the improvements.

## IA fidelity

`reimagined` — the five improvement items require structural IA changes (hero replacement, sidebar de-cluttering, hierarchy introduction). Section sequence is informed by the current IA but not bound to it.

## Divergence (brand-faithful Mode A)

```
decade           ✓ rolled    → 2025-now (contemporary institutional)
craft            ✓ rolled    → data-publication (charts, numbered sequences, monospace accents)
register         ✓ rolled    → research-journal adjacent (not editorial-magazine; formal but designed)
ground-family    inherited   → warm-off-white (#f2f0ee) brand-native
font deck        inherited   → Open Sans (heading + body)
palette          inherited   → captured 7-color GSS set
```

---

## Variant A — Faithful + improvements

**Role**: risk-averse green-light. "Yes, that's us — with the obvious fixes applied."
**Composition**: same IA priorities as captured, improvements applied structurally.
**Motion**: static (no cinematic layer).
**Palette**: Mode A — all values from captured brand surface.
**Typography**: Open Sans throughout; introduce a proper H1 (48px+) and H2 (32px) hierarchy.

**Improvements applied** (from uplift-improvements.md):

1. **Replace carousel** with a single full-width hero panel — fieldwork photography at proper scale, a strong H1 heading as a DOM element (not embedded in an image), and one clear primary CTA. The 50th Anniversary context surfaced as a data-stat callout, not a panel background.
2. **Collapse sidebar widget dump** into a two-section: (a) a prioritized "Researcher Hub" strip (Data, Explorer, Documentation, Questionnaires — the 4 highest-value links) above the fold, and (b) secondary content (Announcements, News) below in a 2-column grid. Eliminate the Quick Links 15-item list from the homepage; it belongs on an index page.
3. **Introduce H1/H2 hierarchy** in the DOM. Hero gets H1. Section headers get H2 at 32px/600. Sidebar widget labels remain H3 but are moved below the fold.
4. **Reduce orange density** — orange is accent-only: CTA fills and one primary highlight per section. Body headings, sidebar labels, and inline links revert to the captured text color (#333333) or the dark surface (#353435).
5. **Surface the 50 years narrative** — add a stat band: "50 years · N,000+ respondents · M questions tracked · Annual since 1972." The numbers do the authority signaling that the banner panel tried to do with color.

---

## Variant B — What if we amplified teal as the institutional ground?

**Role**: design-team motivator. The brand's underused complementary note made structural.
**What if**: "What if the research institute's calm, trustworthy teal (#74a391) became the primary surface — grounding institutional authority in a cool, considered palette — and orange returned to its correct role as a rare, high-signal accent?"
**Captured trait amplified**: Color-ladder re-weighting (candidate #6 from uplift-questions.md)
**Evidence**: `_brand-extraction.json#palette[secondary]` = `#74a391`, count: 5 vs orange at 16+ uses. The teal is present on the captured surface but massively underweighted.
**Composition**: A darker teal (#3d7a6a or the captured #74a391 deepened by 20%) grounds the hero and section alternating backgrounds. Section headers and primary CTAs use white text on teal. Orange is reserved exclusively for one CTA per above-the-fold region. The overall impression shifts from "warm-institution" to "serious-research" — closer to a scientific journal's palette than a marketing site.
**Motion**: static (no cinematic layer).
**A-vs-B differentiation**: teal ground (vs. warm off-white in A) + 2-column layout restructured around data cards (vs. traditional section flow in A) = ≥ 2 structural changes. ✓

---

## Variant C — What if motion was part of the brand's authority?

**Role**: visionary pitch. The brand's institutional presence made kinetic — photography as the identity's third dimension.
**What if**: "What if the GSS's 50 years of fieldwork photography arrived with the same deliberate presence as a photojournalism publication — the hero photo building in as you read, the research narrative unfolding as you scroll?"
**Cinematic register**: `arrival` (auto-picked from PRODUCT.md Brand Personality: civic-formal + institutional + brand register = arrival default)
**Register source**: auto-picked from PRODUCT.md Brand Personality
**Captured trait amplified**: Photography re-foregrounding (candidate #2 from uplift-questions.md)
**Evidence**: banner_5.jpg (1200×500, real fieldwork photography) displayed as carousel background strip — same image at editorial scale would read entirely differently.
**Composition**: identical IA to Variant A. The bet is motion, not layout restructuring.
  - Hero: banner_5.jpg as full-viewport photograph (object-fit: cover, viewport height 85vh). H1 enters with `enterUp` on load (90ms stagger across eyebrow → headline → body). Photo parallaxes upward as you scroll (translateY −35vh, easeOut3).
  - Post-hero block rises faster than hero, covering it ("rising plate" arrival gesture).
  - Per-section entrances: fade + translateY(40px) on scroll trigger with stagger.
  - Stat band (50 years, N respondents): each stat counts up on IO trigger (`[data-countup]`).
  - All motion neutralized under `prefers-reduced-motion: reduce`.
**Motion**: cinematic, `arrival` register.
**A-vs-C differentiation**: hero as full-viewport photography (vs. contained panel in A) + scroll-driven motion system (vs. static in A) = ≥ 2 structural changes. ✓
**B-vs-C differentiation**: B's ground color (teal) vs. C's ground (photography). B's composition bet (color restructuring) vs. C's motion bet (arrival kinetics). ≥ 2 changes. ✓

---

## Per-variant DESIGN file plan

| Field | A | B | C |
|---|---|---|---|
| Background | #f2f0ee (inherited) | #74a391 teal (re-weighted) | #f2f0ee (inherited) |
| Primary accent | #f3901d (accent-only) | #f3901d (accent-only, rare) | #f3901d (accent-only) |
| Hero treatment | single panel, photo constrained | teal-grounded, no hero photo | full-viewport photo, parallax |
| Typography | Open Sans, H1 added | Open Sans, H1 added | Open Sans, H1 added |
| Heading H1 | 52px, #353435 | 52px, #ffffff on teal | 52px, #ffffff over photo |
| Motion | none | none | arrival register |
| extensions.motion | absent | absent | register: "arrival" |
