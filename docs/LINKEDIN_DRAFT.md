# Draf Postingan LinkedIn

> Isi bagian dalam [KURUNG SIKU] dengan angka dan tautan asli dari notebook dan deployment. Jangan posting sebelum semuanya terisi. Lampirkan tangkapan layar atau video singkat demo aplikasi.

---

Bagaimana warganet merespons program Makan Bergizi Gratis (MBG)? Membaca ribuan komentar satu per satu tidak efisien dan rentan bias. Karena itu saya membangun **MBG Insight**, aplikasi analisis sentimen berbasis Transformer untuk komentar YouTube berbahasa Indonesia.

🔍 **Data**: 4.996 komentar unik dari dataset *Indonesian YouTube Comments: MBG Program* (dzikriraihan, Kaggle). Datanya tidak seimbang: 69% Negatif, 23% Positif, dan hanya 8% Netral.

🧠 **Pendekatan**: fine-tuning IndoBERT-lite (`indobenchmark/indobert-lite-base-p1`) dengan PyTorch dan Hugging Face Transformers. Saya membandingkan beberapa strategi penanganan ketidakseimbangan kelas (class weighting dan oversampling) dan memilih yang terbaik berdasarkan Macro F1 di data validasi.

📊 **Hasil pada data uji**: Macro F1 [X,XXX] dan Accuracy [X,XXX], dibandingkan baseline TF-IDF + Logistic Regression dengan Macro F1 0,646. [Satu kalimat temuan utama, misalnya kelas mana yang paling sulit dan mengapa.]

⚠️ **Catatan jujur**: label dataset dihasilkan secara otomatis dan seluruh komentar berasal dari satu video, sehingga hasilnya **tidak mewakili opini publik secara keseluruhan**.

💻 Aplikasinya bisa menganalisis satu komentar (lengkap dengan kata yang paling berpengaruh) maupun ribuan komentar dari CSV, dengan dashboard ringkasan.

🔗 Coba aplikasinya: [URL STREAMLIT]
📂 Kode: [URL GITHUB]

Proyek ini merupakan bagian dari **Cyber Academy Divisi Artificial Intelligence, CPS Laboratory**.

#NLP #IndoBERT #SentimentAnalysis #MachineLearning #HuggingFace #Streamlit #DataScience
