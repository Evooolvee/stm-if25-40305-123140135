# Respiratory Tracking dari Gerak Bahu

Tugas 3 · IF25-40305 Sistem Teknologi Multimedia · M. Gymnastiar Syahputra (NIM 123140135)

Aplikasi webcam live yang melacak gerak vertikal bahu, mengubahnya menjadi sinyal napas, lalu menghitung laju napas (napas/menit). Ada dua metode yang bisa dipilih langsung di app: **A (klasik, optical flow Lucas-Kanade)** dan **B (pose, MediaPipe)**.

- **URL app:** https://evooolvee.github.io/stm-if25-40305-123140135/03_respiratory_tracking/
- **Video demo:** https://youtu.be/pMRurUz60Oo

**Privasi:** video diproses di browser dan tidak dikirim atau disimpan. Yang diunduh dari internet hanya library dan model MediaPipe (untuk Metode B).

## Cara Pakai

1. Buka URL app, klik **Nyalakan kamera**, izinkan akses kamera.
2. Duduk tegak, wajah dan kedua bahu terlihat, jarak ±60–80 cm, cahaya merata.
3. Pilih metode A atau B. Pada Metode A, seret di video untuk memindahkan kotak oranye ke garis bahu.
4. Diam dan bernapas normal. Angka muncul setelah 12 detik data terkumpul.

## Rancangan Pipeline

```mermaid
flowchart TD
    W[Webcam 640x480] --> S{Metode}
    S -->|A klasik| A1[ROI bahu: grayscale, ekualisasi histogram, blur 3x3]
    A1 --> A2[Lucas-Kanade vertikal: dy per frame]
    A2 --> A3[Jumlahkan dy menjadi posisi y t]
    S -->|B pose| B1[MediaPipe Pose: landmark bahu 11 dan 12]
    B1 --> B2[Rata-rata y kiri-kanan dibagi lebar bahu]
    A3 --> R[Resample 15 Hz]
    B2 --> R
    R --> D[Detrend: kurangi moving average 6 dtk]
    D --> M[Moving average 0,4 dtk]
    M --> F[Band-pass Butterworth 0,1-0,7 Hz]
    F --> T[Jendela Hamming, jendela geser 20 dtk]
    T --> P[Puncak spektrum DFT]
    P --> E[EMA, laju napas = frekuensi x 60]
```

| Langkah | Alasan | Kalau dibuang |
|---|---|---|
| Titik/ROI bahu | Bahu ikut naik-turun saat bernapas dan terlihat jelas oleh webcam; garis bahu punya tepi kontras untuk dilacak | Tanpa titik yang tepat, yang terlacak adalah gerak lain (kepala, latar) |
| Grayscale + ekualisasi histogram (A) | Optical flow hanya butuh intensitas; ekualisasi meratakan kontras agar tepi bahu tetap jelas saat cahaya berbeda | Hasil lebih sensitif pada cahaya redup atau berubah |
| Blur 3×3 (A) | Gradien sangat sensitif terhadap noise piksel; blur meredamnya sebelum gradien dihitung | Gradien noisy, sinyal lebih berisik |
| Lucas-Kanade vertikal, dijumlahkan (A) | LK memberi pergeseran vertikal per frame; posisi bahu sepanjang waktu didapat dengan menjumlahkannya | Tanpa penjumlahan, yang didapat hanya kecepatan, bukan posisi |
| Rata-rata kiri-kanan, dibagi lebar bahu (B) | Rata-rata meredam jitter satu titik; pembagian lebar bahu menyamakan skala saat jarak kamera berbeda | Amplitudo bergantung jarak duduk dan jitter lebih besar |
| Resample 15 Hz | Waktu antar frame tidak seragam, sedangkan filter dan spektrum butuh sampel berinterval tetap | Hasil filter dan frekuensi menjadi tidak akurat |
| Detrend | Membuang pergeseran lambat (badan bergeser, error LK yang menumpuk) | Drift mendominasi sinyal dan puncak napas tertutup |
| Moving average 0,4 dtk | Meredam noise cepat (getar kamera, jitter) | Sinyal lebih bergerigi |
| Band-pass 0,1–0,7 Hz | 0,1–0,7 Hz setara 6–42 napas/menit, mencakup napas pelan sampai cepat. Di bawahnya drift, di atasnya getar dan noise | Frekuensi di luar napas ikut masuk spektrum dan bisa jadi puncak palsu |
| Hamming + puncak spektrum DFT | Mencari frekuensi dominan lebih tahan terhadap puncak palsu dibanding menghitung puncak satu per satu; Hamming mengurangi kebocoran spektrum | Puncak spektrum melebar/bocor, estimasi kurang tepat |
| Jendela 20 dtk | Resolusi spektrum = 1/20 Hz = 3 napas/menit; cukup memuat banyak siklus napas tapi tidak terlalu lambat merespons | Lebih pendek: kasar dan loncat-loncat; lebih panjang: lambat menyusul perubahan napas |
| EMA | Menghaluskan angka agar tidak meloncat tiap detik | Angka tampil kurang stabil |

## Parameter Penting

| Parameter | Nilai |
|---|---|
| Resolusi, laju resample | 640×480, 15 Hz |
| Data minimum sebelum angka muncul | 12 dtk |
| Detrend / moving average | 6 dtk / 0,4 dtk |
| Band-pass | Butterworth orde 2, 0,1–0,7 Hz, zero-phase |
| Jendela estimasi (default) | 20 dtk (slider 15–30) |
| Jendela spektrum / rentang cari | Hamming / 0,1–0,7 Hz |
| Penghalusan angka | EMA 0,7 lama + 0,3 baru |
| Model pose | MediaPipe Pose Landmarker (lite), titik 11 & 12 |

## Uji Mandiri

Pengujian: napas normal, dihitung manual dengan stopwatch, jendela FFT 20 detik.

| Metode | Hasil app (napas/menit) | Manual (napas/menit) | Galat | Galat relatif |
|---|---|---|---|---|
| A · Klasik (optical flow) | 15 | ±18 | 3 | ±17% |
| B · Pose (MediaPipe) | 14 | ±18 | 4 | ±22% |

## Kesimpulan

- **Metode terbaik pada uji ini: A (klasik).** Galatnya 3 napas/menit, sedikit lebih kecil dari B (4 napas/menit). Selisihnya hanya 1 napas/menit dari satu percobaan, jadi keunggulan A belum bisa dianggap pasti.
- **Kedua metode menghasilkan angka lebih rendah dari hitungan manual** (15 dan 14 dibanding ±18). Dugaan penyebabnya (belum diuji): galat 3–4 napas/menit sudah sebanding dengan batas resolusi spektrum jendela 20 dtk (±3 napas/menit), hitungan manual dengan stopwatch bersifat perkiraan, dan EMA membuat angka sedikit tertinggal.
- **Preprocessing:** pipeline yang dipakai (detrend, moving average, band-pass 0,1–0,7 Hz, jendela Hamming 20 dtk) dipilih karena alasan di tabel rancangan pipeline. Pengaruh masing-masing langkah belum diukur secara kuantitatif pada uji ini.

## Keterbatasan

- Pengujian baru satu kali per metode, satu orang, satu laptop, dan satu kecepatan napas (normal).
- Metode A bergantung pada posisi ROI dan kontras tepi bahu; perubahan cahaya atau gerakan badan mempengaruhi hasil.
- Metode B butuh internet untuk memuat model, dan landmark bisa bergetar (jitter).
- Rentang laju napas yang terbaca hanya 6–42 napas/menit, dan angka baru muncul setelah 12 detik.

## Bagian yang Dibantu AI

- Kode aplikasi (`index.html`) ditulis dengan bantuan Claude (Anthropic): antarmuka, akses kamera, integrasi MediaPipe, implementasi Lucas-Kanade, filter, DFT, dan grafik.
- Rancangan pipeline awal diusulkan oleh Claude, lalu dipakai dan dipelajari penulis. Draf teks alasan tiap langkah juga dibantu Claude.
- Pengujian, pencatatan hasil, dan penarikan kesimpulan dilakukan sendiri oleh penulis.
