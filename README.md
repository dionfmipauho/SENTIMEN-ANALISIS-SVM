# 📊 Analisis Sentimen: Persepsi Publik Terhadap Program MBKM di Twitter

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Machine_Learning-SVM-orange?style=for-the-badge" alt="SVM" />
  <img src="https://img.shields.io/badge/NLP-Natural_Language_Processing-blue?style=for-the-badge" alt="NLP" />
</p>

---

## 📝 Deskripsi Proyek
Proyek ini bertujuan untuk menganalisis persepsi publik di platform Twitter mengenai program **Merdeka Belajar Kampus Merdeka (MBKM)**. Dengan menggunakan algoritma **Support Vector Machine (SVM)**, data diklasifikasikan ke dalam sentimen positif dan negatif untuk memahami respon masyarakat secara mendalam.

**Disusun Oleh:** **Dion Andrawan Ardan**

---

## 👨‍🏫 Tim Pembimbing
| Pembimbing 1 | Pembimbing 2 |
| :--- | :--- |
| **Dr. Mukhsar, S.Si., M.Si** | **Dr. Gusti Ngurah Adhi Wibawa, S.Si., M.Si** |

---

## 🛠️ Alur Penelitian
Penelitian ini dilakukan melalui beberapa tahapan sistematis untuk memastikan akurasi model:

- [x] **Crawling Data:** Pengambilan data dari Twitter API.
- [x] **Preprocessing:** Pembersihan data (Cleaning, Case Folding, Tokenizing).
- [x] **Filtering:** Seleksi data relevan.
- [x] **Pelabelan:** Pemberian label sentimen pada dataset.
- [x] **Visualisasi:** Pembuatan WordCloud untuk melihat kata kunci dominan.
- [x] **Data Splitting:** Pembagian data menjadi *Training* dan *Testing*.
- [x] **TF-IDF:** Pembobotan kata untuk ekstraksi fitur.
- [x] **SVM Modeling:** Implementasi algoritma Support Vector Machine.

---

## 📈 Hasil Analisis & Visualisasi

### ☁️ WordCloud Sentimen
Visualisasi kata-kata yang paling sering muncul berdasarkan kategori sentimen:

| **Sentimen Positif** | **Sentimen Negatif** |
| :---: | :---: |
| ![Positif](https://github.com/dionfmipauho/SENTIMEN-ANALISIS-SVM/blob/main/DATA%20SET/Public/output.png?raw=true) | ![Negatif](https://github.com/dionfmipauho/SENTIMEN-ANALISIS-SVM/blob/main/DATA%20SET/Public/output1.png?raw=true) |

### 📊 Evaluasi Model
Berikut adalah grafik perbandingan antara **Training Score** dan **Cross Validation Score** untuk mengukur performa model SVM yang dikembangkan:

<p align="center">
  <img src="https://github.com/dionfmipauho/SENTIMEN-ANALISIS-SVM/blob/main/DATA%20SET/Public/output2.png?raw=true" width="80%" alt="Evaluation Score" />
</p>

---

## 🚀 Teknologi yang Digunakan
* **Bahasa:** Python
* **Library:** Scikit-Learn, NLTK, Pandas, Matplotlib, Sastrawi.
* **Platform:** Twitter (X) Data Source.

---
<p align="center">
  © 2024 Dion Andrawan Ardan - Analisis Sentimen MBKM
</p>
