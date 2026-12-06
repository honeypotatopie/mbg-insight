# Project Plan — MBG Insight

## Status per fase
| Fase | Status | Keterangan |
|---|---|---|
| 1. Audit & riset | ✅ Selesai | PDF, dataset, artikel Medium, dan notebook referensi dianalisis ([TECHNICAL_DECISIONS](TECHNICAL_DECISIONS.md)) |
| 2. Akuisisi data | ✅ Selesai | Dataset asli diperiksa; lisensi Kaggle belum terlihat |
| 3. EDA | ✅ Selesai | Grafik di `assets/` |
| 4. Preprocessing & split | ✅ Selesai | `mbg_core.py`; MAX_LEN dihitung di Colab |
| 5. Baseline | ✅ Selesai | Macro F1 uji 0,6461 (TF-IDF + LR balanced) |
| 6–8. Imbalance, fine-tuning, evaluasi | ⏳ Kode siap, perlu dijalankan di Colab | Workspace pengembangan tidak punya GPU/transformers |
| 9. Interpretabilitas | ✅ Kode siap | Occlusion di notebook §17 dan aplikasi |
| 10. Hugging Face Hub | ⏳ Perlu akun user | Notebook §19 |
| 11. Aplikasi Streamlit | ✅ Kode siap & smoke-tested | Perlu model di Hub |
| 12–13. GitHub & deploy | ⏳ Perlu akun user | Langkah di bawah |
| 14. Notebook final | ⏳ Run all di Colab | — |
| 15. Presentasi | ⏳ Perlu template resmi & data tim | — |
| 16. LinkedIn | ⏳ Draf siap | `LINKEDIN_DRAFT.md` |

## Langkah yang harus dijalankan pemilik akun (urut)

### 1. Fine-tuning di Google Colab (±20–30 menit)
1. Buka https://colab.research.google.com → *Upload* → `notebooks/nama_nim.ipynb`.
2. *Runtime → Change runtime type → T4 GPU*.
3. Buat token di https://huggingface.co/settings/tokens (jenis **Write**). Di Colab, klik ikon 🔑 *Secrets* → tambah `HF_TOKEN`, aktifkan *Notebook access*.
4. *Runtime → Run all*. Jika `kagglehub` gagal, unggah `comment_sentiment.csv` saat diminta.
5. Periksa: SHA-256 cocok, tabel eksperimen di §13, hasil uji di §15, dan pesan "Prediksi identik" di §19.
6. *File → Download → .ipynb* (beserta output). Ganti nama menjadi `namaanda_nim.ipynb`. Unduh juga folder `outputs/assets` (terutama `confusion_matrix.png` dan `training_history.png`).

### 2. GitHub
```bash
cd mbg-insight
git init && git add . && git commit -m "MBG Insight: initial commit"
git branch -M main
git remote add origin https://github.com/<username>/mbg-insight.git
git push -u origin main
```
Pastikan repositori **Public**. Salin `confusion_matrix.png` dan `training_history.png` dari Colab ke `assets/`, lalu ganti notebook dengan versi ber-output.

### 3. Streamlit Community Cloud
1. https://share.streamlit.io → *Create app* → pilih repo `mbg-insight`, branch `main`, file `app.py`.
2. *Advanced settings* → **Python 3.11** → *Secrets*: `HF_REPO_ID = "<username-hf>/mbg-indobert"`.
3. Deploy. Ubah subdomain menjadi `mbg-insight-<nama>` jika diinginkan.
4. Uji dari jendela **incognito**: satu komentar, input kosong, satu kata, teks sangat panjang, unggah CSV, unduh hasil, halaman informasi model.
5. Ambil tangkapan layar → `assets/demo.png`. Isi semua tautan di README dan sel "Tautan Proyek".

### 4. LinkedIn & presentasi
- Lengkapi `LINKEDIN_DRAFT.md` dengan angka asli dan tautan, lalu posting dengan visibilitas **Anyone**.
- Presentasi dibuat setelah poin 1–3 selesai, karena slide 9 butuh hasil asli dan slide 12 butuh tiga URL asli untuk QR.

## Yang dibutuhkan untuk menyelesaikan sisa pekerjaan
1. Output notebook setelah *Run all* (berkas .ipynb ber-output, atau minimal tabel §13, laporan §15, dan confusion matrix).
2. Template presentasi resmi Cyber Academy (merah/hitam, .pptx).
3. Nama, NIM, foto, dan peran setiap anggota tim (slide 2).
4. Tiga URL final: Streamlit, GitHub, dan postingan LinkedIn.
