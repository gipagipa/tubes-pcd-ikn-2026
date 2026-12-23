**Klaim 1 — kebocoran spasial.** Pembagian acak memberi akurasi 65,3 %, sedangkan pembagian per blok 600 m memberi 58,2 % (selisih +7,1 poin persen). *Bukti:* tabel `cv_blok_vs_acak.csv`. *Batasan:* besar selisih bergantung pada kerapatan sampel; titik baseline berjarak ≥ 40 m sehingga kebocorannya lebih kecil daripada sampel piksel yang rapat.

**Klaim 2 — efek GLCM (Pertanyaan 3).** Menambah GLCM ke NDVI+NDBI mengubah rerata IoU terbuka & terbangun sebesar -0,006 (SK 95 %: -0,075 s.d. +0,068; nyata: tidak (selang memuat 0)). *Bukti:* `ablasi_fitur_dan_perbandingan_metode.csv`, `bootstrap_selisih_rf.csv`. *Batasan:* titik terbangun sedikit dan terkumpul di sekitar bandara.

**Klaim 3 — fitur terpenting.** Mengacak kelompok *Kemerahan* menurunkan akurasi paling besar (+0,018). *Bukti:* `kepentingan_fitur_permutasi.csv`. *Batasan:* kepentingan diukur per kelompok; fitur yang saling berkorelasi antar-kelompok (mis. NDBI dan kanal B11) masih bisa saling menggantikan.

**Klaim 4 — RF vs metode ambang.** Selisih akurasi RF-4 − M3 = +0,000 (SK 95 %: -0,094 s.d. +0,088; nyata: tidak (selang memuat 0)). *Batasan:* RF membutuhkan label manual, sedangkan M3 tidak.