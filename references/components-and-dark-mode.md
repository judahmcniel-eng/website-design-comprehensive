# Components and dark mode

Deeper module for the website-design-comprehensive skill. Dark mode rules also appear in typography-and-color.md because they are color-system rules. Source map: ../SOURCES.md.

## Phase 9: Components

Primary button standard, the most exact spec in the saved set:

- Size: 48px tall, 44px minimum, 24px side padding (16px to 24px range acceptable). A thumb needs a 44px target; a 40px button misses it.
- Label: 17px, weight 600, sentence case, verb plus object ("Book a visit", "Get a quote"). The label says what happens next.
- Contrast: label at least 4.5:1, edge at least 3:1 against the page. A 1px rim fixes a flat 1.6:1 edge; white label on a saturated fill can reach 14:1.
- Depth: light from above. 1px lit top edge (white 16%), recessed 1px track, shadow y 8 blur 24 falling down. A flat fill looks printed on; depth says push me. Keep depth subtle enough that it does not become a drop-shadow tell.
- Detail: radius equals height divided by 2 for a pill, or one consistent radius system site-wide. One 20px icon, 10px gap from the label. One icon is a hint before you read; two icons is clutter.
- Motion: feedback in 100ms, done in 300ms. Hover rim light 200ms ease-out, press sinks 1px in 120ms, submit goes spinner to check. Each state confirms what happened, then gets out of the way.
- One primary action per view, visually dominant, secondaries quiet. Sticky mobile call-to-action on service pages. Call to action above the fold and repeated after proof sections.

Other component rules:

- Loading states on every async action: skeleton, spinner, or disabled button. A blank pause reads as broken. No skeleton loaders is itself a vibe-coded tell.
- Forms: fewest fields that qualify the lead, labels visible, errors inline and specific, thank-you page after enquiry, response-time promise stated ("we reply within one business day" only if true).
- Cards: group with spacing first; boxes only when the box means something. Inner radius equals outer radius minus padding.
- FAQ accordion: plus-to-cross toggle, answers visible to search in the page content, schema matching the visible text.
- Ecommerce specifics: reviews on product pages, free-shipping progress bar in cart with the threshold just above average order value, one flagship offer built for margin and scale, audience-specific landing pages, post-purchase offers curated from data, and the six core email flows (welcome, browse abandonment, cart abandonment, checkout abandonment, win-back, post-purchase). Test changes on revenue per visitor, not conversion rate alone: a variant at 2.9% conversion and $2.31 revenue per visitor beats 3.1% at $1.84. Percentile ladders in sources are rhetoric, not statistics.

CSS effects, named and dosed:

- Rotating glow border: you cannot animate a gradient directly, so register an angle property with @property (syntax "<angle>", initial 0deg), spin it 0 to 360 degrees in keyframes, and feed it into a conic gradient behind the card. Variants: aurora sweep, comet single chasing beam, gold counter-spin, classic indigo-to-pink. Decorative; one per page at most, never on every card. Check browser support and provide a static border fallback.
- Shader gradients, liquid metal logo treatment, liquid glass surfaces, and 3D environments exist as libraries (ShaderGradient, Liquid Logo, Liquid Glass JS, React Three Fiber in the saved set). Liquid glass is also on the vibe-coded tells list; use it only when the brand direction names it, never as a default.
- SVG background generation (blobs, gradients, waves) and component libraries are sourcing options, not design decisions. Verify license before shipping copied components.
