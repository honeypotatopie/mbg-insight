# Requirements Checklist & Traceability Matrix

Sumber: TUGAS_AKHIR.pdf, Proyek Akhir I (MBG Insight), halaman 1–8 dan 17–18. Ketentuan FireVision tidak dipakai. Status akhir tiap butir ada di [FINAL_QA_REPORT.md](FINAL_QA_REPORT.md).

| ID | Ketentuan (sumber PDF) | Implementasi | Metode validasi |
|---|---|---|---|
| R1 | Dataset utama `comment_sentiment.csv`, input `Cleaned Comment`, label `Sentiment` (§3.1) | `mbg_core.prepare_dataset`, notebook §3–4 | SHA-256 dicetak; kolom diperiksa |
| R2 | Hapus baris kosong & duplikat sebelum split (§3.1) | `prepare_dataset` | Assert di notebook §6; log `duplicates_removed=39` |
| R3 | Stratified split dengan seed tetap (§3.1) | `mbg_core.stratified_split`, notebook §8 | Tabel proporsi per split; assert tanpa overlap |
| R4 | Resampling hanya di data latih (§3.1) | `oversample(train_df)` di `run_experiment` | Pemeriksaan kode: val/test tidak pernah melewati `oversample` |
| R5 | Data uji hanya untuk evaluasi akhir (§3.1) | Notebook §15 dijalankan sekali; pemilihan di §13 via validation | Urutan sel; `BEST` ditentukan sebelum test |
| R6 | EDA: jumlah data, distribusi label, panjang teks, contoh tiap label (§4a) | Notebook §5, `scripts/local_eda_baseline.py`, `assets/*.png` | Grafik dan angka dari eksekusi |
| R7 | Preprocessing: tokenisasi & panjang maksimal teks (§4b) | Notebook §7.2–7.3 (`MAX_LEN` dari cakupan ≥95%) | Output cakupan token |
| R8 | Penanganan ketidakseimbangan kelas (§2, §4c) | Notebook §10–12 (E0–E5) | Tabel perbandingan Macro F1 validation |
| R9 | Fine-tuning Transformer Indonesia, disarankan `indobert-lite-base-p1` (§4d) | Notebook §11–12 | Log training per epoch |
| R10 | Evaluasi Macro F1, Accuracy, Confusion Matrix di data uji + analisis kelas minoritas (§2, §4e) | Notebook §15–17 | Classification report, `confusion_matrix.png`, tabel error |
| R11 | Perbandingan dengan baseline (kriteria penilaian 2) | Notebook §9, §14–15; README | Tabel hasil |
| R12 | Bobot model + tokenizer ke Hugging Face Hub publik (§4f, §9.3) | Notebook §18–19 | Muat ulang dari Hub tanpa token; prediksi identik ≥98% |
| R13 | App Streamlit memuat model dari Hub, diterbitkan di Streamlit Community Cloud (§4g) | `app.py` (`load_model`) | Uji di URL publik |
| R14 | App: kotak teks + tombol analisis (§5a) | `page_single` | Smoke test |
| R15 | App: label + peluang setiap kelas (§5b) | `page_single` (pill + bar chart 3 kelas) | Smoke test |
| R16 | App: info sumber data, keterbatasan (sarkasme, slang), pernyataan tidak mewakili opini publik (§5c) | `page_info`, sidebar | Pemeriksaan teks |
| R17 | App: teks kosong/spasi → pesan informatif (§5) | `core.check_input` | `tests/test_core.py`, smoke test |
| R18 | App: teks sangat pendek → pesan informatif (§5) | `check_input` (peringatan < 3 kata) | Unit + smoke test |
| R19 | App: teks sangat panjang dipotong sesuai max tokenizer (§5) | `truncation=True, max_length=max_len` + info | Smoke test (6.000 token → info) |
| R20 | Struktur repo sesuai §6; nama `mbg-insight` | Folder repo | Pemeriksaan pohon berkas |
| R21 | Bobot model tidak di GitHub; `.gitignore` berisi venv, cache, model, kredensial (§6a–b) | `.gitignore` | Pemeriksaan isi |
| R22 | README memuat bagian wajib (§6) | `README.md` | Checklist bagian |
| R23 | Notebook: seluruh proses, reproducible, output tampil, markdown tiap tahap, sel "Tautan Proyek", nama `nama_nim.ipynb` (§7.1) | `notebooks/nama_nim.ipynb` | Run all di Colab |
| R24 | Presentasi 13–15 slide, template resmi, 3 QR teruji (§7.2) | — | Pindai QR |
| R25 | Postingan LinkedIn publik sesuai §8 | `docs/LINKEDIN_DRAFT.md` | Tautan postingan |
| R26 | Training di Colab/Kaggle (§9.1) | Notebook (metadata GPU T4) | Run di Colab |
| R27 | PyTorch + Transformers (§9.2) | Notebook, `app.py` | Import |
| R28 | Repo GitHub publik (§9.4) | — | URL |
| R29 | Python 3.11, akses publik tanpa login (§9.5) | Setelan deploy | Uji incognito |
| R30 | `@st.cache_resource` untuk pemuatan model (§9.6) | `app.load_model` | Pemeriksaan kode |
| R31 | `requirements.txt` hanya pustaka terpakai, tanpa TensorFlow (§9.7) | `requirements.txt` | Grep + cek import |
| R32 | Tidak ada kredensial di kode/notebook/README (§9.8) | Colab Secrets / Streamlit Secrets | Pindai regex token |
| R33 | Model dilatih sendiri (§10.3) | Notebook §11–12 dari model pretrained murni | Pemeriksaan `MODEL_NAME` |
| R34 | Sumber kode/referensi dicantumkan (§10.4) | README §Referensi, TECHNICAL_DECISIONS | Pemeriksaan teks |
| R35 | Data media sosial dianonimkan (§3.2e, praktik baik) | `PII_COLS` disembunyikan; mention → `@user` | Pemeriksaan output |
