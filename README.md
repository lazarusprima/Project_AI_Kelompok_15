# Sistem Pakar Berbasis Aturan dan Inferensi Logis: Sistem Prioritas Penerimaan Pendidikan Anak

**Mata Kuliah:** Kecerdasan Buatan (KOM1327) — Topik 3  
**Program Studi:** Ilmu Komputer, Sekolah Sains Data, Matematika, dan Informatika, IPB University (2026)  
**Kelompok:** Kelompok 15 (Paralel 1)

| Nama | NIM |
|---|---|
| Lazarus Prima Promuditha | M0403241005 |
| Aaliyah Nofarizki | M0403241011 |
| Syazana Aqila Kiashatina | M0403241058 |
| Jeslyn Angelica Widjaja | M0403241065 |

> **Catatan Akademik:** Proyek ini merupakan **prototipe simulasi akademik** untuk pembelajaran sistem pakar berbasis aturan (*Rule-Based Expert System*) dan penalaran *Forward Chaining*. Hasil klasifikasi (`priority`, `recommend`, `not_recom`) bukan kebijakan resmi dan tidak digunakan sebagai dasar keputusan penerimaan peserta didik di dunia nyata.

---

## 1. Deskripsi Singkat Proyek
Proyek ini mengimplementasikan mesin inferensi **Forward Chaining** secara mandiri dalam Python menggunakan **UCI Nursery Dataset** (12.960 baris, 9 kolom). Dari delapan atribut masukan, tiga atribut (`finance`, `social`, dan `health`) digunakan sebagai kriteria penilaian utama, sedangkan lima atribut lainnya (`parents`, `has_nurs`, `form`, `children`, `housing`) disimpan sebagai fakta awal pendukung (*initial facts*).

Basis pengetahuan terdiri dari:
- **`R1–R8` (Pembentukan Fakta Antara):** Memetakan nilai kategorikal `finance`, `social`, dan `health` menjadi *intermediate facts* (`*_terpenuhi` / `*_tidak_terpenuhi`).
- **`R9–R12` (Klasifikasi Akhir):** Menentukan kategori prioritas:
  - `priority`: 3 dari 3 kriteria terpenuhi
  - `recommend`: 1–2 dari 3 kriteria terpenuhi
  - `not_recom`: 0 dari 3 kriteria terpenuhi
- **`R13` (Uji Konflik Opsional):** Aturan tambahan di luar basis pengetahuan utama (diaktifkan dengan `pakai_r13=True`) untuk menguji mekanisme deteksi konflik (`conflict_detected`).

Penanganan kondisi khusus:
- `on_hold`: Atribut penilaian kosong/tidak lengkap.
- `invalid_input`: Nilai atribut berada di luar domain dataset.
- `conflict_detected`: Dua aturan klasifikasi menghasilkan label akhir berbeda untuk fakta yang sama.
- `no_decision`: Tidak ada aturan klasifikasi akhir yang terpenuhi.

---

## 2. Struktur Folder
```text
ProjectAI/
├── Laporan Proyek Akhir KOM1327 - Kelompok 15 (P1) - Sistem Prioritas Penerimaan Pendidikan Anak.pdf   # Laporan proyek akhir final
├── Proyek_Kecerdasan_Buatan.ipynb                                                                     # Notebook utama (dapat dijalankan ulang dari awal–akhir)
├── souce/                                                                                             # Kumpulan literatur/referensi pendukung
└── README.md                                                                                          # Dokumentasi proyek & panduan reproduksi
```

---

## 3. Sumber Data & Reproduksibilitas
- **Dataset:** UCI Nursery Dataset (Rajkovic, 1989)
- **Tautan Resmi:** https://archive.ics.uci.edu/dataset/76/nursery
- **DOI:** `10.24432/C5P88W`
- **Ukuran Data:** 12.960 baris, 9 kolom (`0` *missing values*, `0` baris duplikat).
- **Random Seed:** `RANDOM_SEED = 42` (digunakan untuk pengambilan sampel acak pada Kasus 5, menghasilkan baris indeks `10476`).

### Cara Mengambil Data
1. Unduh dataset dari halaman UCI Machine Learning Repository (`nursery.zip` / `nursery.data`).
2. Jika menggunakan Google Colab, unggah `nursery.zip` ke Google Drive atau langsung ke sesi Colab sesuai petunjuk pada sel awal notebook `Proyek_Kecerdasan_Buatan.ipynb`.
3. Jika dijalankan secara lokal, letakkan `nursery.zip` di direktori yang sama dengan notebook dan sesuaikan path pembacaan file.

---

## 4. Kebutuhan Library & Cara Menjalankan

### Prasyarat
- Python 3.8+
- Pustaka yang digunakan:
  - `pandas`
  - `matplotlib`
  - Modul standar Python: `zipfile`, `collections`, `time`, `random`

Instalasi pustaka (jika dijalankan secara lokal):
```bash
pip install pandas matplotlib jupyter
```

### Langkah Eksekusi
1. Buka `Proyek_Kecerdasan_Buatan.ipynb` melalui Google Colab atau Jupyter Notebook lokal.
2. Jalankan seluruh sel secara berurutan (**Runtime -> Run all**).
3. Notebook akan mengekstrak dataset, melakukan audit data, menjalankan **5 kasus normal** dan **4 kondisi khusus**, mengeksekusi inferensi pada **12.960 data**, serta menampilkan visualisasi distribusi klasifikasi.

---

## 5. Ringkasan Hasil Eksperimen
- **5 Kasus Normal:** `100% success` (`priority`, `recommend`, `not_recom`) dengan rata-rata waktu inferensi murni **0,0231 ms**.
- **4 Kondisi Khusus:** Seluruh skenario (`on_hold`, `invalid_input`, `conflict_detected` via `R13`, dan `no_decision`) tertangani sesuai rancangan.
- **Eksekusi Penuh (12.960 data):**
  - Status `success`: **12.960 data (100%)**
  - `recommend`: **9.360 data (72,22%)**
  - `priority`: **2.880 data (22,22%)**
  - `not_recom`: **720 data (5,56%)**
  - Rata-rata waktu inferensi murni: **0,0193 ms/data**
- **Verifikasi Konsistensi (ID3):** Ekstraksi 9 cabang aturan pohon keputusan ID3 (`D1–D9`) terbukti 100% ekuivalen dengan himpunan aturan `R1–R12`.

---

## 6. Pengungkapan Penggunaan AI Generatif
Sesuai ketentuan akademik KOM1327, AI generatif dimanfaatkan secara terbatas sebagai alat bantu peninjauan tata bahasa, penyelarasan struktur laporan, dan perapihan dokumentasi. Seluruh perancangan basis pengetahuan, implementasi kode Python, eksekusi eksperimen, serta verifikasi hasil dilakukan dan dipahami sepenuhnya oleh seluruh anggota Kelompok 15.
