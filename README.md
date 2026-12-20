# Memilih Laga Pilihan Liga Inggris untuk TV Gratis (SCTV)

**Nama:** Farrel Lauda Ferdinand
**NIM:** 2802413032
**Kelas:** LA18
**Mata kuliah:** Enterprise Analytics (ISYS6933003), UAS take-home project

## Ringkasan kasus

EMTEK Group memegang hak siar Premier League di Indonesia (2025/26-2027/28). Semua laga tayang berbayar di Vidio, tetapi hanya sekitar 2 dari 10 laga setiap pekan yang menjadi "laga pilihan" di TV gratis (SCTV) pada jam utama. Penonton TV gratis jauh lebih banyak, dan laga yang berat sebelah membuat mereka pindah channel. Proyek ini memakai 3.800 hasil pertandingan Premier League (2016/17-2025/26) untuk menghitung performa setiap tim di 19 laga terakhir, membangun model yang menebak peluang kandang menang, seri, dan tamu menang, lalu memilih 2 laga paling seimbang setiap pekan. Di 2 musim terakhir, laga pilihan model berat sebelah (selisih 3 gol atau lebih) 11,3% dari waktu, dibanding 15,8% kalau memilih acak.

## Dataset

- **Nama:** hasil pertandingan Premier League, musim 2016/17 sampai 2025/26
- **Sumber asli:** https://www.football-data.co.uk/englandm.php
- **Salinan yang diunduh:** https://github.com/datasets/football-datasets (folder `datasets/premier-league`, file `season-XXYY.csv`)
- **Lisensi:** Open Data Commons Public Domain Dedication and License (PDDL) 1.0
- **Salinan di repo ini:** `data/raw/` (10 file, diunduh 20 Desember 2026)

## Pertanyaan kunci

1. **Deskriptif:** Seberapa sering tim kandang menang, dan tim mana yang paling dominan dalam 10 musim terakhir?
2. **Prediktif:** Berapa peluang kandang menang, seri, atau tamu menang, berdasarkan performa 19 laga terakhir kedua tim?
3. **Preskriptif:** Laga mana yang sebaiknya dipilih sebagai laga pilihan SCTV setiap pekan, supaya laga yang ditayangkan lebih jarang berat sebelah?

## Dashboard

Link publik: https://farrellauda.github.io/uas-2802413032-epl-prime-time/dashboard/dashboard.html (GitHub Pages, tanpa login). File HTML: [`dashboard/dashboard.html`](dashboard/dashboard.html), dibuat dengan Python (Plotly) di Step 5 notebook, juga bisa diunduh lalu dibuka di browser tanpa internet. Screenshot ada di `dashboard/screenshots/`.

## Cara menjalankan notebook

1. Install Python 3.11 atau lebih baru.
2. `pip install -r requirements.txt`
3. Buka `notebook/2802413032_analysis.ipynb` (Jupyter, VS Code, atau Google Colab dengan struktur folder yang sama).
4. Pilih **Restart & Run All**. Notebook membaca `../data/raw/`, lalu membuat ulang `data/processed/`, `pipeline/data_pipeline.png`, dan `dashboard/dashboard.html`.

## Penggunaan AI

Saya memakai Claude (Anthropic) untuk mencari dataset, membantu menulis dan menjelaskan kode Python, dan menyusun notebook serta dashboard. Semua angka dihasilkan oleh kode di notebook ini dari data asli. Saya sudah membaca, menjalankan, dan memahami setiap bagian kode. Rincian alat, contoh prompt, dan apa yang saya ubah ada di lampiran laporan.
