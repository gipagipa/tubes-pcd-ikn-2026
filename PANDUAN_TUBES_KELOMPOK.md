# Panduan Kerja Kelompok — Tugas Besar Pengolahan Citra Digital (PCD)
**Semester Gasal 2026/2027 · Program Studi Informatika ITK**

Dokumen ini disusun sebagai acuan bersama untuk **3 anggota kelompok** agar seluruh tahapan, pembagian tugas, alur *coding* di Google Colab + GitHub, serta target luaran sesuai dengan **Brief Tugas Besar PCD 2026/2027**.

---

## 1. Ringkasan Proyek & Target Utama

| Komponen | Ketentuan Kelompok Kita |
| :--- | :--- |
| **Topik** | **Tema 07:** Pembangunan IKN, Kab. Penajam Paser Utara |
| **Lokasi Spesifik (AOI)** | **Kawasan Bandara Internasional Nusantara (VVIP IKN)** — file `aoi/aoi_IKN2.geojson` |
| **Dimensi & Koordinat AOI** | `6,00 km × 6,00 km` (`36,00 km²`, ~600 × 600 piksel @ 10 m), pusat `-1.158611, 116.708056` *(terpisah ~15,5 km di selatan `aoi_IKN1.geojson` milik kelompok lain — 0% tumpang tindih)* |
| **Citra Utama** | **Sentinel-2 L2A** multitahun (**2022 vs 2026**), nilai reflektans asli (GeoTIFF), diunduh sendiri dari **Copernicus Browser** |
| **Validasi / Baseline** | **100–200 titik atau poligon berlabel** hasil interpretasi visual menggunakan **Google Earth** (tanpa pengecekan lapangan) |
| **Alat Kerja** | Python (`NumPy`, `OpenCV`, `scikit-image`, `rasterio`, `matplotlib`, `pandas`, `scikit-learn`) di **Google Colab** + **GitHub** + **Google Drive** |
| **Strategi Nilai** | **Prioritaskan menuntaskan 7 tahap pipeline wajib beserta seluruh aturan teknisnya (bobot 55% nilai akhir).** Model ML opsional (**+10 poin**) hanya dikerjakan jika 7 tahap wajib sudah 100% beres *(syarat ML: split data latih & uji per blok wilayah, bukan piksel acak)*. |

### Rumusan Masalah
> *"Berapa hektare pertambahan lahan terbangun dan lahan terbuka di Kawasan Bandara Internasional Nusantara (IKN), Kabupaten Penajam Paser Utara antara tahun 2022 dan 2026 menggunakan citra Sentinel-2?"*

### Pertanyaan Terukur yang Harus Dijawab dengan Angka
1. Berapa luas (hektare) kelas **Vegetasi**, **Lahan Terbuka**, dan **Lahan Terbangun** pada tahun **2022** dan **2026**?
2. Berapa hektare konversi dari vegetasi menjadi lahan terbuka dan lahan terbangun selama periode **2022–2026**?
3. Seberapa besar peningkatan metrik akurasi (**IoU, Presisi, Recall, Akurasi Keseluruhan**) dalam memisahkan **lahan terbuka** vs **lahan terbangun** setelah menambahkan fitur tekstur **GLCM** dibandingkan hanya memakai **NDVI + NDBI**?

---

## 2. Alur Kerja Google Colab + GitHub + Google Drive (Tanpa Ribet Terminal)

Karena salah satu luaran wajib adalah **Repositori Git** dan **Log Kontribusi (tautan commit tiap anggota)**, kita menggabungkan Google Drive dan GitHub dengan Google Colab sebagai berikut:

1. **Google Drive Bersama → Tempat File Besar (`.tif`)**
   - Simpan file GeoTIFF mentah hasil unduhan Copernicus Browser (`B02.tif`, `B03.tif`, `B04.tif`, `B08.tif`, `B11.tif`, `SCL.tif`) untuk tahun `2022` dan `2026` di folder Drive bersama.
   - Di Google Colab, lakukan *mount* Google Drive untuk membaca file `.tif` tersebut.
2. **Repository GitHub Kelompok → Tempat Kode & Dokumentasi**
   - Simpan file: `README.md`, `aoi/aoi_IKN2.geojson`, `baseline/baseline_points.csv`, `notebooks/*.ipynb`, dan gambar/tabel hasil di `outputs/`.
   - **Cara kerja di Google Colab agar tercatat commit-nya:**
     1. Buka Notebook dari GitHub di Colab (`File → Open notebook → GitHub`).
     2. Setelah mengedit bagian masing-masing, klik **`File → Save a copy in GitHub`**.
     3. Pilih repository kelompok, tulis pesan commit yang jelas (misal: `feat(orang1): tambah EDA histogram & resampling B11`), lalu klik **OK**.
     4. Pastikan **ketiga anggota memakai akun GitHub masing-masing** saat menyimpan agar *history commit* semua anggota terlihat jelas!

---

## 3. Tujuh Tahap Pipeline Wajib & Aturan Teknis

### A. Peta 7 Tahap Pipeline & Bukti Minimal Laporan
| Tahap | Yang Wajib Dikerjakan (Konteks IKN) | Bukti Minimal di Laporan | Sub-CPMK |
| :--- | :--- | :--- | :--- |
| **1. Akuisisi Citra** | Pilih AOI, tanggal kemarau mirip (2022 & 2026, awan minim), unduh GeoTIFF L2A asli | **Tabel scene lengkap**, **peta AOI**, dan **alasan pemilihan tanggal & kanal** | Sub-CPMK-1 |
| **2. Eksplorasi Dataset (EDA)** | Statistik per kanal (min, maks, rerata, persentil), histogram, cek piksel kosong & awan, komposit RGB & False Color SWIR antarwaktu | **Minimal 3 grafik**, masing-masing dilengkapi **1 kalimat temuan** | Sub-CPMK-1, 4 |
| **3. Prapemrosesan** | Potong sesuai AOI, *resampling* `B11` (20 m → 10 m), masking awan (`SCL`), masking air Teluk Balikpapan (`NDWI`), filter derau, peregangan kontras | **Citra sebelum dan sesudah tiap langkah**, beserta alasannya | Sub-CPMK-2 s.d. 6 |
| **4. Pemrosesan & Segmentasi** | Hitung `NDVI` & `NDBI`, **bandingkan minimal 2 metode segmentasi** di AOI yang sama (misal *Spektral Saja / Otsu* vs *Spektral + GLCM* atau *Ambang Adaptif*), bersihkan dengan **morfologi** (*opening/closing*), dan **pelabelan komponen** | **Perbandingan 2 metode secara kuantitatif** pada AOI yang sama + uji parameter | Sub-CPMK-6, 7 |
| **5. Ekstraksi Fitur** | Ekstrak fitur per objek/wilayah: **bentuk** (luas, keliling, kekompakan, eksentrisitas), **spektral** (rerata NDVI/NDBI), dan **tekstur** (**GLCM**) | **Tabel fitur per objek** dan **alasan pemilihan fitur** | Sub-CPMK-8 |
| **6. Representasi & Deskripsi** | Representasikan batas objek sebagai **kontur** (**kode rantai**, *signature*, atau deskriptor Fourier), peta hasil di atas citra, tabel atribut satuan fisik (**ha, km, m**) | **Peta hasil berlegenda, skala, dan atribusi** | Sub-CPMK-9 |
| **7. Analisis & Diskusi** | Jawab pertanyaan dalam angka (ha); evaluasi terhadap 100–200 titik/poligon baseline (**IoU, Presisi, Recall, Akurasi Keseluruhan**); telusuri tahap asal galat terbesar; keterbatasan; kaitan isu IKN | **3 kalimat klaim–bukti–batasan** + **1 kasus gagal yang dijelaskan** | Sub-CPMK-9 |

### B. Tiga Aturan Teknis Wajib (Agar Angka Diakui Penilaian)
1. **Satuan Fisik $0{,}01\text{ ha}$ per piksel (10 × 10 m):**
   $$\text{Luas (ha)} = \text{Jumlah Piksel} \times 0{,}01$$
2. **Minimal 2 Algoritma Inti Ditulis Sendiri (*From Scratch*) dari Definisinya:**
   - Untuk topik kita, wajib menulis implementasi manual fungsi dasar **Otsu Thresholding** dan **GLCM** *(atau **Kode Rantai**)* dari rumus/definisinya, lalu **mencocokkan hasilnya dengan fungsi pustaka** (`skimage`/`cv2`) untuk membuktikan kebenarannya. Selebihnya boleh memakai pustaka.
3. **Alasan & Uji Sensitivitas Parameter:**
   - Setiap parameter (nilai ambang, ukuran kernel filter, ukuran *window* GLCM, jumlah tingkat keabuan) harus punya alasan pemilihan atau **uji sensitivitas sederhana** (misal membandingkan window `5×5` vs `7×7`).

### C. Aturan Akademik Penting
- **Atribusi Citra:** Setiap gambar/peta hasil olahan wajib mencantumkan `"Contains modified Copernicus Sentinel data 2026"`.
- **Sitasi & Pustaka:** Daftar pustaka menggunakan **gaya Harvard** (baik paper ilmiah maupun berita/data kejadian IKN).
- **Transparansi Alat Bantu AI:** Jika memakai AI selama pengerjaan, **wajib dicantumkan di lampiran laporan** (alat apa yang dipakai, untuk apa, dan bagian mana), dan **setiap anggota wajib bisa menjelaskan kode kelompoknya saat tanya jawab**.

---

## 4. Enam Luaran & Bobot Penilaian (55% Nilai Akhir)

| Komponen Penilaian | Bobot | Target Waktu | Bentuk Luaran & Keterangan |
| :--- | :---: | :--- | :--- |
| **1. Proposal** | **5%** | Segera (Minggu 14) | **Maks. 2 halaman** (kumpulkan ke LMS, disetujui dosen): tema & sumber berita/data IKN, pertanyaan terukur, AOI (`.geojson`), rencana tanggal citra, rancangan 7 tahap, pembagian peran. |
| **2. Presentasi Progres** | **10%** | Awal asistensi Minggu 14 | **Slide maks. 8 slide**: hasil sementara Tahap 1–4, angka sementara, kendala, rencana 2 minggu terakhir (`10 menit presentasi + 5 menit tanya jawab`). |
| **3. Laporan Teknis & Repositori Git** | **20%** | Akhir Minggu 15 | **Laporan maks. 15 halaman** (Pendahuluan & isu, Data, Metode 7 tahap, Hasil, Analisis & diskusi, Kesimpulan, pustaka Harvard, lampiran tabel scene, kontribusi, & AI) + **Repositori Git** (kode jalan ulang dari data mentah sampai angka akhir + `README.md` + versi pustaka + *random seed* + tautan Drive + AOI). |
| **4. Presentasi Akhir & Tanya Jawab** | **15%** | Minggu 16 (Dosen) | **Slide presentasi akhir** (unggah H-1 di LMS): `15 menit presentasi + 10 menit tanya jawab`; **setiap anggota wajib menjawab minimal 1 pertanyaan**. |
| **5. Kontribusi & Kerja Sama** | **5%** | Minggu 12–16 | **Log mingguan** (siapa mengerjakan apa + tautan commit GitHub) dan **formulir penilaian sejawat** di Minggu 16. |

---

## 5. Pembagian Jobdesk 3 Orang (Seimbang)

> **Prinsip:** Ketiga anggota sama-sama menyentuh kode Python di Colab, menulis bagian laporannya, dan melakukan commit di GitHub.

### 👤 Orang 1 — PIC Data, EDA, Pra-pemrosesan, & Manajemen Repo
- **Coding (Colab — Tahap 1 s.d. 3):**
  - Buat akun Copernicus Browser, cari & unduh GeoTIFF Sentinel-2 L2A **2022 & 2026** (kanal `B02, B03, B04, B08, B11, SCL`) ke Google Drive bersama.
  - Susun **Tabel Metadata Scene** lengkap (7 kolom wajib).
  - Kerjakan **EDA** (statistik min/maks/rerata/persentil + **minimal 3 grafik** beserta kalimat temuan).
  - Kerjakan **Prapemrosesan**: *resampling* `B11` (20 m → 10 m), masking awan (`SCL`), masking air Teluk Balikpapan (`NDWI`), filter derau spasial, *contrast stretching*, dan plot *before–after* tiap langkah.
- **Dokumen & Git:**
  - Buat **Repository GitHub** & **Folder Google Drive** bersama, lengkapi `README.md` (versi pustaka, *seed*, cara run).
  - Pimpin penyusunan **Proposal (maks. 2 halaman)** dan rekap **Log Kontribusi Mingguan**.

### 👤 Orang 2 — PIC Segmentasi, Algoritma *From Scratch*, & Ekstraksi Fitur
- **Coding (Colab — Tahap 4 & 5):**
  - Hitung indeks spektral **`NDVI`** dan **`NDBI`** (2022 & 2026).
  - Tulis **minimal 2 algoritma inti *from scratch*** dari definisinya: **Otsu Thresholding** dan **GLCM** *(Contrast, Dissimilarity, Homogeneity, Energy)*, lalu **cocokkan hasilnya dengan pustaka** (`skimage`).
  - Lakukan **uji sensitivitas parameter** (misal window `5×5` vs `7×7`, atau variasi ambang) + alasan pemilihan parameter.
  - Bandingkan **2 metode segmentasi** pada AOI yang sama (*Spektral Saja* vs *Spektral + GLCM*), lanjutkan **morfologi** (*opening/closing*) + **pelabelan komponen terhubung** (`regionprops`).
  - Hasilkan **Tabel Fitur per Objek** (bentuk: luas, keliling, kekompakan, eksentrisitas; spektral: rerata NDVI/NDBI; tekstur: GLCM).
- **Dokumen & Git:**
  - Susun bagian Metode & Hasil Tahap 4–5 untuk **Slide Progres (maks. 8 slide)** dan **Laporan Teknis**.

### 👤 Orang 3 — PIC Baseline Google Earth, Kontur, Evaluasi IoU, & Laporan Akhir
- **Coding & Data (Colab & Google Earth — Tahap 6 & 7):**
  - Buat **100–200 titik atau poligon baseline** berlabel (*Vegetasi, Lahan Terbuka, Lahan Terbangun*) untuk **2022 & 2026** lewat interpretasi visual di **Google Earth / geojson.io**, serta catat cara pembuatan & keterbatasannya.
  - Kerjakan **Representasi Kontur** (misal **Kode Rantai** / deskriptor Fourier pada batas objek) dan buat **Peta Hasil Akhir** berlegenda, berskala, dan beratribusi Sentinel-2.
  - Hitung **Luas (hektare)** tiap kelas (2022 vs 2026), peta & matriks transisi **Change Detection**, serta hitung metrik evaluasi terhadap baseline (**IoU, Presisi, Recall, Akurasi Keseluruhan**).
  - Analisis **asal galat terbesar**, tuliskan **3 kalimat klaim–bukti–batasan**, dan dokumentasikan **1 kasus gagal** secara jelas.
- **Dokumen & Git:**
  - Finalisasi **Laporan Teknis (maks. 15 halaman, gaya Harvard, lampiran tabel scene, kontribusi, & penggunaan AI)** serta **Slide Presentasi Akhir**.

*(Catatan: Jika setelah Tahap 1–7 tuntas masih ada waktu luang, seluruh tim bisa menambahkan eksperimen **poin bonus +10 ML**—misalnya Random Forest/SVM—dengan pembagian data latih–uji **per blok wilayah**).*

---

## 6. Timeline Kerja Mulai Sekarang (Minggu 14 → Minggu 16)

### 🔹 Fase 1 (Hari 1–2): Pondasi Data, Repo, & Proposal
- [ ] **Orang 1:** Buat akun Copernicus Browser, unduh GeoTIFF 2022 & 2026 (musim kemarau, awan < 10–15%), unggah ke Google Drive bersama, buat Repo GitHub.
- [ ] **Orang 3:** Mulai tandai 50–100 titik pertama di Google Earth (target akhir 100–200 titik).
- [ ] **Semua:** Susun & kumpulkan **Proposal (maks. 2 halaman)** ke dosen/LMS agar disetujui.

### 🔹 Fase 2 (Hari 3–5): Tahap 1–4 & Presentasi Progres
- [ ] **Orang 1:** Selesaikan kode Tahap 1–3 di Colab (*EDA 3+ grafik, resampling B11, water/cloud mask, filter spasial before–after*) → commit ke GitHub.
- [ ] **Orang 2:** Selesaikan perhitungan NDVI/NDBI, draf segmentasi 2 metode + morfologi, dan mulai kode *from scratch* Otsu/GLCM → commit ke GitHub.
- [ ] **Orang 3:** Selesaikan 100–200 titik/poligon baseline lengkap (2022 & 2026).
- [ ] **Semua:** Buat **Slide Progres (maks. 8 slide)** dan presentasikan ke asisten praktikum.

### 🔹 Fase 3 (Hari 6–9): Tahap 5–7, Algoritma *From Scratch*, & Evaluasi
- [ ] **Orang 2:** Finalisasi **Otsu & GLCM *from scratch*** + pencocokan dengan pustaka `skimage`, uji sensitivitas parameter, pelabelan komponen, dan **Tabel Fitur per Objek** → commit ke GitHub.
- [ ] **Orang 3:** Finalisasi **Kontur (Kode Rantai)**, peta berlegenda & skala, tabel luas (ha), *Change Detection*, evaluasi **IoU/Presisi/Recall/Akurasi**, serta analisis galat & 1 kasus gagal → commit ke GitHub.
- [ ] *(Opsional jika waktu cukup)* Uji 1 model ML (Random Forest / SVM) dengan *split* per blok wilayah sebagai poin bonus.

### 🔹 Fase 4 (Hari 10–12): Finalisasi Laporan, Repo Git, & Latihan Presentasi
- [ ] **Semua:** Jalankan *Run All* pada Notebook Colab dari data mentah sampai angka akhir untuk memastikan **100% reprodusibel**, cek atribusi `"Contains modified Copernicus Sentinel data 2026"` di semua gambar.
- [ ] **Semua:** Finalisasi **Laporan Teknis (maks. 15 halaman)** + lampiran (tabel scene, log kontribusi, lampiran penggunaan AI, daftar pustaka gaya Harvard).
- [ ] **Semua:** Buat **Slide Presentasi Akhir**, unggah H-1 di LMS, dan latihan tanya jawab (pastikan semua anggota paham alur kode dari hulu ke hilir).

---

## 7. Template Log Kontribusi Mingguan (Untuk Lampiran & Asisten)

Salin dan isi tabel ini setiap akhir minggu:

| Minggu | Tanggal | Anggota | Aktivitas yang Dikerjakan | Tautan Commit GitHub / Bukti |
| :---: | :--- | :--- | :--- | :--- |
| 14 | *(tgl)* | Orang 1 | *(mis. Unduh GeoTIFF 2022/2026, setup repo, EDA & prapemrosesan)* | *(link commit)* |
| 14 | *(tgl)* | Orang 2 | *(mis. NDVI/NDBI, Otsu & GLCM from scratch, segmentasi)* | *(link commit)* |
| 14 | *(tgl)* | Orang 3 | *(mis. Digitasi 150 titik baseline Google Earth, kontur & evaluasi IoU)* | *(link commit)* |
| 15 | *(tgl)* | ... | ... | ... |
