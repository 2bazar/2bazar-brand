# `2bazar.az` Brand Palette (`tokens.json` v2.4.0 LOCKED, synced with `v3.1.0`)

> **Full Doctrine:** See `brand-kit/BRAND_AND_ADVERTISING_GUIDELINES.md` (`v3.1.0`), Section 4.

**Visual Volume & Surface Balance (`60 / 30 / <= 5`):**
- **~60% Warm Paper (`#F7F5F0` default primary surface):** Open, calm, trustworthy daylight storytelling (`#EFECE5` raised, `#E7E2D8` recessed). Text on paper stays strictly crisp **`#182235`** (`onLightPrimary`) and **`#5C6575`** (`onLightMuted`).
- **~30% Calm Navy Canvas (`#0D182C`):** Lower-chroma matte dark surface for contrast beats, problem tension, and the closing lockup (`#15243E` elevated tile, `#243554` hairline). Official `#000F31` (`navyDeep`) is reserved strictly for the logo mark and tiny ink accents.
- **<= 5% Sparing Gold (`#F2C14E` / `#F7D98A`):** Strictly tiny active focus dots (`5 px`), `Qapın ✓` anchor dots, and confirmed checkmarks. **ZERO mustard/ochre text (`#8A6518`) and ZERO pale gold text on Warm Paper.**

**Hard Bans:**
- ZERO `#C81D25` red, ZERO green, ZERO orange/amber/teal/purple, ZERO `#8A6518` mustard text on Warm Paper.
- ZERO piercing `#FFFFFF` body/display text on dark navy; always use soft warm ivory **`#F2EFE9`**.
- ZERO linear RGB crossfade or alpha-blend transitions between Warm Paper (`#F7F5F0`) and Navy Canvas (`#0D182C`); use ONLY `drawCurtainWipe` (`cubic-bezier(0.22, 1, 0.36, 1)`) or a crisp hard cut on a spoken beat.
- ZERO harsh pure-black drop shadows, muddy blurs, or neon glow halos; USE restrained 2-pass navy-tinted ambient elevation, `1 px` top specular rim highlights, continuous nested squircle radii, and subtle `1.2-2.0%` monochrome cotton/slate grain.

## Locked Tokens & Verified WCAG 2.1 Contrast Ratios

| Token | Hex | Role | Paired Surface | WCAG Ratio | Pass |
|---|---|---|---|---:|---|
| `paperWarm` | `#F7F5F0` | Primary default editorial canvas (~60%) | Base | Base | Base |
| `paperRaised` | `#EFECE5` | Elevated light tile / split-flap card | Base | Base | Base |
| `paperRecessed` | `#E7E2D8` | Recessed track / subtle pill ground | Base | Base | Base |
| `onLightPrimary` | `#182235` | Primary ink on Warm Paper (`Var`, `~3 dəq`) | `#F7F5F0` | **14.61 : 1** | AAA |
| `onLightMuted` | `#5C6575` | Secondary copy & light-tile `01/02/03` labels | `#F7F5F0` | **5.39 : 1** | AA |
| `onLightLine` | `#DDD7CB` | `1 px` architectural hairline on Paper | `#F7F5F0` | Subtle UI | Hairline |
| `navyCanvas` | `#0D182C` | Calmed matte dark canvas (~30%) + compressed paper bar | `#F7F5F0` | **16.43 : 1** | AAA |
| `navySurface` | `#15243E` | Elevated split-flap / chat surface | Base | Base | Base |
| `navyLine` | `#243554` | `1 px` hairline divider on Navy Canvas | `#0D182C` | Subtle UI | Hairline |
| `navyDeep` | `#000F31` | Official logo mark / tiny ink accents ONLY | `#F7F5F0` | **17.32 : 1** | AAA |
| `onDarkPrimary` | `#F2EFE9` | Soft warm ivory text on Navy Canvas | `#0D182C` | **15.45 : 1** | AAA |
| `onDarkPrimary` | `#F2EFE9` | Soft warm ivory text on Navy Surface | `#15243E` | **13.52 : 1** | AAA |
| `onDarkMuted` | `#A3AEC0` | Secondary / muted copy on Navy Canvas | `#0D182C` | **7.92 : 1** | AAA |
| `onDarkMuted` | `#A3AEC0` | Secondary / muted copy on Navy Surface | `#15243E` | **6.92 : 1** | AA+ |
| `goldSpark` | `#F2C14E` | Tiny `5 px` focus dots / checkmarks ONLY (`<= 5%`) | `#0D182C` | **10.57 : 1** | AAA |
| `goldChampagne` | `#F7D98A` | Soft warm accent line on Dark | `#0D182C` | **12.88 : 1** | AAA |
| `badgeWhite` | `#FFFFFF` | Official awning badge ONLY (never glaring text) | `#000F31` | **19.01 : 1** | AAA |

Visual proofs: `brand-kit/palette_balance_sheet.png`, `brand-kit/state_transitions_sheet.png`, `brand-kit/smoke_test_sheet_v2.png`, `brand-kit/guidelines_storyboards.png`.
