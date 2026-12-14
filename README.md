# Proyek Tugas Besar Pengolahan Citra Digital (PCD) — Gasal 2026/2027
**Program Studi Informatika — Institut Teknologi Kalimantan (ITK)**

- **Topik 7:** Pembangunan IKN, Kabupaten Penajam Paser Utara *(Kawasan Bandara Internasional Nusantara / VVIP IKN)*
- **Data Utama:** Citra Satelit Multispektral **Sentinel-2 L2A** Multitahun (**2022 vs 2026**)
- **Metode Inti:** Indeks Spektral (**NDVI**, **NDBI**, **NDWI**), Ekstraksi Tekstur **GLCM**, Segmentasi, Operasi Morfologi, dan Analisis Perubahan (*Change Detection*)

---

## 1. Rumusan Masalah & Pertanyaan Penelitian Terukur

### Rumusan Masalah
> *"Bagaimana perubahan tutupan lahan dan berapa hektare pertambahan lahan terbangun serta lahan terbuka di Kawasan Bandara Internasional Nusantara (IKN), Kabupaten Penajam Paser Utara antara tahun 2022 dan 2026 menggunakan citra Sentinel-2?"*

### Pertanyaan Penelitian
1. Berapa luas (dalam **hektare**) dan persentase masing-masing kelas tutupan lahan (**Vegetasi**, **Lahan Terbuka**, dan **Lahan Terbangun**) pada tahun **2022** dan **2026** di AOI terpilih?
2. Berapa hektare pertambahan **lahan terbangun** dan **lahan terbuka**, serta berapa hektare **vegetasi** yang berkurang selama periode **2022–2026**?
3. Seberapa efektif penambahan fitur tekstur **GLCM** (*Contrast, Dissimilarity, Homogeneity, Energy*) dalam memisahkan **lahan terbuka** dan **lahan terbangun** dibandingkan hanya menggunakan indeks spektral (**NDVI & NDBI**), berdasarkan evaluasi terhadap **100–200 titik baseline**?

---

## 2. Spesifikasi Area of Interest (AOI)

Batas AOI tersimpan di [`aoi/aoi_IKN2.geojson`](aoi/aoi_IKN2.geojson) dan **tidak tumpang tindih** dengan AOI kelompok lain yang juga mengambil Topik 7 (`aoi_IKN1.geojson` di kawasan KIPP, terpisah ~15,5 km di utara).

| Parameter | Spesifikasi `aoi_IKN2.geojson` |
| :--- | :--- |
| **Lokasi Fokus** | Kawasan Bandara Internasional Nusantara (VVIP IKN) & sekitarnya, Kab. Penajam Paser Utara |
| **Titik Pusat (Lat, Lon)** | `-1.158611, 116.708056` |
| **Batas Longitude (BT)** | `116.681101°` s.d. `116.735011°` (Lebar: **6,00 km**) |
| **Batas Latitude (LS)** | `-1.185742°` s.d. `-1.131480°` (Tinggi: **6,00 km**) |
| **Luas Area** | **36,00 km²** (~3.600 hektare; ~600 × 600 piksel pada resolusi 10 m) |

---

## 3. Pembagian Tugas Tim (3 Orang)

| Anggota | Peran / PIC | Ruang Lingkup Pekerjaan (Kode & Laporan) |
| :--- | :--- | :--- |
| **Orang 1** Giva Asilah & 11241034 | **Akuisisi Data, EDA, & Pra-pemrosesan (Sub-CPMK 2–6)** | Mengunduh citra Sentinel-2 L2A (2022 & 2026), melengkapi tabel metadata *scene*, pembacaan reflektans GeoTIFF, *resampling* kanal `B11` (20 m → 10 m), *cloud masking* (`SCL`), *water masking* (`NDWI`), serta *enhancement*/filter spasial + visualisasi *before–after*. |
| **Orang 2** *(Isi Nama & NIM)* | **Indeks Spektral, Tekstur GLCM, & Segmentasi (Sub-CPMK 7–8)** | Menghitung indeks `NDVI` dan `NDBI`, mengekstrak fitur tekstur **GLCM** (*sliding window*), membangun segmentasi **Pipeline A (Spektral Saja)** vs **Pipeline B (Spektral + GLCM)**, serta pembersihan morfologi (*opening/closing/remove small objects*). |
| **Orang 3** *(Isi Nama & NIM)* | **Baseline, Perhitungan Luas, & Evaluasi (Sub-CPMK 8–9)** | Menyusun **100–200 titik/poligon baseline** manual (2022 & 2026), menghitung luas kelas dalam hektare ($\text{piksel} \times 0{,}01\text{ ha}$), membuat peta transisi perubahan (2022 → 2026), menghitung *Confusion Matrix / Accuracy / F1-Score*, serta merapikan dokumentasi laporan & repository. |

---

## 4. Tabel Metadata Scene Sentinel-2 L2A *(Wajib Diisi Setelah Unduh Citra)*

Sesuai ketentuan akuisisi data (Bagian C Poin 3 Brief), lengkapi setiap kolom berikut dari metadata asli *scene* yang dipakai:

| Tahun | Misi | ID Produk | Tanggal & Jam Akuisisi (UTC) | Level Pemrosesan | Persentase Awan di AOI (%) | Kanal yang Dipakai | Ukuran Piksel (Spasial) | Sistem Koordinat (CRS) |
| :---: | :--- | :--- | :--- | :---: | :---: | :--- | :--- | :--- |
| **2022** | Sentinel-2B | S2B_MSIL2A_20221128T022029_N0510_R003_T50MMD_20240802T071521 | 2022-11-28 02:20:29 UTC | L2A | Tile 42,67% / AOI 22,98% | B02, B03, B04, B08, B11 (, SCL) | 10 m (B11: 20 m → 10 m) | EPSG:4326 |
| **2026** | Sentinel-2A | S2A_MSIL2A_20261104T022121_N0513_R003_T50MMD_20261104T070309 | 2026-11-04 02:21:21 UTC | L2A | Tile 27,37% / AOI 25,83% | B02, B03, B04, B08, B11 (, SCL) | 10 m (B11: 20 m → 10 m), 604×600 px | EPSG:4326 |

---

## 5. Struktur Folder Proyek

```text
Tubes_IKN_PCD/
├── aoi/
│   └── aoi_IKN2.geojson                          # Batas geografis AOI (6 x 6 km)
├── baseline/
│   ├── baseline_template.csv                     # Template format titik validasi (contoh)
│   ├── baseline_kandidat.csv / .kml / .geojson   # 180 titik kandidat berstrata untuk ditafsirkan (Orang 3)
│   ├── baseline_points.csv                       # 171 titik berlabel (dibaca notebook Orang 1, 2, 3 & ML)
│   ├── baseline_usulan_ai.csv                    # Usulan label AI + keyakinan & alasan (tidak dibaca notebook)
│   ├── alat_label_baseline.html                  # Alat verifikasi label di browser (citra Esri Wayback)
│   └── README_BASELINE.md                        # Panduan pelabelan, desain sampel, keterbatasan
├── data/
│   ├── README_DATA.md                            # Panduan unduh & penamaan file GeoTIFF
│   ├── 2022/                                     # GeoTIFF kanal B02, B03, B04, B08, B11, (SCL) tahun 2022
│   └── 2026/                                     # GeoTIFF kanal B02, B03, B04, B08, B11, (SCL) tahun 2026
├── notebooks/
│   ├── Tubes_PCD_Topik7_IKN_Template.ipynb       # Notebook pipeline lengkap (Orang 1, 2, 3)
│   ├── Orang2_Segmentasi_Fitur.ipynb             # Tahap 4-5: indeks, Otsu & GLCM from scratch, segmentasi, fitur
│   ├── Orang3_Kontur_Luas_Evaluasi.ipynb         # Tahap 6-7: luas, change detection, kode rantai, evaluasi, galat
│   └── ML_RandomForest_Bonus.ipynb               # Bonus ML: Random Forest, validasi silang per blok wilayah 600 m
├── outputs/                                      # Hasil gambar PNG, tabel CSV, & laporan PDF
│   └── ml/                                       # Hasil bonus ML (subfolder demo_label_semu/ = mode demo, bukan untuk laporan)
└── README.md                                     # Dokumentasi utama proyek
```

---

## 6. Cara Menjalankan Notebook
1. Siapkan data GeoTIFF di `data/2022/` dan `data/2026/` mengikuti panduan [`data/README_DATA.md`](data/README_DATA.md). *(Jika data GeoTIFF belum tersedia, Notebook tetap dapat dijalankan dalam **mode simulasi sintetis** untuk pengujian awal).*
2. Beri label 180 titik kandidat di [`baseline/baseline_kandidat.csv`](baseline/baseline_kandidat.csv) lewat Google Earth, lalu simpan sebagai `baseline/baseline_points.csv` (panduan: [`baseline/README_BASELINE.md`](baseline/README_BASELINE.md)).
3. Buka [`notebooks/Tubes_PCD_Topik7_IKN_Template.ipynb`](notebooks/Tubes_PCD_Topik7_IKN_Template.ipynb) di Google Colab atau Jupyter lokal. Jupyter lokal butuh **Python ≥ 3.9** (anotasi tipe `tuple[int, int]`); hasil di repo dijalankan dengan Python 3.10, rasterio 1.4.4, scikit-image 0.25.2, scikit-learn 1.7.2, numpy 2.2.6, pandas 2.3.3, opencv-python 5.1.0, matplotlib 3.10.9. Urutan: Template (Orang 1) → Orang 2 → Orang 3 → ML.
4. Instal pustaka pendukung bila menjalankan di Google Colab:
   ```bash
   pip install rasterio scikit-image opencv-python scikit-learn pandas matplotlib
   ```
5. Jalankan seluruh sel secara berurutan. Semua hasil gambar dan ringkasan tabel akan tersimpan otomatis di folder `outputs/`.
6. *(Bonus ML)* Setelah notebook Orang 2 dijalankan, jalankan [`notebooks/ML_RandomForest_Bonus.ipynb`](notebooks/ML_RandomForest_Bonus.ipynb). Selama `baseline/baseline_points.csv` belum berisi ≥ 60 titik berlabel, notebook berjalan dalam **mode demo** (label semu dari konsensus M1–M3; hasil di `outputs/ml/demo_label_semu/`, **tidak untuk laporan**). Setelah baseline terisi, jalankan ulang; hasil resmi tersimpan di `outputs/ml/`.

---

## 7. Tautan Pengumpulan
- **Folder Google Drive**:https://drive.google.com/drive/folders/1PVQo-qL8BRhjbeqXHGTGLakl5rsOuMUc?usp=sharing
- **Repository GitHub:https://github.com/gipagipa/tubes-pcd-ikn-2026

---

## 8. Atribusi Data
Seluruh produk visualisasi citra Sentinel-2 pada proyek ini wajib mencantumkan atribusi resmi:
> **"Contains modified Copernicus Sentinel data 2026"**
