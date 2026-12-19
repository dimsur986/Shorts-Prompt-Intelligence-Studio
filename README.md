# SGE AI 4.0 — Refined Terracotta Edition (with Integrated Digital Assets)

## Yang Sudah Diterapkan
1. **Palet Warna 01 / Refined Terracotta**:
   - Background Dark: `#0f1012`
   - Surface / Card: `#18191d`
   - Primary Accent: `#f08a50` (Terracotta)
   - Info / Research Accent: `#38bdf8` (Sky Blue)
   - Text Main: `#f4f4f5` | Secondary: `#c4c4cb`
2. **Digital Assets Terintegrasi**:
   - Brand logo & favicon SVG kustom di pojok kiri atas & tab browser (`assets/sge-logo.svg`).
   - Hero banner artwork SVG ambient (`assets/sge-hero-banner.svg`).
   - Set ikon vektor SVG yang seragam untuk navigasi, Entry Mode, tab Studio, dan Preflight (`assets/sge-icons.svg`).
3. **Arsitektur 3-Phase Smart Pipeline**:
   - Single Source of Truth di `IndexedDB` (`ytsgs / kv -> sge4_data`).
   - Dual Entry Point: Express Mode (1-Tap) & Pro Research Mode (YouTube API + Gemini).
   - Partial Scene Regeneration per adegan & Preflight Auto-QC sebelum ekspor ZIP / `video-engine.json`.

## Cara Menggunakan
1. Ekstrak file ZIP ini.
2. Buka `index.html` langsung di browser (Chrome, Edge, atau Safari).
3. Masuk ke menu **Pengaturan** untuk memasukkan Gemini API Key (dan YouTube Data API Key jika menggunakan Pro Research Mode), lalu klik **Simpan & Muat Daftar Model**.
