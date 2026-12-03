# Analisis Sentimen Ulasan Gojek di Google Play Store

Project Akhir **Text Mining dan NLP** – Topik 1: *Sentiment Classification + Topic Modeling*.

**Kelompok:** 1  |  **Dosen pengampu:** Dr. Irene Realyta Halldy Trosi Tangkawarouw, ST., MISD.  |  **Semester Ganjil 2026/2027**

| No | Nama Anggota | NIM |
|---|---|---|
| 1 | Moh. Rizky Lauma | 24210126 |
| 2 | Wanly Figel Taula | 23210122 |
| 3 | Muh Reza Hanggara | 24210050 |
| 4 | Okta Kobandaha | 23210006 |

**Repository:** https://github.com/Lauma-Rizky/analisis-sentimen-gojek.git

## Ringkasan
- **Data:** 850 ulasan Gojek → **654** ulasan setelah pembersihan (duplikat teks dibuang).
- **Label:** dari rating (1–2 negatif, 3 netral, 4–5 positif) → {'negatif': 274, 'netral': 43, 'positif': 337}.
- **Pipeline:** normalisasi + slang → stopword (negasi dipertahankan) → stemming → TF-IDF (1–2 gram) → NB / Complement NB / Logistic Regression / Linear SVM (GridSearchCV 5-fold, macro-F1) → LDA pada ulasan negatif.
- **Hasil (data uji, n=131):**

| Model | Accuracy | Macro-F1 |
|---|---|---|
| Lexicon (baseline) | 0.573 | 0.489 |
| Multinomial NB **(terpilih via CV)** | 0.794 | 0.550 |
| Complement NB | 0.756 | 0.528 |
| Logistic Regression | 0.809 | 0.560 |
| Linear SVM | 0.809 | 0.558 |

  Klasifikasi biner (positif vs negatif): accuracy 0.862, macro-F1 0.861.
  Kelas **netral** hampir tidak terprediksi (hanya 43 contoh) – lihat bagian keterbatasan di laporan.

## Struktur repository
```
├── Analisis_Sentimen_Gojek.ipynb   # satu-satunya file kode: seluruh pipeline, fungsi preprocessing, dan demo prediksi
├── requirements.txt
├── data/
│   ├── GojekAppReview...Cleaned850.xlsx   # data mentah
│   ├── gojek_reviews_parsed.csv           # hasil parsing (tanpa userName)
│   └── gojek_reviews_clean.csv            # hasil preprocessing
├── models/
│   ├── best_sentiment_model.joblib        # pipeline TF-IDF + klasifier terbaik
│   └── stem_vocab.json                    # kamus korpus untuk stemmer
├── figures/                        # semua grafik (PNG)
├── docs/                           # pernyataan kejujuran akademik, laporan PDF/DOCX, slide
└── outputs/                        # results.json, daftar kesalahan, konflik rating-vs-teks
```

## Cara menjalankan
```bash
pip install -r requirements.txt
jupyter notebook Analisis_Sentimen_Gojek.ipynb      # lalu Run All; demo prediksi ada di sel paling akhir
```
Di **Google Colab**: (a) buka `Analisis_Sentimen_Gojek.ipynb` lalu Run All dan unggah file Excel saat diminta, atau
(b) clone repository: `!git clone <URL-REPOSITORY>`, `%cd <nama-folder>`, `!pip install -r requirements.txt`, lalu Run All.

## Catatan teknis
- Berkas Excel menyimpan tiap ulasan sebagai satu string CSV dalam satu kolom; notebook mem-*parse*-nya dengan regex.
- Stemmer yang dipakai adalah stemmer berbasis aturan imbuhan dengan validasi kamus korpus (kelas `IndoStemmer` di dalam notebook),
  karena pembuatan awal dilakukan tanpa akses internet untuk memasang Sastrawi. Jika ingin memakai **Sastrawi**:
  `pip install Sastrawi`, lalu ganti pemanggilan stemmer dengan `StemmerFactory().create_stemmer().stem(...)`.
  Angka hasil dapat sedikit berbeda.
- Seed acak tetap (`SEED=42`) sehingga hasil dapat direproduksi.
- Kolom `userName` tidak disertakan pada data hasil olahan.
