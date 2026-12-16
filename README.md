# YouTube Shorts Growth Studio AI (versi inti)
Aplikasi statis: riset niche (YouTube Data API v3), skor peluang, analisis Gemini, strategi, naskah Shorts.

## Setup
1. Buat Gemini API key di Google AI Studio.
2. Di Google Cloud Console: buat project, aktifkan YouTube Data API v3, buat API key, batasi ke API tersebut dan referrer domain Anda.
3. Upload isi folder ke repo GitHub, lalu Settings > Pages > Deploy from a branch.
4. Buka aplikasi > Pengaturan > isi key > Simpan dan muat model > pilih model.

## Batasan
- Belum ada: OAuth, upload API, Analytics, Long-form/Repurpose/SEO Studio, kalender, eksperimen, perbandingan niche, onboarding.
- Terjemahan hanya untuk label utama.
- Skor adalah heuristik dari sampel pencarian, bukan metrik resmi YouTube.
- Kuota: satu riset memakai hingga 8 panggilan search.list; limit default 100 per hari.
- Key terlihat di browser; hanya untuk pemakaian pribadi.

## Masalah umum
403: API belum aktif, referrer salah, atau kuota habis. 429: tunggu lalu coba lagi.
