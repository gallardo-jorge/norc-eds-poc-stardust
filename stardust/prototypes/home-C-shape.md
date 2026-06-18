# Page Shape Brief — home-C
# stardust:prototype · Variant C · Cinematic / arrival register
# Generated: 2026-06-18T16:48:00.000Z

## Design system
- DESIGN-C.md / DESIGN-C.json
- What-if bet: photography re-foregrounding
- Cinematic register: arrival

## Motion choreography
- Hero: banner_5.jpg at 85vh full-viewport, dark scrim, H1/body enters with enterUp stagger
- Parallax: hero photo translateY -35vh as scroll progresses
- Rising plate: post-hero content covers hero on scroll
- Section entrances: fade + translateY(40px) on IO trigger, staggered 90ms
- Stat countups: [data-countup] on IO trigger
- Reduced motion: all transforms 0ms, countups disabled

## Section sequence (same IA as A)
1. Nav — #353435 dark, semi-transparent until scroll
2. Hero — full-viewport photo (85vh), arrival motion
3. Stat strip — countup on IO, [data-countup]
4. Researcher Hub — same as A
5. About + announcement
6. Data Explorer
7. News grid
8. For Journalists
9. Footer
