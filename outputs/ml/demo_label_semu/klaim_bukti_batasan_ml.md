> ⚠ **MODE DEMO — label semu dari konsensus M1–M3. Jangan dipakai di laporan.**

**Klaim 1 — kebocoran spasial.** Pembagian acak memberi akurasi 98,6 %, sedangkan pembagian per blok 600 m memberi 97,9 % (selisih +0,7 poin persen). *Bukti:* tabel `cv_blok_vs_acak.csv`. *Batasan:* besar selisih bergantung pada kerapatan sampel; titik baseline berjarak ≥ 40 m sehingga kebocorannya lebih kecil daripada sampel piksel yang rapat.

**Klaim 2 — efek GLCM (Pertanyaan 3).** Menambah GLCM ke NDVI+NDBI mengubah rerata IoU terbuka & terbangun sebesar +0,036 (SK 95 %: +0,017 s.d. +0,054; nyata: ya). *Bukti:* `ablasi_fitur_dan_perbandingan_metode.csv`, `bootstrap_selisih_rf.csv`. *Batasan:* titik terbangun sedikit dan terkumpul di sekitar bandara.

**Klaim 3 — fitur terpenting.** Mengacak kelompok *Kemerahan* menurunkan akurasi paling besar (+0,212). *Bukti:* `kepentingan_fitur_permutasi.csv`. *Batasan:* kepentingan diukur per kelompok; fitur yang saling berkorelasi antar-kelompok (mis. NDBI dan kanal B11) masih bisa saling menggantikan.