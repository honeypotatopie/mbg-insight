# Final QA Report — MBG Insight

Tanggal audit: 2026-12-05. Status hanya **PASS**, **FAIL**, atau **BLOCKED**. PASS diberikan hanya jika validasi benar-benar dijalankan.

**Lingkungan audit:** workspace cloud dengan Python 3.13, pandas 3.0.5, scikit-learn 1.9.1, matplotlib 3.11.2. **Tanpa** torch, transformers, streamlit, plotly, GPU, maupun akses jaringan ke Hugging Face/Kaggle. Karena itu semua butir yang membutuhkan fine-tuning, Hub, atau deployment berstatus BLOCKED, bukan PASS.

| ID | Ketentuan | Status | Validasi yang dijalankan | Hasil | Bukti | Sisa keterbatasan |
|---|---|---|---|---|---|---|
| R1 | Dataset asli & kolom | PASS | Baca CSV, hash, cek kolom | 5.035×9, UTF-8, SHA-256 `a0283b93…` | `assets/eda_baseline_results.json` | Lisensi Kaggle belum terverifikasi (halaman tidak menampilkannya) |
| R2 | Hapus kosong & duplikat | PASS | `prepare_dataset` + assert | 0 kosong, 39 duplikat dihapus → 4.996 | JSON `cleaning_log`; harness notebook | — |
| R3 | Stratified split + seed | PASS | Split 70/15/15 seed 42 | 3.496/750/750, proporsi sama, overlap teks 0 | JSON `split_counts`, `leakage_text_overlap` | 113 baris test (15,1%) dari komentator yang ada di train |
| R4 | Resampling hanya train | PASS | Inspeksi kode `run_experiment` | `oversample()` hanya dipanggil pada `tr` (salinan train) | `notebooks/nama_nim.ipynb` §12 | Belum dieksekusi dengan torch |
| R5 | Test hanya evaluasi akhir | PASS | Inspeksi alur sel | `BEST` & `BEST_BASELINE` ditentukan dari validation sebelum §15 | Notebook §9, §13, §15 | — |
| R6 | EDA | PASS | Skrip + harness notebook dieksekusi | 4 grafik, statistik, contoh per kelas | `assets/*.png`, JSON | Grafik token length baru dibuat saat notebook jalan |
| R7 | Tokenisasi & MAX_LEN | PASS | Notebook dijalankan di Colab | AutoTokenizer memberi AlbertTokenizer (UNK 77,8%), fallback BertTokenizerFast (UNK 0%); MAX_LEN 128 (cakupan 95,52%) | Notebook §7.2–7.3, tokenizer_config.json di HF (BertTokenizer) | — |
| R8 | Imbalance handling | PASS | Eksperimen E0–E5 | Terbaik di E0–E3: E1; model akhir E4 (val Macro F1 0,7677) | Notebook §10, §13 | Beda E4 vs runner-up E5 hanya 0,0077 (noise); run lain memilih E5 |
| R9 | Fine-tuning IndoBERT-lite | PASS | Training di Colab T4 | 6 eksperimen selesai, checkpoint terbaik epoch 4 | Notebook §12 | Satu seed |
| R10 | Metrik uji + CM + analisis minoritas | PASS | Evaluasi uji sekali | Acc 0,8307, Macro F1 0,7379, F1 Netral 0,5714 | Notebook §15–17 | Netral hanya 63 sampel uji |
| R11 | Perbandingan baseline | PASS | Evaluasi uji kedua model | Macro F1 0,7379 vs 0,6461 (+0,0918) | README, notebook §15 | Selisih belum teruji signifikan |
| R12 | Model ke HF Hub publik | PASS | Notebook §19: muat ulang dari Hub tanpa token; riwayat commit Hub dicek | Prediksi identik dengan model lokal 100,0% (run E4); id2label 3 kelas benar | HF Hub, notebook | Hub memuat satu model per run; unggahan terakhir (E4) cocok dengan hasil di notebook |
| R13 | App memuat dari Hub & deploy | PASS | Diuji user pada aplikasi Streamlit publik dengan model asli (positif, negatif, netral, campuran, batch CSV) | Halaman informasi menampilkan model E4, Accuracy 0,8307, Macro F1 0,7379 | https://honeypotatopie-mbg-insight.streamlit.app/ | Perlu dibuka berkala agar tidak tertidur |
| R14 | Kotak teks + tombol | PASS | Smoke test | Jalur normal menghasilkan prediksi + 2 grafik | smoke test | Render visual belum dilihat |
| R15 | Label + peluang 3 kelas | PASS | Smoke test | Pill label, metrik keyakinan, bar 3 kelas | smoke test | Idem |
| R16 | Info sumber, keterbatasan, disclaimer | PASS | Inspeksi teks + smoke test `page_info` | Dataset, sarkasme/slang, "tidak mewakili opini publik" ada | `app.py` | — |
| R17 | Kosong/spasi | PASS | Unit test + smoke test | Pesan "Komentar masih kosong…" | `tests/test_core.py` | — |
| R18 | Sangat pendek | PASS | Unit + smoke | Peringatan + prediksi tetap tampil | tests | — |
| R19 | Sangat panjang | PASS | Smoke (42.000 karakter) | Peringatan + info pemotongan token | smoke test | Pemotongan nyata oleh tokenizer belum dijalankan |
| R20 | Struktur repo | PASS | Pohon berkas | Sesuai §6 + folder tambahan (diizinkan) | repo | `assets/demo.png` belum ada (butuh app ter-deploy) |
| R21 | .gitignore & tanpa bobot | PASS | Inspeksi | venv, cache, *.safetensors, *.bin, .env, secrets, data | `.gitignore` | — |
| R22 | README lengkap | FAIL | Checklist bagian | Hasil E4, tautan Streamlit, HF, GitHub terisi | `README.md` | Tersisa: tautan post LinkedIn dan `assets/demo.png` |
| R23 | Notebook lengkap & reproducible | PASS | Notebook berhasil dijalankan di Colab | 69 sel, output tersimpan; baseline cocok dengan skrip lokal | notebook | Ganti nama berkas ke nama_nim |
| R24 | Presentasi | BLOCKED | — | — | — | Butuh template resmi, data tim, hasil model, dan 3 URL asli untuk QR |
| R25 | LinkedIn | BLOCKED | — | Draf caption disiapkan | `docs/LINKEDIN_DRAFT.md` | Butuh hasil, URL, dan akun user |
| R26 | Training di Colab | PASS | Notebook dijalankan sampai selesai | Output tersimpan, GPU Tesla T4 | notebook | Hasil antar-run sedikit berbeda (lihat keterbatasan §20) |
| R27 | PyTorch + Transformers | PASS | Inspeksi import | Tidak ada TF/Keras | notebook, app | — |
| R28 | Repo GitHub publik | PASS | Repo dibuka di incognito | Repo publik berisi struktur yang diminta | https://github.com/honeypotatopie/mbg-insight | Notebook harus diperbarui ke versi E4 |
| R29 | Python 3.11, tanpa login | BLOCKED | — | — | — | Dipilih di Advanced settings saat deploy |
| R30 | `@st.cache_resource` | PASS | Inspeksi kode | `load_model` didekorasi | `app.py` | — |
| R31 | requirements tanpa TF | PASS | Grep + cek import | 7 paket, semuanya diimpor app | `requirements.txt` | Versi belum di-pin persis; samakan dengan output §2 notebook |
| R32 | Tanpa kredensial | PASS | Regex `hf_[A-Za-z0-9]{20,}` & `api_key=` | Tidak ditemukan | — | Ulangi sebelum push |
| R33 | Model dilatih sendiri | PASS | Inspeksi | Titik awal `indobert-lite-base-p1` (pretrained murni, bukan model sentimen) | notebook §11 | — |
| R34 | Sumber dicantumkan | PASS | Inspeksi | IndoNLU, ALBERT, artikel Medium, dataset | README | — |
| R35 | Anonimisasi | PASS | Inspeksi output | Kolom PII di-drop saat ditampilkan; mention → `@user` | notebook §4, `mbg_core` | — |

| REF | Repo referensi diperiksa & didokumentasikan; tanpa plagiarisme | PASS | `git clone` penuh, baca semua berkas, 21 commit, metadata model Hub | 2 berkas Python dianalisis; 10 keterbatasan terverifikasi; 1 ide diadopsi dengan atribusi; tidak ada kode/hasil yang disalin | `docs/REFERENCE_ANALYSIS.md`, README Acknowledgments | Repo referensi tidak memuat notebook/metrik, sehingga metodologi pelatihannya tidak dapat dinilai dari repo itu sendiri |

## Bug yang ditemukan dan diperbaiki selama QA
1. **CSV satu kolom salah dibaca.** Deteksi pemisah otomatis memilih huruf "t" sebagai delimiter. Perbaikan: sniffer dibatasi ke `, ; \t |`. Ditemukan oleh `test_utf8_bom`.
2. **Berkas biner diterima sebagai CSV** (terbaca lewat latin-1). Perbaikan: deteksi byte NUL atau rasio karakter kontrol. Ditemukan oleh `test_binary_garbage_fails_cleanly`.
3. **`groupby().apply` di pandas 3** menghilangkan kolom pengelompokan sehingga sel contoh komentar crash (`KeyError: 'label'`). Perbaikan: `groupby().sample()`. Ditemukan oleh harness notebook.
4. Argumen `safe_serialization` dihapus dari `save_pretrained` untuk menghindari ketidakcocokan dengan Transformers v5 (default-nya sudah safetensors).

## Bukti eksekusi
- `pytest -q tests` → **30 passed**
- `python scripts/local_eda_baseline.py data/raw/comment_sentiment.csv` → statistik + 4 grafik + baseline
- Harness notebook → sel non-GPU 1, 3–11, 14–17, 25–29, 34 berjalan tanpa error
- `python scripts/smoke/run_stub.py` → 15 skenario app, 0 exception
