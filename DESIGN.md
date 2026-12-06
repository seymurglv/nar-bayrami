---
name: Nar Bayramı
description: A painted Goychay street in low November sun where the fair is the interface.
colors:
  ink: "#3a1f17"
  ink-2: "#6b3f2c"
  cream: "#fbf1de"
  paper: "#f6e6c8"
  ruby: "#b3203a"
  ruby-deep: "#7a1426"
  ruby-hover: "#c22743"
  apricot-page: "#e9a877"
  sky-top: "#c97566"
  sky-mid: "#e3946f"
  sky-horizon: "#fbe6b8"
  hill-mauve: "#c7a3a8"
  road-ochre: "#d6a472"
  road-shadow: "#b97f55"
  banner-red: "#9e2433"
  saffron-trim: "#e4b04e"
  awning-rose: "#c8455a"
  awning-indigo: "#34466e"
  awning-sage: "#66804a"
  awning-saffron: "#d0902a"
  awning-cream: "#f6e3c6"
  wood: "#a77049"
  wood-dark: "#5a3420"
  pith: "#f1dcae"
  bottle: "#3a1a12"
  juice: "#c0102f"
typography:
  display:
    fontFamily: "Calistoga, serif"
    fontSize: "32px"
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: "-0.01em"
  headline:
    fontFamily: "Calistoga, serif"
    fontSize: "24px"
    fontWeight: 400
    lineHeight: 1.2
  title:
    fontFamily: "Calistoga, serif"
    fontSize: "22px"
    fontWeight: 400
  body:
    fontFamily: "Nunito, system-ui, sans-serif"
    fontSize: "15px"
    fontWeight: 600
    lineHeight: 1.4
  hint:
    fontFamily: "Nunito, system-ui, sans-serif"
    fontSize: "15px"
    fontWeight: 700
  label:
    fontFamily: "Nunito, system-ui, sans-serif"
    fontSize: "13px"
    fontWeight: 800
rounded:
  pill: "999px"
  sheet: "22px"
  bubble: "18px"
  card: "16px"
  button: "14px"
spacing:
  edge: "14px"
  gap-xs: "6px"
  gap-sm: "8px"
  gap-md: "10px"
  sheet-pad: "20px"
components:
  button-primary:
    backgroundColor: "{colors.ruby}"
    textColor: "{colors.cream}"
    typography: "{typography.label}"
    rounded: "{rounded.button}"
    padding: "0 18px"
    height: "48px"
  button-primary-hover:
    backgroundColor: "{colors.ruby-hover}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    rounded: "{rounded.button}"
    padding: "0 18px"
    height: "48px"
  round-button:
    backgroundColor: "{colors.cream}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    size: "44px"
  hint-pill:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.cream}"
    typography: "{typography.hint}"
    rounded: "{rounded.pill}"
    padding: "9px 18px"
  verb-chip-now:
    backgroundColor: "{colors.ruby}"
    textColor: "{colors.cream}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "5px 11px"
  sheet:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sheet}"
    padding: "20px 20px 18px"
  speech-bubble:
    backgroundColor: "{colors.cream}"
    textColor: "{colors.ink}"
    rounded: "{rounded.bubble}"
    padding: "10px 14px"
---

# Design System: Nar Bayramı

## Overview

**Creative North Star: "The Fair Is the Interface"**

A Goychay street in low November sun, painted in code on one 2D canvas: apricot-to-rose sky, mauve Caucasus foothills, golden poplars and pomegranate orchards, a dusty ochre road. Five stalls stand along it, each a hand-made object (scalloped striped awning, kilim backdrop, wooden table, crates, narşərab bottles, a grower behind the plate). Nothing is a screen or a menu; you squeeze, tear and pick at the fruit itself.

The HTML layer is a thin cream-and-ink HUD that sits on top of the painting and gets out of the way: a progress pill, a mute button, one hint line, a speech bubble, and bottom sheets only when there is something to read (verdict, vote, share). Everything else is said by the world, by motion and by sound.

The whole frame is warm. There is no cool neutral and no pure black or white anywhere; even shadows are brown-red (`rgba(58,31,23,…)`, `rgba(40,10,5,…)`).

**Key Characteristics:**
- Painterly, procedurally drawn world: radial "soft" blobs and seeded brush strokes, never flat vector fills.
- One sun at upper left; light comes from the left, shadows fall right.
- Ruby is the hero colour; it belongs to the fruit and to the one action that matters on a sheet.
- Every touch answers with a spring, a sound and (where supported) a vibration.
- Paper grain and a warm vignette over everything.

## Colors

A sunset palette of apricot, ochre and mauve, with ruby fruit as the only saturated note at full strength.

### Primary
- **Pomegranate Ruby** (#b3203a): primary buttons, the active verb chip, completed progress pips, the speech bubble's bold word. Hover lifts to **Ruby Hover** (#c22743).
- **Ruby Deep** (#7a1426): pip crowns and strokes, the needle crown, the focus-ring halo.

### Secondary (stall colours, canvas only)
- **Banner Red** (#9e2433): the "Göyçay Nar Bayramı" banner, sign lettering, the winner's rosette.
- **Saffron Trim** (#e4b04e): banner trim, bunting, rosette petals, earrings and scarves.
- **Awning stripes**: Rose (#c8455a), Indigo (#34466e), Sage (#66804a), Deep Red (#9e2433), Saffron (#d0902a), each alternating with Awning Cream (#f6e3c6 family). Each stall owns one stripe colour and a three-colour kilim; the bunting cycles all five.

### Neutral
- **Ink** (#3a1f17): all HUD text, the hint pill background (at 82% alpha), every shadow tint.
- **Ink 2** (#6b3f2c): secondary text (grower name, scale labels, sub-lines), empty pip strokes.
- **Cream** (#fbf1de): round buttons and progress pill (92% alpha), speech bubble, text on ruby and on ink.
- **Paper** (#f6e6c8): bottom sheets.
- **Apricot Page** (#e9a877): `html` background and `theme-color`, so the browser chrome matches the sky.

### The painted world
- Sky gradient top to horizon: #c97566 → #e3946f → #f2bd86 → #f8d9a4 → #fbe6b8, with a cream sun disc, additive god rays, five painted cloud banks (rose bodies, gold flat undersides, lit from the left) and a few drifting birds.
- Hills: far ridge #c7a3a8 → #e3c0a6 with faint snow; near ridge #b98a82 → #d9ab8a.
- Road: #e6bd8a → #d59f6b → #b77a4f → #9a6441 (darker toward the viewer), with wheel ruts along the street and a scrolling ground tile of fallen leaves, pebbles, straw, lost arils and curls of peel.
- Wood: #a77049 → #6b4029 gradients, dark wood #5a3420. Pith and membranes #f1dcae. Bottles #3a1a12.
- Juice drops cycle #c0102f, #d81e44, #a80c28, #e2405e; screen splats are juice on the lens, in the variety's aril colours (see Motion).
- Each variety has its own skin ramp (`hi / mid / base / deep`), optional `blush`, and aril ramp (`hi / base / deep`) in `STALLS`. They are deliberately far apart so a fruit is recognisable from its colour alone: coral rose (Gülöyşə), near-black wine (Şah nar), ochre with a brick blush (Bala Mürsəl), lacquered scarlet (Qırmızı qabıq), ivory with a pink blush (Şirin nar). Juice, drops and splats take the variety's aril ramp.

### Named Rules
**The Warm Shadow Rule.** Every shadow, overlay and dim is a brown-red tint (`rgba(58,31,23,a)`, `rgba(42,16,10,a)`, `rgba(30,8,5,a)`). Never grey, never black.

**The Ruby Belongs to the Fruit Rule.** Ruby marks the fruit, progress made, and the single primary action on a sheet. A sheet carries at most one ruby button.

## Typography

**Display Font:** Calistoga (self-hosted woff2, latin + latin-ext, `font-display: block`)
**Body Font:** Nunito variable 200–1000 (self-hosted woff2), fallback system-ui

**Character:** Calistoga is the hand-painted sign voice of the fair; Nunito is the friendly, rounded voice of the HUD. Both carry the full Azerbaijani set (ə, ğ, ı, ş, ç, ö, ü); boot waits for both before drawing so canvas text never falls back.

### Hierarchy
- **Display** (Calistoga 400, 32px, 1.05, -0.01em; 28px under 560px): sheet headings (variety name, "Which one wins?").
- **Headline** (Calistoga 400, 24px, 1.2): the share line.
- **Title** (Calistoga 400, 22px): the verdict word in ruby.
- **Canvas signs** (Calistoga 400): banner at 56% of banner height with each letter rotated along the sag; stall sign up to 31·S px in Banner Red, shrunk to fit.
- **Body** (Nunito 600, 15–16px, 1.4, max 60ch): facts on the verdict sheet.
- **Hint** (Nunito 700, 15px): the single instruction line.
- **Label** (Nunito 800, 13–14px, tabular numbers on the counter): verb chips, progress count, meter scale, buttons at 16px.

### Named Rules
**The Sign Voice Rule.** Calistoga is only for things a person at the fair would paint: the banner, stall signs, sheet headings, the verdict word, variety names, the bold word in a speech bubble. UI instructions stay in Nunito.

## Layout

Full-bleed canvas, `position: fixed; inset: 0`, with the HUD as a second fixed layer that only takes pointer events on its children. The HUD respects safe areas: every edge is `max(14px, env(safe-area-inset-*))`.

- **Fixed HUD slots:** progress pill top-left, round buttons (back, mute) top-right with a 10px gap, hint line bottom-centre (max `min(92vw, 560px)`), sheets bottom-centre.
- **World scale:** one unit `S = min(W·k/560, H·0.62/540, 1.3)` with k = 0.88 in portrait and 0.8 in landscape. Stall pitch is `580·S`. Every canvas measurement is in multiples of `S`.
- **Desktop (16:9):** horizon high, two to three stalls visible under the banner, a pomegranate tower at each end of the street.
- **Phone (portrait, `H > 1.15W`):** the ground line sits at 77% of the height; one stall fills the width under the banner.
- **Parallax:** hills 0.1, trees 0.32, banner 0.62, stalls 1. The camera snaps to a stall after each drag, flick or wheel.
- **Sheets:** `min(94vw, 460px)` (vote: `min(96vw, 720px)`), 20px padding, rows of buttons with 10px gaps. The vote grid is five columns; under 560px it is a six-column grid where every card spans two, so the last two sit centred at full width (columns 2–3 and 4–5).
- **Close-up:** the fruit centres at 46% of the height; the grower moves into a cream-rimmed medallion top-left (radius 50px, 34px under 600px) with the bubble beside it. For the spoon, a copper bowl sits low in the middle above the hint (rim width 60% of the screen on phones, at most 54% of the height on wide screens), the half being emptied hangs over it, and the waiting half lies on a small plate: top-left under the medallion on phones, beside the bowl on wide screens. For the taste the full bowl rises to 30–34% of the height at 80% size, the two empty halves on either side, so the sheet fits beneath.

## Elevation & Depth

Depth is painted, not stacked. The world uses a single light source (sun upper left) with soft brown-red cast shadows to the right and below: blurred ground shadows under stalls, ellipse shadows under fruit, `shadowBlur` on awnings, signs and table runners. During a close-up the fair behind is blurred (5px at quarter resolution) and sunk into a radial warm dark (`rgba(58,22,14,.28)` at the fruit to `rgba(26,8,6,.78)` at the edges), with 26 drifting fairy-light bokeh discs, a warm glow behind the fruit and a light pool under it. A walnut table (planks, grain, knots, lit plank lips) rises into frame under the subject, its edge on a spring that follows the fruit, then the bowl; bokeh stays above it. The light pool and warm air follow the point of focus (the fruit's contact, then the bowl). Every object on the table sits in a two-layer soft shadow: a broad warm falloff down-right and a tight dark contact.

The HUD has two shadow levels, both warm:
- **Float** (`0 10px 30px -8px rgba(58,31,23,.45), 0 2px 6px rgba(58,31,23,.25)`, `--shadow`): pills, round buttons, bubble.
- **Sheet** (`0 30px 60px -20px rgba(58,31,23,.6), 0 3px 10px rgba(58,31,23,.3)`): bottom sheets.
- **Primary lift** (`0 6px 14px -4px rgba(122,20,38,.6)`): ruby buttons only.

After the world and before the vignette (and again over the close-up, at 50% and 60%, so it shares the fair's light), a soft-light grade (gold from the sun side to mauve in the far corner) widens the value range. Over the whole frame, in order: warm radial vignette (`rgba(60,20,10,.42)` at the edges, plus a left-to-right sun wash), then juice splats, then flash, then a 220px noise tile in `overlay` blend at 18%.

## Shapes

Round and soft. HUD forms are pills (999px), circles (44px buttons) and generously rounded sheets (22px), bubble (18px), vote cards (16px) and buttons (14px). In the world, the fruit outline is a circle perturbed by three low sine harmonics with a six-sepal dried crown; arils take the variety's shape (round, faceted, chunky, plump or teardrop); awnings end in a scalloped edge; table runners end in a zigzag fringe; bunting is downward triangles on a sagging string. There are no sharp rectangles in the HUD and no hard strokes around world objects.

## Components

### Buttons
- **Shape:** 14px radius, min-height 48px, padding 0 18px, Nunito 800 16px, optional 18px stroke icon.
- **Primary:** Ruby on Cream text with the primary lift shadow; hover #c22743.
- **Ghost:** transparent, Ink text, inset 2px ring at `rgba(58,31,23,.3)`; hover ring becomes solid Ink.
- **Press:** `scale(.95)` with the spring curve. Every button plays `A.tick()`.
- **Focus:** 3px Cream outline, 3px offset, with a 6px Ruby Deep halo (`box-shadow: 0 0 0 6px`), visible on both the painting and the sheets.

### Round buttons (back, mute)
44px cream circles at 92% alpha with the float shadow and a 22px stroke icon in Ink. Hover `scale(1.08)`, press `scale(.92)`.

### Progress pill
Cream pill with five outline pomegranate pips (crown + body, Ink 2 strokes) and "n of 5 tasted". A tasted pip fills Ruby with a Ruby Deep crown and pops (`scale(1.45) rotate(-12deg)`, 0.5s spring). The pill slides up and fades during a close-up and the vote.

### Hint line and verb chips
One Ink pill (82% alpha) with Cream text, bottom centre. During a close-up a cream chip row above it shows Squeeze · Crack · Spoon · Taste; the current verb is a Ruby chip scaled 1.06, finished verbs gain a check and turn Ink.

### Speech bubble
Cream, 18px radius, Nunito 800 15px, max 240px, a rotated-square tail toward the grower. Appears with a 0.5s spring scale from 0.4 at the tail corner and a two-note pluck.

### Sheets (verdict, vote, share)
Paper background, 22px radius, slide up from below the fold on the spring curve (0.6s) and leave on `--out` (0.45s). The verdict sheet holds the sweet–sour meter: a 14px gradient track (#e7b347 → #e59a5a → #d4604f → #a5a43a) with a centre tick and a pomegranate needle driven by an underdamped spring that ticks as it crosses each tenth.

### Signature: the stall
Built once per layout into two cached sprites (back and front) so the grower sits between them: a woven kilim backdrop (rows of stepped göl medallions, hooked bands, side borders, weft texture, the awning's shade across the top), two bulbs on cords that throw warm pools on it, posts with a sun rim and rope lashing, two wooden posts, a scalloped awning in the stall's stripe colour over cream with fabric folds, a hem and a tassel under every scallop, a wooden sign (Calistoga variety name in Banner Red, grower name in Nunito), a table with a kilim runner and zigzag fringe, two crates with 5-4-3 fruit pyramids, two narşərab bottles, a copper bowl of loose arils, leaves tucked into the pyramids, a cream plate with an indigo ring for the featured fruit, a wicker basket on the ground with a cut half leaning on it, and a long blurred shadow falling toward the viewer. The table front is shaded because it faces away from the low sun. Live on top: two strings of fruit hung by the stem that sway, and bulb glows that brighten at dusk. String lights run along the bunting and glow brighter at dusk. All randomness is seeded (`mulberry`), so the stall is identical on every load.

### Signature: the fruit
No two varieties share a silhouette, skin or crown; `form` in `STALLS` sets width and height, lobing, lumps (`knob`), six soft corners (`facet`), crown size, tube length, sepal count and flare, dry sepals, gloss and a texture recipe:

| Variety | Body | Skin (`tex`) | Crown |
|---|---|---|---|
| Gülöyşə | round, a little squat | `rose`: cream-gold shoulder, rose streaks from crown to base, satin | short and neat |
| Şah nar | tall with six angular shoulders | `bloom`: dark wine, long streaks, lit ridges, dusty matte bloom | tall tube, eight flared sepals like a crown |
| Bala Mürsəl | lumpy, uneven | `russet`: ochre with one streaky brick blush, corky russet patches with fine cracks, leathery | dry brown sepals |
| Qırmızı qabıq | a perfect sphere | `lacquer`: clean scarlet, a crisp four-pane window reflection, a red rim reflection, dew beads of juice | small, five sepals |
| Şirin nar | big and wide | `velvet`: ivory skin, a soft pink blush, golden freckles, a broad sheen and a peach-fuzz rim | standard |

On top of the recipe, sprites are rendered per variety at a reference radius: a radial skin gradient from the upper-left highlight, ochre blush blobs, hundreds of small tone shifts for a leathery skin, fine scratches, one weathered scuff, pale lenticels, a multiplied core shadow, warm bounce light from below, a sun rim on the upper-left edge, a sheen, a faint window reflection and a hard white specular dot. The crown is a flared calyx tube with a dark throat of stamens between back and front sepals. The cut face has a bevelled skin edge, a pith ring, wobbly pith walls from an irregular core plus branches, and arils packed with a mask so they never sit on a wall; every part of it follows the variety (next section).

### Signature: the inside
The cut face is as distinct as the skin: `inner` in `STALLS` sets aril size (`ar`, a share of the radius), shape, packing distance (`pack`) and cap, chamber count, branches, wall width and colour, the pith ring ramp, the bed, seed visibility and size, translucency (`clear`), wetness (`wet`), sugar, a honey core, the bite sound and the eaten mark. All arils stay in the pink-to-garnet family. Rule: on a five-up sheet of cut halves at phone size, every half is recognisable at a glance and no two share more than one of colour, aril size, packing and wetness.

| Variety | Arils | Packing / wetness | Walls | Ring | Bite / eaten mark |
|---|---|---|---|---|---|
| Gülöyşə | medium, round, rose-pink, translucent, faint seed | tight, wet sheen and beads | thin cream, 6 chambers | thin, rosy | pop / pale membrane with a rose stain |
| Şah nar | small, faceted, opaque near-black garnet | tight mosaic, dry and glassy | thick butter-yellow web, 8–9 chambers | dark wine | tiny crisp crackle / dark pit |
| Bala Mürsəl | medium, chunky, irregular, pale coral, small visible seeds | loose over a dry fibrous membrane | soft cream, 5 chambers | widest, spongy white | soft low thup / membrane with a seed dent |
| Qırmızı qabıq | large, plump, glassy scarlet | medium, flooded: red juice and glossy pools in the gaps, beads run down over the rim | thin, half drowned, 6 chambers | thinnest | wet squelch and a squirt / juice pool |
| Şirin nar | large, long teardrops, pale blush, almost clear, gold sugar glints | loose, light sheen | thin cream, 6 chambers, honey core | pale ivory | bright plink and a sparkle / honey hollow |

Each aril is painted like the real thing: fine elongated juice cells inside, the seed showing softly through clear flesh, a shadow side, a bright rim on the lit edge, a crisp highlight and a couple of facet sparkles. About a third of the arils on the cut plane are sliced, showing the seed's cross-section (or plain flesh for Şah nar and Şirin nar) under a flat wet sheen. Each aril sprite is pre-rendered at eight rotations so the light always falls from the upper left and shadows fall down-right; whole arils are drawn bottom-up so their shadows land on their neighbours, and the membrane walls carry fine fibres. The halves are mirrored, so they are never clones. While the seam tears, the halves swing apart in a V and the gap shows the variety's real cut face, following the swung edges. Each torn edge is a pith band in the variety's ring colours: widest where it faces us, swelling and narrowing smoothly like torn sponge, lit at the shoulder and dark where it curves under, with uneven spongy patches, a few torn fibres and membrane threads that stretch across the gap and snap one by one. Vote cards show the whole fruit back-left with a cut half leaning in front-right.

### Signature: the grower
Drawn live in vector at design scale: coat, hands on the table, a head that breathes and sways, one of five looks (white kalağayı, papaq, flat cap, headscarf, braid). Moods (idle, happy, proud, laugh, cheer) change eyes, brows and mouth; each mood change kicks a bob spring.

The still parts are painted once per layout into two sprites (`renderGrower`): the coat with brushed texture, a light-to-shadow gradient, fold strokes, a sun rim on the left and a patterned collar per look (kalağayı ends with buta, a silk scarf, a shirt with lapels and buttons, an embroidered blouse); the head with a shaped jaw, warm form shadow, blush, nose shading, age lines for the elders, ears, earrings, and textured headwear (buta-printed silk, herringbone cap with a brim shadow, astrakhan curls on the papaq, hair strands on the braid). Eyes with catchlights, hair-stroke brows, lips, teeth when laughing and a combed moustache stay live. In the fair each grower casts a soft shadow down-right onto the kilim.

## Motion, juice and sound

These are the system's rules, all in the shipped code.

- **Springs:** a semi-implicit spring (`k`, `d`) sub-stepped at 4ms drives the camera (90/19), fruit position (120/18), squash and stretch (420/11), crack gap (320/15), half flip (170/12), half separation (140/11), grower bob (220/10), needle (90/6) and the sour pucker (260/9). CSS uses `--spring: cubic-bezier(.34,1.56,.64,1)` for arrivals and `--out: cubic-bezier(.16,1,.3,1)` for exits.
- **Squeeze:** hold to build pressure (×1.5/s); the fruit squashes up to 1.27 × 0.77, less the thicker the skin (Bala Mürsəl barely gives, Qırmızı qabıq squashes most), and jitters above 80%; creaks speed up with pressure; release springs it back with a squelch. The juicy variety leaks drops and squirts above 55%.
- **Crack (the money shot):** dragging opens a seeded torn seam (smooth low-frequency noise, not a zigzag) whose gap and creak rate follow the pull; a thick skin needs a longer pull. At full pull: hitstop 0.09s (time runs at 4%), screen shake (trauma 0.75, squared, up to 22px and 0.025rad), a warm flash at 0.55, a layered crack sound, vibration `[40,30,80]`, 70+ juice drops and two or more screen splats, then the halves flip open.
- **Each variety's own effect:** the crack, the spoonful and the taste carry one signature: Gülöyşə throws rose petals that flutter down (a petal shower on taste); Şah nar fires lime zigzag "zings" (with the sour pucker on taste); Bala Mürsəl knocks off thick chunks of rind with full shake, and warm motes rise on taste; Qırmızı qabıq bursts into a juice storm and rains juice on taste; Şirin nar sprays twinkling gold sugar crystals and a sugar rain on taste. Each also has its own taste chord (maj7, diminished, a low sus4, an open major with a high third, major with a high 12th), knock pitch and crunch.
- **Crack aftermath:** for the variety's wet ones, juice runs down the rind from the tear in tapered, glossy runs that ride the swinging halves, fan out over the curve and catch the lamp on their lit edge; some stall halfway as a hanging bead. It pools on the table under the fruit (Qırmızı qabıq floods it, Gülöyşə and Şirin nar leave a little, Şah nar and Bala Mürsəl stay dry). The puddle has a new uneven edge each crack, with tongues where the juice ran further and a few stray drops; soaked wood darkens just past it, the far side mirrors the warm light, the near edge catches a bright meniscus, the fruit is faintly mirrored in it, and a lamp highlight shimmers on top. While juice still runs in, rings spread where the streaks land (not in reduced motion). The snap then hangs for 0.6s of real time at 30% speed while the camera leans in 10% on the fruit, and the halves stay open for about 1.2s so the cut face can be looked at.
- **Spoon (one mechanic, about 12s):** the left half flips cut side down over the bowl, tilted about 25° so the emptying face stays visible as a foreshortened ellipse; the right half waits face up on the plate, then the two trade places. A tap anywhere is a whack with a wooden spoon: the spoon snaps down onto the rind and springs back (with a faint smear), the half squashes, the bowl jiggles, light shake (+0.1) and a short buzz. Each whack knocks out about a twelfth of the half; taps faster than about three a second count as a run and knock out up to 1.84× more, with the knock pitch climbing. A patch of the face empties around one spot each time. Emptied arils leave sockets: juice-stained cups in the variety's colour (pale tan for Bala Mürsəl, honey for Şirin nar), a share of them with juice left in the bottom, a wet gloss, and here and there a shred of membrane; a few arils always cling on. There is no counter: the heap is the progress, and the hint "Tap to knock the arils out" shows only on the first stall.
- **The bowl:** a Lahıc-style engraved copper bowl. Arils fall, bounce, roll down the heap's slope and settle where the pile can hold them; at most 150 move at once (80 in reduced motion or on a struggling phone) and settled ones are painted into a cached heap, each shading the ones below in its own juice colour, over a dark body of the pile so gaps read as depth. The heap rises from the bottom to a dome above the rim. Juice drips from the rind into a glossy pool that rises with the fill and ripples where drops land. Each variety pours its own way: Gülöyşə an even pink rain; Şah nar a dry hiss of tiny dark arils like sand; Bala Mürsəl heavy chunks of three that thud and barely bounce; Qırmızı qabıq big bouncy arils that splash and flood the bowl red to the brim; Şirin nar long pale teardrops that slide and throw sugar sparkles.
- **Spoonful:** when the last aril settles the spoon digs in with a scrape, lifts a heaped spoonful and brings it right up to the camera, growing 3.6×; the bite is a close, juicy crunch in the variety's voice, with arils bursting toward the viewer, juice drops, splats, a warm flash and a short hitstop. Then the taste.
- **Grower lines:** a run of fast whacks gets one line per stall (Gülnarə nənə: "Like my mother taught me!"), the full bowl gets another.
- **Rare surprises (about 1 run in 6, no score):** a golden aril that lands on top of the heap and glints; a juice fountain from the crack; a heart where the pith walls meet; a perfect split along a straight seam, with a chime; the whole heart dropping out as one cluster on the last whack. The grower names each one.
- **Back at the stall:** the full bowl stands on the plate between the two empty halves.
- **Taste:** the needle swings on a loose spring. Sweet plays a major plucked chord and sprinkles glints; sour plays a diminished chord, a falling vibrato "pucker", a sour green flash and squeezes the whole frame (1 − 0.07, 1 + 0.05).
- **Splats** are juice on the lens. The main drop has a noisy edge and acts as a little lens: the scene behind it shows through flipped and shrunk, tinted with the variety's juice, darker at the thick rim and on the side facing the lamp, glowing low and right where it focuses the light, with a crisp highlight. A spray of small beads flies out mostly one way, and runs thin as they slide, ending in a bead. They are placed away from the fruit, the halves, the bowl and the medallion, grow in 0.09s, live 4.5s (cut to 1.3s on leaving), max 14. On a struggling phone the lens view is skipped.
- **Sound:** everything is synthesised with Web Audio through one compressor: tick (UI), swoosh (stroll), creak, squelch, splash, crack, thunk (failed pull), the spoon's ASMR set (a wooden knock on the rind, pitched by the skin, arils rustling loose, a hiss for Şah nar, a copper tink while the bowl is near empty and then per-variety landings: soft ticks, sand, thuds, wet plops or tinkles), a scrape, the spoonful crunch, bubble pluck, chords, needle tick, firework whoosh and boom, fanfare. Ambience is a three-band crowd murmur and a slow Karplus-Strong tune in a Shur-like mode with delay. Mute persists in `localStorage`.
- **Haptics:** `navigator.vibrate` on open (8), press (10), squelch (15), crack, every whack (10, a little longer in a run), the cluster landing, the spoonful, taste and fireworks.
- **Finale (the last frame of the loop):** after a pick, dusk falls over 2.6s, but only on the backdrop: sky, hills, banner and orchards take the cool violet multiply, the road takes a warm brick one, and the stalls only a light warm one. Warm `lighter` pools from the bulbs then light each kilim, table and the road in front, and the string lights glow, so the stalls become the brightest thing on screen as the sky darkens. Fireworks are ruby, rose and gold, with a big rose bloom, a red flicker on the street and a shower of the winning variety's arils. The share sheet waits 3.2s (4.8s on phones) so the winner cheers through the first bursts.
- **Reduced motion:** no hitstop, shake, flash, pucker, drifting motes, camera lean, spoon smear or idle bob; the crack slow-mo stays; particles are halved. CSS animations collapse and transitions shorten to 0.12s. Sound, haptics and the bowl are unchanged.
- **Performance:** if frames run past 22ms for 1.5s, the toy halves its particles and drops the close-up bokeh for the rest of the session.

## Do's and Don'ts

### Do:
- **Do** draw new world objects with the same means: seeded `mulberry` randomness, `soft()` radial blobs, `brush()` strokes, sizes in multiples of `S`, light from the upper left.
- **Do** keep every shadow and dim in the warm ink family (`rgba(58,31,23,a)` and darker brown-reds).
- **Do** answer every touch with motion, a synthesised sound and a vibration, and give reduced motion a calm path that keeps the sound.
- **Do** use Calistoga for painted words and Nunito for instructions, and keep Azerbaijani diacritics intact.
- **Do** give each new stall its own stripe colour and kilim drawn from the existing awning family.
- **Do** keep the HUD to its slots: progress top-left, round buttons top-right, one hint line bottom-centre, sheets only when there is something to read.

### Don't:
- **Don't** use flat vector fills, outlines or a "fruit ninja" look for fruit or props.
- **Don't** add menus, panels or a start screen; the visitor is in the fair from the first frame.
- **Don't** introduce cool greys, pure black or pure white surfaces.
- **Don't** put more than one ruby button on a sheet.
- **Don't** add timers, scores or fail states.
- **Don't** use emoji or text glyphs as icons; HUD icons are inline stroke SVGs.
