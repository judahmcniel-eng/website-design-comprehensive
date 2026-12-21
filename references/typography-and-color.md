# Typography and color

Deeper module for the website-design-comprehensive skill. Source map: ../SOURCES.md.

## Phase 4: Type scale

One ratio, one base size, every size derived. No one-off sizes anywhere.

- Base size is body text: 16px on the web, 18px for long reading. Never shrink the base to make the scale fit. Small text floor is 12px.
- Multiply up, divide down, round to whole pixels. Four to six steps is enough: small, body, subheading, heading, title.
- Ratio by feel and page type (two saved sources agree on the method; labels below merge both):
  - 1.125 major second: quiet, tight, refined. Dense editorial, dashboards, long articles.
  - 1.200 minor third: subtle, professional, editorial. Magazines, refined UI.
  - 1.250 major third (one source labels 1.25 perfect fifth, soft and calm): balanced. General websites, blogs, buttons, body, spacing.
  - 1.333 perfect fourth: clear, confident, friendly, balanced. Most websites; the safe default when unsure. H1 to H2 steps, posters.
  - 1.414 silver ratio: modern, geometric, minimal. UI grids, tech layouts.
  - 1.500 perfect fifth: bold, open. Marketing pages, hero-led layouts.
  - 1.618 golden ratio: dramatic, premium, natural elegance. Logos, luxury branding, hero sections, statement pages. Worked example at body 16px: small 10px by math but use the 12px floor, body 16px, subheading 26px, heading 42px, title 68px.
- Service and trade default is 1.333. Use 1.500 for hero-led marketing. Use 1.618 only when the page is a statement and the call to action still dominates at phone width. Drama never outranks the action.
- Hero discipline inside the system: a typical marketing page uses three sizes in active use, four max (headline, subtext, button, plus body), all drawn from the scale. If a line needs an off-scale size to fit, shorten the line.
- Mobile: cut the top steps, not the base. A 68px title can become 42px on a phone; 16px body stays 16px.
- Line height follows size: 1.0 to 1.1 for big display, 1.5 to 1.6 for body. Weight and size work together: lighter at large size, bolder at small. If two levels look alike after sizing, change weight before size.
- Font pairing by contrast: one loud display font, one quiet font, the same two every time. Contrast does the work, not taste. Named pairings from the saved set include Tempting + Switzer, Athelas + Vanguard, Inter + Times New Roman MT, Arial + Epic Pro, Shadow Light + Balboa, Archivo + Abril. Check licensing and web availability before recommending any of them; half were paid fonts in the source. Maximum two families in a hero. Mono only for code, data, and IDs, never body or headings. Tabular numbers in tables, prices, and stats.
- Wrap headlines at natural phrases; no orphaned single word on the last line.
- Report habit: state the ratio and why, the base size, the full scale in pixels, and the scale as CSS variables when code was edited.

## Phase 5: Color

Base pair plus exactly one surprise. This is the deep version of "add one accent color".

1. Audit colors in use and what each one does. Four or five colors that still look dull is a system problem; adding more colors is not the fix.
2. Pick two base colors that carry the design and look good alone, usually dark and light, or background and main. If the client brand color is fixed, it becomes one half of the base pair; build the other half around it. Never recolor a client's identity to satisfy the method.
3. Pick one surprise that contrasts on purpose: different hue family, different temperature, or far more saturated. A slightly different shade is not a surprise. One saved formula: rotate at least 120 degrees on the color wheel from the picked color. Example: primary #1E73E8 with accent #FFD633.
4. Give the surprise exactly one job:
   - Memory: base is correct and forgettable. Surprise on the biggest element, usually the headline or hero word, plus one or two small echoes. Example: Egyptian Blue #03203D and Stone Blue #639CC5, Scarlet Red #EB2F33 on the giant headline and button outline.
   - Cohesion: base feels flat, colors not talking. Surprise as a bridge touching both areas: script word overlapping an image, small graphic, underline. Example: Soft Sand #F0E5DB and Mocha Green #474329, one touch of Watermelon Pink #FC75B4.
   - Direction: nothing says where to click. Surprise reserved for the action only: call to action, links, focus states, nothing else. Example: Flamingo Pink #FAC7E1 and Plum Pink #A5467C, Electric Blue #004AFD on the button. Direction is the default job for service and trade sites.
5. Dose: roughly 5 to 10 percent of the screen. Never a background. Keep it on large text, buttons, and graphics, not body copy. Check contrast wherever it touches text.
6. If the brand color is already loud and saturated, it may already be the surprise. Then the job is discipline (one job, small dose), not a second loud color. Two surprises cancel into loud.
7. For trades, borrow meaning from the trade: safety yellow #FFD400 on black and white for construction (hi-vis), burnt orange #CC5500 with olive #556B2F and cream #F4EEDF for garden design, warm yellow #F6C343 with teal #0F5E63 for plumbing and heating (warmth against cool).
8. Three-color landing formula from the saved set: exactly three distinct colors, one neutral and one colored, one dark and one light for background and typography, plus the accent used sparingly on the subject, one highlighted word, or a button. Only three of that source's claimed eight steps were public; the rest was gated and is not reconstructed here.
9. Ready-to-test dark-plus-light pairings from the saved set (no usage or contrast guidance was stated; test before use): Deep Burgundy #5B0E14 with Golden Sand #F1E194; Soft Sage #ACC8A2 with Deep Olive #1A2517; Pumpkin #FD802E with Charcoal #233D4C; Cloudy Sky #CBDDE9 with Ocean Blue #2872A1; Lemon Chiffon #FEFACD with Ultra Violet #5F4A8B; Peach Ice #FFD2C2 with Aqua Mist #789A99.
10. A decision badge may wear the surprise color ("Free design visit" can change a decision). Filler badges still get deleted. Eyebrows above headlines still go; offer badges near the action are a different element.

Dark mode, when the design system includes it:

- Background dark enough to support a spectrum of foreground colors, light enough to support darker overlays. Example: #0f131a, hsl(215, 21%, 8%).
- Adapt vivid colors by bringing saturation down and shifting luminance up; vivid colors have low luminance contrast against dark backgrounds.
- Light shapes read thicker on dark. Expect optical weight gain and compensate in strokes and icon sizes.
- Photo backgrounds for light text: adjust exposure, offset (black point), and gamma (tonal curve) instead of a flat overlay that kills the photo's detail. No worked values were given in the source; tune per image and verify contrast.
- Implement with color-scheme: light dark plus light-dark() root variables (examples: #0070ac to #00a8ff, #6922ac to #a647ff), or prefers-color-scheme for isolated dark overlays and widgets.
- Text contrast floor everywhere: light gray on white is the most common AI default and the first fix. Label contrast at least 4.5:1; large text and edges at least 3:1.
