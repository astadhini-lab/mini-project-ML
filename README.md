Berikut isi README.md-nya, tinggal salin. Saya pakai blok empat backtick supaya blok kode di dalamnya tidak terpotong.

````markdown
# Prediksi Keselamatan Penumpang Titanic

Mini project mata kuliah **Pembelajaran Mesin (INF10037)**, Praktikum 12: Model dan Framework Machine Learning Berbasis Python.
Program Studi Pendidikan Informatika, Fakultas Sains dan Teknologi, Universitas PGRI Sumatera Barat.

Aplikasi web sederhana yang memprediksi peluang selamat seorang penumpang Titanic berdasarkan data tiket dan data diri, memakai model Random Forest (scikit-learn) yang dibungkus dengan Streamlit atau Gradio.

## Anggota Kelompok

| Nama | NIM | Peran |
|---|---|---|
| ........................ | ........................ | ........................ |
| ........................ | ........................ | ........................ |

## Tujuan

1. Membangun model klasifikasi dalam satu `Pipeline` (praproses + model) dan membandingkannya dengan baseline.
2. Menyimpan model beserta objek praprosesnya dengan `joblib` agar aplikasi tidak perlu menulis ulang praproses.
3. Membuat antarmuka web yang menerima masukan pengguna dan menampilkan prediksi beserta peluangnya.

## Sumber Data

- Dataset **Titanic** (`train.csv`) dari repositori [ageron/handson-ml2](https://github.com/ageron/handson-ml2/tree/master/datasets/titanic).
- Target: `Survived` (0 = tidak selamat, 1 = selamat).
- Fitur: `Pclass`, `Sex`, `Age`, `SibSp`, `Parch`, `Fare`, `Embarked`.

## Struktur Repositori

```
mini-project-ml/
├── README.md              # dokumentasi proyek
├── requirements.txt       # daftar pustaka beserta versinya
├── notebook/              # notebook eksplorasi dan pelatihan
├── app_streamlit.py       # aplikasi web (Streamlit)
├── app_gradio.py          # aplikasi web alternatif (Gradio)
└── model_titanic.joblib   # model terlatih (pipeline lengkap)
```

## Model

| Komponen | Keterangan |
|---|---|
| Praproses numerik | `SimpleImputer(strategy="median")` pada `Pclass`, `Age`, `SibSp`, `Parch`, `Fare` |
| Praproses kategorikal | `SimpleImputer(strategy="most_frequent")` + `OneHotEncoder` pada `Sex`, `Embarked` |
| Model | `RandomForestClassifier(n_estimators=300, max_depth=6, random_state=42)` |
| Evaluasi | Cross-validation 5-fold |

| Model | Akurasi CV 5-fold |
|---|---|
| Baseline (isi, mis. Logistic Regression) | ........ |
| Random Forest | ± 0,822 |

## Instalasi

Pastikan Python 3.10 atau lebih baru sudah terpasang.

```bash
# 1. Clone repositori
git clone https://github.com/<username>/mini-project-ml.git
cd mini-project-ml

# 2. (Opsional) buat virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Pasang dependensi
pip install -r requirements.txt
```

## Cara Menjalankan

**Streamlit** (dijalankan dari terminal, Anaconda Prompt, atau VS Code):

```bash
streamlit run app_streamlit.py
```

Aplikasi akan terbuka otomatis di peramban (biasanya `http://localhost:8501`).

**Gradio** (alternatif, cocok untuk Google Colab):

```bash
python app_gradio.py
```

Di Colab, gunakan `demo.launch(share=True)` untuk mendapat tautan publik sementara.

**Melatih ulang model** (jika `model_titanic.joblib` belum ada): jalankan notebook di folder `notebook/`, khususnya bagian Kegiatan 6, hingga berkas `model_titanic.joblib` terbentuk di folder yang sama dengan aplikasi.

## Cara Memakai Aplikasi

1. Isi data penumpang: kelas tiket, jenis kelamin, usia, harga tiket, jumlah saudara/pasangan, jumlah orang tua/anak, dan pelabuhan keberangkatan.
2. Klik **Prediksi**.
3. Aplikasi menampilkan peluang selamat dan kesimpulan model (selamat / tidak selamat, dengan ambang 50%).

Contoh: masukan bawaan (kelas 3, pria, usia 28, Fare 14,45, pelabuhan S) menghasilkan peluang selamat sekitar **10,9%**.

## Keterbatasan

- Model dilatih pada data historis yang kecil (± 891 penumpang), sehingga prediksi hanya mencerminkan pola dalam data tersebut dan **bukan kepastian**.
- Data tidak mencakup semua penumpang dan memuat nilai kosong (misalnya `Age`) yang diisi dengan imputasi, sehingga dapat menimbulkan bias.
- Model hanya memakai 7 fitur; faktor lain yang berpengaruh pada keselamatan tidak tercakup.
- Aplikasi ini untuk tujuan pembelajaran, bukan untuk pengambilan keputusan nyata.

## Teknologi

Python, scikit-learn, pandas, joblib, Streamlit, Gradio.

## Referensi

- Buku Ajar Pembelajaran Mesin (2026), Bab 9.
- Géron, A. (2019). *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow*.
- Dokumentasi: [scikit-learn](https://scikit-learn.org), [Streamlit](https://docs.streamlit.io), [Gradio](https://gradio.app).
````

Yang perlu Anda sesuaikan: tabel anggota kelompok, hasil baseline, dan `<username>` pada perintah `git clone`.
