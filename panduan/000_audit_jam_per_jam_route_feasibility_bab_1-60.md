# 000 — Audit Jam per Jam & Route Feasibility Bab 1–60
## *Misteri Banjarwatulembu: Rahasia yang Dikubur Sungai Serayu*

**Nama file kanonis:** `000_audit_jam_per_jam_route_feasibility_bab_1-60.md`  
**Versi:** 0.1 — audit operasional awal 60 bab  
**Tanggal penyusunan:** 31 Desember 2026  
**Status:** `PROVISIONAL / NOT CERTIFIED`  
**Acuan tertinggi:** `000_panduan_utama.md`  
**Acuan kronologi:** `000_timeline.md`  
**Acuan sebab-akibat:** `000_master_plot.md`  
**Acuan perjalanan:** `000_route_ledger.md`  
**Acuan pesan:** `000_message_ledger.md`  
**Acuan benda:** `000_custody_ledger.md` dan `000_evidance_register.md`  
**Acuan pengetahuan:** `000_pov_knowledge_ledger.md`  
**Acuan adegan:** `000_scene_card_matrix.md`  
**Cakupan:** lima bagian, Bab 1–60; latar 1830–1835 dengan pusat dramatik sekitar 1833.

> **Pernyataan batas penting:** dokumen ini mengaudit kelayakan urutan, waktu, dan pergerakan berdasarkan informasi yang sudah ada. Dokumen ini tidak mengarang tanggal kalender, jam keberangkatan, jarak, titik penyeberangan, kecepatan, moda, atau durasi yang belum ditetapkan. Karena `000_route_ledger.md` belum menetapkan jarak maupun rentang durasi kanonis, hasil perjalanan yang memerlukannya berstatus `OPEN/HOLD`, bukan diberi angka presisi palsu. Jam relatif `H+00`, `H+01`, dan seterusnya adalah slot audit yang harus diisi setelah keputusan rute; bukan jam historis atau jam adegan yang sudah dikunci.

---

# BAGIAN I — MANDAT DAN METODE AUDIT

## 1. Tujuan

Audit ini memastikan bahwa:

1. tokoh tidak berada di dua tempat pada waktu yang bertumpang tindih;
2. perjalanan memiliki waktu bergerak, hambatan, jeda, dan waktu tiba yang masuk akal;
3. pesan tidak tiba sebelum pembawa atau jalurnya memungkinkan;
4. benda/dokumen tidak berpindah tanpa peristiwa custody;
5. pengetahuan tokoh tidak mendahului penerimaan pesan atau akses bukti;
6. adegan malam, pengejaran, penyeberangan, perjalanan lintas kawasan, dan perpindahan dokumen tidak memakai jalan pintas naratif;
7. fakta sejarah 1830–1835 tidak tercampur dengan rekonstruksi geografi dan peristiwa fiksi.

Audit ini adalah dokumen turunan. Ia tidak berwenang mengubah plot, timeline, identitas tokoh, isi pesan, bukti, atau custody secara sepihak. Konflik harus dicatat dan diajukan sebagai patch.

## 2. Prinsip penguncian waktu

### 2.1 Waktu yang wajib dibedakan

Untuk setiap peristiwa, catat secara terpisah jika relevan:

- waktu kejadian;
- waktu mulai/akhir adegan;
- waktu berangkat dan tiba;
- waktu menunggu/istirahat;
- waktu pesan dibuat, diserahkan, dibawa, diterima, dibaca, dan diteruskan;
- waktu benda berpindah kustodian atau lokasi;
- waktu tokoh melihat, membaca, mendengar, memahami, atau menyimpulkan;
- waktu kesaksian diberikan dan waktu peristiwa yang diingat.

Waktu dokumen 1830 pada Bab 26 bukan waktu adegan Bab 26. Kabar kematian ayah pada Bab 1 bukan fakta objektif kematian. Surat Bab 1 dan surat yang diperiksa pada Bab 42 belum boleh dianggap objek yang sama atau berbeda sebelum Message Ledger memutuskannya.

### 2.2 Kode waktu

| Kode | Arti | Penggunaan |
|---|---|---|
| `H+00` | Awal blok audit satu hari/peristiwa | Titik awal relatif; bukan pukul 00.00. |
| `H+01`, `H+02`… | Slot jam relatif setelah titik awal | Diisi hanya setelah jadwal dan durasi rute ditetapkan. |
| `DAY-n` | Hari relatif ke-n dalam rangkaian | Tidak sama dengan tanggal kalender. |
| `NIGHT-n` | Blok malam pada hari relatif tertentu | Tidak menyiratkan jam atau kondisi cuaca. |
| `OPEN` | Belum ditentukan | Tidak boleh diubah menjadi jam pasti tanpa dasar. |
| `FIC-ORDER` | Urutan fiksi diketahui, waktu kalender belum dikunci | Dipakai untuk kontinuitas makro. |
| `DOC-1830` | Waktu yang dinyatakan pada dokumen fiktif sebagai 1830 | Dicatat terpisah dari penemuan/pembacaannya. |
| `SOURCE-GAP` | Tidak tersedia sumber atau keputusan yang memadai | Tetap terbuka sampai ada dasar. |

### 2.3 Status hasil audit

- `PASS`: waktu, rute, moda, jeda, custody, dan pengetahuan sudah konsisten dengan sumber yang memadai.
- `PASS WITH CONDITIONS`: logika dapat dipakai dengan asumsi rekonstruksi yang dinyatakan jelas.
- `OPEN`: belum cukup data untuk menilai.
- `HOLD`: ada gap P0 yang membuat alibi, perjalanan, atau urutan bukti tidak dapat diuji.
- `FAIL`: jadwal terbukti mustahil atau bertentangan dengan kanon; perlu patch.

## 3. Standar perjalanan

Setiap perjalanan yang signifikan harus memiliki satu `TRV-ID` dan satu `RT-ID` dari Route Ledger. Catat:

| Elemen | Wajib dicatat |
|---|---|
| Identitas | TRV-ID, RT-ID, bab/scene, tanggal atau fase relatif. |
| Pelaku | Tokoh, rombongan, pembawa pesan, dan kondisi fisik. |
| Titik | Titik awal, titik akhir, titik antara, serta nama tempat yang sesuai periode. |
| Moda | Berjalan kaki/kendaraan/hewan/alat angkut hanya jika akses dan penggunaan telah diputuskan. Jangan mengasumsikan moda. |
| Geografi | Dataran, lembah, lereng, hutan, tepian sungai, permukiman, dan penyeberangan. |
| Waktu | Berangkat, bergerak, berhenti, menunggu, bermalam, tiba; seluruhnya rentang. |
| Muatan | Benda, surat, salinan, senjata, atau barang yang dibawa; tautkan ke CU/EV/MSG. |
| Risiko | Air sungai, hujan, kabut, gelap, kelelahan, keamanan, pemeriksaan, dan keterlambatan. |
| Dampak | Alibi, kesempatan, custody, informasi yang dibawa, dan siapa yang mengetahui perjalanan. |
| Dasar | Peta/dokumen sezaman, sumber lokal, atau rekonstruksi yang diberi label. |

**Tidak boleh:** mengukur jarak dari jalan modern lalu menyatakannya sebagai jarak jalan 1830-an; memakai jembatan modern sebagai fasilitas sezaman; menetapkan penyeberangan tanpa dasar; menyamakan jarak lurus dengan jarak lintasan; menganggap perjalanan malam otomatis lebih cepat/aman.

## 4. Rentang kecepatan dan durasi

Versi ini **belum menetapkan angka kecepatan atau durasi standar**. Kecepatan harus diturunkan dari rute dan kondisi aktual cerita, bukan angka generik. Sebelum menetapkan durasi, tentukan:

1. apakah jarak berupa garis lurus, lintasan rekonstruksi, atau jarak peta sezaman;
2. medan dan perubahan elevasi;
3. moda, kondisi hewan/kendaraan, muatan, ukuran rombongan;
4. kebutuhan menyeberang, menunggu, mencari jalan, atau meminta petunjuk;
5. musim dan kondisi air sebagai asumsi naratif, bukan fakta cuaca harian;
6. jeda makan, istirahat, bermalam, dan pemulihan setelah pengejaran/cedera.

Jika semua belum diketahui, gunakan `OPEN` dan jangan membuat hitungan jam palsu.

---

# BAGIAN II — PETA RUTE YANG DIAUDIT

## 5. Register rute aktif

| RT-ID | Koridor | Kegunaan dalam cerita | Status awal Route Ledger | Keputusan audit |
|---|---|---|---|---|
| `RT-001` | Kawasan Banjarmangu ↔ kawasan Banjarwatulembu | Pergerakan lokal, rumah, saksi, pusat lama | `OPEN` | Belum ada jarak, lintasan, moda, atau durasi kanonis. Bab yang bergantung pada perjalanan ini tetap `OPEN`. |
| `RT-002` | Banjarwatulembu/kawasan barat Merawu ↔ koridor Sungai Merawu | Akses tepian sungai, petunjuk, hambatan alam | `OPEN` | Titik lintasan dan penyeberangan belum terverifikasi. Jangan menetapkan adegan seolah ada jembatan tertentu. |
| `RT-003` | Kawasan Banjarmangu/Banjarwatulembu ↔ kawasan selatan Serayu | Perpindahan antara pusat lama dan pusat baru; perjalanan lintas Serayu | `PROVISIONAL` | Perpindahan pusat pemerintahan disebut historiografi lokal; jalur dan tanggal fisik belum pasti. Rute fiksi harus diberi label `R`. |
| `RT-004` | Kawasan Banjar ↔ permukiman/distrik sekitar | Pencarian saksi, pesan, perjalanan lokal | `OPEN` | Batas dan daftar distrik 1830-an belum tuntas; “Banjur” dalam inventaris tidak boleh otomatis disamakan dengan Banjar. |
| `RT-005` | Kawasan Banjar ↔ Banyumas/pusat administrasi residensi | Utusan dan komunikasi administratif | `OPEN` | Hubungan regional diketahui, tetapi lintasan dan waktu tempuh sezaman belum tersedia. |

## 6. Rute tambahan yang mungkin diperlukan

Rute tambahan tidak diberi ID final sebelum kebutuhan adegan dan titiknya jelas. Kandidat: rumah ayah ↔ lokasi keris; rumah ↔ lokasi saksi; penginapan ↔ sumur; kawasan permukiman ↔ pegunungan; tempat penyimpanan ↔ rumah tanpa pintu; lokasi persembunyian ↔ tempat pertemuan ayah. Jangan menganggap lokasi-lokasi tersebut sudah terpetakan hanya karena judul bab menyebutnya.

## 7. Aturan lintas sungai

Setiap adegan yang menyentuh Serayu atau Merawu wajib menjawab:

- sungai mana yang benar-benar dilintasi atau hanya didekati;
- titik/segmen sungai yang digunakan dan dasar pemilihannya;
- sarana penyeberangan, pihak yang mengoperasikan, dan kapasitasnya;
- kondisi air yang menjadi asumsi adegan;
- waktu menunggu dan risiko gagal menyeberang;
- apakah tokoh, pesan, dan benda menyeberang bersama;
- apakah penyeberangan mengubah custody atau memperlihatkan tokoh kepada saksi.

Jika jawabannya belum ada, adegan tidak boleh memakai penyeberangan sebagai fakta detail. Gunakan deskripsi umum atau tahan adegan yang bergantung pada waktu tiba/alibi.

---

# BAGIAN III — AUDIT PER BAB (1–60)

**Cara membaca tabel:** “slot waktu” adalah penanda urutan yang harus dikunci kemudian. “Fokus gerak” mencatat pergerakan yang dinyatakan atau secara logis diperlukan oleh plot, bukan menambah rute baru. “Gate” adalah hal minimum yang harus dipenuhi sebelum bab dapat disertifikasi.

| Bab | Judul kerja | Slot waktu / relasi | Fokus waktu dan pergerakan | Gate audit / status awal |
|---:|---|---|---|---|
| 1 | Surat dari Banjarmangu | T0; `DAY-1?`, jam `OPEN` | Jatmika menerima kabar kematian dan surat ayah. Tetapkan lokasi penerimaan, sumber kabar, penyerahan surat, dan apakah keduanya datang bersama. | `HOLD/P0`: MSG-001 dan MSG-002 belum memiliki asal, pembawa, waktu, dan titik penerimaan lengkap. |
| 2 | Jalan Menuju Banjar Lama | Sesudah Bab 1; hari dan jeda `OPEN` | Perjalanan Jatmika menuju kawasan Banjar lama. Jangan menetapkan jarak, moda, rute, atau waktu tiba sebelum RT-001/RT-005 dipilih sesuai titik asal. | `HOLD/P0`: harus ada titik awal nyata dalam cerita, RT-ID, moda, rentang gerak, jeda, dan waktu tiba. |
| 3 | Rumah yang Tidak Berpenghuni | Setelah perjalanan Bab 2 selesai | Jatmika tiba di rumah ayah dan memeriksa jejak yang menunjukkan rumah pernah diperiksa. | `OPEN`: pastikan perjalanan Bab 2 selesai; waktu pemeriksaan rumah oleh pihak lain harus lebih awal dari observasi Jatmika. |
| 4 | Tujuh Baris Tulisan | Setelah Bab 3; dapat terjadi pada hari yang sama hanya jika jeda masuk akal | Pembacaan lebih teliti atas surat dan frasa “telah ditemukan”. | `OPEN`: catat waktu baca, pencahayaan/kondisi, siapa hadir, bagian surat yang dibaca, dan pengetahuan yang benar-benar timbul. |
| 5 | Keris Watu Lembu | T1; `FIC-ORDER` | Keris bertanda muncul dalam rangkaian investigasi; gerak benda dan Jatmika bergantung pada lokasi kemunculan. | `HOLD` bila keris dibawa/pindah tanpa CU/CE; pemilik, kustodian, akses, dan lokasi awal masih terbuka. |
| 6 | Lelaki di Balik Kabut | T1; urut sesudah petunjuk awal | Jatmika merasa diikuti; gerak penguntit dan Jatmika harus dapat terjadi dalam ruang dan waktu yang sama. | `OPEN`: tentukan apakah penguntit terlihat langsung, dari jarak berapa, berapa lama, dan apakah identitasnya diketahui atau hanya diduga. Kabut bukan cuaca historis terverifikasi. |
| 7 | Saksi yang Menghilang | T1 | Jatmika datang/menunggu pertemuan yang tidak terjadi. | `OPEN`: waktu janji, lokasi, siapa yang membuat janji, waktu saksi terakhir terlihat, dan jalur kabar ketidakhadiran. Jangan menyebut penculikan tanpa bukti. |
| 8 | Ki Wirasentika | T1 | Pertemuan dengan mentor dan pembacaan catatan. | `OPEN`: lokasi/waktu pertemuan, siapa membawa catatan, durasi pembacaan, serta batas informasi yang diberikan. |
| 9 | Nama yang Dihapus | T1 | Perbandingan salinan memperlihatkan nama hilang. | `OPEN`: asal dua salinan, waktu dibuat, kustodian, siapa membaca bagian mana, dan apakah keduanya tersedia bersamaan. |
| 10 | Jejak di Tepi Sungai | T1 | Pemeriksaan lokasi yang dikaitkan dengan peta dan perubahan aliran. | `HOLD` untuk klaim lokasi presisi sampai RT-002 dan dasar geografi ditetapkan; jangan mengklaim perubahan alur historis tanpa bukti. |
| 11 | Malam Berdarah | T1; malam setelah penemuan catatan kedua | Serangan harus terjadi setelah penemuan catatan kedua; pergerakan penyerang dan korban tidak boleh menyalahi urutan. | `HOLD/P0`: jam, tempat, korban, pelaku, akses, saksi, cedera, dan jalur bukti harus diputuskan. Jangan memberi alibi tanpa jadwal. |
| 12 | Peta yang Terbelah | Akhir T1 | Penemuan bagian pertama peta setelah rangkaian Bab 1–11. | `OPEN`: tetapkan siapa menemukan, lokasi, waktu, kondisi, unit fisik, dan siapa memperoleh akses. Plot Point I tidak boleh muncul sebagai kebetulan tanpa jalur. |
| 13 | Perempuan dari Desa Seberang | T2 | Sekar masuk setelah kebutuhan informasi lokal terbentuk. | `OPEN`: alasan Sekar berada di lokasi, titik asal/tujuan, dan apakah ia datang sendiri atau bersama orang lain. Jangan menetapkan “seberang” sebagai penyeberangan sungai tertentu tanpa dasar. |
| 14 | Catatan Sang Juru Tulis | T2 | Dua salinan dibandingkan. | `OPEN`: kedua objek harus berada pada tempat yang sama pada waktu yang sama atau ada perpindahan yang tercatat; akses pembaca dibatasi pada isi yang dilihat. |
| 15 | Rumah di Tengah Hutan | T2 | Kelompok menuju tempat persembunyian yang telah kosong. | `HOLD` jika kedatangan pihak lain menjadi kunci: perlu urutan keberangkatan, durasi, waktu kedatangan kelompok, dan bukti pihak lain datang lebih dahulu. Lokasi fiktif/reka ulang. |
| 16 | Tanda pada Pohon Tua | T2 | Simbol diperiksa sebagai penanda lokasi. | `OPEN`: tentukan lokasi dan akses; jangan menambah rute/penanda historis nyata tanpa sumber. |
| 17 | Orang-Orang Tanpa Nama | T2 | Daftar saksi samaran ditemukan/diperiksa. | `OPEN`: asal daftar, kustodian, waktu penemuan, siapa membaca, dan apakah nama disalin atau hanya dilihat. |
| 18 | Utusan dari Selatan | T2 | Pesan peringatan tiba dari arah selatan. | `HOLD/P0`: MSG-004 memerlukan medium, pengirim, identitas utusan, asal, rute, durasi, titik serah, dan penerima aktual. “Selatan” bukan alamat atau rute terverifikasi. |
| 19 | Malam di Penginapan | T3; malam relatif | Dokumen dicuri; salinan palsu tertinggal. | `HOLD/P0`: tetapkan waktu masuk/keluar, lokasi dokumen sebelum pencurian, akses pelaku, penjaga/saksi, waktu kehilangan diketahui, dan identitas asli vs salinan. |
| 20 | Rahasia dalam Sumur | T3 | Wadah tahan air dan potongan kertas ditemukan. | `HOLD` sampai tempat, kedalaman/akses secara masuk akal, penemu, waktu penempatan, kondisi wadah, dan custody potongan ditetapkan. Jangan menyatakan waktu simpan dari kondisi benda saja. |
| 21 | Jejak Menuju Pegunungan | T3 | Perjalanan Jatmika dan Sekar menguji kerja sama. | `HOLD/P0`: rute, titik awal/akhir, moda, medan, durasi total, jeda, kondisi fisik, dan benda yang dibawa wajib ditentukan. |
| 22 | Kesaksian Mbah Kertawana | T3 | Saksi tua menyampaikan ingatan yang bertentangan dengan arsip. | `OPEN`: waktu/lokasi pertemuan, kesempatan saksi mengamati peristiwa lama, usia pada waktu peristiwa, sumber ingatan, dan siapa mendengar. |
| 23 | Pengkhianatan Pertama | T3 | Rute kelompok diketahui pihak lain. | `HOLD/P0`: tentukan kapan rute diketahui kelompok, kapan informasi bocor, siapa penerima, bagaimana pihak lawan memperoleh dan menggunakan informasi. Bagus belum boleh dipastikan sebagai pembocor oleh Jatmika. |
| 24 | Tiga Nama | Akhir T3 | Tiga orang bermotif; akses dokumen hanya terbukti pada satu orang. | `OPEN`: pisahkan waktu akses dari motif; teori tidak boleh menyamakan kesempatan dengan kehadiran atau kesalahan. Plot Point II. |
| 25 | Arsip yang Dibakar | T4 | Sisa arsip diperiksa; pembakaran tampak selektif. | `HOLD` jika api/pembakaran menjadi bukti waktu atau pelaku: tentukan kapan terbakar, siapa pertama melihat, kapan pemadaman/pemeriksaan, akses, dan apa yang masih tersisa. |
| 26 | Surat dari Tahun 1830 | T4; dokumen `DOC-1830` | Surat lama dibaca dalam waktu adegan utama yang berbeda dari waktu pembuatannya. | `HOLD/P0`: tanggal/penulis/penerima/pembawa/custody surat fiktif harus jelas; jangan menyamakan isi dengan teks besluit/resolusi nyata yang belum diperiksa. |
| 27 | Nama dalam Aksara Jawa | T4 | Variasi penulisan nama dibandingkan dan kesalahan salin dikenali. | `OPEN`: siapa menyalin, kapan, sumber tiap varian, dan kompetensi pembaca; satu ejaan tidak cukup untuk identifikasi. |
| 28 | Penjaga Rahasia | T4 | Penjaga arsip mengaku pernah memindahkan bundel. | `HOLD/P0`: rute bundel sebelum/sesudah perpindahan, waktu, alasan, lokasi simpan, akses, dan siapa yang dapat mengonfirmasi. Pengakuan tidak mengganti jejak custody. |
| 29 | Di Balik Pendopo | T4 | Jatmika mendengar percakapan sepotong dan salah menafsirkannya. | `OPEN`: posisi pendengar, jarak, penghalang, durasi, kata yang benar-benar terdengar, dan bagian yang tidak terdengar. Tidak boleh ada pengetahuan omniscient di POV. |
| 30 | Orang yang Tidak Pernah Ada | T4 | Nama saksi ditelusuri sebagai nama samaran. | `OPEN`: sumber pembuktian alias, urutan pencarian, siapa mengetahui identitas, dan kapan kunci nama tersedia. |
| 31 | Peta Sungai | T5 | Penanda lahan dan perubahan aliran dibandingkan. | `HOLD` untuk kesimpulan lokasi pasti tanpa peta/sumber; bedakan peta fiksi, peta historis, dan peta modern pembanding. |
| 32 | Pengakuan Sekar | T5 | Sekar mengakui keluarganya menyimpan kesaksian untuk melindungi saksi. | `OPEN`: kapan kesaksian diperoleh/disimpan, siapa kustodian, bagaimana Sekar tahu, kapan ia memutuskan bicara, dan apa yang ia serahkan/ungkap. |
| 33 | Tamu Tengah Malam | T5; malam relatif | Seseorang masuk tetapi tidak mengambil barang berharga. | `HOLD` bila identitas/akses menjadi clue: tentukan waktu masuk/keluar, jalur masuk, saksi, apa yang disentuh, dan apakah tokoh benar-benar melihat atau hanya menyimpulkan. |
| 34 | Bagian Kedua | T5 | Bagian kedua manuskrip ditemukan tidak lengkap. | `HOLD/P0`: CU-006 harus punya custody individual; siapa menemukan, lokasi, waktu, kondisi, komponen hilang, dan akses harus jelas. |
| 35 | Pengkhianatan Kedua | T5 | Akses lama dan ketidakcocokan mengarah pada Ki Wirasentika. | `OPEN`: susun alibi Ki dan tokoh lain dengan waktu akses; kecurigaan bukan kepastian. Informasi yang digunakan Jatmika harus sudah diterima. |
| 36 | Nama Sang Pengkhianat | Akhir T5 | Bukti tampak menunjuk satu tokoh, tetapi detail kecil tidak cocok. | `PASS WITH CONDITIONS` hanya sebagai false resolution: jangan mengesahkan Ki sebagai dalang tunggal. Catat bukti yang menguatkan dan yang menyangkal. |
| 37 | Kota yang Berubah | T6 | Perubahan pemerintahan/kepentingan sosial-politik terasa. | `OPEN`: lokasi dan bangunan harus sesuai bukti atau diberi label rekonstruksi; jangan memproyeksikan tata kota 1910/1922 ke 1833. |
| 38 | Utusan Kolonial | T6 | Hendrik meminta dokumen untuk pemeriksaan administratif. | `HOLD` bila Hendrik tiba dari lokasi lain: perlu rute, mandat/akses fiktif, waktu kedatangan, dan siapa yang memberitahunya. Tokoh Hendrik fiktif. |
| 39 | Rumah Tanpa Pintu | T6 | Kesalahan ukuran denah diuji dan tempat simpan ditemukan. | `HOLD/P0`: denah, pengukuran, alat, akses, durasi pencarian, dan lokasi tempat simpan perlu ditetapkan; jangan gunakan teknik/alat modern. |
| 40 | Saksi Terakhir | T6 | Saksi mengungkap adanya tiga versi catatan. | `OPEN`: siapa saksi, bagaimana ia mengetahui tiga versi, apakah melihat langsung, dan urutan pembuatan/perubahan tiap versi. |
| 41 | Kematian Kedua | T6 | Kematian baru memicu saling tuduh. | `HOLD/P0`: korban, waktu, lokasi, sebab, pelaku, kesempatan, saksi, bukti, penemuan jasad/kabar, dan jalur penyebaran belum diputuskan. Tidak boleh mengunci alibi sebelum semua itu jelas. |
| 42 | Surat untuk Jatmika | T6 | Surat ayah diperiksa ulang; petunjuk mengisyaratkan kabar kematian palsu. | `HOLD/P0`: putuskan apakah surat yang sama dengan MSG-002, salinan, atau pesan lain; catat waktu baca dan bukti independen. |
| 43 | Ki Wirasentika | T6 | Mentor mengakui sebagian keterlibatan. | `OPEN`: waktu/lokasi pengakuan, siapa mendengar, bunyi pengakuan, batas yang diakui, dan apa yang belum ia akui. Jangan jadikan pengakuan bukti tunggal. |
| 44 | Malam Pengejaran | T6; malam | Jatmika dan Sekar melarikan diri sambil membawa salinan. | `HOLD/P0`: wajib audit jam per jam; rute, titik awal/akhir, pengejar, jeda, kondisi fisik, muatan, custody salinan, dan siapa melihat mereka. |
| 45 | Tiga Bagian Menjadi Satu | T7 | Sebagian besar dokumen disatukan dan dibandingkan. | `HOLD/P0`: jangan menyatakan semua bagian utuh; S-01/S-02/S-03 memiliki riwayat custody terpisah. Catat siapa menyatukan dan siapa membaca. |
| 46 | Pengakuan yang Terlambat | T7 | Bagus mengakui kebocoran karena tekanan/ketakutan. | `OPEN`: tekanan, waktu Bagus memperoleh rute, waktu/cara kebocoran, penerima, dan pengetahuan Jatmika sebelum pengakuan harus ditetapkan. |
| 47 | Di Bawah Tanah | T7 | Ruang penyimpanan berisi benda-benda yang bukan harta. | `HOLD` bila lokasi ditemukan melalui perjalanan: tentukan petunjuk, rute, akses masuk/keluar, waktu pencarian, dan custody benda. |
| 48 | Orang yang Telah Mati | Akhir T7 | Bukti menguatkan kemungkinan ayah masih hidup. | `OPEN`: minimal dua jalur petunjuk independen harus mendukung kemungkinan; waktu peristiwa ayah dan waktu Jatmika mengetahuinya dibedakan. Plot Point IV. |
| 49 | Pintu Terakhir | T8 | Petunjuk mengarah kembali ke rumah keluarga. | `HOLD` jika perjalanan pulang tidak punya slot: catat dari mana, kapan berangkat, durasi, dan apa yang dibawa. |
| 50 | Serat Watu Lembu | T8 | Tiga bagian manuskrip diuji silang; manuskrip hampir lengkap. | `HOLD/P0`: inventaris fisik tiga bagian, kelengkapan, provenance, akses, dan urutan pembacaan harus cocok. Artefak sepenuhnya fiktif. |
| 51 | Nama yang Sebenarnya | T8 | Kunci nama samaran digunakan untuk mengungkap identitas saksi. | `OPEN`: bukti kunci, pencocokan, sumber pembanding, dan batas kepastian; jangan hanya berdasar pengakuan. |
| 52 | Pengakuan Ki Wirasentika | T8 | Mentor menjelaskan perannya sebagai penulis/penghapus nama. | `OPEN`: pisahkan tindakan yang diakui, motif yang ia klaim, fakta yang dapat diuji, dan akibat yang belum ia ketahui. |
| 53 | Ayah yang Hilang | T8 | Jatmika bertemu ayah yang masih hidup. | `HOLD/P0`: rute pencarian dan pertemuan harus berasal dari petunjuk Bab 42/48; verifikasi identitas, waktu, lokasi, dan siapa yang hadir. |
| 54 | Kebohongan yang Menyelamatkan | T8 | Ayah menjelaskan pemalsuan kematian untuk melindungi Jatmika. | `OPEN`: waktu pemalsuan, pihak yang membantu, cara kabar disebar, dan alasan ayah harus cocok dengan pesan sebelumnya; penjelasan bukan pembenaran otomatis. |
| 55 | Tiga Puluh Tahun yang Hilang | T9 | Riwayat keluarga dan asal-usul catatan dijelaskan. | `OPEN`: pisahkan kronologi keluarga fiktif dari fakta Banjar; umur, generasi, dan tanggal harus cocok dengan profil karakter. |
| 56 | Pengkhianat atau Penyelamat | T9 | Jatmika menilai tindakan mentor dan ayah. | `OPEN`: refleksi harus mengikuti informasi yang benar-benar dimiliki Jatmika setelah Bab 52–54. Tidak perlu perjalanan baru kecuali adegan menetapkannya. |
| 57 | Rahasia Terakhir | T9 | Halaman penting ditemukan di antara catatan rumah tangga. | `HOLD/P0`: pola harus ditanam sebelumnya; waktu penyimpanan, siapa yang menaruh, siapa punya akses, lokasi, dan custody halaman harus masuk akal. |
| 58 | Harga Sebuah Kebenaran | T9 | Jatmika menimbang risiko publikasi penuh. | `OPEN`: tentukan durasi deliberasi dan siapa yang hadir; pastikan keputusan memakai bukti yang telah diperoleh, bukan informasi masa depan. |
| 59 | Sungai yang Menyimpan Rahasia | T9 | Salinan terbatas dipakai memulihkan kesaksian/hak; sebagian nama dilindungi. | `HOLD` sampai bentuk salinan, penerima, rute distribusi, pembawa, waktu, isi yang dibuka/ditahan, dan custody salinan induk jelas. |
| 60 | Surat yang Belum Selesai | Epilog setelah Bab 59 | Dampak keputusan terlihat; satu nama belum terungkap. | `OPEN`: tentukan jeda epilog, lokasi, perubahan selama jeda, dan siapa mengetahui nama yang masih ditahan. Jangan membatalkan resolusi utama. |

---

# BAGIAN IV — PROTOKOL AUDIT JAM PER JAM

## 8. Template satu hari cerita

Salin tabel ini untuk setiap hari relatif yang memuat lebih dari satu adegan atau perjalanan. Jam aktual baru diisi setelah rentang tanggal cerita dan rute diputuskan.

| Slot | Waktu aktual | Lokasi | Tokoh | Aktivitas/peristiwa | RT/TRV | Pesan/benda | Pengetahuan yang timbul | Jeda/hambatan | Status |
|---|---|---|---|---|---|---|---|---|---|
| `H+00` | `OPEN` | `OPEN` | `OPEN` | Titik awal hari/peristiwa | — | — | — | — | OPEN |
| `H+01` | `OPEN` | `OPEN` | `OPEN` | — | — | — | — | — | OPEN |
| `H+02` | `OPEN` | `OPEN` | `OPEN` | — | — | — | — | — | OPEN |
| `H+03` | `OPEN` | `OPEN` | `OPEN` | — | — | — | — | — | OPEN |
| `H+04` | `OPEN` | `OPEN` | `OPEN` | — | — | — | — | — | OPEN |
| `H+05` | `OPEN` | `OPEN` | `OPEN` | — | — | — | — | — | OPEN |
| `H+06` | `OPEN` | `OPEN` | `OPEN` | — | — | — | — | — | OPEN |
| `H+07` | `OPEN` | `OPEN` | `OPEN` | — | — | — | — | — | OPEN |
| `H+08` | `OPEN` | `OPEN` | `OPEN` | — | — | — | — | — | OPEN |
| `H+09` | `OPEN` | `OPEN` | `OPEN` | — | — | — | — | — | OPEN |
| `H+10` | `OPEN` | `OPEN` | `OPEN` | — | — | — | — | — | OPEN |
| `H+11` | `OPEN` | `OPEN` | `OPEN` | — | — | — | — | — | OPEN |
| `H+12` | `OPEN` | `OPEN` | `OPEN` | — | — | — | — | — | OPEN |
| `H+13` | `OPEN` | `OPEN` | `OPEN` | — | — | — | — | — | OPEN |
| `H+14` | `OPEN` | `OPEN` | `OPEN` | — | — | — | — | — | OPEN |
| `H+15` | `OPEN` | `OPEN` | `OPEN` | — | — | — | — | — | OPEN |
| `H+16` | `OPEN` | `OPEN` | `OPEN` | — | — | — | — | — | OPEN |
| `H+17` | `OPEN` | `OPEN` | `OPEN` | — | — | — | — | — | OPEN |
| `H+18` | `OPEN` | `OPEN` | `OPEN` | — | — | — | — | — | OPEN |
| `H+19` | `OPEN` | `OPEN` | `OPEN` | — | — | — | — | — | OPEN |
| `H+20` | `OPEN` | `OPEN` | `OPEN` | — | — | — | — | — | OPEN |
| `H+21` | `OPEN` | `OPEN` | `OPEN` | — | — | — | — | — | OPEN |
| `H+22` | `OPEN` | `OPEN` | `OPEN` | — | — | — | — | — | OPEN |
| `H+23` | `OPEN` | `OPEN` | `OPEN` | — | — | — | — | — | OPEN |

**Aturan:** slot 24 jam di atas adalah kisi audit, bukan klaim bahwa setiap bab berlangsung satu hari penuh. Jika adegan hanya berlangsung beberapa jam, isi slot relevan saja. Jika perjalanan melintasi tengah malam, buat dua baris hari dan satu rangkaian TRV yang sama. Jika dua tokoh bergerak paralel, gunakan baris terpisah dan periksa simultanitas.

## 9. Template audit perjalanan per segmen

| Urutan | Waktu berangkat | Titik asal | Tokoh/pembawa | Moda | Titik antara/medan | Hambatan/jeda | Waktu tiba | Titik akhir | Benda/pesan | Status |
|---:|---|---|---|---|---|---|---|---|---|---|
| 1 | OPEN | OPEN | OPEN | OPEN | OPEN | OPEN | OPEN | OPEN | OPEN | OPEN |
| 2 | OPEN | OPEN | OPEN | OPEN | OPEN | OPEN | OPEN | OPEN | OPEN | OPEN |
| 3 | OPEN | OPEN | OPEN | OPEN | OPEN | OPEN | OPEN | OPEN | OPEN | OPEN |

Perjalanan multi-segmen wajib dipecah jika moda, pembawa, kustodian, atau kondisi rute berubah. Waktu tunggu penyeberangan dan pencarian jalan harus dihitung sebagai bagian durasi total, bukan dihilangkan.

## 10. Audit simultanitas tokoh

| Waktu/slot | Jatmika | Sekar | Ki Wirasentika | Bagus | Hendrik | Tokoh lain/saksi | Konflik? |
|---|---|---|---|---|---|---|---|
| OPEN | OPEN | OPEN | OPEN | OPEN | OPEN | OPEN | Belum dapat diuji |

Satu tokoh tidak boleh berada di dua lokasi dalam slot yang sama kecuali ada bukti bahwa dua adegan berlangsung pada waktu berbeda. Jika narasi berpindah POV, tandai apakah adegan paralel, berurutan, atau kilas balik. Jangan menganggap urutan bab otomatis sama dengan urutan jam bila ada adegan paralel atau flashback.

---

# BAGIAN V — AUDIT KHUSUS PERGERAKAN KRITIS

## 11. Bab 1–4: pemicu dan kepulangan

**Rantai minimum:** kabar kematian diterima → surat diterima → Jatmika mengambil keputusan pulang → perjalanan dimulai → perjalanan selesai → rumah diperiksa → surat dibaca lebih teliti.

Poin pemeriksaan:

- MSG-001 dan MSG-002 harus memiliki jalur yang dapat dibedakan; pembawa kabar tidak otomatis pembawa surat.
- Waktu penerimaan tidak boleh digunakan untuk menyimpulkan waktu penulisan surat.
- Perjalanan Bab 2 harus dimulai setelah keputusan pulang dan selesai sebelum kedatangan Bab 3.
- Bab 3 tidak boleh memuat pemeriksaan rumah sebelum Jatmika tiba.
- Tanda rumah telah diperiksa harus terbentuk sebelum Jatmika mengamatinya; waktu dan pelaku tetap UNKNOWN bila tidak ada bukti.
- Pembacaan Bab 4 harus mengikuti akses fisik terhadap surat setelah Bab 1.

**Status:** `HOLD/P0` sampai asal pesan, titik awal perjalanan, rute, moda, dan rentang waktu disepakati.

## 12. Bab 10–12: sungai, serangan, dan peta

- Bab 10 perlu membedakan pengamatan langsung terhadap sungai dari tafsir peta.
- Jika Bab 11 terjadi malam setelah penemuan catatan kedua, catat urutan penemuan → perpindahan tokoh → serangan.
- Jangan memberi penyerang akses ke lokasi hanya karena ia dibutuhkan oleh plot; akses harus datang dari pengamatan, jaringan, kebocoran, atau kesempatan yang ditanam.
- Peta Bab 12 harus memiliki identitas unit fisik, lokasi temuan, penemu, kondisi, dan kustodian awal.
- Perjalanan pulang/keluar dari lokasi serangan harus memperhitungkan kondisi korban, kegelapan, dan kemungkinan kehilangan benda.

**Status:** `HOLD/P0` untuk kronologi serangan dan provenance peta.

## 13. Bab 18–24: pesan, pencurian, perjalanan, kebocoran

- MSG-004 (pesan peringatan dari selatan) harus memiliki sumber, utusan, rute, waktu tempuh, dan penerima aktual.
- Bab 19 memerlukan rekonstruksi custody sebelum, selama, dan sesudah pencurian; salinan palsu harus dibedakan dari dokumen yang dicuri.
- Bab 20 harus menjelaskan bagaimana wadah dapat ditemukan tanpa menyatakan waktu penempatannya sebagai fakta yang tidak diamati.
- Bab 21 harus memiliki route plan lengkap dan memperhitungkan kelelahan, bekal, jeda, serta benda yang dibawa.
- Bab 22 harus mengatur apakah saksi didatangi kelompok atau bertemu mereka; kesempatan saksi mengetahui peristiwa masa lalu harus masuk akal.
- Bab 23 hanya boleh menunjukkan rute bocor; identitas pembocor belum boleh menjadi pengetahuan Jatmika sebelum payoff Bab 46.
- Bab 24 memisahkan motif dari akses, dan akses dari keberadaan pada waktu pencurian.

**Status:** `HOLD/P0` pada MSG-004, pencurian Bab 19, perjalanan Bab 21, dan kebocoran Bab 23.

## 14. Bab 25–30: arsip, surat 1830, bundel, dan nama samaran

- Bab 25: waktu pembakaran, waktu penemuan, dan waktu pemeriksaan sisa arsip adalah tiga waktu berbeda.
- Bab 26: `DOC-1830` adalah tanggal internal dokumen fiktif; tidak boleh dibuat seolah-olah teks asli besluit atau resolusi sejarah.
- Bab 27: varian nama harus dilacak berdasarkan sumber salinan dan proses penyalinan.
- Bab 28: pengakuan penjaga arsip harus cocok dengan jalur perpindahan bundel yang sudah terjadi; pengakuan tidak boleh menjadi alat untuk menambal semua lubang custody.
- Bab 29: posisi, jarak, penghalang suara, dan durasi dengar membatasi isi yang dapat diketahui Jatmika.
- Bab 30: identitas samaran hanya boleh dibuka setelah kunci atau pembanding tersedia.

**Status:** `HOLD/P0` untuk surat 1830 dan perpindahan bundel.

## 15. Bab 31–36: peta, Sekar, bagian kedua, false resolution

- Bab 31 tidak boleh mengubah peta modern menjadi peta 1833.
- Bab 32: penyimpanan kesaksian keluarga Sekar harus memiliki waktu, kustodian, alasan, dan jalur pengetahuan Sekar.
- Bab 33: kunjungan malam memerlukan bukti masuk/keluar dan batas observasi.
- Bab 34: S-02 harus menjadi unit custody tersendiri dan tidak otomatis berada bersama S-01.
- Bab 35–36: audit alibi Ki Wirasentika dan semua tersangka berdasarkan kesempatan yang benar-benar ada.
- False resolution Bab 36 wajib mempertahankan detail yang tidak cocok; jangan mengonfirmasi mentor sebagai dalang tunggal.

**Status:** `OPEN/HOLD` bergantung pada custody S-02 dan alibi tokoh.

## 16. Bab 37–44: permintaan dokumen, kematian kedua, dan pengejaran

- Bab 37: perubahan kota harus berupa pengalaman tokoh atau rekonstruksi yang diberi label; tidak boleh mengklaim fasilitas 1833 berdasarkan peta 1910/1922.
- Bab 38: kedatangan Hendrik memerlukan jalur informasi, perjalanan, dan akses yang masuk akal; ia tokoh fiktif.
- Bab 39: pencarian tempat simpan harus didahului petunjuk tentang denah/ukuran dan dibatasi alat serta teknik sezaman.
- Bab 40: saksi harus memiliki akses pada tiga versi catatan; kapan ia melihat masing-masing versi perlu dicatat.
- Bab 41: kematian kedua adalah gap P0 paling kritis. Identitas korban, waktu, lokasi, sebab, pelaku, kesempatan, dan jalur penyebaran informasi harus diputuskan sebelum audit alibi.
- Bab 42: relasi surat dengan MSG-002 belum diputuskan.
- Bab 43: pengakuan Ki Wirasentika hanya mencakup tindakan yang benar-benar diakui.
- Bab 44: pengejaran harus dipecah per segmen. Catat siapa membawa salinan, kapan salinan berpindah tangan, kapan kelompok terlihat, waktu istirahat, kondisi fisik, dan apakah pihak pengejar memiliki informasi yang cukup untuk mengikuti.

**Status:** `HOLD/P0` khususnya Bab 41 dan 44.

## 17. Bab 45–54: sintesis manuskrip dan pencarian ayah

- Bab 45 tidak berarti manuskrip lengkap; halaman penting tetap hilang sampai Bab 57.
- Bab 46: Bagus baru mengakui kebocoran di sini; sebelum itu, Jatmika hanya mengetahui rute diketahui pihak lain.
- Bab 47: akses ke ruang bawah tanah dan penemuan benda perlu jalur petunjuk serta custody.
- Bab 48: kemungkinan ayah hidup harus ditopang petunjuk jamak, bukan satu pengakuan.
- Bab 49: perjalanan kembali ke rumah keluarga harus tercatat jika berpindah lokasi.
- Bab 50–52: tiga bagian, kunci nama, dan pengakuan mentor merupakan payoff berbeda; akses tiap tokoh harus dicatat.
- Bab 53: pertemuan ayah harus mengikuti pencarian dan petunjuk yang telah ditanam. Identitas diverifikasi dalam adegan, bukan otomatis karena seseorang mengaku.
- Bab 54: penjelasan ayah tentang pemalsuan kematian harus cocok dengan jalur MSG-001/002 dan tidak menghapus dampak emosional.

**Status:** `HOLD/P0` pada jalur pencarian ayah, identifikasi, dan relasi surat.

## 18. Bab 55–60: keputusan moral, halaman terakhir, distribusi

- Bab 55: usia dan rentang generasi keluarga harus cocok dengan Character Profile/Matrix.
- Bab 56: penilaian moral Jatmika hanya boleh memakai informasi yang telah ia peroleh sampai Bab 54.
- Bab 57: halaman terakhir harus memiliki provenance, waktu penyimpanan, custody, dan penanaman clue sebelumnya.
- Bab 58: keputusan publikasi memerlukan pemetaan risiko bagi saksi/keturunan.
- Bab 59: pengungkapan terbatas perlu ditetapkan sebagai objek/pesan: bentuk, pembuat, penerima, isi, cara distribusi, pembawa, dan custody salinan induk.
- Bab 60: jeda epilog harus cukup untuk memperlihatkan konsekuensi yang diklaim, tetapi tidak boleh menyisipkan perjalanan atau pengetahuan tanpa jalur.

**Status:** `OPEN`; Bab 57 dan 59 `HOLD/P0` sampai custody dan message selesai.

---

# BAGIAN VI — REGISTER GAP DAN PRIORITAS

## 19. Gap P0 (menghalangi sertifikasi)

| ID | Gap | Bab | Dampak | Tindakan wajib | Status |
|---|---|---:|---|---|---|
| `AJ- P0-01` | Tanggal kalender dan jarak hari antar-bab belum dikunci. | 1–60 | Tidak dapat menguji durasi, simultanitas, umur, musim, dan jeda. | Buat kalender cerita relatif setelah rute/pesan kritis dipetakan; baru konversi ke tanggal bila dibutuhkan. | OPEN |
| `AJ-P0-02` | Asal dan penerimaan kabar kematian serta surat ayah belum lengkap. | 1, 4, 42–54 | Pengetahuan awal dan twist ayah tidak dapat diuji. | Lengkapi MSG-001/002, pembawa, titik serah, waktu, dan custody. | OPEN |
| `AJ-P0-03` | RT-001/RT-003/RT-005 belum memiliki jarak dan durasi. | 2, 10, 37, 49, 53 | Perjalanan dan alibi tidak dapat disertifikasi. | Tetapkan titik dan rute rekonstruksi berdasar geografi; beri label R dan rentang. | OPEN |
| `AJ-P0-04` | Kematian pertama/serangan Bab 11 belum memiliki kronologi operasional lengkap. | 11 | Akses, alibi, dan urutan clue tidak dapat diuji. | Putuskan waktu, tempat, pelaku, korban, saksi, dan bukti melalui patch. | OPEN |
| `AJ-P0-05` | Pesan peringatan dari selatan belum memiliki jalur. | 18 | Pihak lawan dapat mengetahui hal tanpa sumber. | Lengkapi MSG-004 dan rute utusan. | OPEN |
| `AJ-P0-06` | Pencurian dokumen dan salinan palsu belum memiliki custody lengkap. | 19 | Identitas dokumen dan peluang pelaku tidak dapat diuji. | Susun CE peristiwa sebelum/saat/sesudah pencurian. | OPEN |
| `AJ-P0-07` | Perjalanan Bab 21 belum memiliki parameter rute. | 21 | Perubahan relasi dan urutan kesaksian tidak dapat diuji. | Tetapkan RT-ID, titik, moda, jeda, rentang durasi, muatan. | OPEN |
| `AJ-P0-08` | Kebocoran rute belum memiliki sumber/penerima/waktu. | 23, 46 | Bagus dapat diketahui sebagai pembocor terlalu dini atau tanpa bukti. | Lengkapi MSG-005 dan jalur Bagus. | OPEN |
| `AJ-P0-09` | Surat 1830 dan perpindahan bundel belum memiliki custody. | 26, 28 | Dokumen dapat muncul tanpa asal atau tertukar dengan arsip sejarah. | Tetapkan objek fiktif, pembuat, waktu, kustodian, dan perpindahan. | OPEN |
| `AJ-P0-10` | Kematian kedua belum memiliki data operasional. | 41 | Alibi dan tuduhan tidak dapat diuji. | Putuskan korban, waktu, lokasi, sebab, pelaku, kesempatan, saksi, bukti, dan jalur kabar. | OPEN |
| `AJ-P0-11` | Rute pengejaran belum dirinci. | 44 | Perjalanan, kelelahan, custody, dan simultanitas rawan mustahil. | Pecah perjalanan per segmen dan uji seluruh tokoh/pengejar. | OPEN |
| `AJ-P0-12` | Jalur bukti bahwa ayah hidup dan rute pertemuan belum lengkap. | 42, 48–54 | Twist dapat terasa kebetulan. | Minimal dua petunjuk independen, rute pencarian, identifikasi, dan waktu pertemuan. | OPEN |
| `AJ-P0-13` | S-01/S-02/S-03 belum memiliki custody terpisah. | 12, 34, 45, 50–52 | Manuskrip dapat menyatu/berpindah tanpa jejak. | Buat jalur CU/CE/CA masing-masing bagian. | OPEN |
| `AJ-P0-14` | Halaman terakhir dan pengungkapan terbatas belum memiliki jalur fisik/pesan. | 57–59 | Payoff dan konsekuensi akhir tidak dapat diaudit. | Lengkapi provenance halaman, MSG-015, penerima, dan distribusi. | OPEN |

## 20. Gap P1 (perlu ditutup sebelum adegan final)

| ID | Gap | Bab | Tindakan |
|---|---|---:|---|
| `AJ-P1-01` | Titik dan kondisi pengamatan penguntit belum jelas. | 6 | Batasi sudut pandang dan jarak observasi. |
| `AJ-P1-02` | Janji pertemuan saksi dan sumber informasi belum jelas. | 7 | Tetapkan siapa membuat janji, kapan, dan bagaimana Jatmika tahu. |
| `AJ-P1-03` | Akses Ki pada salinan/catatan belum dipetakan. | 8–9, 35–36, 43, 52 | Sinkronkan Character Matrix, POV, Evidence, dan Custody. |
| `AJ-P1-04` | Posisi saksi dan peluang mendengar percakapan belum diuji. | 29 | Tentukan batas suara dan informasi. |
| `AJ-P1-05` | Kedatangan Hendrik dan sumber informasinya belum lengkap. | 38 | Buat jalur perjalanan/pesan yang masuk akal. |
| `AJ-P1-06` | Waktu dan kondisi ruang simpan belum diketahui. | 39, 47 | Tetapkan akses dan durasi pencarian. |
| `AJ-P1-07` | Tiga versi catatan belum memiliki kronologi pembuatan. | 40, 50–52 | Buat riwayat tiap versi. |
| `AJ-P1-08` | Jeda epilog belum ditentukan. | 60 | Tetapkan jeda relatif dan konsekuensi yang terlihat. |

---

# BAGIAN VII — PROSEDUR SERTIFIKASI

## 21. Checklist per perjalanan

- [ ] RT-ID dan TRV-ID tersedia serta konsisten.
- [ ] Titik awal, titik akhir, dan titik antara ditetapkan.
- [ ] Dasar geografi diberi label P/D/S/L/R/GAP.
- [ ] Moda dan akses tokoh masuk akal untuk 1830–1835.
- [ ] Jarak memiliki metode ukur dan tidak berasal dari proyeksi jalan modern.
- [ ] Durasi berupa rentang yang mencakup gerak, jeda, hambatan, dan penyeberangan.
- [ ] Kondisi musim/cuaca ditulis sebagai asumsi jika tidak ada bukti harian.
- [ ] Benda dan pesan yang dibawa tercatat di Evidence/Custody/Message Ledger.
- [ ] Waktu tiba tidak mendahului pesan atau orang yang dibawa.
- [ ] Tidak ada tumpang tindih lokasi tokoh.
- [ ] Alibi dan kesempatan diuji.
- [ ] Scene Card dan Timeline telah diperbarui.

## 22. Checklist per bab

- [ ] Waktu adegan dibedakan dari waktu dokumen/ingatan.
- [ ] Urutan sebab-akibat mengikuti Master Plot dan Timeline.
- [ ] Semua perjalanan memiliki rute/durasi atau tidak diklaim secara presisi.
- [ ] Tokoh hanya mengetahui hal yang sudah diterima/dilihat/didengar/disimpulkan secara sah.
- [ ] Semua objek yang berpindah memiliki custody event.
- [ ] Pesan memiliki pembuat, pengirim, pembawa, penerima, dan waktu yang sesuai kebutuhan adegan.
- [ ] Bukti asli, salinan, fragmen, dan transkripsi tidak tertukar.
- [ ] Kondisi fisik, kelelahan, cedera, pakaian, dan muatan berlanjut antaradegan.
- [ ] Fakta sejarah dan rekonstruksi fiksi dibedakan.
- [ ] Tidak ada fasilitas, moda, alat, atau istilah anakronistis.
- [ ] Conflict record dan patch dibuat bila ada perubahan kanon.

## 23. Syarat status akhir

Sebuah bab hanya dapat dinaikkan menjadi `CERTIFIED` apabila seluruh gap P0 yang memengaruhi bab tersebut sudah diselesaikan atau diberi keputusan editorial formal yang dapat diuji. `PASS WITH CONDITIONS` harus menyebutkan asumsi rekonstruksi secara eksplisit. `OPEN` tidak boleh dipoles menjadi `PASS` hanya karena adegan sudah ditulis.

---

# BAGIAN VIII — CROSSWALK DAN PATCH

## 24. Crosswalk lintas dokumen

| Perubahan pada | Dokumen yang wajib diperiksa | Uji utama |
|---|---|---|
| Tanggal/jam/peristiwa | Timeline, Master Plot, Route, Message, Custody, POV, Scene Card | Urutan, durasi, simultanitas, dan pengetahuan. |
| Rute/moda/durasi | Route Ledger, Timeline, Message, Custody, POV, Scene Card | Kelayakan lintasan, alibi, pesan, dan benda yang dibawa. |
| Pembawa/penerima pesan | Message Ledger, Custody, POV, Timeline, Route | Waktu sampai, akses isi, dan jalur penyebaran. |
| Pemegang/lokasi benda | Custody, Evidence, POV, Timeline, Scene Card | Tidak ada lompatan custody/akses. |
| Pelaku/korban kematian kedua | Master Plot, Timeline, Character Matrix, Mystery, Evidence, POV, Custody, Scene Card | Motif, kesempatan, waktu, bukti, dan alibi. |
| Identitas/pengetahuan tokoh | Character Matrix, POV, Message, Evidence, Scene Card | Tidak ada pengetahuan atau akses retroaktif. |
| Detail sejarah/geografi | Riset Sejarah, Claim Register, Timeline, Route, Scene Card | Status kepastian dan batas fakta/fiksi. |

## 25. Format patch wajib

| Elemen | Isi |
|---|---|
| Patch ID | `PATCH-AJ-YYYY-NNN`. |
| Masalah | Gap, kontradiksi, atau kemustahilan yang ditemukan. |
| Sumber | Dokumen/adegan/riset yang mendasari. |
| Keputusan sebelum → sesudah | Nyatakan perubahan secara eksplisit. |
| Alasan | Logika waktu, geografi, karakter, atau dramatik. |
| Bab/scene terdampak | Daftar lengkap. |
| ID terdampak | RT, TRV, MSG, EV, CU, CE, CA, TL, CL, dan ID lain. |
| Perubahan wajib | Dokumen yang harus diperbarui. |
| Perubahan dilarang | Kanon yang tidak boleh berubah sebagai efek samping. |
| Regression audit | Periksa bab sebelum/sesudah dan semua referensi ID. |
| Status | `PROPOSED / APPROVED / REJECTED / CERTIFIED`. |

Urutan propagasi mengikuti Project Document Control: Master Plot/Timeline → Character Matrix/POV → Mystery → Evidence/Custody → Message → Route/Audit → Scene Card → naskah → regression audit.

---

# BAGIAN IX — KESIMPULAN AUDIT VERSI 0.1

## 26. Temuan utama

1. Struktur 5 bagian/60 bab dan urutan dramatik dapat dipakai sebagai kerangka audit.
2. Timeline yang ada masih memakai fase relatif T0–T9; tanggal kalender, bulan, jam, dan jeda antar-bab belum dikunci.
3. Route Ledger menetapkan lima koridor utama tetapi belum menetapkan jarak maupun durasi kanonis. Karena itu, perjalanan Bab 2, 10, 15, 21, 44, 49, dan 53 belum dapat dinyatakan lolos audit.
4. Message Ledger sudah mengidentifikasi pesan prioritas, tetapi jalur beberapa pesan masih OPEN; terutama MSG-001/002, MSG-004, MSG-005, pesan ayah, dan pengungkapan akhir.
5. Custody Ledger menegaskan bahwa surat, keris, tiga bagian Serat, peta/fragmen, bundel, dan halaman terakhir belum memiliki rantai lengkap.
6. Kematian kedua Bab 41 dan pengejaran Bab 44 adalah dua titik P0 yang paling berisiko merusak alibi dan kontinuitas.
7. Pengungkapan ayah hidup pada Bab 48–54 memerlukan petunjuk independen dan rute pertemuan yang ditanam, bukan kebetulan.
8. Audit ini belum dapat memberikan sertifikasi jam per jam karena data pemiliknya belum tersedia/terkunci. Mengisi jam pasti sekarang akan menciptakan presisi palsu.

## 27. Keputusan operasional

- Pertahankan seluruh tanggal adegan utama sebagai `OPEN` sampai kalender cerita disusun dari dependensi pesan, custody, dan rute.
- Gunakan RT-001 sampai RT-005 sebagai koridor kerja, bukan sebagai jalur historis terverifikasi.
- Prioritaskan penutupan gap P0-01 sampai P0-14, dimulai dari pesan Bab 1, perjalanan Bab 2, pencurian Bab 19, kebocoran Bab 23, surat/bundel Bab 26–28, kematian kedua Bab 41, pengejaran Bab 44, dan pertemuan ayah Bab 53.
- Jangan mengunci tanggal atau jam hanya untuk memenuhi format audit.
- Jangan menaikkan status dokumen menjadi `CERTIFIED` sebelum regression audit lintas dokumen selesai.

## 28. Status sertifikasi

| Area | Status | Catatan |
|---|---|---|
| Struktur Bab 1–60 | `PROVISIONAL-SYNC` | Mengikuti Timeline/Master Plot 1.0. |
| Kalender cerita dan jam adegan | `OPEN` | Tanggal dan jam belum ditetapkan. |
| Koridor rute | `PROVISIONAL/OPEN` | RT-003 provisional; RT-001/002/004/005 open. |
| Jarak dan durasi | `OPEN` | Tidak ada angka kanonis yang ditetapkan. |
| Perjalanan pesan | `OPEN/P0` | Sejumlah jalur belum lengkap. |
| Custody benda/dokumen | `OPEN/P0` | Tiga bagian Serat dan dokumen utama belum memiliki rantai lengkap. |
| Simultanitas/alibi | `NOT TESTABLE` | Menunggu kalender dan durasi rute. |
| Kematian kedua | `OPEN/P0` | Operasional belum diputuskan. |
| Kesiapan drafting final | `NOT CERTIFIED` | Audit ini kerangka operasional, bukan sertifikat kelayakan seluruh bab. |

**Akhir dokumen — `000_audit_jam_per_jam_route_feasibility_bab_1-60.md`**

## Addendum FIC-PATCH-002 — pembaruan Bab 48–53

- B48 ditetapkan 16 Mei 1833, 16.00–17.00 (`FIC-R`).
- B49–B52 berlangsung 17–20 Mei 1833; `MSG-016` disampaikan pada B52, 20 Mei 16.00–17.00.
- B53: RT-007 pada 21 Mei 1833; berangkat 07.00, tiba sekitar 09.30–10.00, berjalan kaki 2–3 jam untuk 4–6 km (seluruh parameter adalah rekonstruksi fiktif `R`).
- B54: 21 Mei 1833, 11.15–13.00.
- Jalur informasi B48–53 kini tertutup secara naratif; rute RT-007 bukan validasi historis.
- Metadata kurir MSG-002, detail upstream rumor MSG-001, EV-05 pra-penemuan, dan rincian ancaman MSG-014 tetap terbuka.

**Status pembaruan:** `PASS WITH OPEN LIMITATIONS — NOT CERTIFIED`; lihat `000_regression_audit_fic_patch_002_enam_bab.md`.

## TEMPORAL-PATCH-001 — supersesi audit waktu untuk jangkar yang telah diputuskan

Bagian awal audit yang menyatakan belum ada tanggal/jam untuk seluruh rangkaian tidak berlaku untuk jangkar yang kemudian ditetapkan oleh FIC-PATCH-002, PROVENANCE-PATCH-003/004, dan TEMPORAL-PATCH-001. Jangkar kini tersedia untuk B01, B04, B42, B47–B54 serta pertemuan sumber MSG-016 pada 12 Mei. Gunakan urutan dan waktu pada TEMPORAL-PATCH-001 sebagai data terbaru.

**Hasil uji terbatas:** urutan B47 pagi→B48 sore konsisten; waktu sumber MSG-016 12 Mei terpisah dari relay 20 Mei; B53 perjalanan 07.00→tiba 09.30–10.00→pertemuan 10.00–11.00 mendahului B54 11.15; B01 penerimaan surat dan rumor berjarak 1 jam 45 menit. Tidak ditemukan konflik aritmetis di antara jangkar tersebut.

**Batas:** audit jam-per-jam Bab 1–60 tetap NOT CERTIFIED. Kalender bab lain, upstream route MSG-001/002, kematian kedua B41, pengejaran B44, serta beberapa jalur pesan/custody belum memiliki data cukup. Jangan mengubah OPEN menjadi jam pasti.

## ROUTE-PATCH-001 — uji terbatas RT-007 dan batas perjalanan lain

**Hasil:** `PASS WITH OPEN LIMITATIONS — NOT CERTIFIED`.

- RT-007: 21 Mei 1833 (`FIC-R`), berangkat 07.00, tiba 09.30–10.00. Durasi tersirat 2,5–3 jam sesuai rentang 2–3 jam. Jarak 4–6 km dan moda berjalan kaki adalah asumsi fiktif `R`, bukan data geografis.
- Pertemuan B53 10.00–11.00 mendahului B54 11.15. Selang 15 menit dicatat sebagai urutan waktu saja; tidak diasumsikan adanya perpindahan lokasi. Jika Scene Card kelak menempatkan B54 di lokasi berbeda, perpindahan harus diuji ulang.
- Tidak ada titik antara, penyeberangan, jembatan, nama jalan, koordinat PT-008, atau kondisi cuaca yang ditambahkan.
- MSG-002/kurir: waktu penerimaan 08.30 bukan dasar untuk menghitung waktu berangkat atau ETA upstream. Tetap `NO ROUTE CLAIM`.
- MSG-001/perantara: rantai informasi lisan, bukan rute kurir; tidak diberi RT-ID.
- Pertemuan Ayah–Ki dan relay MSG-016 tidak diberi lintasan fisik tanpa titik/waktu perjalanan yang sah.

Hasil RT-007 hanya menunjukkan konsistensi internal naratif. RT-007 belum tervalidasi secara geografis atau historis; perjalanan bab lain tetap OPEN/HOLD sesuai gap masing-masing. Lihat `000_route_patch_001_uji_kelayakan_perjalanan.md` dan `000_regression_audit_route_patch_001.md`.
