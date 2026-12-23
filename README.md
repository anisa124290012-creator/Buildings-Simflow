# Buildings-Simflow
# Simulasi Fluida di Sekitar Bangunan (SimFlow)

Repository ini berisi laporan, berkas proyek SimFlow, dan seluruh file luaran (*output*) untuk pengerjaan **Soal 2 (Simulasi Fluida)** Ujian Akhir Semester mata kuliah **Komputasi Sains Atmosfer dan Keplanetan (AK25-31132)** Semester Ganjil 2026/2027, Program Studi Sains Atmosfer dan Keplanetan, Institut Teknologi Sumatera (ITERA).

## Identitas
- **Nama:** Anisa Ayu Rahmadani
- **NIM:** 124290012
- **Dosen Pengampu:** Ridlo Wahyudi Wibowo, Alvin Pratama

## Deskripsi Proyek
Simulasi ini memodelkan aliran angin di sekitar bangunan menggunakan perangkat lunak **SimFlow** dengan mengacu pada studi kasus referensi resmi SimFlow (*buildings tutorial*). Pengujian dilakukan dengan membandingkan dua skenario variasi kecepatan angin masuk (*inlet velocity*):
- **Skenario 1 (Berdasarkan NIM):** $v_1 = 12\text{ m/s}$
- **Skenario 2 (Eksplorasi Bebas):** $v_2 = 50\text{ m/s}$

*(Catatan: Pengerjaan berfokus pada simulasi dasar, variasi kecepatan angin, serta analisis komparatif hasil simulasi).*

## Struktur Folder
- `01_laporan/` : Dokumen laporan teknis lengkap dalam format PDF (termasuk tangkapan layar tahapan, visualisasi hasil, analisis, serta deklarasi penggunaan AI).
- `02_simflow_case/` : Berkas proyek dan konfigurasi simulasi SimFlow untuk kedua skenario.
- `03_output/` : Seluruh file luaran (*output*) hasil *post-processing* untuk masing-masing skenario.

## Fokus Analisis
- Perbandingan distribusi dan arah vektor kecepatan angin (*velocity vector / streamlines*) di sekitar dan di belakang bangunan (zona bangun/*wake*).
- Perbandingan distribusi tekanan (*pressure distribution*) yang diterima oleh permukaan dinding bangunan.
- Fenomena fisis yang teramati seperti turbulensi dan pusaran (*vortex*) akibat perbedaan kecepatan angin.

## Referensi
- SimFlow Buildings Tutorial: https://help.sim-flow.com/tutorials/buildings
