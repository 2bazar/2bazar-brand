# `2bazar.az` Motion & Component Doctrine (`ad-engine/Primitives.swift`, synced with `v3.1.0` / `v2.4.0 LOCKED`)

> **Full Doctrine:** See `brand-kit/BRAND_AND_ADVERTISING_GUIDELINES.md` (`v3.1.0`), Sections 4, 6, 9, 10, 11, and 13, plus `brand-kit/guidelines_storyboards.png`.

## 0. TRUE SYMMETRIC CENTERING (`x = 540 px`), SINGLE-GAZE MOTION & TACTILE MATERIALITY (`v3.1.0`)
- **TRUE SYMMETRIC CANVAS CENTER (`v2.4.0`):** `canvasCenterX = 540.0` (`1080 / 2` invariant), `safeMarginLeft = 130.0`, `safeMarginRight = 130.0` (strictly equal), `maxContentWidth = 820.0` (`x: 130..950`), vertical safe bounds `Y: 280..1250 px`. **Ban asymmetric safe-box centering.** Every primary container centers strictly on `x = 540.0 +- 2.0 px` (`LayoutGuardrails.assertHorizontallyCentered`). Inner left/right chat bubbles remain asymmetric inside the centered card; the card itself centers at `540.0`.
- **SINGLE-GAZE MOTION LAW & ZERO DEAD HANDOFFS (`v3.1.0`):** The exact element currently spoken is the **only** element allowed to move AND must occupy the viewer's active gaze zone. **NEVER** animate a dot grid or secondary graphic in one zone while expecting viewers to read static hook text in another (if the hook is a question, the question itself fills the gaze zone and animates directly). Transition to the next eye anchor within `<= 120 ms` or cut immediately once a motion finishes.
- **TACTILE "CANDY" MATERIALITY (`v2.4.0`):** Zero harsh black drop shadows, muddy blurs, or neon glows. USE `drawTactileCard`, `drawAmbientShadow` (2-pass navy-tinted elevation), `drawTopRimHighlight` (`1 px` top specular catch-light), `squirclePath` + `nestedRadius` (`innerRadius = max(4, outerRadius - padding)`), `drawSurfaceGrain` (`1.2-2.0%` monochrome cotton/slate grain), and `tactilePressScale` (`0.96` compression + spring rebound) + `drawConfirmSheen` (`<= 5%` warm champagne-gold sweep on `Təsdiqləndi ✓`).
- **SHOW-ONLY-WHEN-SPOKEN LAW:** Elements, numbers, labels, buttons, rows, and secondary lines stay completely hidden (`opacity: 0`, NOT dimmed at `22%`) until the exact spoken word referencing them begins. Frame `0.000 s` active hook is the sole exception.
- **FOCAL ZOOM & POP-FORWARD EMPHASIS:** Pull viewer attention cleanly onto named elements via controlled editorial camera push-in (`1.06` to `1.12x`, damped spring, bounded inside safe zones) and tactile spring hops (`scale 0.92 -> 1.03 -> 1.0`, `y +16 -> -4 -> 0`).
- **TRUE `1.1x` TEMPO PIPELINE:** Pitch-preserved `ffmpeg -af "atempo=1.1"` on VO BEFORE timestamp extraction; keep acoustic music stem at natural `1.0x`; guarantee `>= 101` frames (`>= 1.683 s`) for `0..100` counters; hold `PermanentEndCard` `2.4` to `2.8 s` real wall-clock time.
- **BANNED SEPARATORS & PRICE LABELS:** Never render middle dot (`U+00B7`), bullet (`U+2022`), pipe character, em-dash (`U+2014`), en-dash (`U+2013`), or AI-sounding price labels (`AdPrimitives.assertNoMiddleDot` / `assertNoBannedPriceLabels`).

## 1. ONE FOCAL POINT LAW (Zero Forced Parallax Hacks)
- **Purposeful Motion Only:** Do NOT add continuous background parallax or micro-wiggle hacks just to satisfy `pixel_diff`. Stillness around the focal point creates trust.
- **Single Active Motion:** At any moment, EXACTLY ONE primary element moves or transitions; everything else stays calmly anchored.
- **ZERO Lingering Ghost Lines:** Previous sentences exit cleanly BEFORE or AS the new active line enters.
- **Vertical Optical Centering:** Center combined hero + visual mass around `Y: 660..760 px` inside `Y: 280..1250 px`.
- **Surface Transition Law:** **Ban linear RGB crossfades** between Warm Paper (`#F7F5F0`) and Calm Navy (`#0D182C`). Use ONLY `AdPrimitives.drawCurtainWipe` (`cubic-bezier(0.22, 1, 0.36, 1)`), beat hard cuts, or live match-cuts.

## 2. Standard Thin-Stroke UI Icons (`1.75` to `2 px` Vector, Zero Clipart)
- Approved minimal vector UI glyphs: `SearchIcon`, `CameraIcon`, `SendIcon`, `CheckIcon`.
- Banned clipart: cartoon doors, bags, clocks, zig-zags, hollow loading boxes, floating air brackets.

## 3. Approved Editorial Primitives (`ad-engine/Primitives.swift`)
1. **`DotMatrixCounter`:** Strictly consecutive `0..100` tabular integers in lockstep with a `10x10` dot matrix.
2. **`SplitDotMatrix`:** Explicit narration-driven focus (`.groupA`, `.groupB`, `.both`, `.neutral`).
3. **`TimelineRuler`:** Sleek `8 px` rounded hairline capsule track with calm `#97A3AF` bar compressing to `#0D182C` on Warm Paper, gold strictly on the `Qapın ✓` anchor dot.
4. **`HairlineDirectory`:** Flat `1 px` architectural hairline rows (`660` to `700 px` centered), zero rounded button borders, highlighting only the single active jumping row on problem beats; `#182235` `Var` + tiny `5 px` gold dot on Warm Paper.
5. **`SearchStateBar`:** Matte `#15243E` search bar with `SearchIcon` + real item query -> `Yoxdur` -> `0 nəticə`.
6. **`LiveChatApprovalCard` (`TwoSidedLiveChatCard`, Tactile Squircle `r=28`, ZERO green, ZERO middle dots, lowercase `2bazar.az` header):**
   - Tactile `#FCFBF8` Warm Paper continuous squircle card (`28 px` outer radius, `2-pass` navy ambient shadow, `1 px` top specular rim highlight, nested `innerRadius = outerRadius - padding`), minimal `#EFECE5` header with awning avatar, lowercase **`2bazar.az`**, and plain `Canlı` label beside a tiny `#F2C14E` dot.
   - **Step A:** Tap `Foto` -> 4-tile real-photo gallery drawer slides up -> `#0D182C` focus ring + `#F2C14E` corner check dot selects item tile.
   - **Step B:** Gallery closes -> thumbnail attaches in composer with `0.30 s` loading ring -> user taps `SendIcon` -> **RIGHT-aligned** `#15243E` customer bubble (`left margin >= 120 px`) with reference thumbnail + message + `✓✓`.
   - **Step C:** **LEFT-aligned** `#EFECE5` `2bazar.az` reply (`right margin >= 100 px`): `"Şəklini aldım. İndi baxıram."` -> center muted hairline pill `Axtarılır...` -> `6 dəq sonra` or `8 dəq sonra`.
   - **Step D:** Viewport scrolls smoothly upward as **LEFT-aligned** `2bazar.az` approval card (`~79%` inner width, clear right margin) slides in with real in-hand bazaar photo, clean item caption (`Paslanmayan termos (1L)`; if a real verified seller quote exists, show ONLY the plain number + `₼` with zero label, otherwise omit the price line completely), and side-by-side `İmtina` / `Təsdiqlə` buttons -> settles to `Təsdiqləndi` with a tiny `#F2C14E` check dot.
7. **`FlipCard`:** Tactile split-flap squircle tiles (`r=8`, `#15243E` dark / `#EFECE5` paper) with `2-pass` navy ambient shadow, `1 px` top specular rim light, and `1 px` center crease line.
8. **`BlurRevealRow`:** Pure-CPU `vImage` Gaussian blur for brief locked-row teasers; active beats show only the single active line cleanly.
9. **`PermanentEndCard`:** Calm `#0D182C` canvas, `#F2EFE9` awning (`46` to `52%` width), lowercase `2bazar.az` (`600`), and `"Vaxtını sevdiklərinlə keçir. / Qalanını biz düşünərik."` (`1.38` line height, `2.4` to `2.8 s` hold).
