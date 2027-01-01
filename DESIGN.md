---
version: "3.0.0"
tokensVersion: "2.3.1"
status: "LOCKED"
brand: "2bazar.az"
guidelines: "brand-kit/BRAND_AND_ADVERTISING_GUIDELINES.md"
colors:
  primarySurface: "#F7F5F0"
  secondarySurface: "#EFECE5"
  recessedSurface: "#E7E2D8"
  calmNavyCanvas: "#0D182C"
  calmNavySurface: "#15243E"
  calmNavyLine: "#243554"
  logoInkNavy: "#000F31"
  onLightPrimary: "#182235"
  onLightMuted: "#5C6575"
  onLightLine: "#DDD7CB"
  onDarkPrimary: "#F2EFE9"
  onDarkMuted: "#A3AEC0"
  silverHairline: "#97A3AF"
  goldSpark: "#F2C14E"
  goldChampagne: "#F7D98A"
typography:
  videoPrimary: "Onest"
  webParity: "Source Sans 3"
  allowedWeights: [400, 500, 600]
  bannedSentenceWeights: [700, 800, 900]
  tabularNumerals: true
  lineHeightSentence: [1.32, 1.38]
rounded:
  tile: 6
  chip: 10
  card: 16
  modalCard: 20
spacing:
  canvasWidth: 1080
  canvasHeight: 1920
  canvasCenterX: 540
  safeMarginLeft: 130
  safeMarginRight: 130
  maxContentWidth: 820
  verticalSafeMinY: 280
  verticalSafeMaxY: 1250
  stageToListMinGutter: 56
motion:
  springCalm: { dampingRatio: 0.82, frequency: 9.6 }
  springSnap: { dampingRatio: 0.74, frequency: 12.4 }
  curtainWipeBezier: [0.22, 1.0, 0.36, 1.0]
  curtainWipeDurationSec: 0.36
  voTempoMultiplier: 1.1
  musicStemTempoMultiplier: 1.0
components:
  - DotMatrixCounter
  - SplitDotMatrix
  - TimelineRuler
  - HairlineDirectory
  - SearchStateBar
  - LiveChatApprovalCard
  - FlipCard
  - BlurRevealRow
  - PermanentEndCard
---

# 2bazar.az Design & Creative System (v3.0.0 / Tokens v2.3.1 LOCKED)

> **Canonical Advertising Doctrine:** Pair this `DESIGN.md` with `brand-kit/BRAND_AND_ADVERTISING_GUIDELINES.md` (`v3.0.0`) and `brand-kit/tokens.json` (`v2.3.1 LOCKED`). These documents supersede older dark launch-countdown visuals and the retired `"Sizə gələn bazar"` placeholder tagline for all video and social advertising.

## Overview
`2bazar.az` is Baku's calm, trustworthy online bazaar and personal shopping service opening on `6 Fevral 2027` (`Açılış günü ilk sifarişə pulsuz çatdırılma`, starting with `Elektronika` and everyday non-grocery bazaar goods; not a supermarket, no fruit). The creative philosophy prioritizes visual-first human storytelling, real in-hand photo proof before purchase, emotional weekend relief, and zero ad-yell.

## Colors
Maintain a strict `60 / 30 / <= 5` surface balance across screens and vertical video timelines:
- **60% Warm Paper (primary lead):** `#F7F5F0` canvas, `#EFECE5` raised tiles, `#E7E2D8` recessed tracks. Primary ink `#182235` (14.61:1 AAA), muted `#5C6575` (5.39:1 AA), `1 px` hairline `#DDD7CB`.
- **30% Calm Navy Canvas:** `#0D182C` full-screen matte dark surface, `#15243E` elevated tile, `#243554` hairline. Soft warm ivory `#F2EFE9` text (15.45:1 AAA) and `#A3AEC0` muted copy (7.92:1 AAA). Reserve official `#000F31` strictly for logo ink and tiny accents.
- **<= 5% Sparing Gold:** `#F2C14E` and `#F7D98A` strictly for tiny focus dots (`5 px`), travel ticks, and confirmed checkmarks. Never render mustard (`#8A6518`) or pale gold text on Warm Paper. Zero red, green, orange, teal, or purple.

## Typography
Use **Onest** (`400` Regular, `500` Medium, `600` SemiBold max) for motion graphics and brand visuals; use **Source Sans 3** with SVG manat (`₼`) parity on web. Ban weights `700 / 800 / 900` on sentences. Enforce tabular lining numerals on counters and dates, and native Azerbaijani glyph support (`ə ı ö ü ğ ş ç İ I Ə Ö Ü Ğ Ş Ç ₼ ?`).

## Layout
Center every primary container strictly on true symmetric canvas center (`x = 540 px` on `1080x1920`) with equal `130 px` left and right margins (`maxContentWidth = 820 px`, `x: 130..950`) and vertical safe bounds `Y: 280..1250 px`. Ban asymmetric safe-box centering. Separate Stage and List zones by a mandatory `>= 56 px` gutter.

## Elevation and Depth
Flat matte architectural surfaces only. Establish hierarchy through tonal surface steps (`#F7F5F0` to `#EFECE5`, `#0D182C` to `#15243E`) and crisp `1 px` hairline dividers. Ban drop shadows, radial glow halos, and gradient blobs.

## Shapes & Icons
Clean editorial geometry: `6 px` radius on mechanical split-flap tiles, `10 px` on compact chips, `14` to `16 px` on photo frames and input bars, `20 px` on outer chat cards. Thin-stroke `1.75` to `2 px` UI icons (`SearchIcon`, `CameraIcon`, `SendIcon`, `CheckIcon`) are allowed; cartoon clipart and thick SaaS pill borders are banned.

## Motion & Attention Psychology
Follow the **Scroll-Stop Test**, **Visual-First Storytelling**, **One Focal Point Law**, **Hook-First Frame 0 Law**, and **Show-Only-When-Spoken Law**: elements stay hidden (`opacity: 0`) until spoken, and only one focal element moves at a time while surrounding layout stays calm. Deliver deliberate micro-shifts every `1.5` to `3.0 s` and intentional `0.35` to `0.45 s` silence pockets. Use damped springs (`springCalm`, `springSnap`), controlled focal zoom (`1.06` to `1.10x`), and `drawCurtainWipe` (`cubic-bezier(0.22, 1, 0.36, 1)`) for Paper and Navy transitions. Ban linear RGB crossfades between light and dark surfaces and ban forced background parallax hacks.

## Voice and Dual-Mode Strategy
Write natural spoken Baku Azerbaijani that passes the read-aloud test (`<= 2.2` to `2.7` words/sec). Support two modes:
- **`mode: "brand"`:** Launch, pinned, paid, or explicit ad format closing with `PermanentEndCard` and the permanent tagline: `Vaxtını sevdiklərinlə keçir. Qalanını biz düşünərik.`
- **`mode: "native"`:** Story-first organic Reels (`16` to `24 s`) with zero spoken brand pitch, a moment-first Frame 0 hook, quiet lowercase `2bazar.az` only inside the chat header, no billboard end card, and a single calm `PINNED_COMMENT` in `caption.txt`.

## Components
Reuse canonical primitives: `DotMatrixCounter`, `SplitDotMatrix`, `TimelineRuler`, `HairlineDirectory`, `SearchStateBar`, `LiveChatApprovalCard` (two-sided gallery, right customer bubble, left rep reply and approval card), `FlipCard`, `BlurRevealRow`, and `PermanentEndCard`.

## Do's and Don'ts
- **Do:** Lead with Warm Paper, enforce symmetric `x = 540 px` centering, reveal elements only when spoken, use real in-hand bazaar photos, respect traditional bazaar sellers, and use commercial-safe audio/voice only.
- **Don't:** Never use middle dot (`U+00B7`), bullet (`U+2022`), pipe character, em-dash (`U+2014`), or en-dash (`U+2013`) in rendered copy or captions. Never use glaring `#FFFFFF` text on dark navy, mustard text on Warm Paper, green UI elements, fake survey percentages, invented AZN prices, or corporate jargon.
