# DeskTidier — Web Demo

Aplikasi web untuk mencoba model klasifikasi meja **Bersih** atau **Kotor** langsung dari browser. Pengguna mengunggah foto meja, lalu aplikasi menampilkan label, tingkat keyakinan, dan Grad-CAM yang menunjukkan area yang diperhatikan model.

| | Tautan |
|---|---|
| Web demo | [meja-bersih-pcd.vercel.app](https://meja-bersih-pcd.vercel.app) |
| Kode sumber | [github.com/zaidrobbani/table-detection](https://github.com/zaidrobbani/table-detection) |

Kode aplikasi disimpan di repositori terpisah karena memakai toolchain sendiri (bun untuk web dan uv/Python untuk API) serta di-deploy sebagai dua proyek Vercel.

## Model yang Dipakai

Aplikasi memakai dua model MobileNetV2 dari eksperimen utama. Backbone kedua model dibekukan.

| Model | Pipeline | Praproses | Accuracy | Macro F1 |
|---|---|---|---:|---:|
| B | P0 | Resize proporsional + padding abu (114, 114, 114) ke 224 × 224 | 81,48% | 81,07% |
| C | P1 | P0 ditambah CLAHE pada kanal L ruang warna LAB (clip limit 2,0, grid 8 × 8) | 87,04% | 86,82% |

Angka di atas adalah hasil pada 54 citra testing primer. Model C menjadi model bawaan di halaman demo.

Untuk inferensi, model `.keras` diekspor ke ONNX sehingga API tidak membutuhkan TensorFlow saat berjalan. Lapisan Dense terakhir, sigmoid, dan Grad-CAM dihitung dengan NumPy. Hasil ONNX divalidasi terhadap model Keras dengan selisih probabilitas di bawah 1e-4.

## Struktur Aplikasi

```text
table-detection/
├── api/                 # Backend FastAPI + ONNX Runtime
│   ├── app/
│   │   ├── routers/     # Endpoint /health, /predict, /compare
│   │   ├── services/    # Praproses P0/P1, inferensi, Grad-CAM
│   │   └── core/        # Konfigurasi, error, rate limit
│   ├── models/          # Model ONNX dan bobot Dense (B dan C)
│   ├── scripts/         # Ekspor Keras ke ONNX
│   └── tests/           # Tes paritas praproses dan prediksi
├── web/                 # Frontend Next.js 16
│   ├── src/app/         # Halaman /, /bandingkan, /hasil
│   ├── src/feature/     # Fitur deteksi, bandingkan model, hasil eksperimen
│   ├── src/repository/  # Pemanggilan API dan data eksperimen
│   └── scripts/         # Pembangun data eksperimen dari output notebook
└── dev.sh               # Menjalankan API dan web sekaligus untuk pengembangan lokal
```

| Bagian | Teknologi | Deploy |
|---|---|---|
| Frontend | Next.js 16 (App Router), React 19, Tailwind CSS v4, TanStack Query, Recharts | Vercel |
| Backend | FastAPI, ONNX Runtime, OpenCV, NumPy | Vercel Python Function |

### Endpoint API

| Metode | Path | Keterangan |
|---|---|---|
| GET | `/health` | Status API dan model yang sudah dimuat |
| POST | `/predict` | Klasifikasi satu foto dengan model `C` (bawaan) atau `B` |
| POST | `/compare` | Klasifikasi satu foto dengan model B dan C sekaligus |

API menerima JPEG, PNG, WEBP, dan HEIC dengan ukuran maksimal 10 MB. Batas permintaan adalah 30 per menit per IP.

## Fitur Aplikasi

### 1. Demo Deteksi (`/`)

- Unggah foto, ambil foto dari kamera HP, atau pilih foto contoh dari set testing.
- Potong foto ke area permukaan meja sebelum dikirim ke model.
- Lihat label Bersih/Kotor, tingkat keyakinan, dan nilai P(Kotor) pada penggaris dengan ambang 0,5.
- Lihat tiga gambar berdampingan: foto asli, input model setelah praproses, dan overlay Grad-CAM. Transparansi heatmap dapat diatur.
- Beralih antara model C dan model B.

### 2. Bandingkan Model (`/bandingkan`)

- Satu foto diproses oleh model B dan C sekaligus, lalu hasilnya ditampilkan berdampingan.
- Penanda apakah kedua model sepakat atau berbeda.
- Slider sebelum/sesudah untuk melihat perbedaan input P0 dan P1 (efek CLAHE).

### 3. Hasil Eksperimen (`/hasil`)

- Ringkasan metrik, tabel perbandingan, dan grafik seluruh eksperimen.
- Confusion matrix, uji McNemar, dan interval kepercayaan bootstrap.
- Kurva training, efek CLAHE, galeri Grad-CAM, serta penjelasan metode.

Angka di halaman ini dibangun otomatis dari berkas output notebook, bukan diketik manual.

### Privasi

Foto diproses di memori server, tidak disimpan ke disk, dan isi gambar tidak dicatat di log. Foto untuk halaman Bandingkan hanya disimpan sementara di `sessionStorage` browser dan hilang saat tab ditutup.

## Cara Menjalankan Lokal

Prasyarat: [bun](https://bun.sh) 1.4+, [uv](https://docs.astral.sh/uv/), dan Python 3.11.

```bash
git clone https://github.com/zaidrobbani/table-detection.git
cd table-detection
./dev.sh
# API -> http://localhost:7860
# Web -> http://localhost:3000
```

Langkah manual, variabel lingkungan, pengujian, dan cara deploy dijelaskan di [README repositori web demo](https://github.com/zaidrobbani/table-detection#readme).

## Penanggung Jawab

| Anggota | Peran |
|---|---|
| Muhammad Zaid Robbani | Pengembangan web demo: frontend, backend API, ekspor model ke ONNX, dan deploy |

Model yang dipakai berasal dari eksperimen kelompok: model B (MobileNetV2 P0) oleh Faruqi Akbar dan model C (MobileNetV2 P1 CLAHE) oleh Muhamad Fahry Pratama Putra.
