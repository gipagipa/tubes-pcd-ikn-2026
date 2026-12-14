**Klaim 1 — kebocoran spasial.** Pembagian acak memberi akurasi 68,4 %, sedangkan pembagian per blok 600 m memberi 64,9 % (selisih +3,5 poin persen). *Bukti:* tabel `cv_blok_vs_acak.csv`. *Batasan:* besar selisih bergantung pada kerapatan sampel; titik baseline berjarak ≥ 40 m sehingga kebocorannya lebih kecil daripada sampel piksel yang rapat.

**Klaim 2 — efek GLCM (Pertanyaan 3).** Menambah GLCM ke NDVI+NDBI mengubah rerata IoU terbuka & terbangun sebesar -0,012 (SK 95 %: -0,070 s.d. +0,046; nyata: tidak (selang memuat 0)). *Bukti:* `ablasi_fitur_dan_perbandingan_metode.csv`, `bootstrap_selisih_rf.csv`. *Batasan:* titik terbangun sedikit dan terkumpul di sekitar bandara.

**Klaim 3 — fitur terpenting.** Mengacak kelompok *Kemerahan* menurunkan akurasi paling besar (-0,002). *Bukti:* `kepentingan_fitur_permutasi.csv`. *Batasan:* kepentingan diukur per kelompok; fitur yang saling berkorelasi antar-kelompok (mis. NDBI dan kanal B11) masih bisa saling menggantikan.

**Klaim 4 — RF vs metode ambang.** Selisih akurasi RF-4 − M2 = +0,123 (SK 95 %: +0,029 s.d. +0,222; nyata: ya). *Batasan:* RF membutuhkan label manual, sedangkan M2 tidak.