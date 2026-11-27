# DeskTidier — Study Desk Cleanliness Classification

**Final Project — Pengolahan Citra Digital & Visi Komputer**

## 1. Ringkasan Proyek

DeskTidier merupakan sistem klasifikasi kondisi kebersihan meja belajar berbasis Pengolahan Citra Digital (PCD), Machine Learning, dan Deep Learning.

Sistem dirancang untuk menerima citra meja belajar dan mengklasifikasikan kondisinya ke dalam dua kelas, yaitu Bersih dan Kotor.

Dataset utama merupakan data primer yang diakuisisi secara langsung oleh anggota kelompok di lingkungan Universitas Brawijaya. Data sintetis digunakan sebagai data tambahan untuk mendukung proses training.

Proyek ini menggunakan pendekatan binary image classification, bukan object detection.

## 2. Definisi Kelas

| Kelas | Definisi |
| --- | --- |
| Bersih | Meja kosong atau memiliki barang yang tertata dengan rapi dan tidak terdapat sampah atau barang berserakan. |
| Kotor | Meja dengan barang yang tidak tertata, kertas berserakan, sampah, atau kondisi berantakan sesuai kriteria pelabelan. |

**Catatan:** Keberadaan laptop, buku, atau alat tulis tidak secara otomatis menyebabkan meja diklasifikasikan sebagai Kotor.

## 3. Tujuan Proyek

- Mengembangkan sistem klasifikasi kondisi kebersihan meja belajar.
- Menerapkan teknik Pengolahan Citra Digital pada dataset primer.
- Mengembangkan model Machine Learning klasik dan Deep Learning.
- Membandingkan performa tiga skenario eksperimen.
- Menganalisis pengaruh preprocessing PCD terhadap performa model.
- Menganalisis keberhasilan dan kegagalan prediksi.

## 4. Skenario Eksperimen

| Eksperimen | Pendekatan | Deskripsi |
| --- | --- | --- |
| A | PCD + Handcrafted Features + ML | Klasifikasi menggunakan fitur hasil ekstraksi citra dan algoritma Machine Learning klasik. |
| B | Raw Image + DL | Klasifikasi menggunakan Deep Learning tanpa preprocessing PCD tambahan. |
| C | PCD + DL | Klasifikasi menggunakan Deep Learning dengan preprocessing PCD. |

Evaluasi dilakukan menggunakan metrik berikut:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Perbandingan eksperimen dilakukan menggunakan test set primer yang sama untuk memperoleh hasil evaluasi yang adil.

## 5. Struktur Repository

Struktur repository berikut merupakan target integrasi source code kelompok. Notebook dan hasil eksperimen akan dilengkapi secara bertahap.

```text
desk-cleanliness-detection/
├── .github/
│   └── pull_request_template.md
│
├── data/
│   ├── README.md
│   ├── metadata_template.csv
│   └── splits_template.csv
│
├── docs/
│   ├── GIT_FLOW.md
│   ├── COLAB_GUIDE.md
│   └── DATA_GUIDE.md
│
├── notebooks/
│   ├── 01_EDA_Preprocessing_PCD.ipynb
│   ├── 02_Feature_Extraction_SVM.ipynb
│   └── 04_MobileNetV2_P0_ipnyb.ipynb
│
├── results/
│   ├── figures/
│   └── metrics/
│
├── src/
│   ├── __init__.py
│   └── preprocessing.py
│
├── .gitignore
├── CONTRIBUTING.md
├── README.md
└── requirements.txt
```

### Keterangan Folder

| Folder | Fungsi |
| --- | --- |
| `notebooks/` | Notebook Google Colab untuk EDA, PCD, ML, DL, evaluasi, dan inferensi. |
| `src/` | Source code Python dan fungsi yang dapat digunakan kembali. |
| `data/` | Referensi dataset, metadata, dan pembagian dataset. |
| `results/figures/` | Grafik, visualisasi preprocessing, dan confusion matrix. |
| `results/metrics/` | Hasil evaluasi kuantitatif model. |
| `docs/` | Dokumentasi teknis dan panduan kolaborasi. |
| `.github/` | Konfigurasi dan template Pull Request. |

## 6. Google Drive Bersama

Dataset, model hasil training, dokumentasi akuisisi, dan hasil eksperimen disimpan dalam Google Drive bersama kelompok.

[Google Drive — Computer Vision](https://drive.google.com/drive/folders/1GadVrl6WBVIJjZkpDRe3mhi87sRq3P0w)

```text
Computer Vision/
├── 01_dataset/
│   ├── Raw/
│   ├── EDA[Crop Dataset Raw]/
│   └── Dataset_Split/
│
├── 02_notebook/
│
├── 03_hasil_eksperimen/
│   ├── EDA/
│   ├── PCD/
│   ├── ML/
│   └── DL/
│
├── 04_dokumentasi_akuisisi/
├── 05_presentasi/
├── 06_laporan/
├── Synthetic_QC_Quarantine_20261117/
└── PCD CENTRALIZED.xlsx
```
