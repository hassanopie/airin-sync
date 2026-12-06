# GEMINI.md — Airin TikTok Shop Remotion Factory Rules

Arahan teras operasi kilang render & QA video affiliate TikTok Shop **Airin** dalam workspace `C:\Users\PC\airin-studio`.

## 1. Skop & Platform Lock
- **Platform:** **TikTok-only** (format menegak 9:16, `1080x1920`, `30fps`).
- **Akaun / Fokus:** Fokus khusus kepada katalog & kandungan affiliate **Airin** sahaja. **Skip Baby & Uteh** (jangan jana, sunting, atau campurkan konten/aset akaun Baby atau Uteh dalam pipeline ini).
- **Format Kreatif:** **Silent Cinematic (zero-VO)** — tiada suara latar / *voice-over*, semua penceritaan dan penukaran (*conversion*) disampaikan melalui visual produk + *On-Screen Text* (OST) yang ringkas dan jelas.

## 2. Pematuhan TikTok Shop Affiliate (Strict Compliance Lock)
Terpakai kepada **semua OST, subtitle, callout, PiP label, dan kapsyen**:
- **Zero Fixed Price:** Dilarang sama sekali menulis harga tetap atau angka RM (cth. `RM12.99`, `Bawah RM15`, `RM12.89 promo 12.12`). Gunakan frasa selamat seperti `"harga mampu milik"` atau `"cek harga terkini di beg kuning"`.
- **Zero Fake Urgency:** Dilarang menggunakan gesaan palsu (cth. `sebelum sold out`, `paling laju habis`, `stok terhad`, `Restock`). Gunakan frasa neutral seperti `"pilihan corak ada di beg kuning"`.
- **Zero Absolute Overclaim:** Dilarang membuat dakwaan mutlak (cth. `tak panas langsung`, `tak melekat langsung`, `paling selesa`). Gunakan penerangan realistik & berfakta (cth. `"kain ringan & sejuk"`, `"cutting longgar, selesa bergerak"`).

## 3. Visual, Typography & Safe-Zone Lock
- **Zero Pill Box / Card Behind OST:** Dilarang meletakkan kotak *pill* atau kad latar di belakang teks OST. Gunakan *invisible soft dark radial glow* dan `textShadow` sahaja.
- **Zero Progress Bar:** Dilarang menambah sebarang *progress bar* pada video.
- **Simbol Kawaii Monokrom Sahaja:** Gunakan simbol Unicode monokrom `♡`, `✿`, `✦`, `✧` sahaja. **Dilarang sama sekali** menggunakan emoji berwarna (cth. 💗 ✨ 🛍️ 🔥).
- **Safe-Zone Typography:**
  - Margin selamat kiri & kanan: `left: 165`, `right: 165`.
  - Kedudukan menegak OST: `textTopPercent <= 50` (ideal `40–48%` di kawasan torso pakaian; elakkan menutup dagu, mulut, atau mata model).
  - Gunakan `textWrap: "balance"`, nisbah fon tajuk `58–62px` / sub-tajuk `34px`.
  - Putar tema merentasi `cozy-cute`, `girly-editorial` (`textEffect: "blur-in"`), dan `flash-deal` (`textEffect: "pop"`).
- **Transisi OST:** Pastikan OST *fade out* sepenuhnya sebelum *cross-fade* transisi (`exitEnd` menolak `transitionFrames` pada beat bukan terakhir) supaya tajuk berturutan tidak bertindih.

## 4. Seni Bina GitHub + Google Drive
- **Jejak dalam GitHub (folder lokal):** `src/`, `batches/`, `.agents/skills/`, `render-batch.mjs`, `package.json`, `remotion.config.ts`, `GEMINI.md`, `airin_production_log.txt`.
- **Sync melalui Google Drive (Windows Directory Junction):** HANYA `public/` (`G:\My Drive\airin-sync\public`) dan `out/` (`G:\My Drive\airin-sync\out`).
- **Larangan Video di Git:** Semua `.mp4` (termasuk `public/**/*.mp4`, `out/`, dan folder sementara `qa_frames/`) wajib kekal diabaikan dalam `.gitignore`.

## 5. SOP Render, G3 QA & Log Pengeluaran
1. Sentiasa imbas struktur sebenar folder `public/` sebelum menulis JSON batch; guna path relatif tepat dengan *forward slash* (`/`) untuk mengelakkan ralat `404 MediaPlaybackError`.
2. Render batch melalui: `node render-batch.mjs batches/<nama-batch>.json`.
3. Jalankan **G3 Frame-by-Frame QA** menggunakan FFmpeg lokal (`fps=2`) ke folder sementara `qa_frames/` untuk menyemak posisi teks, *callouts*, *clip framing*, dan pematuhan visual sebelum muat naik.
4. Rekod setiap pengeluaran/QA dalam `airin_production_log.txt` mengikut format kolum:
   `YYYY-MM-DD | Hari | SKU | Angle | Format | Status | Nota QA / Filter`
5. Rujuk skill terperinci di `.agents/skills/airin-tiktok-remotion/SKILL.md`.
