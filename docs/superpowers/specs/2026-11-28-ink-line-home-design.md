# one ink line: home page redesign

## why
The v2 home page has six unrelated effects (photo wall, orbit, 3D ring, hover list, hanging badges, pattern strip). Each one works on its own, but they don't add up to "inks & interfaces", so the page feels templated, not premium. The reference (hotsaucestudio.co) feels premium because its name runs through every section, not because it has more motion.

## the idea
A single coral ink stroke is the only thing that moves on its own. It starts in the hero and is drawn as you scroll down the page. Every section's motion is that same line doing a different job. Ink (the hand-drawn line) turns into interface (the finished work) whenever the line closes a shape.

## goals
- One visual thread from the preloader to the footer.
- Premium through restraint: paper and ink, big type, real project photography, one moving element.
- Copy that uses the name, in the brand voice (lowercase, founder-first, no banned words).
- Lead-gen order is kept: outcome first, work as evidence, CTA at the end.

## non-goals
- Other pages (work, services, studio, contact, case studies) are out of scope for this pass. They only pick up the shared cursor and the page-transition wipe.
- No new dependencies, and no new content or metrics. Copy only uses what's already in projects.json and index.html, reworded.

## anti-goals (fails even if it "works")
- Effects that don't come from the line (the 3D ring, the orbit and the photo wall drift are removed from home).
- A line that looks like a generic SVG squiggle. It needs a brush-pen feel: a variable-width look made by layering two strokes, with round caps.
- Motion that hides content: everything must be readable with reduced motion on, with the line fully drawn and static.

## approaches considered
1. **One SVG path over the whole page, drawn by scroll progress.** It's literally continuous, but it breaks whenever section heights change (resize, fonts, mobile), and it's hard to route around content.
2. **Chained segments (chosen).** Each section owns its own SVG segment, and segments meet at shared x positions on section edges, so the line reads as one stroke. GSAP DrawSVG (free in the installed GSAP 3.15) is scrubbed by ScrollTrigger per segment. It survives resize because each segment is recalculated from its own section's box.
3. **A canvas or WebGL brush simulation.** It's the richest ink look, but it's heavy, fights the brand's flat graphic rule, and is hard to make accessible.

## section by section (home)
| # | section | what the line does |
|---|---|---|
| 0 | preloader | A coral nib draws one horizontal stroke across a paper screen, then the screen splits along that stroke to reveal the hero. Max 1.4s, once per session. |
| 1 | hero (paper) | Headline "brands founders can sell with." The line writes the underline under *sell*, overshoots, and drops off the right edge as a thread downward. The photo wall is replaced by one large featured project image that the line traces before the image unclips (ink → interface). |
| 2 | selected work (paper → ink) | 4 featured projects as large editorial rows (outcome headline, founder, image). For each one, the line draws the image frame, then the photo fills it. Between rows the line loops once, like a pen moving to the next page. |
| 3 | what we do (ink) | The line becomes the vertical spine of the services list. The active row (closest to the viewport centre) gets a hand-drawn circle around its number, and the cursor preview image stays as it is now. |
| 4 | two founders (paper) | The sagging wire the ID cards hang from *is* the line, drawn in as you arrive. The existing badge physics is kept. |
| 5 | proof (ink) | Logo marquee stays. Review quotes get the line as a hand-drawn quote mark and underline. |
| 6 | cta / footer (coral plate) | The line writes the closing headline's underline and ends in the "start a project" button. On hover, the button fills with ink from the entry point. |

Shared pieces:
- **Cursor:** a small nib dot. Over links it leaves a short ink trail that fades. Desktop only.
- **Page transitions:** a coral stroke wipes across, the same stroke as the preloader.
- **The full archive of all 31 projects** stays on /work. Home links to it from the end of section 2 ("all 31 brands →").

## copy direction (examples, final wording at build time)
- section 2 label: "inked, then shipped"
- section 3: "what we put ink to"
- footer: "let's put your brand in ink." Kept as written: "let's grow yours."

## constraints
- Brand: coral #F25B54, ink #0B0B0B, paper #F5F1EC, Space Grotesk, JetBrains Mono labels, lowercase headlines, logo files only.
- Stack: Vite, vanilla JS, GSAP + ScrollTrigger + DrawSVG, Lenis. Three.js is no longer loaded on home.
- Animate only transform, opacity, clip-path and stroke-dashoffset.
- Reduced motion: line static and fully drawn, no preloader, images visible.
- Mobile (<768px): the line runs as a single left-margin thread with simpler loops. No frame tracing on images; they unclip instead.

## left to the builder
Exact path shapes per section, timing curves, the copy wording within the direction above, and which 4 projects lead (default: the 4 featured projects that have results data: vanya-luxe, piq, terra-cork, the-saucy-heat).
