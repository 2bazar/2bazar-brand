# 2bazar.az Brand Voice & Copy Law (`BRAND_VOICE.md`, synced with `v3.1.0`)

> **Full Doctrine:** See `brand-kit/BRAND_AND_ADVERTISING_GUIDELINES.md` (`v3.1.0`), Sections 1, 3, 6, 8, 10, 11, and 15.

## Locked Brand Facts (Verified Only)
- **Brand:** `2bazar.az` (always lowercase `b` in wordmarks, UI headers, and copy)
- **Location:** Baku, Azerbaijan
- **Launch Date:** `6 Fevral 2027` (`06.02.2027`)
- **Launch Offer:** `Açılış günü ilk sifarişə pulsuz çatdırılma`
- **Catalog Positioning:** Starts with `Elektronika` plus everyday non-grocery bazaar goods (kitchenware, home essentials, accessories). **NOT a supermarket. Does NOT sell fruits.**
- **Pricing Model:** Pre-negotiated fixed prices (`qiymət öldürmədən`, zero haggling). Always respect traditional Baku bazaar culture and sellers; never mock or embarrass vendors.
- **Custom Sourcing:** **`Tapmadığın şeyi də tapırıq.`** User writes what they want or sends a photo -> we find it in Baku's bazaars and send a real in-hand photo and the seller's verified price -> bought ONLY if they approve (`bəyənsən, alırıq`).
- **Delivery & Languages:** Direct doorstep delivery in Baku (`qapına gəlir`); multilingual `AZ / EN / RU`.
- **Contact:** `https://www.2bazar.az`, `support@2bazar.az`, `+994 10 315 38 07`, Instagram/TikTok `@2bazar.az`, Facebook `2Bazar`, LinkedIn `company/2bazar`.
- **Mascot Rule:** Zero `bazar Uşağı` reliance.

## Permanent Closing Line (`mode: "brand"`, LOCKED)
Never replace in `mode: "brand"` unless explicitly overridden by the founder (retiring `"Sizə gələn bazar"` for new video ads):
> **Vaxtını sevdiklərinlə keçir.**  
> **Qalanını biz düşünərik.**

## Two Production Modes & 6-Hook Matrix (`v3.1.0 LOCKED`)
- **Hook Selection:** Every Reel/Short brief declares one explicit `hook_type` (`tactile_candy_object`, `question_only_hero`, `in_medias_res_action`, `contrarian_pattern_break`, `visual_contrast_before_after`, or `curiosity_loop`) paired with Single-Gaze Motion Law (spoken element moves inside the gaze zone alone; `<= 120 ms` handoffs).
- **`mode: "brand"` (launch / pinned / paid / brand film):** Uses `6 Fevral 2027` split-flap beat (when launch-relevant) + `PermanentEndCard` with the locked tagline above.
- **`mode: "native"` (viral Reel / TikTok / organic / story-first / no-ad-feel, `16` to `24 s`):**
  - ZERO spoken brand pitch (never say `2bazar`, `açılış`, `6 fevral`, `tətbiq`, or `link profildə` in VO or subtitles).
  - Open Frame `0.000 s` on a real, painfully specific Baku moment.
  - Brand appears quietly ONLY as lowercase `2bazar.az` inside the `LiveChatApprovalCard` header while solving the problem naturally.
  - No billboard ending (omit `6 Fevral 2027` and `PermanentEndCard`; cut cleanly `~0.8 s` after the relief beat for natural looping).
  - Put a single calm `PINNED_COMMENT:` line in `caption.txt` pointing curious viewers to `2bazar.az` (`6 Fevral 2027`), zero banned separators.

## Natural Spoken Baku Azerbaijani Rules
Every spoken script and on-screen caption must pass the **read-aloud test** (`<= 2.2` to `2.7` words/sec, `sən` for relatable Reels, `siz` for courier/support/formal notices):
1. **ZERO Banned Separator Characters:** Never use middle dot (`U+00B7`), bullet (`U+2022`), pipe character, em-dash (`U+2014`), or en-dash (`U+2013`) in on-screen copy, UI labels, cards, or captions. Separate info with clean line breaks, tonal hierarchy, generous spacing, or natural phrasing (`AdPrimitives.assertNoMiddleDot`).
2. **ZERO Turkish Leaks:** Always use `yaxın` (not `yakın`), `indidən` (not `şimdiden`), `qapına gəlir` (not `qapına çıxır`).
3. **ZERO Stiff Corporate, Translated Jargon, or AI-Sounding Price Labels (`v3.0.1 LOCKED`):**
   - Banned jargon: `razılaşdırılmış`, `razılaşdırılıb`, `tez bir zamanda`, `məhsul` (in casual Reels), `sürətli`, `rahat nəfəs alırsan`, `innovativ platforma`, `unikal fürsət`, `məcburiyyətin yoxdur`, `təsdiqləyəndə alınır`.
   - Banned AI-sounding price labels (case-insensitive, enforced by `AdPrimitives.assertNoBannedPriceLabels`): `Açıq qiymət`, `Şəffaf qiymət`, `Dəqiq qiymət`, `Sabit qiymət`, `Təsdiqlənmiş qiymət`, and any AI-sounding badge use of `Qiymət bəlli`.
   - **Approval card / UI demo price rule:** If a real verified seller quote exists, show ONLY the plain number + `₼` (zero label). If no verified price exists yet, **omit the price line completely** (show just the item name like `Paslanmayan termos (1L)` or `Qranit qazan`, or plain human chat wording like `Bax, uyğundur?`). Never invent a price and never fill the slot with a corporate buzzword.
   - Approved: `bazarlıq yoxdur`, `xırda əşya`, `qapına gəlir`, `şəklini göstər`, `bəyənsən, alırıq`, `şənbə qaldı sənə`, `əliboş qayıtmaq`, `"Şəklini aldım, indi baxıram."`, `"Bax, uyğundur?"`.
4. **ZERO Fabricated Claims:** Never invent survey percentages (no unpolled `85/15` claims in live ads), never invent AZN prices, and never promise unverified delivery times.
5. **ZERO Logo-Swap Boasts:** Never write `ən yaxşı`, `ən sürətli`, `nömrə bir`, or `müştərilər bizi sevir`.
6. **Instagram Caption Rules:** Short natural Baku AZ, zero banned separators, max 5 diacritic-free tags (`#baki #azerbaycan #bazar #alisveris #2bazar`), `IG Auto-Captions: OFF`.
