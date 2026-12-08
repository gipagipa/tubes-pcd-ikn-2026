# Panduan Pembuatan Baseline (Orang 3)

Baseline adalah **180 titik berlabel** (90 titik tahun 2022 + 90 titik tahun 2026) hasil interpretasi visual citra
resolusi tinggi Google Earth, **tanpa pengecekan lapangan**. Titik ini dipakai untuk menghitung IoU, Presisi, Recall,
dan Akurasi Keseluruhan di `notebooks/Orang3_Kontur_Luas_Evaluasi.ipynb` (dan bagian 7.3 notebook Orang 2).

## File di folder ini

| File | Isi |
| :--- | :--- |
| `baseline_kandidat.csv` | 180 titik kandidat **tanpa label** (dibuat otomatis oleh notebook Orang 3, seed 42) |
| `baseline_kandidat.kml` | Titik yang sama untuk **Google Earth Pro**: folder per tahun + kotak 10×10 m piksel Sentinel-2 + batas AOI |
| `baseline_kandidat.geojson` | Titik yang sama untuk **geojson.io** |
| `strata_baseline.csv` | Luas tiap strata, dipakai sebagai bobot evaluasi |
| `baseline_points.csv` | **Hasil akhir berlabel** (dibuat oleh penafsir; inilah yang dibaca notebook) |
| `baseline_template.csv` | Contoh format awal (tidak dipakai lagi) |

## Cara mengisi label

1. Buka `baseline_kandidat.kml` di **Google Earth Pro** (desktop, gratis): *File → Open*.
2. Aktifkan **citra historis**: *View → Historical Imagery* (ikon jam). Geser waktu ke tanggal yang **paling dekat**
   dengan tanggal Sentinel-2:
   - folder **Baseline 2022** → citra sekitar **28 November 2022**;
   - folder **Baseline 2026** → citra sekitar **4 November 2026** (atau citra terbaru bila belum ada).
3. Klik tiap titik, lihat **kotak 10×10 m** di sekitarnya, lalu tentukan kelas yang **menutupi sebagian besar kotak**:

   | `true_label` | Kelas | Ciri visual di AOI |
   | :---: | :--- | :--- |
   | 1 | Vegetasi | hutan, semak, kebun, rumput hijau |
   | 2 | Lahan Terbuka | tanah kupasan/laterit (jingga–coklat), timbunan tanah, jalan tanah, lahan konstruksi tanpa perkerasan |
   | 3 | Lahan Terbangun | landasan pacu, *taxiway*, apron, jalan aspal/beton, atap bangunan, perkerasan |

4. Isi kolom `true_label` (1/2/3) di salinan `baseline_kandidat.csv`. Kolom `notes` boleh berisi sumber dan tingkat
   keyakinan, misalnya `GE 2022-10-15; yakin` atau `GE 2025-08; ragu, campuran tanah-aspal`.
   **Jangan mengubah** kolom `id`, `year`, `lon`, `lat`, `strata`, `baris`, `kolom`.
5. Simpan sebagai **`baseline/baseline_points.csv`**, lalu jalankan ulang notebook Orang 3 (dan Orang 2).

Kolom `true_class_name` boleh dikosongkan, karena diisi otomatis dari `true_label`. Titik yang benar-benar tidak bisa
ditafsirkan (tertutup awan di Google Earth, tidak ada citra) **biarkan `true_label` kosong** dan tulis alasannya di
`notes`. Titik itu otomatis diabaikan.

## Aturan agar baseline sah

- **Tafsirkan tanpa melihat peta segmentasi.** File kandidat sengaja tidak memuat kelas prediksi
  (*blind interpretation*), agar label tidak terpengaruh hasil yang akan dinilai.
- Nilai **piksel 10 m di dalam kotak**, bukan objek besar di sekitarnya.
- Bila kotak berisi campuran, pilih kelas yang **dominan (> 50 %)** dan catat `campuran` di `notes`.

## Desain sampel (untuk bagian Metode di laporan)

Sampel acak berstrata (Olofsson *et al.*, 2014) dengan strata dari kesepakatan tiga metode segmentasi Orang 2:

| Strata | Definisi | Titik/tahun |
| :--- | :--- | :---: |
| S1 Vegetasi | ketiga metode = vegetasi | 25 |
| S2 Terbuka sepakat | ketiga metode = lahan terbuka | 20 |
| S3 Terbangun sepakat | ketiga metode = lahan terbangun | 20 |
| S4 Tidak sepakat | daratan valid lainnya | 25 |

Titik berada di pusat piksel, berjarak minimal 40 m satu sama lain dalam satu tahun, dan tidak berada di piksel
air/awan. Metrik dilaporkan tak berbobot dan berbobot luas strata ($N_h/n_h$).

## Keterbatasan (wajib disebut di laporan)

1. **Tanpa cek lapangan**: label adalah tafsiran visual, sehingga tanah padat yang terang dan perkerasan baru bisa
   tertukar.
2. **Selisih tanggal**: citra Google Earth jarang bertanggal sama dengan Sentinel-2. Di kawasan konstruksi aktif,
   beberapa bulan saja sudah dapat mengubah kelas.
3. **Perbedaan resolusi**: piksel Sentinel-2 10 m sering mencakup lebih dari satu kelas (piksel campuran), sedangkan
   citra Google Earth beresolusi < 1 m.
4. **Strata dari peta yang dinilai**: strata dibentuk dari peta segmentasi. Karena itu metrik tak berbobot
   menitikberatkan area tempat metode berbeda, sedangkan estimasi akurasi peta yang tidak bias adalah versi
   berbobot luas strata.
