# Klasifikasi Gambar Sampah (8 Kategori)

Proyek tim untuk **Data Science Competition Gelar Rasa 2026**: memprediksi kategori sampah dari gambar, dengan data latih yang tidak memiliki label.

Kategori: `glass`, `paper`, `electronic`, `metal`, `plastic`, `cardboard`, `textile`, `foodwaste`.

## Dataset

Dataset kompetisi berisi 1.920 gambar latih (tanpa label) dan 480 gambar uji. Dataset tidak disertakan di repository ini.

## Pipeline (sesuai notebook)

1. **Prapemrosesan:** padding menjadi persegi, resize 224×224, dan normalisasi ImageNet.
2. **Pseudo-label:** fitur ResNet50, PCA 96 komponen, K-Means 240 klaster, lalu tiap klaster dipetakan secara manual ke 8 kategori.
3. **Ekstraksi fitur:** gabungan DINOv2 ViT-S/14, ConvNeXt-Small, dan ResNet50 (3.968 dimensi), direduksi dengan PCA menjadi 1.022 komponen (95,01% variansi).
4. **Ensemble:** pendekatan klaster (55%), SVM RBF (25%), MLP (10%), dan Logistic Regression (10%), dengan Stratified 5-Fold.
5. **Test-Time Augmentation:** gambar asli, flip horizontal, flip vertikal, dan rotasi 90°.

## Hasil

| Penilaian kompetisi | Nilai |
|---|---|
| Leaderboard Kaggle | 65,33 dari 70 |
| Total nilai (termasuk juri) | 87,83 dari 100 |

Kesesuaian *out-of-fold* tiap model terhadap pseudo-label:

| Model | Kesesuaian | Macro F1 |
|---|---|---|
| SVM RBF | 81,88% | 81,79% |
| MLP | 81,25% | 81,22% |
| Logistic Regression | 77,19% | 77,08% |

Angka ini **bukan akurasi terhadap label asli**, karena pembandingnya adalah pseudo-label hasil pemetaan klaster. Skor 100% pada ensemble di notebook tidak dipakai sebagai hasil, karena salah satu komponennya adalah pemetaan klaster yang juga membentuk label tersebut.

## Keterbatasan

- Data latih tidak memiliki label asli.
- Pemetaan klaster dilakukan manual, sehingga bisa mengandung kesalahan.
- Notebook memakai path lokal dan file cache fitur, sehingga perlu disesuaikan sebelum dijalankan ulang.

## Laporan

Laporan analisis menjelaskan versi awal pipeline (ResNet50, PCA, dan K-Means). Notebook memuat pengembangan yang lebih baru.

## Tim Jarvis

- Nazwa Alifa Rahmadhani
- Surya Adi Saputra
- Tomy

## Struktur Repository

```
├── README.md
├── notebooks/DSC2026_Notebook_01.ipynb
└── reports/DSC2026_Laporan_Jarvis.pdf
```
