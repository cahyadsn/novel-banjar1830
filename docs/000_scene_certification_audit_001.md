# 000 — SCENE-CERTIFICATION-AUDIT-001

**Proyek:** *Misteri Banjarwatulembu: Rahasia yang Dikubur Sungai Serayu*  
**Tanggal audit:** 1 Januari 2027  
**Status:** `COMPLETED — CERTIFICATION WITHHELD / 0 OF 60 CHAPTERS CERTIFIED`  
**Acuan induk:** `000_panduan_utama.md`  
**Objek audit utama:** `000_scene_card_matrix.md` versi 10  
**Dokumen silang:** Master Plot, Timeline v8, Character Matrix v2, POV Knowledge Ledger v6, Mystery Ledger v7, Evidence Register v7, Custody Ledger v7, Message Ledger v9, Route Ledger v6, Project Document Control v8, serta patch temporal/provenance/rute yang telah diterapkan.

---

## 1. Ringkasan eksekutif

Audit memeriksa rancangan seluruh 60 bab terhadap gate pra-drafting dan sertifikasi yang ditetapkan dalam Scene Card Matrix Bagian 8 serta prinsip anti-retroaktif dan hierarki kanon pada Panduan Utama.

**Hasil utama:**
- Cakupan: 60/60 bab diperiksa.
- Scene Card individual: belum tersedia secara konsisten. Matriks berisi ringkasan fungsi/beat per bab; belum memecah bab menjadi adegan bernomor `Bxx-Sxx` dengan metadata lengkap.
- Sertifikasi: **0/60 CERTIFIED**; seluruh status bab tetap `PROVISIONAL`.
- Temuan prioritas: ketidaklengkapan struktur scene-level adalah blocker universal. Selain itu terdapat gap P0 khusus pada perjalanan, custody, provenance, jalur pesan, saksi, alibi, dan autentikasi dokumen.
- Tidak ada keputusan yang menaikkan `OPEN`, `PROVISIONAL`, atau `UNKNOWN` menjadi fakta baru. Tidak ada tanggal, lokasi, rute, pembawa, kustodian, pelaku, atau detail sejarah yang diisi dengan tebakan.

Audit ini bukan penilaian mutu prosa final karena belum ada naskah adegan yang menjadi objek pemeriksaan. Ini adalah audit kesiapan dan kontinuitas rancangan.

## 2. Metode dan kriteria

Setiap bab diuji terhadap sepuluh domain wajib:
1. Fungsi dan sebab-akibat terhadap Master Plot.
2. Waktu, urutan, durasi, dan transisi menurut Timeline.
3. Lokasi, rute, moda, jarak, dan kelayakan perjalanan menurut Route Ledger.
4. POV, sumber informasi, waktu pengetahuan, dan batas inferensi menurut POV Knowledge Ledger.
5. Tujuan, akses, relasi, kondisi, serta perubahan karakter menurut Character Matrix.
6. Identitas, kondisi, autentikasi, dan batas proposisi bukti menurut Evidence Register.
7. Custody, akses, perpindahan, dan saksi menurut Custody Ledger.
8. Pembuat, pengirim, pembawa, penerima, isi, dan waktu pesan menurut Message Ledger.
9. Penanaman clue, tafsir awal, red herring, dan payoff menurut Mystery Ledger.
10. Batas fakta sejarah, rekonstruksi, dan fiksi menurut Panduan Utama, Riset Sejarah, dan Claim Register.

Status P0 berarti ada prasyarat yang belum dapat diuji dan dapat memengaruhi logika, pengetahuan, bukti, custody, rute, atau sebab-akibat. P1 berarti rancangan dapat diteruskan secara terbatas, tetapi belum memenuhi detail yang diperlukan untuk sertifikasi. P0/P1 di tabel ini adalah prioritas temuan audit, bukan perubahan status kanonis bab.

## 3. Blocker universal

### SC-AUD-001 — belum ada pemecahan Scene Card individual

Scene Card Matrix menyediakan template, tetapi sebagian besar bab hanya memiliki satu ringkasan fungsi, rangkaian inti, kontinuitas kritis, dependensi generik, dan exit beat generik. Belum tersedia rincian per adegan untuk:
- ID `Bxx-Sxx` dan urutan adegan final;
- tanggal/jam/lokasi tiap adegan (atau alasan sah mengapa tidak diperlukan);
- tujuan, hambatan, pilihan, perubahan, dan exit beat spesifik;
- pengetahuan awal/baru POV beserta sumber, penerima, reliabilitas, dan waktu;
- bukti/benda dan custody sebelum-sesudah;
- pesan dan siapa benar-benar mengetahui isinya;
- rute/pergerakan antar lokasi;
- klaim sejarah/fiksi yang dipakai pada adegan;
- dependensi dan regression checks.

**Dampak:** seluruh 60 bab tidak dapat memperoleh `CERTIFIED` hanya dari ringkasan bab. Tidak ada bab yang dinaikkan statusnya.

### SC-AUD-002 — kalender global belum lengkap

Timeline hanya menetapkan jangkar FIC-R untuk B01, B04, B42, dan B47–B54; bab lain masih menggunakan fase relatif atau waktu terbuka. Fase relatif tidak boleh diubah menjadi tanggal kalender tanpa keputusan.

### SC-AUD-003 — sejumlah rantai bukti dan custody belum tertutup

Custody Ledger sendiri menyatakan akses tokoh per bab P0, tiga bagian manuskrip dan salinan/fragmen/peta memiliki gap custody, sementara EV-05 memiliki batas provenance pra-penemuan yang tetap UNKNOWN. Status bounded unknown adalah batas yang benar, bukan izin untuk mengarang asal-usul.

### SC-AUD-004 — rute hanya diuji pada satu lintasan fiktif

RT-007/B53 konsisten secara internal pada parameter FIC-R, tetapi belum diverifikasi secara geografis/historis. Rute B02, B21, B44 dan pergerakan lain belum memiliki data cukup untuk diuji. MSG-002 tetap NO ROUTE CLAIM; MSG-001 tetap rantai informasi lisan tanpa rute fisik.

## 4. Hasil per bab (B01–B60)

| Bab | Prioritas temuan | Temuan dan batas yang harus dipertahankan |
|---|---|---|
| B01 | `P0` | Dua kanal pesan telah dibedakan dan jangkar penerimaan tersedia. Lokasi adegan, mekanisme penyerahan surat, akses fisik, serta metadata upstream tetap terbatas; jangan membuat rute kurir. |
| B02 | `P0` | Perjalanan pulang belum memiliki titik asal/tujuan, moda, durasi, dan slot waktu; route feasibility belum dapat diuji. |
| B03 | `P0` | Akses rumah, keadaan awal, jejak pemeriksaan, pelaku akses, benda yang disentuh/dipindah, dan custody sesudah pemeriksaan belum dirinci. |
| B04 | `P1` | Identitas surat dan batas isi sinkron. Waktu tersedia; lokasi, siapa hadir, cakupan pembacaan, dan akses fisik belum ditetapkan. |
| B05 | `P0` | Asal, pemilik/kustodian, kondisi, tanda keris, autentikasi, serta akses pemeriksaan belum dikunci. |
| B06 | `P0` | Penguntitan belum memiliki waktu, posisi pengamat, kondisi penglihatan, jarak, dan jalur gerak; identitas tidak boleh disimpulkan. |
| B07 | `P0` | Janji pertemuan belum memiliki pembuat, waktu, kanal pesan, konfirmasi saksi, lokasi, dan penerima informasi yang jelas. |
| B08 | `P1` | Batas pengetahuan Ki sudah diingatkan, tetapi sumber spesifik tiap informasi, akses dokumen, motif, dan perubahan relasi belum dipetakan. |
| B09 | `P0` | Versi daftar, pembuat salinan, waktu/lokasi perubahan, asal naskah, autentikasi, dan saksi pembanding belum ditentukan. |
| B10 | `P0` | Lokasi sungai dan hubungan peta dengan lanskap belum terverifikasi; perlu label rekonstruksi, titik observasi, serta batas peta modern. |
| B11 | `P0` | Serangan belum memiliki kronologi, posisi tokoh, kesempatan, luka, saksi, benda, alibi, pelaku dan bukti; tidak layak disertifikasi. |
| B12 | `P0` | Provenance peta, unit/bagian yang ditemukan, kondisi, custody, akses, dan dasar inferensi lokasi belum cukup rinci. |
| B13 | `P1` | Sumber informasi Sekar dan waktu/jalur perolehan belum dirinci; agensi/tujuan telah dinyatakan tetapi belum dapat diuji per adegan. |
| B14 | `P0` | Dua salinan belum diidentifikasi satu per satu: asal, pembuat, waktu, bahan, custody, akses, dan metode pembandingan. |
| B15 | `P0` | Lokasi, akses tempat persembunyian, siapa tiba lebih dahulu, lama kosong, serta ketahanan jejak belum ditetapkan. |
| B16 | `P1` | Tafsir simbol dibatasi, tetapi bukti pembanding, siapa yang mengamati, dan bagaimana makna baru diperoleh masih belum spesifik. |
| B17 | `P0` | Daftar saksi fiktif perlu identitas artefak, pembuat, tujuan, custody, akses, versi, dan batas inferensi yang dapat dilacak. |
| B18 | `P0` | Pesan peringatan belum memiliki pembuat/pembawa, waktu kirim/terima, rute, moda, isi yang diketahui, dan autentikasi. |
| B19 | `P0` | Pencurian dan salinan palsu memerlukan urutan akses kamar, waktu, objek/unit, pelaku yang mungkin, kondisi sebelum/sesudah, dan custody. |
| B20 | `P0` | Wadah dan potongan kertas belum memiliki provenance, waktu penempatan, kondisi material, lokasi, penemu, akses, dan custody. |
| B21 | `P0` | Perjalanan Jatmika–Sekar belum memiliki titik, moda, waktu, durasi, medan, bekal, kondisi fisik, dan alasan memilih jalur. |
| B22 | `P0` | Kesaksian perlu identitas waktu/tempat/peristiwa yang disaksikan, usia/kemampuan, sumber ingatan, bias, dan pembanding independen. |
| B23 | `P0` | Kebocoran rute belum memetakan siapa mengetahui rute, kapan memperoleh, siapa penerima, sumber pembanding, dan jendela akses. |
| B24 | `P1` | Tiga kandidat dan motif disebut, tetapi matriks akses/waktu/kesempatan serta dasar pembeda belum cukup; teori tidak boleh dianggap bukti. |
| B25 | `P0` | Arsip terbakar: waktu, lokasi, akses, kondisi sebelum/sesudah, selektivitas, pelaku, saksi, dan unit dokumen terdampak belum dipetakan. |
| B26 | `P0` | Surat tahun 1830 perlu dipisahkan waktu pembuatan dari penemuan/pembacaan; identitas, asal, isi yang benar-benar terbaca, dan autentikasi belum rinci. |
| B27 | `P1` | Variasi aksara tidak boleh otomatis mengidentifikasi orang; bentuk grafis, versi, penyalin, pembanding, dan metode transliterasi perlu dicatat. |
| B28 | `P0` | Pengakuan Wiratma tentang bundel belum mengunci kapan/di mana dipindah, dari siapa ke siapa, alasan, identitas bundel, dan bukti pendukung. |
| B29 | `P0` | Percakapan sepotong memerlukan posisi dengar, jarak, gangguan, kata yang benar-benar terdengar, saksi lain, dan dasar salah tafsir. |
| B30 | `P0` | Nama samaran memerlukan rantai identifikasi, kunci, versi, sumber pembanding, akses, dan batas siapa yang mengetahui identitas. |
| B31 | `P0` | Peta sungai membutuhkan sumber peta, skala, toponim, titik pembanding, rentang perubahan geografi, dan pemisahan data/fiksi. |
| B32 | `P1` | Pengakuan Sekar adalah kesaksian; keluarga, benda/kesaksian yang disimpan, custody, waktu, motif, dan pembanding belum cukup rinci. |
| B33 | `P0` | Penyusup belum memiliki kronologi masuk/keluar, akses, posisi POV, kesempatan, jejak, benda yang disentuh, dan identitas yang dibatasi. |
| B34 | `P0` | Bagian kedua manuskrip belum memiliki ID unit, provenance, custody, kondisi, halaman hilang, waktu/keadaan temuan, dan autentikasi internal. |
| B35 | `P1` | Kecurigaan terhadap Ki harus membedakan akses lama dari tindakan aktual; sumber ketidakcocokan dan alternatif belum dirinci. |
| B36 | `P1` | False resolution telah diberi batas, tetapi tiga kandidat, bukti yang tampak menunjuk, serta detail yang tidak cocok belum dibangun secara scene-level. |
| B37 | `P0` | Konteks perubahan pemerintahan harus dipetakan ke klaim sejarah bersumber dan lokasi/waktu adegan; hindari menyamakan perubahan administratif dan perpindahan fisik. |
| B38 | `P0` | Permintaan Hendrik perlu waktu/tempat, bentuk pesan/dokumen, kapasitas fiktif, prosedur, kewenangan, saksi, dan respons Jatmika. |
| B39 | `P0` | Denah, ukuran, metode pengukuran, ruang temuan, akses, konstruksi, benda yang ditemukan, dan custody belum tercatat memadai. |
| B40 | `P0` | Saksi tiga versi perlu waktu/tempat melihat, identifikasi tiap versi, kemampuan membedakan, sumber pengetahuan, dan cross-check. |
| B41 | `P0` | Kematian kedua masih FIC-OPEN pada korban/sebab/pelaku/waktu/motif; alibi, kesempatan, saksi, dan bukti belum ada. |
| B42 | `P1` | Surat yang sama dan batas inferensi sinkron. Waktu ada; lokasi, siapa hadir, akses Sekar, cakupan pembacaan, dan custody saat akses tetap OPEN. |
| B43 | `P1` | Pengakuan parsial perlu batas kalimat/tindakan yang diakui, siapa mendengar, waktu, sumber silang, dan hal yang belum diakui. |
| B44 | `P0` | Pengejaran dan perpindahan salinan belum memiliki rute, waktu, kondisi fisik, titik transisi, siapa membawa unit mana, dan custody. |
| B45 | `P0` | Penyatuan dokumen perlu identitas tiga bagian/versi, metode pencocokan, bagian hilang, autentikasi internal, akses, dan proposisi yang terbukti. |
| B46 | `P1` | Pengakuan Bagus perlu rincian apa yang dibocorkan, kepada siapa, kapan, melalui kanal apa, tekanan, dan dukungan selain pengakuan. |
| B47 | `P0` | EV-05 observasi B47 sudah dibatasi; namun inventaris seluruh benda, lokasi/akses ruang, custody saat ditemukan/ditangani, dan batas observasi harus dicatat. Pra-penemuan tetap UNKNOWN, tidak boleh diisi. |
| B48 | `P1` | Inferensi ayah mungkin hidup dibatasi dengan benar. Sumber independen harus eksplisit di prosa; EV-05 tidak mengidentifikasi pembuat dan bukan konfirmasi. |
| B49 | `P0` | Petunjuk kembali ke rumah belum menunjuk rantai deduksi spesifik; akses rumah, benda yang ditinjau, custody, dan hubungan waktu antar bab perlu diisi. |
| B50 | `P0` | Tiga bagian manuskrip perlu unit/versi, penyalin, bahan, custody, asal, bagian hilang, metode uji silang, dan autentikasi internal. |
| B51 | `P0` | Identitas saksi tidak boleh diungkap melalui intuisi; kunci, bukti independen, urutan akses, sumber dan siapa hadir perlu dicatat. |
| B52 | `P1` | Slot waktu dan isi terbatas MSG-016 sinkron. Klaim Ki tentang perannya perlu dipisahkan satu per satu dari fakta teruji; penerima hanya tahu PT-008 dan seseorang menunggu. |
| B53 | `P1` | Urutan pengenalan dan MSG-016 sinkron; RT-007 hanya kelayakan naratif FIC-R. Lokasi fiktif, rute historis tidak tervalidasi; saksi hadir dan keadaan B54/lokasi bersama perlu dipastikan. |
| B54 | `P1` | MSG-014 tetap kesaksian. Ancaman, kronologi rekayasa, perantara, pembantu, dan bukti independen belum diputuskan; jangan memberi detail baru atau pengampunan otomatis. |
| B55 | `P0` | Rentang 30 tahun, usia/generasi, tanggal, sumber keluarga, dan batas sejarah administratif belum dijabarkan; rawan kontradiksi kronologi. |
| B56 | `P1` | Penilaian moral perlu berbasis tindakan/akibat yang telah dibuktikan; perbedaan motif dan fakta serta konsekuensi korban perlu scene-level. |
| B57 | `P0` | Halaman terakhir: petunjuk lokasi harus ditanam sebelumnya; asal, penyimpanan, akses, kondisi, custody, dan autentikasi belum dipetakan. |
| B58 | `P1` | Keputusan publikasi perlu opsi yang benar-benar tersedia, risiko yang telah diketahui, pihak terdampak, dan konsekuensi kausal. |
| B59 | `P1` | Resolusi harus menunjukkan jalur pemulihan hak/kesaksian, custody salinan lengkap/terbatas, otorisasi akses, dan alasan nama ditahan. |
| B60 | `P1` | Epilog perlu waktu/lokasi, keadaan setelah resolusi, sumber informasi dampak, jalur pesan, serta batas nama yang tetap tidak diketahui. |


**Pembacaan status:** seluruh 60 baris di atas adalah temuan terhadap rancangan, bukan persetujuan mengubah status bab. Seluruh bab tetap `PROVISIONAL`; tidak ada `CERTIFIED`, `LOCKED`, atau `REJECTED` yang ditetapkan oleh audit ini.

## 5. Cross-audit jalur kritis B01/B04/B42 dan B47–B54

### 5.1 Surat dan kabar kematian

- `MSG-002`/`EV-01`/`CU-001` tetap satu surat fisik: Ayah → kurir titipan tepercaya → Jatmika.
- `MSG-001`/`EV-02` tetap kabar lisan: Ayah → perantara → Nyai Sembadra → Jatmika; Nyai bukan saksi kematian dan `CU-002` tetap NOT-APPLICABLE.
- Kurir surat dan perantara rumor adalah dua peran berbeda.
- Jangkar penerimaan B01 2 Mei 1833 08.30 dan 10.15 hanya waktu penerimaan Jatmika; bukan bukti waktu keberangkatan atau durasi upstream.
- B04 (3 Mei, 16.00–17.00) dan B42 (14 Mei, 19.00–19.45) membaca ulang objek yang sama. `MSG-011` tetap alias retired/merged; `MSG-003` bukan surat ayah dan tidak dibaca di B04.
- Gap autentikasi tulisan, identitas kurir/perantara, lokasi, dan upstream tetap terbuka. Tidak ada rute atau ETA baru yang dapat dibuat.

### 5.2 EV-05 dan inferensi B47–B48

- B47: observasi EV-05 pada 16 Mei 1833, 09.00–10.30 (`FIC-R`).
- Pembuat, waktu pembuatan, custody pra-penemuan, jalur masuk, dan akses sebelumnya tetap `UNKNOWN / SOURCE GAP — BOUNDED`.
- B48: simpul hanya mengingatkan Jatmika pada pola yang diajarkan ayah; kemiripan bukan autentikasi dan bukan atribusi. Kesimpulan “ayah mungkin masih hidup” tetap `T`, bukan `C`.
- B48 tidak boleh menyatakan lokasi ayah, identitas pembuat simpul, atau mekanisme pemalsuan kematian.

### 5.3 Relay dan pertemuan B52–B54

- B52: MSG-016 disampaikan lisan oleh Ki kepada Jatmika pada 20 Mei 1833, 16.00–17.00 (`FIC-R`), setelah prasyarat B51. Jatmika mengetahui lokasi PT-008 dan bahwa seseorang akan menunggu; belum mengetahui orang itu ayah.
- B53: 21 Mei, berangkat 07.00; tiba sekitar 09.30–10.00; pertemuan 10.00–11.00. RT-007 (4–6 km, 2–3 jam, berjalan kaki) adalah rekonstruksi fiktif naratif, bukan rute historis terverifikasi. Konfirmasi ayah hidup berasal dari pengalaman langsung dan pengenalan timbal balik.
- B54: 21 Mei, 11.15–13.00. MSG-014 adalah kesaksian/pengakuan ayah tentang motif; bukan bukti independen otomatis. Lokasi B54 harus kompatibel dengan slot B53; jangan mengasumsikan perpindahan tempat tanpa keputusan dan rute yang diuji.

## 6. Matriks risiko lintas bab

| Domain | Hasil audit | Implikasi |
|---|---|---|
| Scene-level decomposition | `P0 — UNIVERSAL` | Pecah bab menjadi adegan sebelum sertifikasi. |
| Kalender B01–B60 | `P0/P1 — PARTIAL` | Jangan mengisi tanggal bab yang masih relatif/OPEN. |
| POV & waktu pengetahuan | `P0 — MULTIPLE CHAPTERS` | Setiap informasi penting perlu sumber dan waktu per tokoh. |
| Evidence/custody | `P0 — MULTIPLE CHAPTERS` | Identitas unit, akses, dan perpindahan perlu event yang terlacak. |
| Message chain | `P0 — B07/B18/B23; B01 bounded` | Tidak boleh ada pesan tiba tanpa jalur yang mungkin. |
| Route feasibility | `P0 — B02/B21/B44; B53 provisional` | Uji setelah titik dan jangkar waktu tersedia; jangan invent rute. |
| Mystery/payoff | `P1/P0 — B09–B12, B25–B36, B40–B51` | Pastikan clue ditanam, alternatif adil, dan kesimpulan tidak melampaui bukti. |
| Historical boundary | `P0/P1 — B26/B37 dan adegan geografis/administratif` | Claim Register dan sumber sejarah harus mengawal prosa; artefak cerita tetap fiktif. |

## 7. Keputusan sertifikasi

1. **Tidak ada bab yang disertifikasi.** Hasil: `0/60 CERTIFIED`.
2. Semua status bab tetap `PROVISIONAL`; tidak ada perubahan status kanonis pada register pemilik.
3. Audit tidak mengubah isi Master Plot, Timeline, karakter, clue, evidence, custody, message, route, atau fakta sejarah.
4. Gap yang sudah dibatasi sebagai `UNKNOWN / SOURCE GAP` tetap demikian; tidak dianggap kesalahan yang harus ditutup dengan rekaan.
5. B53 hanya `narrative-feasible` dalam batas RT-007 FIC-R; tidak lulus validasi geografis/historis.
6. Status audit keseluruhan: `COMPLETED — PASS WITH OPEN LIMITATIONS; CERTIFICATION WITHHELD`.

## 8. Tindakan korektif yang disarankan

Urutan kerja yang disarankan, tanpa mengubah kanon:

1. Buat `SCENE-CARD-EXPANSION-001`: pecah B01–B60 menjadi adegan bernomor, mulai dari bab dengan jangkar waktu/provenance paling matang (B01, B04, B42, B47–B54), lalu lanjutkan per bagian.
2. Untuk tiap adegan, isi hanya data yang telah didukung. Jika metadata tidak diketahui, tulis `OPEN`/`SOURCE GAP` dan jelaskan apakah gap itu menghalangi adegan.
3. Buat conflict record untuk setiap konflik nyata; jangan menutup gap hanya agar tabel penuh.
4. Uji route-dependent scenes setelah endpoint dan slot waktu tersedia (terutama B02, B21, B44); jangan membuat jalur untuk MSG-001/MSG-002 tanpa dasar.
5. Lakukan regression audit setelah pemecahan scene, khususnya akses, custody, waktu pengetahuan, dan urutan antaradegan.
6. Sertifikasi hanya per adegan/bab yang seluruh gate P0-nya lulus; bab lain tetap provisional atau held sesuai dampak gap.

## 9. Jejak dokumen yang diperiksa

- `000_panduan_utama.md` — hierarki kanon, anti-retroaktif, status, dan batas sejarah/fiksi.
- `000_scene_card_matrix.md` v10 — template, 60 rancangan bab, gate sertifikasi, serta addenda patch.
- `000_timeline.md` v8 — fase relatif dan jangkar FIC-R.
- `000_project_document_control.md` v8 — status kendali dan hasil patch sebelumnya.
- `000_route_ledger.md` v6 — batas route claims dan RT-007.
- `000_pov_knowledge_ledger.md` v6 — sumber/waktu/batas pengetahuan.
- `000_custody_ledger.md` v7 — custody dan akses.
- `000_evidance_register.md` v7 — identitas dan status bukti.
- `000_mystery_ledger.md` v7 — clue, payoff, dan batas inferensi.
- `000_karakter_matrix.md` v2 — tujuan, akses, dan perubahan karakter.

**Catatan:** dokumen ini adalah hasil audit kesiapan Scene Card. Ia bukan sertifikat kebenaran sejarah, bukan audit naskah prosa final, dan bukan keputusan untuk mengubah fakta kanonis.
