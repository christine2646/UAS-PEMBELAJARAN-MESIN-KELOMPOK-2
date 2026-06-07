# Analisis Komparatif Ekstraksi Fitur Deep Learning dan Handcrafted terhadap Performa Model SVM dan XGBoost untuk Klasifikasi Penyakit Kulit

## Nama Anggota:
## 1. Christine Aprilia Putri (24031554046)
## 2. Nadia Kaila (24031554109)

## Dataset

Skin Disease Image Dataset

## Deskripsi Proyek

Proyek ini mengimplementasikan sistem klasifikasi penyakit kulit berbasis pengolahan citra digital dan machine learning untuk mengidentifikasi lima jenis penyakit kulit, yaitu Nail Psoriasis, SJS-TEN, Vitiligo, Acne, dan Hyperpigmentation. Klasifikasi penyakit kulit merupakan salah satu permasalahan penting di bidang kesehatan karena banyak penyakit memiliki karakteristik visual yang serupa, sehingga proses diagnosis secara manual memerlukan waktu dan keahlian khusus dari tenaga medis.

Penelitian ini membandingkan tiga pendekatan ekstraksi fitur yang berbeda. Pendekatan pertama menggunakan fitur tradisional berupa kombinasi Gray Level Co-occurrence Matrix (GLCM), Local Binary Pattern (LBP), dan Histogram of Oriented Gradients (HOG) untuk menangkap karakteristik tekstur, pola lokal, dan bentuk lesi kulit. Pendekatan kedua menggunakan fitur deep learning yang diekstraksi dari model pre-trained EfficientNetB0, sedangkan pendekatan ketiga menggunakan EfficientNetB5 yang memiliki kapasitas representasi fitur lebih besar.

Fitur yang dihasilkan dari masing-masing pendekatan kemudian diklasifikasikan menggunakan dua algoritma klasifikasi, yaitu Support Vector Machine (SVM) dan Extreme Gradient Boosting (XGBoost). SVM dipilih karena kemampuannya dalam membangun hyperplane optimal pada data berdimensi tinggi, sedangkan XGBoost dipilih karena mampu menangani hubungan non-linear dan menghasilkan performa yang tinggi pada berbagai permasalahan klasifikasi.

Melalui enam kombinasi eksperimen yang diuji, penelitian ini bertujuan untuk menemukan kombinasi ekstraksi fitur dan algoritma klasifikasi yang memberikan performa terbaik berdasarkan metrik accuracy, precision, recall, dan F1-score. Selain itu, dilakukan analisis menggunakan confusion matrix dan learning curve untuk mengevaluasi kemampuan klasifikasi serta generalisasi model terhadap data yang digunakan.
