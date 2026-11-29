# Task 02 – Landing page: “Why eSIMo is the best one-stop-shop communication app”

**Files**
- `site/index.html` + `site/styles.css`: the responsive page in plain HTML/CSS, with no framework. A small vanilla-JS block at the end of `index.html` adds micro-interactions, and the page works fully without it. Open `index.html` in a browser.
- `eSIMo-Landing-Page-Desktop-Mobile-Notes.pdf`: desktop and mobile views, page anatomy and breakpoints, annotated.
- `screens/`: screenshots at 1440 px (desktop), 820 px (tablet) and 390 px (mobile).

## Structure and conversion logic
1. **Hero:** the promise (“Everything your phone needs abroad. In one app.”), destination search as the primary CTA, and proof (1M+ travelers, 200+ destinations, from $3.90). A CSS-only phone mockup shows data, calls and the second number in one screen.
2. **“One app replaces…” strip:** the one-stop-shop idea in a single glance.
3. **Key benefits:** a bento grid covering eSIM data, calls, second number, 24/7 support and the eSIMoney club, each card with one concrete proof.
4. **Competitive comparison:** eSIMo is highlighted and its winning rows (calls, number) come first. Rows where all providers match are shown honestly. Summary row, then starting prices, with a source footnote.
5. **How it works:** 3 steps that lower the perceived effort.
6. **CTA:** the official App Store and Google Play badges (current artwork from Apple's and Google's badge guidelines) plus a web fallback.
7. **FAQ:** native `<details>` that answers the last objections.

## Motion & micro-interactions
The motion language is taken from esimo.io (inspected 29 Nov 2026), so the landing page feels like the same product:

| Element | Behaviour | Timing (as on esimo.io) |
|---|---|---|
| Section reveal | Fade in and rise 20 px on scroll, staggered about 60 ms | opacity 0.8 s ease, rise 0.9 s `cubic-bezier(.22,.61,.36,1)` |
| Hero headline | Words rise out of a mask one by one, then the “In one app.” highlight lands | 0.92 s, 55 ms stagger |
| Eyebrow | Live dot pulse; the feature line rotates (data → calls → number → cashback) | out 0.45 s / 0.62 s, every 2.6 s |
| Search | One-off blue sheen after the hero lands | 1.05 s, 1.1 s delay |
| Phone mockup | Lifts in, the data bar fills, status chips pop in and then drift | lift 15 px + scale 0.96 |
| Header | Turns into a floating frosted pill once the page scrolls | 0.52 s `cubic-bezier(.32,.72,0,1)` |
| “One app replaces” strip | Strike-throughs draw across, eSIMo lands last | 0.5 s per item |
| Cards and steps | Lift 5 px with a soft blue shadow on hover | 0.25 s |
| Comparison | eSIMo ticks pop row by row; rows highlight on hover | 70 ms per row |
| CTA | Clouds drift (as in the esimo.io footer), the mascot floats, the arrow nudges on hover | 9–11 s linear, alternate |
| FAQ | The answer slides in when opened | 0.5 s, 14 px |

Accessibility: hidden start states only apply when JS runs. `prefers-reduced-motion: reduce` disables every animation and transition and stops the rotating line, and screen readers get the full static eyebrow text.

## Breakpoints
| Width | Behaviour |
|---|---|
| > 1024 px | Two-column hero, 6-column bento, full table |
| ≤ 1024 px | Bento in 2 columns, strip stacks |
| ≤ 860 px | Nav hidden, hero stacks and centres, steps in one column, CTA centred |
| ≤ 560 px | Sticky bottom CTA, search stacks, phone mockup scaled down, bento in one column, table scrolls with a sticky first column |

## Comparison data sources (checked 26 Nov 2026)
- **eSIMo:** esimo.io, esimo.io/international-calls, esimo.io/faq. 24/7 support is taken from the brief.
- **Airalo:** airalo.com (200+ locations, unlimited, 24/7). Calls and number on some plans only: airalo.com/help (“How can I use calls and texts with my eSIM”). Airmoney loyalty: airalo.com/help (Airalo Loyalty Program). Price from $4.00 is the USD listing.
- **Holafly:** esim.holafly.com/plans (unlimited; monthly from €45.95). No outgoing calls, number for inbound SMS only: esim.holafly.com/faq (SMS abroad). HolaCoins: esim.holafly.com/esim-rewards-loyalty-program.
- **Saily:** support.saily.com (200+, Ultra unlimited, credits). Second US number with local calls as a paid add-on: support.saily.com article 27948598334620. From $3.99 on the UK page.

Prices and features change often. Check the table again before publishing.
