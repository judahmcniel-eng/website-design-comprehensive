# Layout and hero

Deeper module for the website-design-comprehensive skill. Source map: ../SOURCES.md.

## Phase 6: Layout

- Group with spacing, not boxes or lines. Related close, unrelated far. Spread the composition, not the decision: one headline, one line, one action, reading order obvious.
- Enlarge the main feature. The most important element is the biggest thing on screen. Size, color, and placement all point at the same element, not three competing ones.
- Design system tokens: one set of spacing, radii, colors, type sizes. Inner radius equals outer radius minus padding for nested cards. Align by eye, not pixels; optical alignment beats mathematical.
- Icons: one set, one stroke weight, one size.
- Character moves, one per symptom, only after clutter is cut (layout-lift):
  - Boring: oversized cutout subject overlapping the headline, scaled until it is the biggest thing on screen, crossing an edge of the headline for depth. Keep the headline short so overlap never buries words. The saved landing formula agrees: make the subject huge, extending beyond the page.
  - Flat: background as a scene tied to the content (weather gets sky, plant gets its environment), content layered in front. Contrast is mandatory: scrim, card, or darker area behind text. A random pretty picture is decoration, not a scene. Physical textures (paper, concrete, glass) beat solid colors and gradients when the brand allows.
  - Generic: styled crops (circle, arch, rounded blob), curved lettering for short display words, buttons styled in the same radius, color story, and weight. The three details must agree; one style carried through reads as designed.
- Four boring-design fixes from the saved set, same family: adjust layout, exaggerate scale, add details, use contrast for a focal point.
- Character moves are allowed only as a coherent system passing contrast, wrapping, and mobile checks. Curved type is never body text and never the only place critical information lives. Dense, task-first, text-heavy screens skip character moves; scanning speed wins.
- Do not stack a full-screen hero scene and a scene section directly under it without a contrast and rest break. Hero scene and section scene are the same move at different scales.

## Phase 7: Hero

Ten steps, subtraction first, mobile check last and decisive:

1. Remove the eyebrow label above the headline. If it carries real information, move it into the headline or subtext.
2. Declutter: one headline, one short line that says what it is, one action. Everything else goes or moves below the hero.
3. Change the typeface: distinctive headline face that fits the business, readable body, maximum two families.
4. Fix font sizes from the type scale; three sizes in active use, four max.
5. Full-screen imagery: full-bleed photo or video of the real product, place, or result. Real beats stock; full-screen stock beats boxed stock.
6. Spread out the layout: title, text, and button across the screen, not one centered stacked block. Try at least two arrangements, keep the one that reads fastest. Report the layout chosen, the second layout tried, and why it lost.
7. Keep the header simple: logo, short link set, at most one button.
8. Preloader only if a real wait exists, under a second of added delay or tracking real progress, never blocking first meaningful content on an SEO or landing page. Default for ordinary client sites: no preloader. Skip it and report the skip.
9. Reveal the text: headline, then subtext, then button, short stagger, one easing, one direction, short duration. With prefers-reduced-motion, show text at once.
10. Media switch only when multiple backgrounds each keep text readable; small quiet corner control, never competing with the action for the accent color. Drop a background before adding a heavier overlay.

Mobile pass at phone width decides whether the hero passes: headline does not wrap into a tall stack, subtext short, button easy to tap, image still reads as an image, action findable in a five-second screenshot. If the spread layout fails on mobile, stack cleanly on mobile only.

Step-inside hero (gaussian splat), a gated branch, default answer no:

- Use only when stepping inside is the selling point: venue, studio, shop, rental, portfolio. Never on task pages (booking, checkout, contact, directions), never with another wow moment, never asking camera permission on load.
- Capture the real space offline from many angles; choose a space with depth. Compress to .ksplat under 10 MB. Lazy-load the viewer; designed loading state; static fallback frame if not ready in a few seconds.
- Head tracking drives the camera a few degrees of orbit, roughly 5 to 10 percent of scene width. Smooth with lerp 0.05 to 0.1 per frame at 60fps, dead zone of a few pixels, clamped range. If the visitor notices the camera moving, it is too much; they should notice the room responding.
- Permission once, on a clear user gesture, plain-language reason, never re-ask after a no. Fallbacks always: mouse parallax or idle drift, static frame for no webcam or reduced motion, touch on mobile. Privacy line on the page: tracking runs locally, no video leaves the device.
- Copy: one big line, one small line, one link at most. The room does the selling. A splat will not save a dull room; the place has to be interesting first.
- A gaussian hero consumes the entire interaction budget for the page. For most client sites the correct output is a documented no with one line of why.
