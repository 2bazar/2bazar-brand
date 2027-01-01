---
name: 2bazar-brand-production
version: "3.1.0"
tokensVersion: "2.4.0"
status: "LOCKED"
description: >-
  Portable public production skill for creating 2bazar.az scripts, storyboards, captions, vertical Reels, YouTube ads, and brand visuals.
  Supports mode: "brand" (launch/pinned/paid/brand film) and mode: "native" (story-first organic Reels and TikToks).
---

# 2bazar.az Portable AI Production Skill (v3.1.0 LOCKED)

Load `BRAND_AND_ADVERTISING_GUIDELINES.md`, `DESIGN.md`, `tokens.json`, `BRAND_VOICE.md`, and `MOTION_COMPONENTS.md` before creating any script, storyboard, caption, or visual for `2bazar.az`.

## Production Modes

1. **`mode: "brand"` (Default for launch, pinned, paid, YouTube 16:9, or explicit ad requests):**
   - Keeps the `6 Fevral 2027` split-flap beat (when launch-relevant) and closes with `PermanentEndCard` (`#0D182C`, `#F2EFE9` awning, lowercase `2bazar.az`, and `"Vaxtını sevdiklərinlə keçir. Qalanını biz düşünərik."` held `2.4` to `2.8 s`).
2. **`mode: "native"` (Default when asked for viral Reel, TikTok, organic, story-first, or no-ad-feel):**
   - **Zero spoken brand pitch:** Never say `2bazar`, `açılış`, `6 fevral`, `tətbiq`, or `link profildə` in voiceover or subtitles.
   - **Moment-first hook (`16` to `24 s`):** Open Frame `0.000 s` on a real, painfully specific Baku moment.
   - **Quiet in-solution presence:** Show lowercase `2bazar.az` only inside the `LiveChatApprovalCard` header while solving the problem naturally.
   - **No billboard ending:** Omit `6 Fevral 2027` and `PermanentEndCard`; cut cleanly `~0.8 s` after the relief beat so the clip loops naturally.
   - **Whisper-light pinned comment:** Put one calm `PINNED_COMMENT:` line in `caption.txt` pointing curious viewers to `2bazar.az` (`6 Fevral 2027`).

## Locked Visual, Attention & Layout Rules

- **60 / 30 / <= 5 Balance:** Lead ~60% with Warm Paper (`#F7F5F0`, `#EFECE5`, `#E7E2D8`), ~30% Calm Navy (`#0D182C`, `#15243E`, `#243554`; `#000F31` logo ink only), <= 5% Sparing Gold (`#F2C14E`, `#F7D98A`).
- **Soft Contrast:** Use `#F2EFE9` and `#A3AEC0` on dark navy (never glaring `#FFFFFF` text); use `#182235` and `#5C6575` on Warm Paper (never mustard `#8A6518` or pale gold text on Warm Paper).
- **Zero Banned Hues:** Zero red, green, orange, teal, or purple UI elements.
- **Typography:** `Onest` weights strictly `400 / 500 / 600` max (`700/800/900` banned on sentences; `Source Sans 3` on web). Tabular numerals on counters and dates.
- **True Symmetric Centering:** Center every primary container strictly on `x = 540 px` (`1080x1920`) with equal `130 px` left and right margins (`maxContentWidth = 820 px`) and vertical safe bounds `Y: 280..1250 px`. Ban asymmetric safe-box centering.
- **Tactile "Candy" Materiality (`v2.4.0`):** Zero harsh pure-black drop shadows, muddy blurs, or neon glows. Use restrained Apple/Stripe-inspired craft: 2-pass navy-tinted ambient elevation, `1 px` top specular rim light (`#FFFFFF @ 0.72` on light cardstock, `#F2EFE9 @ 0.12` on dark slate), continuous nested squircle radii (`innerRadius = max(4, outerRadius - padding)`), `1.2-2.0%` monochrome cotton/slate grain, `0.96` tactile press/rebound + subtle confirmation sheen on `Təsdiqləndi ✓`, and appetizing high-micro-contrast macro product photography.
- **Single-Gaze Motion Law & 6-Hook Matrix (`v3.1.0`):** Only the exact element currently spoken moves inside the active gaze zone (NEVER animate a dot grid while expecting viewers to read static hook text; hand off within `<= 120 ms` or cut immediately). Every brief names one Frame `0.000 s` `hook_type` (`tactile_candy_object`, `question_only_hero`, `in_medias_res_action`, `contrarian_pattern_break`, `visual_contrast_before_after`, or `curiosity_loop`) tracked manually in `analytics_log.csv` (`hook_type`, `hold_1s_pct`, `hold_3s_pct`, `skip_rate_pct`). Pass the Scroll-Stop Test on mute, reveal elements only when spoken (`opacity: 0` until referenced), deliver micro-shifts every `1.5` to `3.0 s`, use controlled focal zoom (`1.06` to `1.08x`), and transition between Paper and Navy strictly via directional matte curtain wipes (`cubic-bezier(0.22, 1, 0.36, 1)`), beat hard cuts, or live match-cuts. Ban linear RGB crossfades, forced parallax hacks, sterile flat PDF boxes, and cartoon clipart.
- **Audio & Licensing:** Master to `-14.00 LUFS` and `< -1.0 dBTP`, sync SFX within `+-1 frame`, use `0.35` to `0.45 s` silence pockets, and use commercial-safe voice or acoustic music only (never rotate free-tier non-commercial AI voices).

## Script, Truth & Caption Rules (Baku Azerbaijani)

- Must pass the natural spoken Baku Azerbaijani read-aloud test (`<= 2.2` to `2.7` words/sec, consistent `sən` or `siz`).
- **Banned characters in all rendered copy and captions:** middle dot (`U+00B7`), bullet (`U+2022`), pipe character, em-dash (`U+2014`), and en-dash (`U+2013`).
- **Zero Turkish leaks:** use `yaxın`, `indidən`, `qapına gəlir`.
- **Zero corporate stiffness or AI-sounding price labels:** ban `razılaşdırılmış`, `razılaşdırılıb`, `tez bir zamanda`, `məhsul`, `sürətli`, `rahat nəfəs alırsan`, `innovativ platforma`, `unikal fürsət`, plus banned price labels `Açıq qiymət`, `Şəffaf qiymət`, `Dəqiq qiymət`, `Sabit qiymət`, `Təsdiqlənmiş qiymət`, and badge-style `Qiymət bəlli`. On approval cards and UI demos, show ONLY the plain number + `₼` when a real verified seller quote exists; otherwise omit the price line completely (show just the item name or plain human chat wording like `Bax, uyğundur?`).
- **Verified Facts Only:** `6 Fevral 2027`, `Elektronika` plus everyday non-grocery bazaar goods (not a supermarket, no fruits), free first-order delivery on launch day, fixed prices, real photo approval before purchase. Zero fake `%` stats, zero invented AZN prices, zero unverified delivery times, zero mocking of bazaar sellers.
- **Instagram Captions:** Short natural Baku AZ, max 5 diacritic-free tags (`#baki #azerbaycan #bazar #alisveris #2bazar`), `IG Auto-Captions: OFF`.
