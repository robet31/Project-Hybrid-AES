# Project Hybrid — Automated Essay Scoring (BGE-M3 + IndoELECTRA)

Repository publik berisi **source code**, **dataset**, dan **snapshot hasil running** untuk eksperimen *Automated Essay Scoring* (AES) pada esai siswa PNUP 300 (KANIP + SMK Krian 1).

Eksperimen membandingkan tiga pendekatan: embedding semantik BGE-M3 yang dibekukan, adaptasi IndoELECTRA (frozen / LoRA / partial / full fine-tuning), dan kombinasi keduanya lewat feature fusion serta late fusion.

## Ringkasan

| Item | Keterangan |
|---|---|
| Metrik utama | Quadratic Weighted Kappa (QWK) |
| Metrik pendukung | MAE, RMSE, akurasi tepat, akurasi ±1 |
| Validasi | Nested grouped cross-validation 5 outer × 5 inner, dikelompokkan per siswa |
| Seleksi model | Inner-OOF pool, tanpa kebocoran ke outer fold |
| Inference statistik | Bootstrap 10.000 per siswa, interval 95%, koreksi Holm |
| Seed | 42 |
| Sampel | 260 esai, 10 butir soal, skor total 0–100 |

## Struktur Repository

```
.
├── src/                  # Source code notebook untuk ketiga skenario
│   ├── Skenario_1_BGE-M3_Frozen_AES_v7.ipynb
│   ├── Skenario_2_IndoELECTRA_AES_v7.ipynb
│   └── Skenario_3_Hybrid_BGE-M3_IndoELECTRA_AES_v7.ipynb
├── hasil-running/        # Notebook + export HTML hasil run utama terbaru
│   ├── skenario-1-bge-m3-frozen.{ipynb,html}
│   ├── skenario-2-indoelectra.{ipynb,html}
│   └── skenario-3-hybrid-bge-m3-indoelectra.{ipynb,html}
└── dataset/
    └── Dataset Gabungan KANIP + SMK Krian 1 (Clean v2).xlsx
```

## Tiga Skenario

| Skenario | Source | Pendekatan |
|---|---|---|
| 1 — BGE-M3 Frozen | [`src/Skenario_1_BGE-M3_Frozen_AES_v7.ipynb`](src/Skenario_1_BGE-M3_Frozen_AES_v7.ipynb) | BGE-M3 sebagai ekstraktor embedding beku 1.024 dimensi + Ridge; backbone tidak di-fine-tune |
| 2 — IndoELECTRA | [`src/Skenario_2_IndoELECTRA_AES_v7.ipynb`](src/Skenario_2_IndoELECTRA_AES_v7.ipynb) | Frozen, LoRA q/v r8, partial top-2, dan full fine-tuning; jalur `e2e` (direct head) dan `feat` (adapted feature + Ridge) |
| 3 — Hybrid | [`src/Skenario_3_Hybrid_BGE-M3_IndoELECTRA_AES_v7.ipynb`](src/Skenario_3_Hybrid_BGE-M3_IndoELECTRA_AES_v7.ipynb) | BGE-M3 selalu frozen, digabung dengan IndoELECTRA via feature concatenation + Ridge (`feat`) atau weighted prediction (`late`) |

File di `src/` adalah versi source code ringkas untuk masing-masing skenario. File di `hasil-running/` memuat snapshot hasil run utama terbaru beserta tabel perbandingan dan uji berpasangan.

## Dataset

`dataset/Dataset Gabungan KANIP + SMK Krian 1 (Clean v2).xlsx`

- Sheet: `Dataset Gabungan`
- 260 baris data (tanpa header), 74 kolom
- 10 butir soal esai bertema poster dan berita (bahasa Indonesia)
- Label: `Total Nilai (100)`
- Kolom identitas: `Timestamp`, `ID`, `Nama Sekolah`
- Versi sudah dibersihkan (`Clean v2`)

## Hasil Utama (snapshot run terbaru)

Model terbaik per skenario berdasarkan QWK pooled outer-OOF:

| Skenario | Model | QWK | CI 95% | MAE | RMSE |
|---|---|---|---|---|---|
| 1 | `S1_BGE_Ridge` | 0,6508 | 0,5731–0,7086 | 0,9229 | 1,2179 |
| 2 | `S2_partial_top2_feat` | 0,6557 | 0,5701–0,7214 | 0,9097 | 1,2132 |
| 3 | `S3_lora_qv_r8_late` | 0,6604 | 0,5780–0,7236 | 0,8959 | 1,2172 |

Catatan: peringkat di tabel bersifat **deskriptif**. Klaim signifikansi harus dibaca dari tabel uji berpasangan dengan koreksi Holm (`p Holm < 0,05`), bukan selisih QWK mentah. Detail seluruh kandidat dan uji Holm ada di notebook `hasil-running/`.

## Cara Menjalankan

1. Buka salah satu notebook di `src/` di Kaggle atau Google Colab (GPU disarankan untuk IndoELECTRA/BGE-M3).
2. Jalankan Bagian 0 untuk install dependensi, lalu pastikan file dataset tersedia di path yang diharapkan notebook.
3. Jalankan seluruh sel secara berurutan. Notebook akan membangun grouped CV, baseline Ridge, ekstraksi embedding, eksperimen adaptasi per outer fold, agregasi OOF, dan ekspor artefak.
4. Untuk melihat angka publik yang sudah tervalidasi, buka file HTML di `hasil-running/` — tidak perlu menjalankan ulang notebook.

Dependensi utama: `pandas`, `numpy`, `scikit-learn`, `torch`, `transformers`, `peft`, `sentence-transformers` (BGE-M3), `scipy`, `matplotlib`, `seaborn`.

## Catatan Reproduksi

- Angka pada bagian akhir notebook `hasil-running/` adalah **snapshot dari run utama terbaru**, disalin apa adanya dari source implementasi AES v7. Menjalankan ulang notebook akan menghasilkan tabel baru di folder output; angkanya dapat berbeda mengikuti lingkungan dan versi pustaka.
- Strategi *leakage-safe*: pemilihan alpha/selector hanya memakai inner-OOF, evaluasi akhir memakai pooled outer-OOF.
- Seed ditetapkan 42 dan bootstrap per siswa sebanyak 10.000 iterasi.

## Lisensi

MIT — silakan pakai untuk riset dan referensi akademik. Jika memakai dataset atau hasil ini, cantumkan sumber repository ini.
