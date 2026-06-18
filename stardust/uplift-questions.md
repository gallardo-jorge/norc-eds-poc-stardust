---
_provenance:
  writtenBy: stardust:uplift
  writtenAt: 2026-06-18T16:44:00.000Z
  againstInput: https://gss.norc.org/
  readArtifacts:
    - stardust/current/_brand-extraction.json
    - stardust/current/pages/home.json
    - stardust/current/brand-review.html
---

# "What if…" candidates — https://gss.norc.org/

Assessment of all eight catalog candidates against the captured GSS brand surface.

---

## 1 · Display-typography amplification

**What if we extended the captured display family from eyebrows into the page's structural voice?**

Triggering signal check: The captured surface uses Open Sans exclusively for all headings and body. Open Sans is a workhorse neutral sans-serif without a signature axis or display variant in the captured stack. There is no underused display family to promote.

**DISQUALIFIED** — The captured type family is generic neutral-sans (Open Sans, Roboto). No display register exists on the captured surface; amplifying Open Sans at display size would add scale but not distinctiveness.

---

## 2 · Photography re-foregrounding

**What if the GSS's fieldwork photography breathed at editorial scale — interviewers, respondents, real social moments as full-canvas images rather than background crops?**

Triggering signal: banner_4.jpg (1200×500), banner_5.jpg (1200×500), banner_6.jpg (1200×502) are high-quality fieldwork/people photography showing real survey fieldwork. They're currently rendered as background tiles in a rotating carousel at a height of ~500px — the format that most reduces their emotional impact (horizontal strip, text overlay, auto-rotate). The images have ample quality and subject matter for editorial-scale presentation (full-width bleed, portrait crop, foreground prominence).

Captured evidence: `stardust/current/assets/media/banner_5.jpg`, `banner_4.jpg`, `banner_6.jpg` — real fieldwork photography, NOT generic stock.

Variant role: best serves **variant C** (motion bet) — the `arrival` register's hero-photo-parallax move is exactly what photography re-foregrounding needs. The photography becomes the motion protagonist.

**QUALIFIED.** ✓

---

## 3 · Live-data promotion

**What if real-time data signals were elevated to hero priority?**

Triggering signal check: The GSS releases batched annual datasets. There are no real-time operational signals on the captured page — no wait times, no live counts, no refresh cadences. "2024 data now available" is an announcement, not a live operational state.

**DISQUALIFIED** — No live operational data detected on the captured surface. The GSS publishes annual cohorts; the `live-systems` register requires real-time state that doesn't exist here.

---

## 4 · Signature-gesture extension

**What if the captured signature gesture extended into a system beyond the hero?**

Triggering signal check: The GSS logo is a text wordmark (png). No captured SVG motif, no illustrated gesture, no typographic identity mark (monogram, stadium emblem, transport wordmark). The 50th Anniversary panel uses orange fill but this is a temporary event overlay, not a recurring identity gesture.

**DISQUALIFIED** — No captured signature gesture exists on this surface.

---

## 5 · Voice-register pivot

**What if the warm, participatory tone found in the survey-participant communications became the site's primary voice — "your voice matters" over "data is available in SAS/Stata/SPSS formats"?**

Triggering signal: The captured voice table shows a clear tonal split. Primary voice: technical/institutional ("these data, collected between April and December of 2024, include historically repeated measures"). Secondary voice: notably warm and participatory in the "Invited to Participate?" widget ("Has NORC contacted you... be sure to check out... your voice matters!"). The gap between these two tones is the widest captured tonal contrast.

Captured evidence: `_brand-extraction.json#voice.firstParagraph` (institutional/technical) vs. sidebar widget "Invited to Participate?" (warm, second-person, community-oriented).

Variant role: best serves **variant B** (composition/IA/voice bet) — a voice-register pivot changes section heads, CTA copy, and IA language without requiring motion. This is a writing-and-hierarchy bet, not a motion bet.

**QUALIFIED.** ✓ (reserve for B or C — stronger than color-reweight for B)

---

## 6 · Color-ladder re-weighting

**What if the underused teal (#74a391) became the primary surface color — a research-institute tone grounding the palette — relegating orange to accent-only?**

Triggering signal: The teal (#74a391, #868797) appears only 5–8 times as a background on the captured page, versus orange (#f3901d, #f89a2c) at 16+ uses. The teal reads as a complement — academic, calm, trustworthy — and is never used as a primary surface. The orange dilution problem (weakness #4 in uplift-improvements.md) is directly addressable by swapping the proportion: teal as the ground, orange as the accent-only signal.

Captured evidence: `_brand-extraction.json#palette[secondary]` = `#74a391`, count: 5 (deeply underused relative to its visual weight).

Variant role: best serves **variant B** (composition bet) — this is a pure palette-proportion change with IA and layout staying close to A. No motion required; the visual shift is in color massing.

**QUALIFIED.** ✓ (selected for B)

---

## 7 · Audience-routing reframe

**What if the homepage foregrounded the researcher path — data access, codebook, explorer — over the multi-audience widget dump?**

Triggering signal: The homepage serves 5+ distinct audience intents simultaneously: researchers (GET THE DATA, Documentation), journalists (GSS Media Room), survey participants (Invited to Participate), data explorers (Start Exploring), and general public (GSS in the News, 50th Anniversary). The resulting sidebar has 15+ links with no priority hierarchy. The primary audience (academic researchers) shares equal visual priority with "Quality of Working Life Reports."

Captured evidence: `pages/home.json#sections` — 9 distinct widget sections with 5 different CTA verbs and 3+ distinct audience targets above the fold.

Variant role: could serve B or C — IA change without motion is B-territory. However, this is superseded by the color-reweight bet for B.

**QUALIFIED** — not selected (audience routing is addressed as a direct improvement in variant A; color-reweight is a stronger B candidate).

---

## 8 · Motif vocabulary swap

**What if the sidebar-widget stack became an indexed editorial grid — numbered research pillars replacing anonymous link lists?**

Triggering signal: The dominant layout primitive is the sidebar widget (H3 label + short body + CTA, stacked vertically). An alternate primitive appears in the "GSS Data Explorer" section — a feature card with screenshot + copy + CTA — which reads at a different visual register than the widget stack. The captured Quick Links section has 15 unordered items; reframing these as a numbered research hierarchy (5 pillars: Data, Documentation, Tools, Media, About) would add IA clarity.

Captured evidence: `pages/home.json#sections[6]` (Quick Links, 15 items) vs. `sections[3]` (GSS Data Explorer, feature card) — two incompatible layout primitives on the same page.

Variant role: best serves B — layout/composition change without motion.

**QUALIFIED** — not selected (color-reweight is a more visually differentiated B candidate; audience-routing and motif-swap are partially addressed in A's improvements).

---

## Summary

| # | Candidate | Status | Variant role |
|---|---|---|---|
| 1 | Display-typography amplification | DISQUALIFIED (generic family) | — |
| 2 | Photography re-foregrounding | **QUALIFIED → selected for C** | C (arrival motion) |
| 3 | Live-data promotion | DISQUALIFIED (no live data) | — |
| 4 | Signature-gesture extension | DISQUALIFIED (no captured gesture) | — |
| 5 | Voice-register pivot | QUALIFIED (not selected) | addressed in A |
| 6 | Color-ladder re-weighting | **QUALIFIED → selected for B** | B (composition) |
| 7 | Audience-routing reframe | QUALIFIED (not selected) | addressed in A |
| 8 | Motif vocabulary swap | QUALIFIED (not selected) | addressed in A |
