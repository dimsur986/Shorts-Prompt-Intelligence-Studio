# SGE AI — AI Creative Director Studio

Aplikasi statis satu file (`index.html`), tanpa build dan tanpa backend.

## Arsitektur
HTML, CSS, dan Vanilla JavaScript. Skrip inti (riset, AI, penyimpanan), Prompt Studio/Library, lalu lapisan Creative Director dan Performa yang memperluas fungsi sebelumnya. Data: IndexedDB `ytsgs` › `kv` › `data` (`opps`, `scripts`, `selected`, `projects`, `active`, `metrics`).

## Migrasi dan cadangan
- Struktur lama tidak diubah; field baru hanya ditambahkan.
- Salinan data disimpan di key `data_pre_sge` saat pertama dibuka. Unduh lewat Pengaturan.
- Backup tetap `version: 1`. Impor **menggabungkan** berdasarkan ID, sehingga data dengan ID sama ditimpa isi file.
- "Hapus data" menghapus proyek dan data performa juga.

## Konfigurasi API
Isi Gemini API key dan YouTube Data API v3 key di Pengaturan, lalu "Simpan dan muat model". Key tersimpan di browser (terlihat lewat DevTools). Batasi key di Google Cloud dan jangan taruh di source code.

## Deploy ke GitHub Pages
1. Ganti `index.html` di repositori (pertahankan folder `assets/` bila ada).
2. Settings › Pages › Deploy from a branch › pilih branch dan `/root`.
3. Data browser terikat ke alamat situs. Jika alamat berubah, ekspor lalu impor.

## Status fitur
- **Dipertahankan:** Niche Finder, strategi, paket Shorts, edit/salin/hapus, tema, bahasa, backup.
- **Ditingkatkan:** navigasi, warna, Master Prompt (memuat DNA), Library (folder dan tag).
- **Baru:** proyek dan DNA berversi, Kreasi, Produksi, Performa (manual, CSV, JSON).
- **Sebagian:** Story, Retensi, dan Review berupa teks AI; Beranda masih sederhana; cadangan pra-SGE dipulihkan lewat unduh lalu impor.
- **Disiapkan untuk nanti / belum ada:** backend FastAPI + PostgreSQL, autentikasi, sinkronisasi, OpenAI, Anthropic, YouTube Analytics.

## Hasil pengujian (otomatis, jsdom, respons Gemini tiruan)
Lulus: 10 halaman terbuka, naskah lama tetap ada, persetujuan DNA, DNA terkirim ke AI, peringatan durasi, DNA di Master Prompt, filter folder, simpan metrik.

Belum diuji: browser asli, tampilan mobile, API Gemini/YouTube asli, riset niche, impor/ekspor file, impor CSV.

## Keterbatasan dan pengembangan
Tidak ada jaminan viralitas atau konsistensi visual antar-platform. Prioritas berikutnya: uji dengan API asli, tampilan terstruktur untuk review, lalu backend (perlu server dan kredensial).
