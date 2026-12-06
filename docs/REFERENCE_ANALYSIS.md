# Reference Analysis — notlnss/Youtube_MBG_Sentiment_Analysis

**Repositori:** https://github.com/notlnss/Youtube_MBG_Sentiment_Analysis (branch `main`)
**Diperiksa:** 2026-12-05, dengan `git clone` penuh ke direktori terpisah (`reference_project/`) tanpa modifikasi.
**Cakupan pemeriksaan:** seluruh berkas, 21 commit, dan metadata model Hugging Face yang dirujuk aplikasinya (`notlnss/mbg-sentiment-indobert-onnx`, lewat API publik Hub).

Semua temuan di bawah merujuk ke berkas dan baris yang nyata. Hal yang tidak ada di repositori ditulis **"tidak ada"**, bukan diasumsikan.

## 1. Gambaran proyek
Aplikasi Streamlit yang menerima **tautan video YouTube**, mengambil komentar publik lewat YouTube Data API v3, membersihkan teks, lalu memprediksi sentimen setiap komentar (Negative/Neutral/Positive) dengan model IndoBERT berformat ONNX terkuantisasi yang diunduh dari Hugging Face Hub. Hasilnya diringkas dalam persentase, pie chart, bar chart, dan tabel yang bisa difilter.

## 2. Struktur repositori
```
Youtube_MBG_Sentiment_Analysis/
├── .devcontainer/devcontainer.json   # Codespaces, image Python 3.11, auto `streamlit run app.py`
├── MbgSentiment2.py   (358 baris)    # versi aplikasi yang lebih baru
├── app.py             (298 baris)    # versi lama; entry point di devcontainer
├── README.md          (1 baris: judul saja)
└── requirements.txt                  # streamlit, transformers, optimum[onnxruntime], onnxruntime,
                                      # huggingface_hub, google-api-python-client, pandas, numpy, plotly
```
**Tidak ada:** notebook pelatihan, dataset, skrip preprocessing/training/evaluasi, aset visualisasi, `.gitignore`, metrik, confusion matrix, dan dokumentasi metodologi.

Riwayat commit: 21 commit pada 9–11 September 2026 oleh satu penulis, Rainda Akmal Ghazali Kamsin. Hampir semuanya mengubah UI `app.py`. `MbgSentiment2.py` ditambahkan belakangan (commit `07be7b6`) sebagai versi yang sudah di-refactor.

**Keterkaitan dengan notebook yang diunggah sebelumnya** (`Rainda_Akmal_Ghazali_K_2603_Week4BD_LAS26.ipynb`): nama penulisnya sama, dan beberapa detail cocok:
- Fungsi `clean_text` di aplikasi memakai pola regex yang sama dengan sel preprocessing notebook.
- `LABEL_NAMES = ["Negative","Neutral","Positive"]` cocok dengan urutan `LabelEncoder` di notebook.
- `MAX_LEN = 128` sama.
- Model di Hub berarsitektur `BertForSequenceClassification`, cocok dengan `indobert-base-p1` di notebook.

Kemungkinan besar notebook itulah sumber model aplikasi ini, tetapi repositori tidak menyatakannya secara eksplisit.

## 3. Metodologi aktual (berdasarkan kode)
| Tahap | Implementasi | Lokasi |
|---|---|---|
| Pengambilan data | YouTube Data API v3 `commentThreads.list`, `order="relevance"`, maks 50–2.000 komentar (slider), hanya komentar level atas | `fetch_youtube_comments` |
| Preprocessing | Hapus URL, hapus mention, hapus `#`, huruf berulang ≥3 → 2, **hapus semua karakter di luar `[a-zA-Z0-9\s.,!?'"-]`** (emoji & huruf non-ASCII hilang), rapikan spasi | `clean_text` |
| Tokenisasi | `AutoTokenizer`, `truncation=True`, `max_length=128`, padding per batch 16 | `predict_sentiment` |
| Model | `ORTModelForSequenceClassification` dari `notlnss/mbg-sentiment-indobert-onnx`. Isi repo Hub: `model_quantized.onnx`, `config.json`, `label_mapping.json`, tokenizer, `vocab.txt`; ±125 MB; **tanpa model card** | `load_model_and_tokenizer` + Hub API |
| Output | Softmax NumPy → label, confidence | `softmax_np`, `predict_sentiment` |
| Visualisasi | `st.metric` persentase per kelas, peringatan bila negatif ≥30%, pie + bar Plotly, tabel difilter & diurutkan menurut confidence | bagian UI |

## 4. Pemrosesan dataset
Tidak dapat dinilai dari repositori ini, karena tidak ada dataset, EDA, penanganan missing/duplikat, pelabelan, maupun pembagian data. Satu-satunya pemrosesan teks adalah `clean_text` saat inferensi. (Pemrosesan saat pelatihan dibahas di [TECHNICAL_DECISIONS.md](TECHNICAL_DECISIONS.md) bagian notebook referensi.)

## 5. Arsitektur model
Dari `config.json` di Hub: `BertForSequenceClassification`, diekspor ke ONNX dan dikuantisasi (`model_quantized.onnx`, `ort_config.json`). Base model, data latih, dan metrik **tidak dinyatakan** di repo maupun di Hub. Docstring di kedua berkas aplikasi menyebut "ensemble IndoBERT (5-fold)", tetapi kode `predict_sentiment` memakai **satu model** ("single model, tanpa ensemble"). Dokumentasi dan implementasi tidak konsisten.

## 6. Metodologi evaluasi
**Tidak ada** di repositori: tidak ada accuracy, precision, recall, F1, confusion matrix, baseline, maupun analisis kesalahan.

## 7. Kelebihan
1. **Use case yang konkret**: analisis langsung dari tautan YouTube, cocok untuk pemantau opini.
2. **Deployment efisien**: ONNX terkuantisasi dengan onnxruntime menghindari dependensi PyTorch di server dan mempercepat inferensi CPU.
3. **Model dimuat dari Hub** dengan `@st.cache_resource`, dan bobot model tidak disimpan di GitHub.
4. **Inferensi berkelompok** (batch 16) dengan padding dinamis.
5. Versi `MbgSentiment2.py` menyimpan hasil di `st.session_state`, sehingga hasil tidak hilang saat filter diubah, dan memakai `st.secrets` untuk API key.
6. Pratinjau judul dan thumbnail video sebelum analisis.

## 8. Keterbatasan dan bug yang terverifikasi
| # | Temuan | Bukti | Dampak |
|---|---|---|---|
| L1 | **Bug alur kontrol di `app.py`**: blok "Detail Komentar" (baris 283–298) berada di dalam `if analyze_button:`, tetapi di luar cabang yang mendefinisikan `df_comments` | Indentasi 4 spasi pada baris 285, sedangkan definisi `df_comments` ada di cabang `else` | Jika tombol ditekan tanpa API key/link, muncul `st.error`, lalu `NameError` (traceback ke pengguna). Mengubah filter memicu rerun dan seluruh hasil hilang. Bug ini sudah diperbaiki di `MbgSentiment2.py`, tetapi devcontainer masih menjalankan `app.py` |
| L2 | **Pesan error menampilkan exception mentah**: `f"... Detail: {e}"` | `app.py` baris 212, 226; `MbgSentiment2.py` baris 263, 278 | Traceback/teks teknis tampil ke pengguna. `HttpError` dari google-api-python-client biasanya memuat URL permintaan, yang berisi parameter `key=`. Ini **berpotensi** membocorkan API key milik pemilik aplikasi yang disimpan di secrets ke siapa pun yang memicu error (belum diuji langsung karena butuh API key) |
| L3 | **Data pribadi ditampilkan**: kolom `author` (nama akun YouTube) tampil di tabel | baris tabel `display_df` | Bertentangan dengan prinsip anonimisasi data media sosial (PDF 3.2e) |
| L4 | **Preprocessing membuang emoji dan semua karakter non-ASCII** | `NON_STANDARD_CHAR_PATTERN` | Sinyal sentimen dari emoji hilang. Komentar yang hanya berisi emoji menjadi kosong dan dibuang diam-diam |
| L5 | **Urutan label di-hardcode** (`LABEL_NAMES`), tidak dibaca dari `config.id2label` | baris 32 | Jika urutan saat ekspor berbeda, semua label tertukar tanpa error. Repo Hub juga menyimpan `label_mapping.json`, tetapi aplikasi tidak memakainya |
| L6 | Docstring "ensemble 5-fold" vs kode single model | baris 8 vs 131 | Dokumentasi menyesatkan |
| L7 | `st.secrets.get(...)` tanpa penanganan saat secrets tidak ada | `MbgSentiment2.py` baris 193 | Bisa error saat dijalankan lokal tanpa `secrets.toml` (tergantung versi Streamlit) |
| L8 | Regex `extract_video_id` pertama (`(?:v=|\/)([0-9A-Za-z_-]{11})`) mencocokkan 11 karakter setelah `/` mana pun | `extract_video_id` | Tautan non-video, misalnya ID kanal, bisa salah dianggap ID video |
| L9 | Tidak ada validasi teks pendek/panjang, tidak ada informasi keterbatasan model, tidak ada sumber data di UI | seluruh UI | Bila dinilai dengan PDF §5 MBG Insight: tidak ada kotak teks + tombol untuk satu komentar (§5a) dan tidak ada panel informasi/keterbatasan (§5c) |
| L10 | README hanya judul, tanpa `.gitignore` maupun model card | struktur repo | Sulit direproduksi atau diaudit |

## 9. Potensi perbaikan
- Simpan hasil di `session_state` dan hapus `app.py` lama (L1). Jangan pernah menampilkan `str(e)` (L2). Sembunyikan atau hash nama penulis (L3).
- Pertahankan emoji (dipetakan ke teks) (L4). Baca `id2label` dari config (L5).
- Tambahkan model card berisi data, metrik, dan keterbatasan (L10). Tambahkan validasi input dan panel informasi (L9).

## 10. Ide yang relevan untuk MBG Insight
| Ide dari referensi | Keputusan | Alasan |
|---|---|---|
| Menyimpan hasil di `st.session_state` agar tidak hilang saat filter berubah | **Sudah ada** di MBG Insight (`st.session_state["batch"]`), ditulis independen | — |
| Mengurutkan tabel menurut confidence | **Diadopsi** (tabel dashboard kini diurutkan menurut `keyakinan`, menurun) | Komentar yang paling meyakinkan dibaca lebih dulu; perubahan kecil tanpa risiko |
| ONNX + kuantisasi dinamis untuk deployment | **Tidak diadopsi saat ini** | Model lite hanya ±11,7 juta parameter (±45 MB fp32), sehingga manfaatnya kecil. Kuantisasi INT8 bisa menggeser prediksi dan harus dievaluasi ulang di data uji. PDF mensyaratkan PyTorch + Transformers. Dicatat sebagai pengembangan |
| Analisis langsung dari tautan YouTube | **Tidak diadopsi saat ini, dicatat sebagai pengembangan** | Bukan ketentuan PDF. Butuh API key server-side dengan mitigasi L2, kuota API, dan anonimisasi penulis (L3). Fitur unggah CSV sudah memenuhi kebutuhan analisis massal |
| Peringatan saat negatif ≥30% | **Tidak diadopsi** | Ambang arbitrer. Dataset MBG sendiri 69% negatif, sehingga peringatan akan selalu muncul tanpa makna |
| Membaca label dari `config.id2label`, menyembunyikan exception, anonimisasi | **Sudah ada** di MBG Insight (pelajaran dari L2, L3, L5) | — |

## Tabel perbandingan
| Komponen | Proyek referensi (temuan aktual) | Ketentuan resmi (PDF) | Implementasi MBG Insight |
|---|---|---|---|
| Dataset | Tidak ada di repo. Inferensi memakai komentar live dari YouTube API | `comment_sentiment.csv` (Kaggle, dzikriraihan) | Dataset resmi, 5.035 → 4.996 baris setelah dedup, hash diverifikasi |
| Preprocessing | `clean_text` saat inferensi: hapus URL/mention/`#`, huruf berulang → 2, **buang emoji & non-ASCII** | Hapus kosong & duplikat, tokenisasi, panjang maksimal | Normalisasi minimal (HTML, NFKC, URL, mention → `@user`, emoji → nama), negasi utuh, satu fungsi untuk training & app |
| EDA | Tidak ada | Jumlah data, distribusi label, panjang teks, contoh per label | Lengkap + panjang per kelas, analisis silver label, overlap komentator |
| Model | `BertForSequenceClassification` ONNX terkuantisasi; base model & pelatihan tidak didokumentasikan | Transformer Indonesia, disarankan `indobert-lite-base-p1`, dilatih sendiri | `indobert-lite-base-p1` di-fine-tune dengan training loop PyTorch |
| Imbalance handling | Tidak terlihat di repo | Wajib | Eksperimen terkontrol E0–E5, dipilih via Macro F1 validation |
| Evaluasi | Tidak ada | Macro F1, Accuracy, Confusion Matrix di data uji + analisis kelas minoritas | Lengkap + baseline TF-IDF/LR + analisis kesalahan kuantitatif & kualitatif |
| Aplikasi web | Streamlit: input tautan YouTube, ringkasan %, pie/bar, tabel. Tanpa input satu komentar & panel keterbatasan | Streamlit: kotak teks + tombol, label + peluang, panel info & keterbatasan, edge case | Streamlit: satu komentar + kata berpengaruh, unggah CSV + dashboard + unduh, panel info model, 15 skenario edge case diuji |
| Deployment | Model di HF Hub (tanpa model card). Devcontainer Codespaces. Status Streamlit Cloud tidak tercantum | HF Hub publik + Streamlit Community Cloud, Python 3.11 | HF Hub dengan model card, metrik & config. Streamlit Cloud (menunggu akun pengguna) |

## Validasi orisinalitas
- **Tidak ada kode yang disalin.** MBG Insight ditulis sebelum repositori ini diperiksa. Pola yang mirip (memuat model dengan `@st.cache_resource`, `session_state`, pie/bar Plotly) adalah pola standar Streamlit, bukan turunan kode referensi.
- **Tidak ada hasil eksperimen yang dipakai.** Repositori referensi memang tidak memuat metrik.
- Satu ide yang diadopsi (urutan tabel menurut confidence) dicantumkan di README bagian Acknowledgments.
