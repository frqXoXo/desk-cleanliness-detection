# DeskTidier — Deteksi Kondisi Kebersihan Meja Belajar

**Final Project Pengolahan Citra Digital & Visi Komputer**

Kelompok 7 — Teknik Informatika, Fakultas Ilmu Komputer, Universitas Brawijaya, 2026.

## 1. Deskripsi Proyek

DeskTidier merupakan sistem klasifikasi citra meja belajar ke dalam dua kelas, yaitu **Bersih** dan **Kotor**, menggunakan Pengolahan Citra Digital (PCD), Machine Learning, dan Deep Learning.

Penelitian ini bertujuan membandingkan performa model klasifikasi serta menganalisis pengaruh preprocessing CLAHE terhadap hasil klasifikasi.

## 2. Anggota Kelompok

| Anggota | Kontribusi |
|---|---|
| Faruqi Akbar | Akuisisi data, EDA, PCD, dan MobileNetV2 P0 |
| Muhamad Fahry Pratama Putra | Akuisisi data, ekstraksi fitur, SVM, dan MobileNetV2 P1 |
| Muhammad Zaid Robbani | Akuisisi data, Random Forest, evaluasi, dan web demo |

## 3. Dataset

Dataset primer diakuisisi secara langsung oleh seluruh anggota kelompok di lingkungan Universitas Brawijaya.

| Jenis Dataset | Bersih | Kotor | Total |
|---|---:|---:|---:|
| Primer | 170 | 180 | 350 |
| Sintetis | 296 | 158 | 454 |
| **Total** | **466** | **338** | **804** |

Pembagian dataset terdiri atas 698 citra training, 52 citra validation, dan 54 citra testing. Data sintetis hanya digunakan pada training.

### Akses Dataset

- [Dataset Primer](https://drive.google.com/drive/folders/1Aj3Ve0zNxDMIFby_qX574enZ27jwxaR5)
- [Dataset Split](https://drive.google.com/drive/folders/1Hgyg_DLWT7H6XNMbst3Q58y9a-ClDT4H)
- [Dokumentasi Akuisisi](https://drive.google.com/drive/folders/1DE7DpkYgDaBD3ANLZWAhDDsFe-VrLR_U)
- [Google Drive Kelompok](https://drive.google.com/drive/folders/1GadVrl6WBVIJjZkpDRe3mhi87sRq3P0w)

## 4. Skenario Eksperimen

| Eksperimen | Pendekatan | Algoritma |
|---|---|---|
| A | PCD + Handcrafted Features + ML | SVM dan Random Forest |
| B | Raw Image + Deep Learning | MobileNetV2 P0 |
| C | PCD (CLAHE) + Deep Learning | MobileNetV2 P1 |

Ekstraksi fitur Machine Learning menggunakan HSV Histogram, Local Binary Pattern (LBP), dan Sobel dengan total 78 fitur.

## 5. Hasil Eksperimen

Evaluasi dilakukan menggunakan 54 citra testing primer yang sama.

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| SVM P0 | 75,93% | 75,24% |
| SVM P1 | 79,63% | 79,45% |
| Random Forest P0 | 68,52% | 68,51% |
| Random Forest P1 | 75,93% | 75,92% |
| MobileNetV2 P0 | 81,48% | 81,07% |
| **MobileNetV2 P1** | **87,04%** | **86,82%** |

MobileNetV2 dengan CLAHE menghasilkan performa testing tertinggi. Namun, peningkatan terhadap baseline belum signifikan secara statistik berdasarkan uji McNemar (p = 0,375).

## 6. Struktur Repository

```text
desk-cleanliness-detection/
├── .github/
├── appDemo/
├── data/
├── notebooks/
├── .gitignore
├── CONTRIBUTING.md
├── README.md
└── requirements.txt
```

| Folder | Keterangan |
|---|---|
| [notebooks/](notebooks/) | Source code dataset splitting, EDA, PCD, ML, DL, dan evaluasi |
| [data/](data/) | Metadata dan manifest dataset |
| [appDemo/](appDemo/) | Direktori aplikasi web DeskTidier |

## 7. Cara Menjalankan

Notebook penelitian dapat dibuka menggunakan Google Colab atau Jupyter Notebook.

1. Akses dataset melalui tautan Google Drive.
2. Buka notebook pada folder `notebooks/`.
3. Sesuaikan path dataset dengan lokasi penyimpanan.
4. Jalankan notebook sesuai urutan eksperimen.

Panduan aplikasi web tersedia pada direktori [appDemo/](appDemo/).

---

**DeskTidier — Kelompok 7 | FILKOM Universitas Brawijaya © 2026**
