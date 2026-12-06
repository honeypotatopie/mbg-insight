# 🍱 MBG Insight

**Analisis Sentimen Opini Publik terhadap Program Makan Bergizi Gratis Berbasis Transformer**
Proyek Akhir I · Cyber Academy Divisi Artificial Intelligence · CPS Laboratory

MBG Insight mengklasifikasikan komentar YouTube berbahasa Indonesia tentang program Makan Bergizi Gratis (MBG) ke dalam tiga kelas sentimen: **Negatif**, **Netral**, dan **Positif**. Model yang dipakai adalah IndoBERT-lite yang di-fine-tune sendiri. Model diterbitkan ke Hugging Face Hub dan dipakai oleh aplikasi web Streamlit.

> ⚠️ Hasil prediksi **tidak mewakili keseluruhan opini publik**. Model dilatih dari komentar satu video YouTube yang labelnya dihasilkan secara otomatis (lihat [Keterbatasan](#keterbatasan)).

## Latar belakang
Lembaga kajian kebijakan publik perlu memantau respons masyarakat terhadap program MBG. Ribuan komentar warganet tidak efisien dibaca secara manual dan rentan bias pembaca. Sistem klasifikasi sentimen otomatis membantu memetakan pola kritik dan dukungan dengan cepat dan konsisten.

**Tujuan.** Membangun model klasifikasi sentimen tiga kelas dengan Macro F1 sebagai metrik utama, membandingkannya dengan baseline, lalu menerbitkannya sebagai aplikasi web publik.

## Demo
Aplikasi Streamlit: https://honeypotatopie-mbg-insight.streamlit.app

<p>
<img src="assets/demo.png" width="48%" alt="Prediksi komentar Positif">
<img src="assets/demo_2.png" width="48%" alt="Prediksi komentar Negatif">
</p>
<p>
<img src="assets/demo_3.png" width="48%" alt="Prediksi komentar Netral">
<img src="assets/demo_4.png" width="48%" alt="Prediksi komentar campuran">
</p>
<p>
<img src="assets/demo_dashboard.png" width="48%" alt="Dashboard analisis massal dari CSV">
<img src="assets/demo_model_info.png" width="48%" alt="Halaman informasi model">
</p>

Fitur aplikasi: analisis satu komentar (label, tingkat keyakinan, peluang tiap kelas, kata berpengaruh), analisis massal dari CSV dengan dashboard dan unduhan hasil, serta halaman informasi model dan keterbatasannya.

## Dataset
| Atribut | Keterangan |
|---|---|
| Nama | Indonesian YouTube Comments: MBG Program |
| Penyusun | dzikriraihan |
| Tautan | https://www.kaggle.com/datasets/dzikriraihan/indonesian-youtube-comments-mbg-program |
| Berkas | `comment_sentiment.csv` (5.035 baris × 9 kolom; SHA-256 `a0283b93…956fba`) |
| Kolom | `Cleaned Comment` (masukan), `Sentiment` (label) |
| Lisensi | CC0: Public Domain (sesuai keterangan di halaman Kaggle) |
| Tanggal akses | 2026-12-06 |

**Catatan anonimitas:** dataset memuat nama dan ID komentator. Kolom tersebut tidak dipakai sebagai fitur, tidak ditampilkan di output publik, dan berkas data tidak disimpan di repositori ini.

### Ringkasan EDA (data asli)
| | Negatif | Netral | Positif | Total |
|---|---|---|---|---|
| Setelah pembersihan | 3.446 (68,98%) | 420 (8,41%) | 1.130 (22,62%) | 4.996 |
| Train / Val / Test | 2.412 / 517 / 517 | 294 / 63 / 63 | 790 / 170 / 170 | 3.496 / 750 / 750 |

- 39 komentar duplikat dihapus. Ada 342 baris berisi entitas HTML yang di-decode saat normalisasi.
- Rasio kelas terbesar:terkecil 8,2:1. Model yang selalu menebak "Negatif" sudah mencapai accuracy ~69% tetapi Macro F1 hanya 0,27. Karena itu Macro F1 dijadikan metrik utama.
- Median panjang komentar 18 kata (p95: 90 kata). Komentar Netral jauh lebih pendek (median 9 kata) dibanding Negatif (20) dan Positif (18).
- Seluruh komentar berasal dari **1 video** dengan 4.431 komentator.
- Label tampaknya dihasilkan model otomatis (ada kolom `Confidence Score`). Sebanyak 452 baris memiliki confidence < 0,6, dan rata-rata confidence kelas neutral hanya 0,778.

![Distribusi sentimen](assets/sentiment_distribution.png)
![Panjang per sentimen](assets/length_by_sentiment.png)

## Metodologi
1. **Preprocessing minimal yang ramah BERT** ([`mbg_core.normalize_text`](mbg_core.py)): decode entitas HTML, NFKC, hapus URL, mention → `@user`, emoji yang sering muncul → nama deskriptif, huruf berulang ≥4 dipangkas jadi 3. **Tanpa** stemming, tanpa penghapusan stopword (kata negasi tetap utuh), tanpa penghapusan tanda baca. Fungsi yang sama dipakai notebook dan aplikasi.
2. **Pembersihan:** validasi label → buang teks kosong → buang duplikat → split stratified 70/15/15 (seed 42). Tidak ada teks yang tumpang tindih antar split.
3. **Panjang token maksimal** ditentukan dari distribusi token IndoBERT: kandidat terkecil yang mencakup ≥95% komentar.
4. **Baseline:** TF-IDF (kata 1–2 gram + karakter 2–5 gram) + Logistic Regression, tanpa bobot dan `balanced`.
5. **Fine-tuning `indobenchmark/indobert-lite-base-p1`** (ALBERT, ±11,7 juta parameter) dengan training loop PyTorch: AdamW (lr 2e-5; 5e-5 pada E4, weight decay 0,01), scheduler linear + warmup 10%, fp16, gradient clipping 1,0, batch 32, maksimal 5 epoch, early stopping patience 2 pada Macro F1 validation.
6. **Eksperimen ketidakseimbangan kelas** (dipilih berdasarkan validation): E0 tanpa penanganan, E1 weighted CE `balanced`, E2 weighted CE akar, E3 random oversampling (hanya train). Lalu di atas yang terbaik: E4 lr 5e-5, E5 buang silver label confidence < 0,6 dari train. Model akhir adalah **E4** (Macro F1 validation tertinggi, 0,7677).
7. **Evaluasi sekali pada data uji**: Accuracy, Macro F1, Confusion Matrix, F1 per kelas, dan analisis kesalahan.

## Hasil evaluasi (data uji, n = 750)
| Model | Accuracy | Macro F1 | F1 Negatif | F1 Netral | F1 Positif |
|---|---|---|---|---|---|
| Majority class | 0,6893 | 0,2720 | 0,8161 | 0,0000 | 0,0000 |
| TF-IDF + LR (tanpa bobot) | 0,7973 | 0,5396 | 0,8748 | 0,0845 | 0,6595 |
| TF-IDF + LR (balanced) ← dipilih via validation | 0,7653 | 0,6461 | 0,8452 | 0,4306 | 0,6626 |
| **IndoBERT-lite (fine-tuned, E4)** | 0,8307 | 0,7379 | 0,8863 | 0,5714 | 0,7560 |

Baseline dan IndoBERT dievaluasi pada data uji yang sama (750 komentar, dievaluasi sekali setelah model dipilih lewat validation). IndoBERT dilatih di Colab (Tesla T4) dengan seed 42.

**Temuan utama (dan batasannya):**
- IndoBERT-lite unggul atas baseline terbaik: Macro F1 +0,0918 dan Accuracy +0,0654. Ini hasil satu run dengan satu seed dan Netral hanya 63 sampel uji; selisihnya belum diuji signifikansinya. Pada run lain dengan seed yang sama (model E5), Macro F1 uji 0,6806 (+0,0345 atas baseline), jadi besar keunggulannya tidak stabil antar-run.
- Macro F1 validation (0,7677) lebih tinggi daripada uji (0,7379). Selisih ini wajar karena E4 dipilih dari 6 konfigurasi yang dibandingkan di validation, dan beda E4 dengan runner-up E5 hanya 0,0077.
- Kelas Netral tetap terlemah (F1 0,5714, presisi dan recall sama-sama 0,5714, n = 63): model cenderung menebak Netral untuk komentar sangat pendek.
- Kesalahan terbanyak: Positif→Negatif (38), Negatif→Positif (35), Netral→Negatif (23). Error rate komentar dengan confidence silver label < 0,6 adalah 46,0% (n = 63) berbanding 9,4% untuk confidence ≥ 0,9, jadi sebagian error kemungkinan berasal dari noise label, bukan dari model.
- Komentar sangat pendek (≤ 3 kata) paling sulit: error 36,4% (n = 44).
- Komentar dengan negasi justru tidak lebih sulit (error 10,2% vs 16,9% keseluruhan).
- Skor mengukur kesesuaian dengan silver label, bukan kebenaran sentimen sebenarnya.

Confusion matrix IndoBERT-lite pada data uji:

![Confusion matrix IndoBERT-lite](assets/confusion_matrix.png)

Confusion matrix baseline TF-IDF + LR (balanced):

![Baseline confusion matrix](assets/baseline_confusion_matrix.png)

## Struktur repositori
```
mbg-insight/
├── app.py                 # aplikasi Streamlit
├── mbg_core.py            # preprocessing & logika inti (dipakai notebook dan app)
├── requirements.txt
├── README.md
├── .gitignore
├── .streamlit/config.toml # tema & pengaturan (secrets TIDAK di-commit)
├── notebooks/Muhammad_Zehan_Royyan_Wahyudi_103012500281.ipynb
├── assets/                # grafik EDA, confusion matrix, statistik dataset
├── scripts/               # skrip EDA/baseline lokal, builder notebook, smoke test app
├── tests/test_core.py     # 30 unit test logika inti
└── docs/                  # rencana, keputusan teknis, checklist, laporan QA
```

## Cara menjalankan
**Melatih ulang model:** buka `notebooks/Muhammad_Zehan_Royyan_Wahyudi_103012500281.ipynb` di Google Colab (GPU T4), simpan token Hugging Face sebagai secret `HF_TOKEN`, lalu *Run all*.

**Menjalankan aplikasi secara lokal (Python 3.11):**
```bash
git clone https://github.com/honeypotatopie/mbg-insight.git
cd mbg-insight
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export HF_REPO_ID=perkedelkentang/mbg-indobert       # Windows: set HF_REPO_ID=...
streamlit run app.py
```
**Tes:** `pip install pytest scikit-learn && pytest -q`

## Keterbatasan
- **Bukan representasi opini publik**: data berasal dari satu video YouTube.
- **Silver label**: label dataset dihasilkan model otomatis yang tidak terdokumentasi, sehingga metrik mengukur kesesuaian dengan label tersebut, bukan dengan penilaian manusia.
- Sarkasme, bahasa gaul, dan sentimen campuran sulit dikenali. Kelas Netral memiliki data paling sedikit.
- Sekitar 15% baris data uji ditulis oleh komentator yang juga muncul di data latih.

## Tautan terkait
- Hugging Face Hub: https://huggingface.co/perkedelkentang/mbg-indobert
- Repositori GitHub: https://github.com/honeypotatopie/mbg-insight
- Postingan LinkedIn: https://lnkd.in/p/gJM_MeCw

## Acknowledgments
- Repositori [notlnss/Youtube_MBG_Sentiment_Analysis](https://github.com/notlnss/Youtube_MBG_Sentiment_Analysis) dipakai sebagai referensi implementasi. Tidak ada kode maupun hasil eksperimen yang disalin. Satu ide yang diadopsi: tabel hasil analisis massal diurutkan menurut tingkat keyakinan. Analisis lengkap dan pelajaran yang diambil (misalnya tidak menampilkan exception mentah, membaca label dari config model, dan menyembunyikan nama penulis komentar) ada di [docs/REFERENCE_ANALYSIS.md](docs/REFERENCE_ANALYSIS.md).

## Referensi
- Wilie, B. et al. (2020). *IndoNLU: Benchmark and Resources for Evaluating Indonesian Natural Language Understanding.* AACL-IJCNLP. Model: https://huggingface.co/indobenchmark/indobert-lite-base-p1
- Lan, Z. et al. (2020). *ALBERT: A Lite BERT for Self-supervised Learning of Language Representations.* ICLR.
- Rizky Dwi. *Fine-Tuning BERT for Sentiment and Emotion Analysis for Indonesian Sociopolitical Issues.* Medium. Dipakai sebagai referensi metodologi umum; perbedaannya dijelaskan di [docs/TECHNICAL_DECISIONS.md](docs/TECHNICAL_DECISIONS.md).
