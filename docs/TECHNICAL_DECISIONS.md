# Keputusan Teknis — MBG Insight

Setiap keputusan dicatat beserta bukti dan alternatif yang ditolak. Angka berasal dari `assets/eda_baseline_results.json` (hasil eksekusi `scripts/local_eda_baseline.py`).

| # | Keputusan | Alasan / bukti | Alternatif yang ditolak |
|---|---|---|---|
| D1 | Memakai `comment_sentiment.csv` asli tanpa dataset tambahan | PDF 3.1; dataset tersedia dan terverifikasi (SHA-256 `a0283b93…`) | Dataset alternatif (wajib dokumentasi lisensi tambahan, tanpa manfaat jelas) |
| D2 | Label mentah `negative/neutral/positive` dipetakan ke Negatif/Netral/Positif di kolom baru; nama kolom asli tidak diubah | Label asli berbahasa Inggris, PDF memakai istilah Indonesia | Mengganti nama kolom |
| D3 | Dedup berdasarkan teks **setelah** normalisasi, dilakukan **sebelum** split | PDF 3.1; 39 duplikat; mencegah teks yang sama ada di train dan test | Dedup berdasarkan Comment ID saja (hanya 1 duplikat) |
| D4 | Normalisasi minimal (HTML, NFKC, URL, mention → `@user`, peta emoji, pangkas huruf berulang) | 342 baris berisi entitas HTML; emoji muncul di ±800 baris; BERT dilatih pada teks alami | Lowercase manual, stemming, hapus stopword/tanda baca (merusak negasi & nuansa) |
| D5 | Emoji dipetakan ke **nama deskriptif**, bukan kata sentimen | Mempertahankan sinyal tanpa menyuntikkan label buatan sendiri; notebook 7.2 memverifikasi emoji mentah menjadi `[UNK]` | Membuang emoji (cara notebook referensi; 27 baris hanya berisi emoji) |
| D6 | Slang tidak dinormalisasi ke kata baku | Kamus slang yang tidak lengkap berisiko mengubah makna; tokenizer subword cukup tahan variasi ejaan | Kamus normalisasi slang |
| D7 | `MAX_LEN` = kandidat terkecil dengan cakupan ≥95% token | Median 18 kata, p95 90 kata, maks 1.485; biaya attention kuadratik | 512 tetap (cara artikel Medium; boros) |
| D8 | Split stratified 70/15/15, seed 42 | PDF 3.1; Netral hanya 63 sampel di val dan di test | 80/20 tanpa validation (artikel; memilih model di data evaluasi) |
| D9 | Tidak memakai group split per komentator | PDF meminta stratified split; overlap dilaporkan transparan (113 baris test, 15,1%) | StratifiedGroupKFold (menyimpang dari ketentuan) |
| D10 | Baseline TF-IDF kata + karakter + LR, dua varian, dipilih via validation | Karakter n-gram tahan typo/slang; varian `balanced` naik dari Macro F1 0,536 → 0,678 (val) | Naive Bayes (lebih lemah untuk fitur TF-IDF gabungan) |
| D11 | Model utama `indobenchmark/indobert-lite-base-p1` | Disarankan PDF; ±11,7 juta parameter → cepat dan ringan untuk Streamlit Cloud | IndoBERT-base (±10× lebih besar), IndoBERTweet (dicatat sebagai pengembangan) |
| D12 | Tidak memakai model sentimen siap pakai sebagai titik awal | PDF 10.3; artikel Medium justru memulai dari model sentimen jadi (`Aardiiiiy/indobertweet-...-sentiment-analysis`) | Melanjutkan dari model yang sudah dilatih untuk sentimen |
| D13 | Training loop PyTorch eksplisit, bukan `Trainer` | Menunjukkan setiap komponen (scheduler, fp16, clipping, early stopping); kebal perubahan API `TrainingArguments` antara v4 dan v5 | `Trainer` + `WeightedTrainer` (pola notebook referensi; menghindari kemiripan struktur, PDF 10.5) |
| D14 | Eksperimen imbalance E0–E3 terkontrol, lalu E4 (lr) dan E5 (filter confidence) satu per satu di atas yang terbaik | Master prompt: jangan menggabungkan metode tanpa justifikasi; ALBERT sering butuh lr lebih besar; label noise terindikasi | Grid search besar (mahal, rawan overfit ke validation) |
| D15 | Bobot kelas dihitung hanya dari data latih (setelah resampling/filter) | Mencegah kebocoran statistik validation/test | Menghitung dari seluruh data (kebocoran kecil di notebook referensi) |
| D16 | Pemilihan checkpoint dan eksperimen berdasarkan Macro F1 **validation**; test dievaluasi sekali | PDF: data uji hanya untuk evaluasi akhir | Memilih berdasarkan `eval_loss` di data uji (artikel) |
| D17 | Penjelasan prediksi memakai occlusion (hapus satu kata), bukan LIME | Deterministik, tanpa dependensi tambahan, cukup murah untuk model lite di CPU; batasannya dinyatakan di UI | LIME/SHAP (ratusan forward pass per komentar; lambat di Streamlit Cloud) |
| D18 | `mbg_core.py` dipakai bersama oleh notebook (`%%writefile`) dan aplikasi | Menghilangkan *training–serving skew*; dapat diuji tanpa model (30 unit test) | Menyalin fungsi secara manual |
| D19 | Aplikasi membaca `max_len`, label mapping, dan metrik dari repo Hugging Face | Tidak ada angka evaluasi yang ditulis manual di kode | Menulis metrik di app.py |
| D20 | Torch versi CPU di requirements, tanpa TensorFlow | PDF 9.7; ukuran instalasi kecil | Torch CUDA (beberapa GB, gagal di batas sumber daya) |
| D21 | Fitur ringkasan LLM (opsional) belum diimplementasikan | Prioritas: komponen wajib dulu; butuh API key dan biaya. Dashboard menyediakan ringkasan non-LLM (frekuensi kata per sentimen) | — (kandidat pengembangan) |

| D22 | Tidak memakai ONNX/kuantisasi untuk deployment | Model lite ±45 MB fp32; kuantisasi INT8 perlu evaluasi ulang; PDF mensyaratkan PyTorch + Transformers | ONNX + onnxruntime (pola repo referensi notlnss) |
| D23 | Tidak menambah fitur ambil komentar dari tautan YouTube | Bukan ketentuan PDF; butuh API key, kuota, dan mitigasi kebocoran key serta anonimisasi | YouTube Data API (pola repo referensi notlnss) |

Lihat [REFERENCE_ANALYSIS.md](REFERENCE_ANALYSIS.md) untuk analisis lengkap repo referensi.

## Artikel Medium: dipakai vs tidak
Diambil sebagai referensi: alur fine-tuning dengan `AutoModelForSequenceClassification`, titik awal hyperparameter (lr 2e-5, weight decay 0,01, ±5 epoch), dan penyimpanan model ke Hugging Face Hub.
Tidak diikuti: titik awal model sentimen siap pakai (D12), undersampling ke 800 per kelas (membuang ±2.600 data Negatif), split 80/20 tanpa validation (D16), padding statis 512 (D7), dan accuracy sebagai satu-satunya metrik.

## Notebook referensi (Rainda, Week 4): dipakai vs tidak
Notebook ini memakai dataset MBG **yang berbeda** (Neutral mayoritas 71%), jadi angkanya tidak dapat dibandingkan. Ide yang dipakai (ditulis ulang): weighted cross-entropy, dynamic padding, early stopping pada Macro F1. Yang diperbaiki: duplikat dihapus, emoji dipertahankan, ada data uji terpisah yang belum tersentuh, bobot kelas dihitung dari data latih saja, ada baseline, dan `id2label` dikunci sebagai `str`/`int` murni.
