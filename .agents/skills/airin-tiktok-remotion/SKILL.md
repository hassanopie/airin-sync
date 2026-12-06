---
name: airin-tiktok-remotion
description: Production rules for Airin's 9:16 TikTok Shop silent cinematic affiliate videos using Remotion in airin-studio / airin-sync.
---

# Airin TikTok Shop Remotion Rules

## 1. Visual, Layout & Safe-Zone Typography Locks
- **Format:** 9:16 vertical video for TikTok Shop Affiliate.
- **Themes:** Rotate across `cozy-cute`, `girly-editorial`, and `flash-deal` (keep raw warm tones).
- **Safe-Zone Typography & Contrast:**
  - Keep `textTopPercent <= 50` (ideally 40–48% over the garment torso, never covering the model's chin/mouth/eyes).
  - Left/right safe margins: `165px`.
  - Font size ratio: `58–62px` (title) / `34px` (subtitle).
  - Use `textWrap: "balance"`.
  - Contrast: invisible soft dark glow behind OST only — **zero pill boxes/cards behind text** and **zero progress bar**.
- **Symbols:** Strictly BAN color emojis (💗 ✨ 🛍️). Use clean monochrome Unicode symbols only (`♡`, `✿`, `✦`, `✧`).
- **Transitions:** Fade OST out slightly before cross-fade transitions so consecutive beat titles never overlap.

## 2. TikTok Shop Affiliate Compliance Lock (Strict — All OST & Captions)
- **NO fixed prices:** Ban `"RM12.99"`, `"bawah RM15"`, or any hardcoded price. Use `"harga mampu milik"` or `"cek harga terkini di beg kuning"`.
- **NO fake urgency:** Ban `"sebelum sold out"`, `"stok laju habis"`, `"Restock"`, etc. Use `"pilihan corak ada di beg kuning"`.
- **NO absolute overclaims:** Ban `"tak panas langsung"`, `"paling selesa"`, etc. Use grounded phrasing (`"kain ringan & sejuk"`, `"cutting longgar, selesa bergerak"`).

## 3. Remotion VFX Toolkit (`src/AirinTemplate.tsx`)
- **`playbackRate`:** Use `1.15` for fast hooks and `0.8` for micro slow-mo fabric/drape shots.
- **`textEffect`:** Match theme strictly — `"blur-in"` for `girly-editorial`, `"pop"` for `cozy-cute` and `flash-deal`.
- **`splitSrc`:** Top/bottom Split-Screen (A vs B) with `splitStartSec`, `splitLabelA`, and `splitLabelB` for pattern/color comparison days.
- **`callouts[]` (G3 Frame-Accurate Physics Lock):** Staggered 1–3 callouts on the left edge (`pointRight: true`) whose `topPercent` and `startSec`/`endSec` coordinates are read directly from the actual video frames during QA.

## 4. Asset & Batch JSON Rules
- Always scan `public/` first and use exact relative paths from `public/` with forward slashes (e.g., `missy-pyjamas-bajutidursatin/universeai-233ec7c6.mp4`).
- Match `src/AirinTemplate.tsx` and `render-batch.mjs` schema strictly.
- Match OST copy to the actual clip framing (close-up = fabric/comfort copy; full/3-4 shot = fit/cutting copy; PiP label must accurately describe the PiP clip).
- Target minimum 5 videos per daily batch. Render via `node render-batch.mjs batches/<filename>.json`.
