# Interactions and motion

Deeper module for the website-design-comprehensive skill. Source map: ../SOURCES.md.

## Phase 8: Imagery and animation styles

- Real owned imagery first: own photos and footage over stock, unique media helps both visitors and search. Show the actual product, place, food, rooms, and people. Generated animation never depicts the client's actual work or premises; if a visitor could mistake it for the real thing, use the real thing.
- Imagery jobs: hero scene, oversized cutout subject, proof (before and after, team, shop floor), product detail, texture background. Every image earns its place or goes.
- Animation style is a named choice, not a default. The 20-style vocabulary in Phase 1 plus the reskin list (typographic brutalism, golden-age airline, Showa retro, camera interface, naive design, firecracker label, architectural duotone, tooled leather, technical x-ray, and a second set: lowbrow, renaissance revival, sumi-e, collage, thermal, slavic folk, 80s memphis, pastel southwestern, pulp cover) are direction names for briefing. Their original prompts were gated and are not in this skill.
- One still, many styles (social and decorative loops): one strong still locks composition as the first frame; the prompt supplies style, motion, and sound. Five-part prompt formula: (1) era plus medium plus texture, (2) one tiny story with beginning, turn, ending that fits 6 seconds, one action and one surprise, (3) camera mostly locked or slow push, (4) sound design named in the prompt, (5) clean final frame, held and readable. Judge the last frame first; if the ending is not clean, the clip will not cut or loop well. Reference format: 6 second clips, 1080x1440, 3:4 portrait. Subject off the frame edges so motion has somewhere to go.
- Motion asset pipelines from the saved set, as options to evaluate, not endorsements: text-to-video for hero clips, keyframe morph tools for infinitely looping backgrounds, character replacement and face-driven tools for presenter clips, talking-avatar tools for explainers, and a layered pipeline (shoot reference performance, character replace, polish pass, generate background separately, composite last). Tool names, free claims, and pricing in 2024 sources are stale; verify current status, licensing, watermarks, and commercial terms before use. Never use copyrighted characters in client work.
- Product image cleanup (object removal, background cleanup) is a legitimate production step; keep the product itself truthful.


## Phase 10: Interactions and motion

Budget: one or two premium interactions per page. Six on one page is a demo reel, not a website. Every interaction names the problem it solves in one sentence, or it is decoration and gets cut. Report interactions considered and rejected, one line each on why.

The six premium interactions, problem first:

1. Drag-to-explore product grid. Problem: grid feels like a catalog, visitors guard against being sold to. Fix: drag through products like handling objects. Not when visitors must scan and find fast; never the only way to browse a large catalog. Pair with a scan alternative or skip it. Source comments split on this one; no conversion data exists in the source.
2. Browse-mode toggle. Problem: some visitors wander, some scan and compare. Fix: toggle two modes on the same listing. Not when the catalog is small, or when the toggle becomes a decision before visitors see anything.
3. Designed loading screen. Problem: blank screen or generic spinner makes a short wait feel long. Fix: branded, short, designed. Not when the load is instant; a loading screen for a load that does not exist is pure delay.
4. Visible pre-loader counter. Problem: uncertainty makes waiting feel long. Fix: number counting up with real progress. Never fake progress; a counter that stalls at 99 is worse than no counter. Not for loads under a second.
5. Horizontal scroll. Problem: a story in a vertical list gets skimmed. Fix: move the story sideways; unfamiliarity slows attention. Narrative sections only, keep it short. Never lists, catalogs, or anything with a price and a buy button.
6. Light on/off toggle. Problem: a product photo cannot show the product in use. Fix: toggle showing it switched on, closing the imagination gap in one click. Not when the product has no on-state worth showing.

Named microinteraction vocabulary, request by name with trigger context: arrow relay (nav or call-to-action arrow handoff), letter roll (text link), square fill (primary button fill), tracing line (outlined button), lift and tilt (shop call to action), closing brackets (bracketed call to action), button-to-Sent morph (form confirmation), selection hop (size selector), plus-to-cross (FAQ toggle), pen underline (nav underline), cursor ring (custom cursor). No spring values were disclosed in the source; tune timings to the button motion standard above (feedback 100ms, done 300ms).

Named page-effect vocabulary, hero scale, one per page at most and only with a brand reason: silk page (cursor drags a fabric hero), flashlight mode (cursor lights a dark site), pour scroll (scroll fills the page like liquid), pond ripple (cursor ripples), photo trail (photos drop behind the cursor and fade), sunset scroll (scroll sets the sun), follow text (headline letters turn toward the cursor), book flip (scroll turns pages), liquid glass menu, glass shatter transition. The original prompts were gated; brief from the behavior descriptions. Every effect needs a reduced-motion and touch fallback, and the main task must work with the effect off.

Motion doctrine, reconciling all sources:

- Order is law: unslop first, systems second, character third, interactions last, final unslop pass after.
- Friction is a narrative device, not a navigation device. Drag and horizontal scroll never block checkout, contact, or booking.
- Keyboard and touch equivalents for every pointer interaction, or it does not ship.
- Prefers-reduced-motion: text at once, no parallax, no head tracking, static frames.
- Static, generic, no motion is the diagnosis trio for vibe-coded UI. The fix is easing and timing discipline plus real references, not more animation.
