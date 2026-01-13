<div align="center">

  <img src="https://capsule-render.vercel.app/render?type=waving&color=auto&height=250&section=header&text=Sentiment%20Analysis%20MBKM&fontSize=50&animation=fadeIn" width="100%" />

  # 📊 Analisis Sentimen Persepsi Publik: Program MBKM
  **Studi Kasus: Twitter (X) menggunakan Algoritma Support Vector Machine (SVM)**

  <p align="center">
    <a href="#-deskripsi-proyek">Deskripsi</a> •
    <a href="#-alur-penelitian">Alur</a> •
    <a href="#-hasil-visualisasi">Visualisasi</a> •
    <a href="#-teknologi">Teknologi</a>
  </p>

  [![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org)
  [![Scikit-Learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
  [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
</div>

---

## 📝 Deskripsi Proyek
Proyek ini melakukan analisis sentimen terhadap opini masyarakat mengenai kebijakan **Merdeka Belajar Kampus Merdeka (MBKM)**. Data diambil dari Twitter dan diklasifikasikan menggunakan **SVM** untuk mendapatkan tingkat akurasi yang optimal dalam membedakan opini positif dan negatif.

> **Penulis:** [Dion Andrawan Ardan](https://github.com/dionfmipauho)  
> **Pembimbing 1 :** Dr. Mukhsar, S.Si., M.Si  
> **Pembimbing 2 :** Dr. Gusti Ngurah Adhi Wibawa, S.Si., M.Si

---

## ⚙️ Alur Penelitian
Prosedur pengolahan data dirancang secara sistematis untuk menjamin validitas hasil:

| Tahap | Aktivitas | Deskripsi |
| :-- | :-- | :-- |
| 01 | **Data Acquisition** | Crawling data Twitter menggunakan API |
| 02 | **Preprocessing** | Cleaning, Filtering, & Stopword Removal |
| 03 | **Labeling** | Pelabelan data (Positif & Negatif) |
| 04 | **Feature Engineering** | Pembobotan kata menggunakan TF-IDF |
| 05 | **Classification** | Pemodelan menggunakan Kernel SVM |

---

## 📈 Hasil Visualisasi

### ☁️ Analisis Kata (WordCloud)
Visualisasi kata yang paling sering muncul untuk masing-masing sentimen:

<table border="0">
 <tr>
    <td><b align="center">Sentimen Positif</b></td>
    <td><b align="center">Sentimen Negatif</b></td>
 </tr>
 <tr>
    <td><img src="https://github.com/dionfmipauho/SENTIMEN-ANALISIS-SVM/blob/main/DATA%20SET/Public/output.png?raw=true" width="400"></td>
    <td><img src="https://github.com/dionfmipauho/SENTIMEN-ANALISIS-SVM/blob/main/DATA%20SET/Public/output1.png?raw=true" width="400"></td>
 </tr>
</table>

### 📊 Performa Model
Evaluasi model menunjukkan stabilitas antara *Training* dan *Cross-Validation*:

<p align="center">
  <img src="https://github.com/dionfmipauho/SENTIMEN-ANALISIS-SVM/blob/main/DATA%20SET/Public/output2.png?raw=true" width="700" alt="Evaluation Plot" />
</p>

---

## 🛠️ Teknologi & Library
Kumpulan *tools* yang digunakan dalam pengembangan aplikasi:

* **Core:** `Python 3.x`
* **Data Science:** `Pandas`, `NumPy`
* **Machine Learning:** `Scikit-learn`
* **NLP:** `NLTK`, `Sastrawi` (Indonesian Stemmer)
* **Visualisasi:** `Matplotlib`, `Seaborn`, `WordCloud`

---

## 📧 Kontak & Kontribusi
Jika Anda memiliki pertanyaan atau ingin berkolaborasi, silakan hubungi saya:

<p align="left">
<a href="https://github.com/dionfmipauho"><img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" /></a>
<a href="mailto:emailanda@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

---
<div align="center">
  <sub>Dibuat oleh Dion Andrawan Ardan</sub>
</div>
