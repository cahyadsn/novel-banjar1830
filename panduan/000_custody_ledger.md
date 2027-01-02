# 000 — Custody Ledger
## *Misteri Banjarwatulembu: Rahasia yang Dikubur Sungai Serayu*

**Nama file kanonis:** `000_custody_ledger.md`  
**Versi:** 1.1 — ID-PATCH-001 diterapkan  
**Tanggal penyusunan:** 31 Desember 2026  
**Status dokumen:** PROVISIONAL-SYNC; belum CERTIFIED atau LOCKED  
**Acuan tertinggi:** `000_panduan_utama.md`  
**Acuan bukti:** `000_evidance_register.md`  
**Acuan plot:** `000_master_plot.md`  
**Acuan kronologi:** `000_timeline.md`  
**Acuan pesan:** `000_message_ledger.md` (dokumen aktif; identitas pesan dan akses harus disinkronkan)  
**Acuan pengetahuan:** `000_pov_knowledge_ledger.md`  
**Acuan misteri:** `000_mystery_ledger.md`  
**Cakupan cerita:** 5 bagian, 60 bab; latar sejarah 1830–1835 dengan pusat dramatik 1833

---

# 0. Kedudukan, tujuan, dan batas kewenangan

## 0.1 Tujuan

Custody Ledger adalah register operasional untuk mencatat **siapa yang secara fisik menguasai, menyimpan, memindahkan, menyerahkan, menerima, menemukan, meminjam, menyembunyikan, kehilangan, atau memperoleh akses terhadap benda/dokumen**, serta kapan, di mana, dengan cara apa, dan dalam kondisi bagaimana tindakan itu berlangsung.

Ledger ini menjawab:

1. Objek apa yang sedang dilacak, dan apa identitas unit fisiknya?
2. Siapa pemilik yang diketahui, siapa kustodian aktual, dan siapa yang hanya memiliki akses sementara?
3. Kapan dan di mana objek berpindah tangan atau berpindah tempat?
4. Bagaimana perpindahan terjadi: penyerahan, pinjaman, penemuan, pencurian, penyimpanan, penyalinan, pemecahan, atau cara lain?
5. Siapa yang menyaksikan atau dapat mengonfirmasi peristiwa custody?
6. Bagaimana kondisi, kelengkapan, segel, pembungkus, atau susunan objek sebelum dan sesudah perpindahan?
7. Siapa yang dapat melihat, menyentuh, membaca, menyalin, atau memeriksa objek—dan tindakan mana yang benar-benar dilakukan?
8. Apakah rantai penguasaan utuh, parsial, diperselisihkan, atau belum diketahui?

Ledger ini **tidak** menentukan sendiri keaslian objek, kebenaran isi, makna petunjuk, atau apa yang diketahui tokoh. Penilaian tersebut tetap berada pada register terkait.

## 0.2 Pembagian kewenangan

| Dokumen | Pertanyaan utama | Batas terhadap Custody Ledger |
|---|---|---|
| `000_panduan_utama.md` | Prinsip kanon, etika fiksi, anti-retroaktif, dan aturan kontinuitas | Menjadi acuan tertinggi; ledger tidak boleh melonggarkan prinsipnya. |
| `000_evidance_register.md` | Apa objek/bukti itu, klasifikasi, autentikasi, kondisi, dan proposisi yang didukung | Evidence ID menjadi identitas rujukan; ledger ini mencatat riwayat penguasaan fisik. |
| `000_message_ledger.md` | Siapa membuat, mengirim, membawa, menerima, dan mengetahui isi pesan | Perjalanan surat/pesan dicatat di sana; custody mencatat penguasaan fisik surat sebagai objek. |
| `000_pov_knowledge_ledger.md` | Apa yang diketahui tokoh, kapan, dari siapa, dan melalui jalur apa | Akses fisik tidak otomatis menjadi pengetahuan atau pemahaman. |
| `000_timeline.md` | Urutan dan waktu peristiwa | Waktu custody harus konsisten; jangan menciptakan tanggal yang masih OPEN. |
| `000_mystery_ledger.md` | Fungsi clue, teori, red herring, dan payoff | Ledger ini tidak menetapkan makna dramatik sebuah benda. |
| `000_master_plot.md` | Sebab-akibat dan struktur lima bagian | Ledger ini tidak mengubah plot atau jawaban kanonis. |
| `000_karakter_matrix.md` | Kapasitas, relasi, kepentingan, dan akses tokoh | Kemampuan memperoleh/menyimpan objek harus masuk akal dan konsisten. |

## 0.3 Hierarki dan penyelesaian konflik

Ikuti hierarki kanon pada panduan induk. Jika ada perbedaan antara ledger ini, Evidence Register, Timeline, Message Ledger, POV Knowledge Ledger, Master Plot, atau Scene Card:

1. Jangan mengubah catatan secara diam-diam.
2. Buat **Conflict Record** dengan dua versi, sumber, dampak, dan keputusan yang dibutuhkan.
3. Tandai peristiwa atau rentang custody yang diperselisihkan sebagai `DISPUTED` atau `OPEN`.
4. Ajukan patch yang mencantumkan semua dokumen dan bab terdampak.
5. Jangan mengesahkan adegan yang bergantung pada custody P0 sebelum konflik diselesaikan atau diberi keputusan editorial formal.

## 0.4 Prinsip wajib

- **Kepemilikan hukum, penguasaan fisik, penyimpanan, dan akses adalah empat hal berbeda.**
- Orang yang memegang benda belum tentu pemiliknya.
- Orang yang memiliki benda belum tentu sedang menyimpannya.
- Orang yang melihat atau menyentuh objek belum tentu membaca isinya.
- Orang yang membaca belum tentu memahami atau menafsirkan dengan benar.
- Mengetahui keberadaan objek tidak berarti mengetahui lokasinya saat ini.
- Akses ke satu bagian manuskrip tidak berarti akses ke bagian lain.
- Menguasai salinan tidak berarti menguasai naskah induk.
- Objek tidak boleh berpindah tangan, tempat, isi, atau kondisi tanpa peristiwa yang dapat dilacak.
- Jangan menyimpulkan pelaku pencurian, pemalsuan, penghapusan, atau pemindahan hanya dari motif dan kesempatan.
- Jangan mengisi kekosongan rantai custody dengan asumsi naratif.
- Waktu kejadian, waktu ditemukan, waktu diserahkan, waktu diterima, dan waktu dibaca harus dibedakan.
- Jika waktu tepat tidak diketahui, gunakan rentang atau `UNKNOWN`; jangan menciptakan presisi palsu.
- Setiap klaim custody harus menyebut sumber pengetahuan: pengamatan langsung, saksi, catatan, pengakuan, atau inferensi.
- Pengakuan satu tokoh tidak otomatis membuat seluruh rantai custody terverifikasi.

---

# BAGIAN I — MODEL DATA DAN ID

## 1. Skema ID

Gunakan ID stabil dan jangan pernah memakai ulang ID yang sudah dibatalkan.

| Pola | Fungsi |
|---|---|
| `CU-###` | Satu objek/unit fisik yang memiliki riwayat custody sendiri. |
| `CE-###` | Satu peristiwa custody: penyerahan, penerimaan, penemuan, pemindahan, kehilangan, dan sebagainya. |
| `CA-###` | Satu catatan akses: melihat, menyentuh, membaca, menyalin, atau memeriksa. |
| `CS-###` | Satu lokasi penyimpanan atau titik custody yang teridentifikasi. |
| `CC-###` | Satu konflik/putus rantai custody yang perlu diselesaikan. |
| `CP-###` | Satu patch/perubahan kanonis terkait custody. |

**Aturan tautan:** setiap CU harus ditautkan ke Evidence ID yang sesuai. Jika Evidence Register belum menetapkan ID fisik, tulis `EV-ID: PENDING` dan jangan membuat ID tandingan. CU ID melacak rantai penguasaan; EV ID mengidentifikasi bukti.

## 2. Jenis peran dalam custody

| Peran | Definisi |
|---|---|
| `LEGAL-OWNER` | Pihak yang dinyatakan memiliki hak kepemilikan; dasar klaim harus dicatat. |
| `PHYSICAL-CUSTODIAN` | Pihak yang secara nyata memegang atau menguasai objek pada waktu tertentu. |
| `STORAGE-HOLDER` | Pihak yang menyediakan tempat penyimpanan, meski tidak selalu memegang objek. |
| `TEMPORARY-HOLDER` | Pihak yang memegang objek untuk waktu atau tujuan terbatas. |
| `CARRIER` | Pihak yang membawa objek dari satu tempat ke tempat lain. |
| `DISCOVERER` | Pihak yang pertama menemukan objek dalam konteks peristiwa tertentu. |
| `WITNESS` | Pihak yang menyaksikan peristiwa custody; tidak otomatis menjadi kustodian. |
| `ACCESS-ONLY` | Pihak yang mendapat akses terbatas tanpa penguasaan penuh. |
| `CLAIMANT` | Pihak yang mengaku memiliki atau berhak menguasai objek, tetapi klaimnya belum diverifikasi. |

Satu tokoh dapat memegang beberapa peran pada waktu berbeda. Catat peran per peristiwa, bukan sebagai label permanen karakter.

## 3. Jenis peristiwa custody

Gunakan salah satu atau beberapa label berikut:

- `CREATED/ASSEMBLED` — objek dibuat atau bagian-bagiannya dirakit.
- `RECEIVED` — diterima dari pihak lain.
- `HANDOVER` — diserahkan secara sadar.
- `LOANED` / `RETURNED` — dipinjamkan atau dikembalikan.
- `FOUND` — ditemukan; pemilik sebelumnya belum tentu diketahui.
- `STOLEN/TAKEN` — diambil tanpa persetujuan; gunakan hanya jika peristiwa atau dasar inferensinya tercatat.
- `HIDDEN/STORED` — disembunyikan atau ditempatkan untuk disimpan.
- `MOVED` — dipindahkan oleh kustodian yang sama.
- `COPIED/TRANSCRIBED` — dibuat salinan/transkripsi; objek induk tetap unit terpisah.
- `SEPARATED/REJOINED` — bagian dipisah atau disatukan kembali.
- `INSPECTED` — diperiksa tanpa perpindahan kepemilikan.
- `LOST/MISSING` — keberadaan atau lokasi tidak diketahui.
- `RECOVERED` — ditemukan kembali setelah hilang/diambil.
- `DESTROYED/DAMAGED` — rusak atau dihancurkan; catat dasar dan saksi.
- `DISPUTED` — peristiwa atau pelakunya diperselisihkan.
- `UNKNOWN` — informasi belum tersedia.

Jangan menggunakan `STOLEN`, `FORGED`, `DESTROYED`, atau label yang menyatakan niat sebagai fakta jika yang diketahui hanya hasil atau dugaan.

---

# BAGIAN II — FORMAT CATATAN

## 4. Kartu identitas objek (CU)

Setiap objek penting memiliki satu kartu induk.

| Kolom | Isi wajib |
|---|---|
| Custody ID | ID stabil `CU-###`. |
| Evidence ID | ID dari Evidence Register; jika belum ada, `PENDING`. |
| Nama kerja | Nama netral objek, tidak menyimpulkan keaslian. |
| Identitas unit | Objek tunggal, bundel, lembar, fragmen, salinan, pembungkus, atau bagian. |
| Parent/child/related | Hubungan dengan objek induk, bagian lain, salinan, atau benda terkait. |
| Kategori | Dokumen, manuskrip, surat, peta, benda, jejak, dan sebagainya. |
| Status sejarah/fiksi | `FICTIONAL-IN-WORLD`, `HISTORICAL-REAL`, `HISTORICAL-REFERENCED`, `RECONSTRUCTED`, atau `DISPUTED`. |
| Deskripsi teramati | Bentuk dan ciri yang sudah ditetapkan; hindari detail material yang belum diputuskan. |
| Kondisi awal | Kondisi pada kemunculan pertama yang benar-benar dirancang/tercatat. |
| Pemilik awal | Nama atau `UNKNOWN`; bedakan pemilik yang diklaim dan terverifikasi. |
| Kustodian awal | Nama atau `UNKNOWN`. |
| Lokasi awal | Lokasi cerita atau `UNKNOWN`; jangan menyamakan lokasi naratif dengan koordinat historis. |
| Dasar provenance | Kesaksian, catatan, pengakuan, dokumen, atau inferensi. |
| Status rantai | `INTACT`, `PARTIAL`, `BROKEN`, `DISPUTED`, `UNKNOWN`, atau `NOT-STARTED`. |
| Bab/adegan terkait | Bab dan adegan; gunakan `OPEN` jika belum ditetapkan. |
| Cross-reference | Evidence, Message, Mystery, Timeline, POV, dan Scene Card ID. |
| Catatan/gap | Pertanyaan yang belum terjawab, prioritas, dan tindakan berikutnya. |

## 5. Catatan peristiwa custody (CE)

Setiap perpindahan atau perubahan penguasaan wajib memiliki satu baris peristiwa.

| Kolom | Isi wajib |
|---|---|
| Event ID | `CE-###`. |
| Custody ID | Objek yang berpindah/berubah. |
| Jenis peristiwa | Salah satu label pada Bagian 3. |
| Waktu mulai | Tanggal/jam atau rentang; `OPEN` jika belum ditetapkan. |
| Waktu selesai | Jika relevan; jangan menyamakan dengan waktu mulai. |
| Lokasi asal | Tempat sebelum peristiwa. |
| Lokasi tujuan | Tempat setelah peristiwa. |
| Pihak sebelum | Kustodian sebelum peristiwa atau `UNKNOWN`. |
| Pihak sesudah | Kustodian setelah peristiwa atau `UNKNOWN`. |
| Cara perpindahan | Penyerahan, dibawa, ditemukan, disimpan, dicuri, dan sebagainya. |
| Saksi | Nama/sumber saksi; `NONE-KNOWN` hanya jika sudah diaudit. |
| Dasar pencatatan | Pengamatan langsung, kesaksian, dokumen, pengakuan, atau inferensi. |
| Kondisi sebelum | Kondisi objek tepat sebelum peristiwa, jika diketahui. |
| Kondisi sesudah | Kondisi objek setelah peristiwa, jika diketahui. |
| Segel/pembungkus | Ada/tidak/tidak diketahui; jangan mengasumsikan. |
| Tingkat kepastian | `DIRECT`, `CORROBORATED`, `REPORTED`, `INFERRED`, atau `UNKNOWN`. |
| Status | `CONFIRMED`, `PROVISIONAL`, `DISPUTED`, `OPEN`, atau `REJECTED`. |
| Referensi | Bab/adegan, EV ID, MSG ID, Timeline ID, CA ID. |
| Catatan | Keterbatasan, kontradiksi, atau tindak lanjut. |

## 6. Catatan akses (CA)

Akses dicatat terpisah dari custody. Satu tokoh bisa melihat objek tanpa memegangnya; bisa memegang tanpa membaca; bisa membaca tanpa memahami.

| Kolom | Isi |
|---|---|
| Access ID | `CA-###`. |
| Custody ID / Evidence ID | Objek yang diakses. |
| Tokoh | Pihak yang memperoleh akses. |
| Jenis akses | `SAW`, `TOUCHED`, `HELD`, `OPENED`, `READ`, `COPIED`, `INSPECTED`, `HEARD-ABOUT`, atau `UNKNOWN`. |
| Waktu/tempat | Waktu dan lokasi akses. |
| Durasi/batas | Penuh, sekilas, sebagian, dibatasi, atau `UNKNOWN`. |
| Bagian yang diakses | Sampul, satu lembar, satu bagian, seluruh isi, atau `UNKNOWN`. |
| Hasil pengetahuan | Apa yang secara wajar diketahui; tautkan ke POV Knowledge Ledger. |
| Sumber pengetahuan | Pengalaman sendiri, saksi, atau catatan. |
| Kepastian | `DIRECT`, `PARTIAL`, `REPORTED`, `INFERRED`, `UNKNOWN`. |
| Bab/adegan | Lokasi adegan. |
| Catatan | Salah baca, salah tafsir, atau batas akses. |

## 7. Lokasi penyimpanan (CS)

Lokasi dicatat dengan nama yang dipakai dalam cerita dan deskripsi secukupnya. Jangan menambahkan koordinat atau denah historis tanpa sumber.

| Kolom | Isi |
|---|---|
| Storage ID | `CS-###`. |
| Nama lokasi | Nama kerja lokasi. |
| Deskripsi | Ciri yang sudah ditetapkan dalam plot/adegan. |
| Jenis akses | Terbuka, terbatas, privat, dijaga, atau `UNKNOWN`. |
| Pengelola/kustodian | Pihak yang mengendalikan akses, jika diketahui. |
| Periode penggunaan | Rentang waktu atau `OPEN`. |
| Objek terkait | CU ID. |
| Dasar | Adegan, kesaksian, atau dokumen. |
| Catatan sejarah | Apakah lokasi fiktif, rekonstruksi, atau historis terverifikasi. |

---

# BAGIAN III — INVENTARIS AWAL OBJEK

**Peringatan:** daftar di bawah adalah inventaris kerja yang diturunkan dari Master Plot dan Evidence Register. Entri ini tidak menetapkan pemilik, kustodian, tempat penyimpanan, atau perpindahan yang belum ditentukan. Semua rantai awal berstatus `NOT-STARTED` atau `UNKNOWN` sampai peristiwa cerita ditetapkan.

## 8. Daftar objek yang perlu dilacak

| Custody ID | Evidence ID | Objek | Unit dan batas identitas | Status awal custody | Prioritas |
|---|---|---|---|---|---|
| `CU-001` | `EV-01` | Surat ayah Jatmika | Satu surat fisik; pembuat ayah, penerima Jatmika, dan urutan pemegang Ayah → kurir titipan → Jatmika dikunci pada tingkat plot. | `PARTIAL / PROVENANCE-DECIDED`; tanggal, identitas kurir, moda, rute, kondisi, dan penyimpanan setelah penerimaan OPEN. | P0 |
| `CU-002` | `EV-02` | Placeholder historis — tidak ada objek fisik | `MSG-001` adalah kabar lisan; CU-002 dipertahankan hanya untuk keterlacakan ID dan tidak merepresentasikan unit benda. | `NOT-APPLICABLE — ORAL MESSAGE`; tidak boleh diaktifkan tanpa patch kanonis baru yang menetapkan objek fisik. | P0 |
| `CU-003` | `EV-03` | Tanda rumah ayah telah diperiksa | Jejak/tanda yang terlihat; bukan otomatis benda yang dapat dipindahkan. Jika berupa jejak tetap, custody mencatat lokasi dan akses, bukan pemilik benda. | `OPEN` — jenis jejak, lokasi, pembuat, dan waktu belum ditetapkan. | P1 |
| `CU-004` | `EV-04` | Keris bertanda Watu Lembu | Satu benda fisik; tanda, asal, usia, pemilik, dan arti belum ditetapkan. | `OPEN` — pemilik/kustodian awal belum diketahui. | P1 |
| `CU-005` | `PENDING` | Serat Watu Lembu — S-01 Catatan Tanah | Bagian pertama manuskrip fiktif; unit fisik, jumlah lembar, dan versi belum diputuskan. | `NOT-STARTED` — jangan mengarang custody. | P0 |
| `CU-006` | `PENDING` | Serat Watu Lembu — S-02 Daftar Kesaksian | Bagian kedua manuskrip fiktif; diperlakukan terpisah dari S-01 dan S-03. | `NOT-STARTED` — jangan mengarang custody. | P0 |
| `CU-007` | `PENDING` | Serat Watu Lembu — S-03 Catatan Perubahan | Bagian ketiga manuskrip fiktif; memuat fungsi kunci/riwayat perubahan dalam rancangan plot, tetapi isi rinci dan custody masih OPEN. | `NOT-STARTED` — jangan mengarang custody. | P0 |
| `CU-008` | `PENDING` | Salinan/fragmen catatan dan peta terbelah | Objek yang muncul dalam rangkaian petunjuk awal; tentukan apakah satu unit, beberapa fragmen, atau beberapa salinan sebelum memberi ID anak. | `OPEN` — identitas unit dan hubungan induk-anak belum ditetapkan. | P0 |
| `CU-009` | `PENDING` | Catatan keluarga ayah yang tidak utuh | Kumpulan atau satuan dokumen belum diputuskan; jangan menyamakan dengan Serat Watu Lembu. | `OPEN` — inventaris lembar dan bagian yang hilang belum tersedia. | P1 |
| `CU-010` | `PENDING` | Dokumen/versi pembanding yang dipakai menguji perubahan | Belum jelas apakah berupa salinan, petikan, transkripsi, atau catatan terpisah. | `OPEN` — perlu identitas dan hubungan ke EV/Proposition. | P1 |

### 8.1 Aturan pemecahan unit

1. S-01, S-02, dan S-03 adalah tiga bagian berbeda dan harus memiliki riwayat custody masing-masing.
2. Jika satu bagian terdiri dari beberapa lembar yang selalu bergerak bersama dan tidak dapat dibedakan secara naratif, boleh dicatat sebagai satu unit dengan daftar komponen.
3. Jika lembar, fragmen, atau salinan dapat berpindah secara terpisah, buat CU anak dan tautkan ke CU induk.
4. Transkripsi bukan naskah asli; salinan bukan fragmen; fragmen bukan bagian lengkap.
5. Pembungkus, wadah, peti, atau segel hanya mendapat CU tersendiri jika menjadi objek bukti atau berpindah secara independen.
6. Jangan membuat CU untuk “isi rahasia” yang tidak memiliki bentuk fisik; pengetahuan/isi dikelola pada Evidence, Mystery, dan POV Ledger.

---

# BAGIAN IV — LOG PERISTIWA DAN AKSES

## 9. Log peristiwa custody

Belum ada jalur custody yang boleh dinyatakan lengkap hanya berdasarkan premis atau ringkasan plot. Isi baris berikut setelah peristiwa spesifik ditetapkan dalam adegan.

| Event ID | CU ID | Peristiwa | Waktu | Dari → kepada | Lokasi | Dasar/saksi | Kondisi | Status |
|---|---|---|---|---|---|---|---|---|
| `CE-001` | `CU-001` | Surat ditulis ayah, dititipkan kepada kurir tepercaya, lalu diserahkan kepada Jatmika pada Bab 1. | Diterima Jatmika 2 Mei 1833, 08.30 (`FIC-R`); waktu penulisan/penitipan/serah sebelumnya `OPEN` | Ayah → kurir titipan → Jatmika | Lokasi tiap serah-terima `OPEN` | Keputusan provenance PROVENANCE-PATCH-002; identitas kurir dan saksi adegan belum ditetapkan. | Kondisi saat diterima `OPEN` | `PROVENANCE-DECIDED / RECEIPT SLOT SET; ROUTE DETAILS OPEN` |
| `CE-002` | `CU-002` | Tidak berlaku: `MSG-001` adalah pesan lisan tanpa objek fisik. | `N/A` | `N/A` | `N/A` | PROVENANCE-PATCH-002; informasi berpindah melalui tuturan, bukan penguasaan benda. | `N/A` | `NOT-APPLICABLE — NOT A CUSTODY EVENT` |
| `CE-003` | `CU-004` | Keris bertanda Watu Lembu muncul dalam rangkaian petunjuk. | `OPEN` | `UNKNOWN` | `OPEN` | Master Plot menyebut tanda keris; detail pemegang dan perpindahan belum ditetapkan. | `UNKNOWN` | `OPEN` |
| `CE-004` | `CU-005` | S-01 masuk ke jalur investigasi. | `OPEN` | `UNKNOWN` | `OPEN` | Rancangan manuskrip tiga bagian; belum ada jalur custody adegan. | `UNKNOWN` | `OPEN` |
| `CE-005` | `CU-006` | S-02 masuk ke jalur investigasi. | `OPEN` | `UNKNOWN` | `OPEN` | Rancangan manuskrip tiga bagian; belum ada jalur custody adegan. | `UNKNOWN` | `OPEN` |
| `CE-006` | `CU-007` | S-03 masuk ke jalur investigasi. | `OPEN` | `UNKNOWN` | `OPEN` | Rancangan manuskrip tiga bagian; belum ada jalur custody adegan. | `UNKNOWN` | `OPEN` |
| `CE-007` | `CU-008` | Fragmen/salinan/peta terbelah muncul dalam penyelidikan. | `OPEN` | `UNKNOWN` | `OPEN` | Master Plot; unit dan jalur fisik belum ditetapkan. | `UNKNOWN` | `OPEN` |

**Catatan:** `CE-001` hanya mencatat fakta plot tingkat umum bahwa Jatmika menerima surat. Ia tidak menetapkan bahwa surat diserahkan langsung, dikirim melalui utusan tertentu, atau dibawa pada waktu tertentu. Rincian itu harus diputuskan dan disinkronkan sebelum adegan disertifikasi.

## 10. Log akses tokoh

| Access ID | CU ID | Tokoh | Jenis akses | Waktu/adegan | Bagian yang diakses | Pengetahuan yang sah | Status |
|---|---|---|---|---|---|---|---|
| `CA-001` | `CU-001` | Raden Jatmika | Menerima/melihat surat. | Bab 1; 2 Mei 1833, 08.30 (`FIC-R`). | Surat; cakupan pembacaan penuh tetap `UNKNOWN`. | Mengetahui surat diterima dan mengenali tulisan sebagai tulisan ayah; isi tidak otomatis menjelaskan asal atau tanggalnya. | `PROVISIONAL` |
| `CA-002` | `CU-002` (tautan historis; NOT-APPLICABLE untuk benda) | Raden Jatmika | Mendengar kabar lisan dari Nyai Sembadra; bukan akses fisik. | Bab 1; 2 Mei 1833, 10.15 (`FIC-R`); lokasi adegan tetap tidak dirinci. | Klaim kematian yang disampaikan secara lisan. | Mengetahui kabar diterima, bukan kebenaran kematian atau sumber primer rumor. | `PROVISIONAL / ORAL INFORMATION ACCESS` |
| `CA-003` | `CU-004` | Raden Jatmika | Melihat tanda pada keris; sentuhan/penguasaan belum ditetapkan. | Bagian I; adegan `OPEN`. | Tanda yang tampak. | Boleh mengetahui bentuk tanda yang dilihat; belum boleh mengetahui usia, asal, pemilik terdahulu, atau makna tanda tanpa bukti tambahan. | `PROVISIONAL` |
| `CA-004` | `CU-005` | Tokoh terkait S-01 | `OPEN` | `OPEN` | `OPEN` | Jangan menetapkan siapa membaca atau memahami S-01 sebelum Scene Card dan POV Ledger disinkronkan. | `OPEN` |
| `CA-005` | `CU-006` | Tokoh terkait S-02 | `OPEN` | `OPEN` | `OPEN` | Jangan menetapkan siapa membaca atau memahami S-02 sebelum Scene Card dan POV Ledger disinkronkan. | `OPEN` |
| `CA-006` | `CU-007` | Tokoh terkait S-03 | `OPEN` | `OPEN` | `OPEN` | Jangan menetapkan siapa membaca atau memahami S-03 sebelum Scene Card dan POV Ledger disinkronkan. | `OPEN` |
| `CA-007` | `CU-001` | Raden Jatmika | Memeriksa ulang surat ayah yang sama; akses fisik/isi pada Bab 42. | Bab 42; 14 Mei 1833, 19.00–19.45 (`FIC-R`). | Bagian yang diperiksa; pembacaan penuh tetap `UNKNOWN`. | Dugaan bahwa kabar kematian mungkin palsu menguat; belum menjadi konfirmasi langsung bahwa ayah hidup. Tidak ada objek/surat baru. | `PROVISIONAL` |

---

# BAGIAN V — RANTAI PENGUASAAN PER OBJEK

## 11. CU-001 — Surat ayah Jatmika (EV-01)

**Fungsi:** surat dengan tulisan tangan yang dikaitkan dengan ayah Jatmika; menjadi salah satu ketidakselarasan awal dengan kabar kematian ayah.

- **Status fiksi:** `FICTIONAL-IN-WORLD`.
- **Bentuk:** satu surat fisik; bahan, ukuran, tinta, lipatan, segel, dan ciri tulisan belum dikunci.
- **Pembuat yang diklaim:** ayah Jatmika; atribusi belum boleh dianggap terautentikasi hanya karena tulisan tampak serupa.
- **Penerima yang diklaim:** Jatmika.
- **Pemilik/pembuat awal:** ayah Jatmika (keputusan plot).
- **Kustodian sebelum diterima:** Ayah → kurir titipan tepercaya (rantai peran; identitas kurir dan serah-terima upstream `UNKNOWN / SOURCE GAP — BOUNDED`).
- **Kustodian setelah diterima:** Jatmika; tempat penyimpanan setelah itu tetap `OPEN`.
- **Waktu:** penerimaan Jatmika dikunci 2 Mei 1833, 08.30 (`FIC-R`); waktu penulisan, penitipan, dan perjalanan tetap `UNKNOWN`.
- **Rantai custody:** `PARTIAL / ROLE-CHAIN DECIDED — UPSTREAM METADATA BOUNDED`; tidak mengklaim detail perpindahan kurir.
- **Akses:** Jatmika menerima surat; pembacaan Bab 1 dan Bab 4 serta pemeriksaan ulang Bab 42 mengacu pada satu unit fisik yang sama. Akses Bab 42 dicatat sebagai `CA-007`; apakah Sekar membaca langsung atau hanya mendengar penjelasan tetap OPEN. Tidak ada custody event baru hanya karena surat dibaca ulang.
- **Gap tersisa:** identitas kurir, waktu/titik serah upstream, moda/rute, kondisi/pembungkus, saksi penyerahan, serta lokasi penyimpanan setelah diterima tetap bounded unknown; waktu penerimaan 2 Mei 1833, 08.30 (`FIC-R`) sudah dikunci.
- **Larangan:** jangan mengganti rantai Ayah → kurir titipan → Jatmika tanpa patch baru; jangan menyimpulkan surat ditulis sesaat sebelum diterima.

## 12. CU-002 — Kabar/catatan kematian ayah (EV-02)

**Fungsi:** memicu kepulangan dan penyelidikan Jatmika.

- **Status:** `NOT-APPLICABLE` untuk custody fisik; `MSG-001` adalah kabar lisan.
- **Pembedaan:** yang berpindah adalah informasi melalui tuturan; tidak ada surat, catatan, akta, atau bukti kematian fisik dalam kanon saat ini.
- **Sumber kendali rumor:** ayah mengatur rekayasa; perantara yang ditugasi menyampaikan klaim kepada Nyai Sembadra; Nyai meneruskan kepada Jatmika.
- **Pemilik/kustodian/rantai custody:** tidak berlaku. Jangan catat perantara atau Nyai sebagai kustodian benda.
- **Waktu/lokasi:** Nyai menyampaikan kepada Jatmika pada 2 Mei 1833, 10.15 (`FIC-R`); waktu/lokasi Ayah→perantara dan perantara→Nyai tetap `UNKNOWN / SOURCE GAP — BOUNDED`.
- **Gap tersisa:** identitas perantara, kata-kata persis, dan dasar kepercayaan tetap bounded unknown.
- **Larangan:** jangan mengaktifkan CU-002 atau CE-002 sebagai custody fisik tanpa patch baru.

## 13. CU-003 — Tanda rumah ayah telah diperiksa (EV-03)

**Fungsi:** menimbulkan kecurigaan bahwa rumah ayah telah dimasuki atau diperiksa.

- **Jenis:** jejak/tanda pada lokasi; belum tentu objek yang dapat dipindahkan.
- **Kustodian:** tidak otomatis ada. Catat siapa menguasai rumah/lokasi dan siapa memiliki akses.
- **Waktu pembentukan:** `UNKNOWN`.
- **Waktu pengamatan:** `OPEN`.
- **Pembuat:** `UNKNOWN`; jangan menyimpulkan identitas dari kesempatan semata.
- **Rantai custody:** gunakan riwayat akses lokasi dan perubahan jejak, bukan pemindahan benda jika jejak tetap berada di tempat.
- **Gap P1:** bentuk tanda, lokasi tepat dalam ruang fiksi, siapa pertama melihat, siapa pernah memasuki rumah, apakah tanda dapat berasal dari sebab biasa, serta apakah kondisi berubah setelah pengamatan.
- **Larangan:** jangan menyebutnya bukti pasti pembobolan atau mengidentifikasi pelaku sebelum alternatif diuji.

## 14. CU-004 — Keris bertanda Watu Lembu (EV-04)

**Fungsi:** benda bertanda yang menghubungkan petunjuk awal dengan nama Watu Lembu.

- **Status:** artefak dalam dunia cerita; detail asal dan usia belum ditetapkan.
- **Pemilik awal:** `UNKNOWN`.
- **Kustodian awal:** `UNKNOWN`.
- **Lokasi kemunculan:** `OPEN`.
- **Tanda:** keberadaan tanda menjadi bagian rancangan; bentuk, teknik, dan usia tanda belum ditetapkan.
- **Rantai custody:** `OPEN`.
- **Akses:** Jatmika melihat tanda dalam rancangan plot; apakah memegang atau membawa keris harus ditentukan.
- **Gap P1:** pemilik, asal, waktu pembuatan, riwayat pemegang, lokasi penyimpanan, kapan tanda dibuat, dan apakah tanda asli atau tambahan.
- **Larangan:** jangan menganggap tanda membuktikan keris berasal dari manuskrip, pemilik tertentu, atau kelompok tertentu.

## 15. CU-005 — Serat Watu Lembu S-01 Catatan Tanah

**Fungsi:** memuat daftar bidang tanah, penanda batas, dan perbedaan antara catatan lapangan dengan salinan.

- **Status:** `FICTIONAL-IN-WORLD`; bukan manuskrip sejarah nyata.
- **Unit:** bagian pertama; jumlah lembar, format, pembungkus, dan kondisi `OPEN`.
- **Pemilik/kustodian awal:** `UNKNOWN`.
- **Rantai custody:** `NOT-STARTED`.
- **Akses tokoh:** `OPEN`; jangan menganggap semua penyelidik melihat bagian ini.
- **Gap P0:** siapa menyusun, kapan dibuat dalam dunia cerita, di mana disimpan, siapa menyalin, kapan bagian ini terpisah dari bagian lain, dan jalur masuknya ke investigasi.
- **Autentikasi:** hubungan tekstual dengan S-02/S-03 tidak membuktikan bahwa ketiganya selalu disimpan bersama.
- **Larangan:** jangan menggunakan S-01 sendirian untuk membuktikan identitas pengubah atau kebenaran semua catatan tanah.

## 16. CU-006 — Serat Watu Lembu S-02 Daftar Kesaksian

**Fungsi:** memuat nama saksi yang disamarkan, variasi ejaan, tanda koreksi, dan kesaksian yang saling bertentangan.

- **Status:** `FICTIONAL-IN-WORLD`.
- **Unit:** bagian kedua, terpisah dari S-01 dan S-03.
- **Pemilik/kustodian awal:** `UNKNOWN`.
- **Rantai custody:** `NOT-STARTED`.
- **Akses tokoh:** `OPEN`.
- **Gap P0:** pembuat/penyalin, asal, riwayat penyimpanan, kapan nama disamarkan, siapa pernah melihat identitas asli, dan kapan bagian ini ditemukan.
- **Larangan:** jangan menyimpulkan identitas saksi hanya dari satu variasi nama atau satu kesaksian; jangan menganggap semua kesaksian merupakan pengamatan langsung.

## 17. CU-007 — Serat Watu Lembu S-03 Catatan Perubahan

**Fungsi:** mencatat riwayat perubahan salinan dan menyediakan kunci untuk membaca nama samaran dalam rancangan plot.

- **Status:** `FICTIONAL-IN-WORLD`.
- **Unit:** bagian ketiga; bukan lampiran yang otomatis menyatu dengan S-01/S-02.
- **Pemilik/kustodian awal:** `UNKNOWN`.
- **Rantai custody:** `NOT-STARTED`.
- **Akses tokoh:** `OPEN`.
- **Gap P0:** siapa menulis/menyalin, siapa menguasai kunci, kapan dibuat, siapa mengetahui fungsinya, dan bagaimana S-03 masuk ke rangkaian penemuan.
- **Larangan:** jangan menjadikan S-03 sebagai penjelasan serba lengkap atau bukti tunggal keterlibatan Ki Wirasentika.

## 18. CU-008 — Salinan, fragmen, dan peta terbelah

**Fungsi:** petunjuk yang memperluas skala masalah dan menunjukkan bahwa catatan pernah dipisah atau disalin.

- **Status:** `OPEN`; unit fisik belum ditetapkan.
- **Aturan:** sebelum penulisan adegan final, tentukan apakah objek merupakan peta terbelah, fragmen manuskrip, salinan catatan, atau beberapa benda berbeda.
- **Kustodian:** `UNKNOWN`.
- **Rantai custody:** `OPEN`.
- **Gap P0:** identitas tiap bagian, siapa membuat salinan, sumber salinan, apakah ada bagian yang hilang, apakah peta merupakan bagian Serat atau petunjuk terpisah, dan urutan penemuan.
- **Larangan:** jangan menyebut semua potongan sebagai satu dokumen atau menganggap peta sebagai peta historis autentik.

## 19. CU-009 — Catatan keluarga ayah yang tidak utuh

**Fungsi:** memperlihatkan ketidaklengkapan arsip keluarga dan menjadi konteks awal penyelidikan.

- **Status:** artefak fiksi dalam dunia cerita.
- **Unit:** `OPEN`; bisa berupa bundel atau beberapa dokumen.
- **Kustodian/pemilik:** `UNKNOWN`.
- **Rantai custody:** `OPEN`.
- **Gap P1:** daftar komponen, bagian hilang, kapan ketidaklengkapan diketahui, siapa yang terakhir memeriksa, dan apakah kehilangan terjadi sebelum atau sesudah rumah diperiksa.
- **Larangan:** jangan menyamakan bagian yang tidak ditemukan dengan bukti bahwa bagian itu sengaja dicuri.

## 20. CU-010 — Dokumen pembanding

**Fungsi:** membantu membandingkan salinan, entri, dan perubahan catatan.

- **Status:** `OPEN`; bentuk belum ditetapkan.
- **Unit:** tentukan apakah dokumen pembanding merupakan naskah, salinan, petikan, transkripsi, atau kesaksian tertulis.
- **Rantai custody:** `NOT-STARTED`.
- **Gap P1:** asal, pembuat, tanggal, hubungan dengan dokumen induk, pemegang, serta siapa yang dapat membandingkan.
- **Larangan:** jangan menyebutnya salinan autentik dari naskah asli sebelum provenance dan integritasnya diuji.

---

# BAGIAN VI — GAP, KONFLIK, DAN AUDIT

## 21. Register gap custody

| Gap ID | Masalah | Prioritas | Dampak jika tidak diselesaikan | Tindakan berikutnya | Dependensi |
|---|---|---|---|---|---|
| `CC-001` | Jalur fisik surat ayah sampai kepada Jatmika belum lengkap. | P0 | Surat dapat muncul tanpa pembawa, waktu, atau peristiwa penerimaan yang masuk akal. | Tetapkan pembuat/pengirim/pembawa/penerima dan titik serah-terima; catat juga di Message Ledger. | Evidence, Message, Timeline, POV |
| `CC-002` | Detail pelaksanaan jalur kabar kematian ayah masih perlu dirinci. | P0 | Risiko menyamakan pesan lisan dengan objek fisik atau memberi Nyai pengetahuan saksi mata. | Pertahankan kabar lisan Ayah → perantara → Nyai Sembadra → Jatmika; rincikan waktu/tempat/kata-kata adegan. | Evidence, Message, POV |
| `CC-003` | Pemilik/kustodian awal keris belum diketahui. | P1 | Asal dan akses keris dapat berubah tanpa jejak. | Tetapkan hanya jika diperlukan plot; buat urutan custody. | Evidence, Character Matrix |
| `CC-004` | Tiga bagian Serat belum memiliki riwayat custody terpisah. | P0 | Penemuan dan pengungkapan manuskrip tidak dapat diaudit; bagian dapat berpindah tanpa sebab. | Rancang jalur tiap bagian secara terpisah dan uji apakah pertemuan bagian masuk akal. | Evidence, Mystery, Timeline, POV |
| `CC-005` | Hubungan peta terbelah, fragmen, dan salinan belum ditetapkan. | P0 | Objek dapat tertukar atau dianggap satu unit tanpa dasar. | Tetapkan unit fisik, parent/child, dan urutan salinan. | Evidence, Mystery |
| `CC-006` | Riwayat akses tokoh pada tiap bagian manuskrip belum lengkap. | P0 | Pengetahuan dini atau akses yang tidak mungkin dapat terjadi. | Buat CA per tindakan; sinkronkan dengan POV Knowledge Ledger. | POV, Scene Card |
| `CC-007` | Tempat penyimpanan dan keamanan objek belum ditetapkan. | P1 | Objek dapat hilang/muncul kembali tanpa peluang akses yang jelas. | Tetapkan lokasi fiksi, pengelola, dan kondisi akses. | Character Matrix, Timeline |
| `CC-008` | Waktu peristiwa custody belum disinkronkan dengan tanggal bab. | P0 | Alibi, perjalanan, dan simultanitas menjadi tidak konsisten. | Gunakan penanda relatif sampai Timeline mengunci tanggal; lalu audit durasi. | Timeline, Route, Message |
| `CC-009` | Bukti pengakuan Ki Wirasentika belum dipisahkan dari bukti fisik. | P0 | Pengakuan dapat diperlakukan sebagai autentikasi atau bukti tunggal. | Catat pengakuan sebagai sumber kesaksian; cari bukti silang yang independen dalam plot. | Evidence, Mystery, POV |
| `CC-010` | Belum ada pemetaan final bab/adegan untuk setiap perpindahan. | P1 | Peristiwa custody penting tidak tertanam dalam adegan dan pembaca tidak dapat mengikutinya. | Isi nomor bab/adegan setelah Scene Card tersedia. | Scene Card, Master Plot |

## 22. Konflik custody

Belum ada konflik custody yang diputuskan final dalam versi 1.0. Jika dua versi muncul, gunakan format berikut:

| Conflict ID | Objek | Versi A | Versi B | Sumber masing-masing | Dampak | Keputusan yang diperlukan | Status |
|---|---|---|---|---|---|---|---|
| `CCON-001` | `CU-___` | `OPEN` | `OPEN` | `OPEN` | `OPEN` | `OPEN` | `OPEN` |

**Aturan:** konflik tidak boleh diselesaikan dengan memilih versi yang paling dramatis. Jika konflik berasal dari ingatan saksi, catat siapa mengingat apa, kapan, dan dari sumber mana.

## 23. Checklist audit rantai penguasaan

### 23.1 Identitas objek
- [ ] Setiap objek memiliki CU ID stabil.
- [ ] Setiap objek memiliki Evidence ID yang cocok atau status `PENDING`.
- [ ] Naskah asli, salinan, transkripsi, fragmen, dan pembungkus tidak tertukar.
- [ ] Bagian S-01, S-02, dan S-03 diperlakukan sebagai unit terpisah.
- [ ] Objek yang dapat berpindah secara independen memiliki entri terpisah.

### 23.2 Perpindahan dan penyimpanan
- [ ] Setiap perpindahan memiliki Event ID.
- [ ] Pihak sebelum dan sesudah perpindahan diketahui atau ditandai `UNKNOWN`.
- [ ] Waktu dan lokasi asal/tujuan masuk akal.
- [ ] Cara perpindahan dinyatakan dan tidak disimpulkan tanpa dasar.
- [ ] Ada sumber atau saksi untuk setiap klaim penting.
- [ ] Kondisi sebelum/sesudah dicatat jika berubah.
- [ ] Lokasi penyimpanan dan siapa yang dapat mengaksesnya konsisten.
- [ ] Tidak ada benda yang berpindah di luar adegan/peristiwa yang tercatat.

### 23.3 Akses dan pengetahuan
- [ ] Melihat, menyentuh, memegang, membuka, membaca, menyalin, dan memahami dibedakan.
- [ ] Akses pada satu bagian tidak otomatis berarti akses ke bagian lain.
- [ ] Akses tokoh cocok dengan POV Knowledge Ledger.
- [ ] Tidak ada pengetahuan yang muncul sebelum jalur penerimaan.
- [ ] Tokoh tidak mengetahui pemilik, pembuat, atau pelaku hanya karena memegang objek.

### 23.4 Integritas dan autentikasi
- [ ] Perubahan fisik atau isi memiliki waktu dan pelaku yang diketahui atau ditandai UNKNOWN.
- [ ] Asal-usul yang diklaim tidak disamakan dengan provenance terverifikasi.
- [ ] Keaslian objek tidak disamakan dengan kebenaran isi.
- [ ] Pengakuan tidak menjadi satu-satunya dasar autentikasi.
- [ ] Rantai putus tidak ditutup dengan asumsi.
- [ ] Detail material/teknik sesuai periode atau diberi label rekonstruksi fiksi.

### 23.5 Sinkronisasi
- [ ] EV ID cocok dengan Evidence Register.
- [ ] MSG ID cocok dengan Message Ledger.
- [ ] Waktu cocok dengan Timeline.
- [ ] Akses dan pengetahuan cocok dengan POV Knowledge Ledger.
- [ ] Fungsi clue cocok dengan Mystery Ledger.
- [ ] Adegan yang menampilkan perpindahan tercatat di Scene Card.
- [ ] Tidak ada perubahan yang melanggar Master Plot atau panduan induk.

---

# BAGIAN VII — SINKRONISASI DAN PROTOKOL PATCH

## 24. Crosswalk lintas dokumen

| Dokumen | Data yang harus sinkron | Aturan |
|---|---|---|
| `000_panduan_utama.md` | Hierarki kanon, anti-retroaktif, batas fakta/fiksi | Custody Ledger tidak boleh mengubah prinsip induk. |
| `000_riset_sejarah.md` | Sumber sejarah, status verifikasi, batas klaim | Jangan memberi rantai custody fiktif pada dokumen sejarah nyata tanpa bukti sumber. |
| `000_evidance_register.md` | EV ID, unit objek, kondisi, provenance, autentikasi | Satu identitas objek; jangan membuat duplikasi ID. |
| `000_message_ledger.md` | Surat, pembuat, pengirim, pembawa, penerima, waktu | Custody mengelola objek surat; Message mengelola isi dan perjalanan pesan. |
| `000_pov_knowledge_ledger.md` | Siapa melihat, memegang, membaca, menyalin, memahami | Akses fisik bukan pengetahuan isi. |
| `000_timeline.md` | Waktu pembuatan, perpindahan, penemuan, pemeriksaan | Pisahkan waktu kejadian dan waktu diketahui. |
| `000_mystery_ledger.md` | Clue ID, proposisi, payoff | Custody tidak menetapkan tafsir clue. |
| `000_master_plot.md` | Sebab-akibat dan urutan penemuan | Tidak boleh memindahkan objek demi memudahkan plot. |
| `000_karakter_matrix.md` | Kemampuan, kepentingan, akses, leverage | Akses harus sesuai kapasitas dan peluang tokoh. |
| `000_scene_card_matrix.md` | Peristiwa perpindahan dan akses di setiap adegan | Setiap perpindahan penting harus tampak atau dapat ditelusuri. |

## 25. Protokol patch

Setiap perubahan terhadap identitas objek, kustodian, pemilik, lokasi, akses, atau urutan custody wajib memiliki patch.

| Elemen patch | Isi |
|---|---|
| Patch ID | `CP-###`. |
| Tanggal versi | Tanggal perubahan dokumen. |
| Masalah | Gap, kontradiksi, atau kebutuhan cerita yang ditemukan. |
| Sumber | Panduan induk, dokumen kanonis, Scene Card, atau keputusan eksplisit. |
| Keputusan sebelum | Status/catatan lama. |
| Keputusan sesudah | Perubahan yang diusulkan/disahkan. |
| Alasan | Alasan logis dan dramatik; bukan sekadar kemudahan. |
| Objek/ID terdampak | CU, CE, CA, CS, EV, MSG, dan ID lain. |
| Bab/adegan terdampak | Daftar bab dan adegan. |
| Perubahan wajib | Semua pembaruan lintas dokumen. |
| Perubahan dilarang | Hal yang tidak boleh berubah sebagai efek samping. |
| Regression audit | Akses, alibi, pengetahuan, kondisi, dan perpindahan. |
| Status | `PROPOSED`, `APPROVED`, `REJECTED`, atau `CERTIFIED`. |

### 25.1 Urutan propagasi perubahan

1. Keputusan kanonis/panduan induk jika prinsip atau kanon berubah.
2. Evidence Register untuk identitas atau kondisi objek.
3. Custody Ledger untuk peristiwa penguasaan dan akses.
4. Message Ledger untuk perjalanan pesan.
5. Timeline untuk waktu dan urutan.
6. POV Knowledge Ledger untuk pengetahuan tokoh.
7. Mystery Ledger untuk fungsi clue dan payoff.
8. Character Matrix dan Scene Card untuk akses serta adegan.
9. Master Plot jika sebab-akibat atau struktur berubah.

Jangan memperbaiki satu ledger dengan mengabaikan dependensi dokumen lain.

---

# BAGIAN VIII — STATUS SERTIFIKASI

## 26. Status kerja

| Area | Status | Catatan |
|---|---|---|
| Skema ID custody | `PROVISIONAL` | Pola CU/CE/CA/CS/CC/CP ditetapkan untuk kerja. |
| Inventaris objek awal | `PROVISIONAL — PROVENANCE-BOUNDED` | EV-05/CU-011 memiliki titik awal rantai yang terbatas pada lokasi temuan B47; custody pra-penemuan tetap `UNKNOWN / SOURCE GAP`, bukan atribusi kepada tokoh tertentu. |
| Custody surat ayah | `PARTIAL / PROVENANCE-DECIDED` | Ayah → kurir titipan → Jatmika; waktu, lokasi, identitas kurir, kondisi, dan penyimpanan tetap OPEN. |
| Kabar kematian ayah | `NOT-APPLICABLE — ORAL MESSAGE` | Jalur informasi dikunci; tidak ada objek fisik/custody. Metadata adegan tetap OPEN. |
| Keris Watu Lembu | `OPEN / P1` | Asal, pemilik, kustodian, dan riwayat akses belum ditetapkan. |
| Serat S-01/S-02/S-03 | `OPEN / P0` | Ketiga bagian belum memiliki rantai custody individual. |
| Salinan/fragmen/peta terbelah | `OPEN / P0` | Identitas unit dan hubungan induk-anak belum ditetapkan. |
| Akses tokoh per bab | `OPEN / P0` | Harus disinkronkan dengan POV Knowledge Ledger. |
| Lokasi penyimpanan | `OPEN / P1` | Belum ada daftar lokasi dan kontrol akses yang disahkan. |
| Kesiapan custody | `NOT CERTIFIED` | Belum cukup untuk sertifikasi adegan yang bergantung pada perpindahan bukti. |

## 27. Syarat sertifikasi

Custody Ledger hanya dapat dinaikkan ke `CERTIFIED` untuk objek/adegan tertentu jika:

1. Identitas objek jelas dan cocok dengan Evidence Register.
2. Setiap perpindahan penting memiliki Event ID dan sumber.
3. Tidak ada lompatan waktu atau lokasi yang tidak dapat dijelaskan.
4. Peran pemilik, kustodian, pembawa, dan saksi dibedakan.
5. Kondisi dan kelengkapan objek konsisten.
6. Akses setiap tokoh dibatasi pada apa yang benar-benar terjadi.
7. Pengetahuan tokoh cocok dengan POV Knowledge Ledger.
8. Waktu dan urutan cocok dengan Timeline dan Message Ledger.
9. Hubungan salinan/fragmen/naskah induk jelas.
10. Konflik P0 diselesaikan atau diberi keputusan editorial formal.
11. Detail historis dan fiktif diberi label yang tepat.
12. Regression audit memastikan tidak ada perubahan retroaktif yang tidak disahkan.

**Status global versi 1.0: PROVISIONAL-SYNC — NOT CERTIFIED.**  
Dokumen ini adalah kerangka kerja dan inventaris gap, bukan pernyataan bahwa rantai penguasaan semua benda dalam cerita sudah diketahui.

---

# BAGIAN IX — CATATAN KEPUTUSAN AWAL

## 28. Keputusan yang dipakai dalam versi 1.0

1. Custody Ledger melacak penguasaan fisik dan akses; ia tidak menggantikan Evidence, Message, Timeline, Mystery, atau POV Ledger.
2. `Serat Watu Lembu` adalah artefak fiksi. S-01, S-02, dan S-03 harus memiliki riwayat custody terpisah.
3. EV-01 sampai EV-04 mengikuti label awal Evidence Register; CU ID hanya menjadi penghubung custody, bukan pengganti EV ID.
4. Kabar kematian ayah tidak diasumsikan sebagai objek fisik sampai medium penyampaiannya diputuskan.
5. Peta terbelah, salinan, fragmen, dan catatan keluarga yang tidak utuh belum boleh digabung sebagai satu unit.
6. Penerimaan surat oleh Jatmika tidak menetapkan siapa pembawa, kapan diserahkan, atau siapa yang memegangnya sebelumnya.
7. Pemegang objek tidak otomatis mengetahui isi; akses dan pengetahuan dicatat terpisah.
8. Semua detail waktu, lokasi, kondisi, bahan, pembungkus, segel, dan cara penyimpanan yang belum diputuskan tetap `OPEN` atau `UNKNOWN`.
9. Tidak ada tokoh sejarah nyata yang diberi tindakan kriminal atau manipulasi dokumen fiktif sebagai fakta.
10. Gap P0 harus ditutup sebelum adegan yang bergantung padanya dinyatakan tersertifikasi.

## 29. Referensi internal

- `000_panduan_utama.md` — hierarki kanon, anti-retroaktif, bukti, custody, akses, dan pengetahuan tokoh.
- `000_riset_sejarah.md` — batas fakta sejarah, ketidakpastian historiografi, dan etika penggunaan dokumen sejarah.
- `000_master_plot.md` — premis, mesin sebab-akibat, tiga bagian Serat Watu Lembu, dan urutan misteri.
- `000_timeline.md` — urutan bab, waktu kejadian, dan dependensi pesan/bukti.
- `000_evidance_register.md` — EV-01–EV-04, klasifikasi, autentikasi, dan batas kesimpulan.
- `000_mystery_ledger.md` — fungsi misteri, clue, dan payoff.
- `000_pov_knowledge_ledger.md` — akses dan pengetahuan tokoh berdasarkan waktu/sumber.
- `000_karakter_matrix.md` — kapasitas, relasi, kepentingan, dan akses tokoh.

**Akhir dokumen — `000_custody_ledger.md`**


## 30. Log perubahan — ID-PATCH-001

| Patch | Perubahan | Status |
|---|---|---|
| `ID-PATCH-001` | Memastikan `CU-001` tetap satu-satunya custody unit untuk surat `EV-01`/`MSG-002`; menambahkan akses ulang Bab 42 sebagai `CA-007`, bukan custody event atau objek baru; menjadikan `CU-002`/`CE-002` bersyarat karena `MSG-001` belum terbukti berbentuk fisik; memperbarui referensi aktif Message Ledger. | APPLIED — 1 Januari 2027 |

**Batas:** pemegang, lokasi penyimpanan, waktu, pembawa, dan rantai fisik surat tetap OPEN. Patch tidak mengisi celah custody dengan asumsi.


## 16. PROVENANCE-PATCH-002 — supersesi rantai surat dan rumor

Rantai fisik CU-001 dikunci pada tingkat peran: Ayah → kurir titipan → Jatmika. `CE-001` merekam rangkaian penyerahan tersebut, tetapi bukan bukti bahwa waktu, lokasi, moda, atau identitas kurir telah ditetapkan. Bab 1, Bab 4, dan Bab 42 adalah akses pada unit yang sama; pembacaan ulang bukan custody event baru. `CU-002` dan `CE-002` berstatus NOT-APPLICABLE karena kabar kematian adalah pesan lisan. Jalur informasi rumor (Ayah → perantara → Nyai Sembadra → Jatmika) tidak dicatat sebagai custody fisik.


## 21. CU-011 — Ikat serat pada bundel ruang penyimpanan (EV-05)

- **Status:** `PROVENANCE-BOUNDED / AUTHENTICATION-LIMITED — FICTIONAL-IN-WORLD / RECONSTRUCTION`.
- **Unit:** satu ikat serat yang menahan bundel benda di ruang penyimpanan; simpul berupa pola balik-ganda. Tidak ada rincian bahan, ukuran, atau umur yang diklaim.
- **Titik awal rantai yang dapat dipastikan:** ikat ditemukan/diobservasi pada bundel di ruang penyimpanan fiktif dalam B47, 16 Mei 1833, 09.00–10.30 (`FIC-R`). Posisi rinci dalam ruang tidak dikunci.
- **Sebelum titik temuan:** pembuat, waktu pembuatan, pemilik/kustodian, orang yang mengikat, jalur masuk bundel, dan akses terdahulu `UNKNOWN / SOURCE GAP`. Tidak ada rantai fisik pra-penemuan yang dapat direkonstruksi.
- **Peristiwa akses:** Jatmika melihat dan memeriksa simpul pada rangkaian Bab 47. Statusnya `OBSERVATIONAL ACCESS`; ia bukan pemegang fisik kecuali naskah memperlihatkan ia mengangkat/membawa ikat.
- **Rantai custody:** `PRE-DISCOVERY UNKNOWN → located/observed in fictional storage room (B47) → Jatmika observes/examines`. Tidak ada pemindahan fisik setelah observasi yang dikunci oleh patch ini.
- **Dasar identifikasi:** Jatmika mengingat ayah mengajarkan pola simpul serupa saat menata catatan. Ini memori personal (`SRC-MEM`), bukan pembanding material independen atau saksi pembuatan.
- **Status gap:** gap pra-penemuan ditutup sebagai batas kanonis `UNKNOWN / SOURCE GAP — BOUNDED`, bukan sebagai atribusi atau klaim bahwa rantai lengkap telah ditemukan.
- **Larangan:** jangan menyatakan EV-05 berasal dari ayah, dibuat setelah kabar kematian, atau dipindahkan oleh tokoh tertentu; jangan menambah pembawa/pesan; jangan menyamakan CU-011 dengan CU-001.

## 22. FIC-PATCH-002 — status fisik MSG-016

`MSG-016` adalah transmisi lisan dua tahap (Ayah → Ki Wirasentika pada 12 Mei 1833; Ki → Jatmika pada 20 Mei 1833). Tidak ada surat, catatan, token, atau benda yang menjadi pembawa. Karena itu tidak dibuat CU/CE baru dan status custody adalah `NOT-APPLICABLE — ORAL MESSAGE`. Waktu pengetahuan tiap tokoh dicatat di POV Knowledge Ledger; jangan mengubahnya menjadi custody event fisik.

## 23. FIC-PATCH-002 — slot waktu akses surat dan pesan lisan

- `CE-001`: hanya waktu penerimaan surat oleh Jatmika ditetapkan pada 2 Mei 1833, 08.30 (`FIC-R`). Waktu penulisan, penitipan, perjalanan kurir, dan titik serah tetap OPEN; jangan menganggap seluruh rantai custody telah lengkap.
- `CA-001`: akses penerimaan surat B01 pada 2 Mei 1833, 08.30.
- `CA-002`: akses informasi lisan B01 pada 2 Mei 1833, 10.15; ini bukan custody fisik.
- `CA-007`: pemeriksaan ulang surat yang sama pada B42, 14 Mei 1833, 19.00–19.45.
- **`CA-008` (tambahan):** Jatmika membaca lebih teliti `CU-001`/`EV-01` pada B04, 3 Mei 1833, 16.00–17.00; tidak ada custody event baru.
- Semua tanggal/jam adalah FIC-R; rute kurir dan lokasi rinci tetap terbuka.


## 24. PROVENANCE-PATCH-003 — batas custody EV-05 dan non-custody MSG-016

- `CU-011` tetap satu-satunya referensi custody untuk unit fisik `EV-05`; tidak dibuat nomor custody baru.
- Rantai yang dapat dipertanggungjawabkan dimulai pada lokasi temuan B47: `PRE-DISCOVERY UNKNOWN → located/observed in fictional storage room → Jatmika observes/examines`. Kustodian pra-penemuan, pembuat, waktu pembuatan, jalur masuk, dan akses sebelumnya tetap `UNKNOWN / SOURCE GAP — BOUNDED`.
- Jatmika tidak otomatis menjadi pemegang fisik. Jika ia hanya melihat/memeriksa simpul di tempat, catat sebagai akses observasional. Jika naskah memperlihatkan pengangkatan/pemindahan, tambahkan event aktual melalui patch berikutnya; jangan mengasumsikan peristiwa itu sekarang.
- `MSG-016` tetap transmisi lisan Ayah → Ki (12 Mei 1833, FIC-R) → Jatmika (20 Mei 1833, FIC-R). Tidak ada objek pembawa, sehingga tidak ada `CU`, `CE`, atau event custody baru. Status `NOT-APPLICABLE — ORAL MESSAGE`.
- Status area EV-05: `PROVENANCE-BOUNDED / AUTHENTICATION-LIMITED`; status MSG-016: `PROVENANCE-DECIDED / ORAL-RELAY / NOT-APPLICABLE CUSTODY`. Tidak ada sertifikasi umum atas Custody Ledger.

## 25. PROVENANCE-PATCH-004 — pembatasan custody surat dan non-custody rumor

- `CU-001`: rantai peran `Ayah → kurir titipan tepercaya → Jatmika` dipertahankan. Titik penerimaan Jatmika 2 Mei 1833, 08.30 (`FIC-R`) menjadi jangkar custody pertama yang waktunya diketahui. Identitas kurir, waktu/titik serah Ayah→kurir, lintasan, moda, kondisi saat transit, dan saksi tetap `UNKNOWN / SOURCE GAP — BOUNDED`. Setelah diterima, Jatmika adalah kustodian; lokasi penyimpanan berikutnya belum ditetapkan.
- `CU-002`: tidak ada rantai custody fisik. `MSG-001` hanya transmisi lisan Ayah→perantara→Nyai→Jatmika; Nyai menyampaikan kepada Jatmika 2 Mei 1833, 10.15 (`FIC-R`). Jangan membuat CE atau kustodian fisik untuk perantara/Nyai.
- Kurir `MSG-002` dan perantara `MSG-001` adalah dua peran berbeda dan tidak boleh digabungkan.
- `CA` untuk pembacaan B04/B42 tetap akses terhadap satu surat yang sama; tidak ada custody event baru hanya karena pembacaan ulang.

## TEMPORAL-PATCH-001 — waktu custody dan akses benda

`CU-001` mengikuti satu surat fisik `MSG-002`/`EV-01`: Jatmika menerima 2 Mei 1833 08.30 (`FIC-R`); akses baca ulang B04 3 Mei 16.00–17.00 dan B42 14 Mei 19.00–19.45 tidak menciptakan unit baru atau perpindahan custody baru. Waktu sebelum penerimaan, identitas kurir, titik serah upstream, serta kondisi/segel tetap bounded unknown.

`CU-002` tetap `NOT-APPLICABLE` untuk kabar lisan `MSG-001`; Nyai menyampaikan kepada Jatmika 2 Mei 1833 10.15. Jangan membuat custody fisik untuk rumor.

`EV-05`/`CU-011`: waktu observasi B47 16 Mei 1833 09.00–10.30 bukan waktu pembuatan atau waktu awal custody. Pra-penemuan custodian, jalur masuk, dan akses tetap UNKNOWN. Jangan menyimpulkan Jatmika membawa/menguasai objek hanya dari observasi.


## 30. P0-RESOLUTION-PATCH-001 — resolusi owner ledger B11, B19, B23

**Tanggal:** 1 Januari 2027  
**Status:** PARTIALLY APPLIED — ownership boundaries resolved; physical custody and identity gaps remain HELD.  
**Prinsip:** patch ini tidak menciptakan pemilik, kustodian, saksi, pembawa, penerima, objek, atau Evidence/Custody ID yang tidak didukung ledger pemilik.

### 30.1 B11 — catatan kedua dan serangan

| Elemen | Resolusi owner ledger |
|---|---|
| Objek yang disebut | “Catatan kedua” dalam Scene Card; unit fisik belum dapat dipetakan secara sah ke EV/CU yang sudah ada. |
| Pemilik | `UNKNOWN`. Tidak ada dasar untuk menyatakan Jatmika, ayah, atau tokoh lain sebagai pemilik. |
| Kustodian sebelum serangan | `UNKNOWN`. |
| Penemu/pemegang/pembaca | `UNKNOWN`; akses tidak boleh diasumsikan dari kehadiran dalam adegan. |
| Korban, pelaku, saksi, waktu | `OPEN`; tidak termasuk data custody yang telah diputuskan. |
| Status rantai | `NOT-STARTED / SOURCE GAP — BOUNDED`. |
| Referensi | CL-11; B11-S01–S03. Referensi EV/CU spesifik belum sah ditetapkan. |

**Keputusan:** urutan naratif tetap `penemuan catatan kedua → serangan → penilaian akibat`. Tidak ada unit bukti baru atau peristiwa custody baru dicatat. B11 tetap `HELD` untuk drafting final. Catatan kedua tidak boleh otomatis disamakan dengan S-02, S-03, peta terbelah, atau fragmen lain.

### 30.2 B19 — dokumen yang dicuri dan salinan yang tertinggal

| Elemen | Dokumen asli yang dicuri | Salinan yang tertinggal |
|---|---|---|
| Identitas unit | `OPEN`; belum dipetakan ke CU/EV kanonis. | `OPEN`; harus menjadi unit terpisah jika terbukti berupa objek fisik terpisah. |
| Pemilik | `UNKNOWN`. | `UNKNOWN`; pembuat salinan juga `UNKNOWN`. |
| Kustodian sebelum peristiwa | `UNKNOWN`. | `UNKNOWN` sampai waktu pembuatannya ditentukan. |
| Kustodian sesudah peristiwa | Pihak yang mengambil belum diketahui; jangan menyebutnya pencuri bernama tertentu. | Pihak yang menemukan/menguasai setelah peristiwa `UNKNOWN`. |
| Status autentikasi | Belum dapat dibandingkan. | Belum terbukti palsu; “salinan palsu” tetap klaim/tafsir plot yang harus diuji. |
| Status rantai | `OPEN / P0`. | `OPEN / P0`. |

**Keputusan:** pertahankan dua unit konseptual yang tidak boleh dilebur: dokumen yang hilang dan objek yang tertinggal. Jangan menetapkan pemilik, pembuat salinan, kustodian, waktu pencurian, pelaku, atau lokasi simpan. Rujukan `EV-10` pada Mystery Ledger belum memiliki pasangan entri dalam Evidence Register yang diperiksa; karenanya tidak boleh dipakai sebagai ID yang telah tervalidasi. `CU-010` tetap dokumen pembanding generik dan tidak boleh otomatis dialihkan menjadi dokumen B19.

### 30.3 B23 — kebocoran rute oleh Bagus

| Elemen | Resolusi owner ledger |
|---|---|
| Pemilik informasi awal | Kelompok penyelidik sebagai sumber kolektif informasi rute; siapa yang menyusun/mengetahui tiap bagian rute tetap `OPEN`. |
| Pihak yang memperoleh informasi | Bagus mengetahui informasi yang ia bocorkan; detail bagian rute dan waktu perolehan `OPEN`. |
| Pembocor | Bagus — fakta plot dikunci oleh pengakuan Bab 46; identitas ini tidak diketahui Jatmika pada Bab 23. |
| Penerima bocoran | `UNKNOWN / OPEN`; tidak boleh diisi Hendrik, Pieter, atau tokoh lain tanpa dasar. |
| Medium/perantara | `UNKNOWN`; bisa lisan/tertulis/pengamatan, belum diputuskan. Jangan membuat objek fisik atau Custody ID. |
| Kustodian | `NOT-APPLICABLE` selama informasi disampaikan secara lisan/tidak ada objek fisik yang ditetapkan. Jika kelak diputuskan ada surat/catatan, buat patch identitas unit sebelum memberi CU. |
| Tekanan/motif | Ketakutan/tekanan adalah alasan plot umum; sumber tekanan, bentuk ancaman, dan waktunya masih `OPEN`. |

**Keputusan:** MSG-005 tetap satu peristiwa kebocoran informasi, bukan objek fisik. Bab 23 hanya boleh memperlihatkan bahwa pihak lain mengetahui rute; Jatmika memiliki pengetahuan `K` tentang kebocoran dan `T` tentang sumbernya. Bagus tidak boleh diidentifikasi sebagai pembocor oleh POV sebelum MSG-013/pengakuan Bab 46.

### 30.4 Koreksi silang dan ID

1. `EV-06`, `EV-10`, `EV-14` yang disebut dalam dokumen turunan tidak ditemukan sebagai entri aktif pada Evidence Register versi yang diperiksa. Perlakukan sebagai referensi yatim/konflik ID, bukan sebagai bukti tervalidasi.
2. `CU-005`–`CU-010` tetap sesuai definisi inventaris yang ada; tidak ada yang otomatis ditetapkan sebagai dokumen B11 atau B19.
3. `MSG-005` dan `MSG-013` tetap ID pesan yang berlaku untuk kebocoran dan pengakuan Bagus. Tidak dibuat MSG baru.
4. Tidak ada Custody ID, Event ID, atau Access ID baru dibuat oleh patch ini karena belum ada peristiwa fisik/akses yang dapat dicatat dengan dasar memadai.
5. Semua UNKNOWN di atas adalah batas kanonis yang disengaja, bukan kelalaian yang boleh diisi oleh Scene Card.

### 30.5 Dampak dan status

- B11: `HELD` — pemetaan catatan kedua, korban, pelaku, saksi, waktu, bukti, dan alibi belum selesai.
- B19: `HELD` untuk drafting final — dua unit konseptual dipisahkan, tetapi identitas, pemilik, kustodian, akses dan urutan custody belum lengkap.
- B23: `PROVISIONAL` — identitas Bagus sebagai pembocor dikunci hanya pada tingkat plot/pengakuan Bab 46; jalur informasi masih OPEN.
- Regression boundary: tidak mengubah urutan peristiwa, identitas Bagus yang diketahui POV, atau payoff Bab 46; tidak mengubah Route Ledger atau Timeline.

**Hasil:** owner ledger telah diperjelas dengan batas kepemilikan/penguasaan yang sah. P0 belum seluruhnya ditutup; adegan yang memerlukan detail yang belum tersedia tetap ditahan.


## 31. P0-RESOLUTION-PATCH-002 — keputusan batas custody B19, B23, dan B11

**Tanggal:** 1 Januari 2027  
**Status:** PARTIALLY RESOLVED — tidak ada rantai yang dinaikkan menjadi lengkap; batas kanonis diperjelas dan gap P0 dipertahankan secara eksplisit.

### 31.1 B19 — dua unit dokumen

1. Objek yang hilang dan objek yang tertinggal adalah **dua unit konseptual berbeda**. Tidak boleh digabung, dan belum boleh diberi CU/EV baru.
2. Belum ada dasar kanonis untuk menyebut salah satu unit sebagai bagian tertentu dari Serat Watu Lembu, surat, peta, atau dokumen pembanding.
3. Pemilik, pembuat, kustodian sebelum kejadian, pihak yang mengambil, penemu objek tertinggal, waktu, dan lokasi penyimpanan tetap `UNKNOWN / OPEN`.
4. Sebutan “salinan palsu” hanya boleh muncul sebagai hipotesis tokoh sampai ada pembandingan yang dapat diamati dan dicatat pada Evidence Register.
5. `CU-010` tetap dokumen pembanding generik. `EV-10` tetap referensi yatim/tidak tervalidasi sampai Evidence Register memuat identitas unit dan riwayat ID yang sah.
6. **Gate B19:** belum dapat ditutup. Penutupan memerlukan identitas konten/versi kedua unit, relasi asli-salinan yang dapat diuji, urutan siapa memegang apa, serta bukti akses kamar yang tidak bertentangan.

### 31.2 B23 — kebocoran rute

1. `MSG-005` tetap peristiwa informasi, bukan objek fisik.
2. Fakta plot bahwa Bagus membocorkan informasi tetap dikunci oleh pengakuan Bab 46 (`MSG-013`); hal ini tidak membuat penerima, medium, waktu, atau tekanan menjadi diketahui.
3. Informasi awal berasal dari rute kelompok penyelidik, tetapi orang yang menyampaikan rincian rute kepada Bagus, bagian rute yang diketahui Bagus, dan waktu ia memperolehnya tetap `OPEN`.
4. Penerima kebocoran, medium/perantara, waktu transmisi, waktu penerima mengetahui, dan sumber/bentuk tekanan tetap `UNKNOWN / OPEN`.
5. Tidak ada CU/CE/CA baru karena belum ada objek fisik atau tindakan akses fisik yang ditetapkan.
6. **Gate B23:** belum dapat ditutup. Rantai minimum yang masih diperlukan ialah: sumber rincian rute → akses Bagus → keputusan/tekanan → kanal transmisi → penerima → waktu penerimaan → bukti/landasan pengakuan Bab 46.

### 31.3 B11 — batas custody catatan kedua

1. “Catatan kedua” belum dapat dipetakan ke EV/CU aktif. Jangan menyamakannya dengan S-02, S-03, peta terbelah, atau fragmen lain.
2. Pemilik, kustodian, penemu, pemegang, pembaca, dan lokasi simpan tetap `UNKNOWN / OPEN`.
3. Urutan `penemuan catatan kedua → serangan → penilaian akibat` tetap kanonis.
4. Tidak ada dasar untuk menambahkan unit bukti, luka, benda jatuh, jejak, atau perpindahan custody baru.
5. **Gate B11:** tetap `HELD`. Custody saja tidak dapat menyelesaikan identitas korban, saksi, waktu, pelaku, atau alibi; seluruhnya memerlukan keputusan plot/adegan dan sinkronisasi Timeline, Character Matrix, Evidence, POV, serta Scene Card.

**Regression boundary:** keputusan ini tidak mengubah identitas pelaku/penerima yang belum diketahui, tidak menambah ID, dan tidak mengubah rute atau tanggal yang telah dikunci di dokumen lain.

## P0-RESOLUTION-PATCH-003 — custody EV-06, EV-09, EV-10

### CU-012 — EV-06, catatan kedua B11
- Unit: satu lembar catatan kecil terlipat; bukan surat tujuh baris, peta, fragmen, atau bagian Serat Watu Lembu.
- Penemu/pemegang awal: Jatmika; ia mengambil catatan dari celah batu tetap di tepi sungai pada akhir B10-S03. B11-S01 hanya peninjauan atas unit yang sama.
- Akses: Bagus melihat setelah Jatmika mengangkatnya; Bagus tidak memegang atau menyimpan.
- B11: penyerang tak dikenal mencoba merebut catatan, gagal, dan melarikan diri. Jatmika mempertahankan unit.
- Kustodian setelah B11: Jatmika. Pembuat, waktu pembuatan, dan custody pra-penemuan tetap UNKNOWN.

### CU-013 — EV-09, salinan kerja daftar kesaksian S-02
- Unit: satu lembar petikan/salinan kerja berisi enam alias dan satu koreksi margin; bukan keseluruhan S-02.
- B17: ditemukan dalam kelompok catatan yang diperiksa Jatmika dan Sekar. Jatmika mengambil custody; Sekar membaca entri yang dibuka bersama. Bagus mengetahui keberadaan daftar, tetapi tidak diberi akses membaca isinya.
- Sebelum B19: Jatmika menyimpan EV-09 dalam kantong dokumen pada tas perjalanannya.
- B19: dicuri dari kantong saat kamar tidak dijaga; setelah pencurian status `MISSING`, kustodian dan lokasi berikutnya UNKNOWN.

### CU-014 — EV-10, tiruan yang ditinggalkan B19
- Unit terpisah dari EV-09; dibuat oleh pihak tak dikenal dan diletakkan di tempat EV-09 semula disimpan.
- Penemu/pemegang: Jatmika menemukan EV-10 setelah kembali ke kamar dan mengambilnya untuk dibandingkan.
- Ciri: tidak memiliki takik sudut kanan bawah, tidak memuat koreksi margin, dan menukar urutan dua alias pada entri keempat/kelima.
- Pembuat, waktu pembuatan, dan custody sebelum ditinggalkan tetap UNKNOWN.

`CU-010` tetap dokumen pembanding generik dan tidak dialihkan ke B19. Tidak ada custody untuk MSG-005 karena kebocoran disampaikan secara lisan.



## P0-RESOLUTION-PATCH-004 — CU-015 / custody EV-11

**Status:** APPLIED — custody sejak recovery ditetapkan; custody pra-penemuan tetap UNKNOWN.  
**Objek:** `EV-11` — satu paket komposit wadah tertutup + kelompok fragmen kertas.  
**Custody ID:** `CU-015`.  
**Lokator:** `WELL-B20-01` (label produksi fiktif, bukan toponim historis).

### CU-015 — EV-11, paket wadah dan fragmen B20

- **Unit:** satu paket fisik sebagaimana ditemukan; wadah dan isi tidak dipisahkan dalam identitas custody.
- **Pemilik hukum:** `UNKNOWN`; tidak ada klaim kepemilikan yang disahkan.
- **Pembuat/penempat:** `UNKNOWN`.
- **Custody sebelum recovery:** `UNKNOWN / SOURCE GAP — BOUNDED`. Tidak ada rantai dari pembuat/penempat menuju sumur yang dapat ditetapkan.
- **Peristiwa recovery:** `CE-008` — B20-S02, Jatmika mengangkat/mengambil paket dari sumur `WELL-B20-01` menggunakan tali dan kait sederhana dari bibir sumur; tidak ada tokoh yang turun ke dalam sumur. Ini adalah `STAGING-REKONSTRUKSI FIC-R`, bukan klaim praktik atau lokasi historis terverifikasi. Waktu kalender dan jam absolut tetap OPEN.
- **Kustodian setelah recovery:** Jatmika, sebagai discoverer dan physical custodian. Tidak ada perpindahan tangan setelah recovery yang ditetapkan dalam B20.
- **Saksi:** Sekar menyaksikan proses recovery dari area bibir sumur; ia bukan kustodian dan tidak menyentuh, membuka, atau membaca isi paket pada B20-S02.
- **Akses pemeriksaan:** `CA-009` — B20-S03, Jatmika sendiri membuka paket dan membaca hanya bagian yang benar-benar terbaca. Sekar tidak diberi akses membaca pada staging ini. Bagus tidak hadir dan tidak memiliki akses.
- **Kondisi saat ditemukan:** wadah tertutup dengan kelompok fragmen kertas di dalamnya. Bahan, kondisi lembap/kering, kerusakan, segel, dimensi, dan jumlah fragmen tetap UNKNOWN sampai dicatat sebagai observasi sah dalam naskah/ledger.
- **Setelah pemeriksaan:** paket tetap satu unit di bawah custody Jatmika; lokasi penyimpanan berikutnya dan serah-terima setelah B20 tetap OPEN sampai adegan berikutnya menetapkannya.
- **Provenance:** hanya recovery di B20 yang diketahui. Waktu penempatan, siapa menempatkan, alasan, pemilik/kustodian terdahulu, dan akses sebelum B20 tetap UNKNOWN.

### Register event/access tambahan

| ID | Bab/adegan | Tindakan | Pelaku/peran | Objek/lokasi | Hasil dan batas |
|---|---|---|---|---|---|
| `CE-008` | B20-S02 | RECOVERED / DISCOVERED | Jatmika — discoverer dan physical custodian | EV-11/CU-015; WELL-B20-01 | Recovery dari bibir sumur dengan tali dan kait sederhana; FIC-R staging; waktu absolut UNKNOWN. |
| `CA-009` | B20-S03 | OPENED / READ-EXAMINED | Jatmika — sole reader | EV-11/CU-015 | Hanya bagian yang benar-benar terbaca; tidak mengesahkan pembuat, usia, provenance, atau makna penuh. |

**Batas penting:** tidak ada custody event untuk EV-09/CU-013 yang hilang dan tidak ada perubahan CU-014/EV-10. CU-015 tidak mengisi atau memperbaiki rantai custody EV-09. Tidak ada akses oleh pencuri B19 yang dapat disimpulkan dari penemuan EV-11.

---

## FIC-R-SEED-INTEGRATION-001 — integrasi seed literal S-01/S-02/S-03 dan provenance CL-28

**Status patch:** `APPLIED — REGRESSION PASS WITH LIMITATIONS`
**Otoritas:** `000_fic_r_literal_seed_decision_001.md` (keputusan kreatif FIC-R; bukan klaim sejarah).
**Batas keputusan:** hanya satu pengenalan identitas privat yang lolos: `Juru Watu → Raka Wening`. Lima pasangan lain tetap `KEY-INDICATED / IDENTITY OPEN`. Publikasi nama tetap keputusan etis terpisah.

### Seed literal kanonis
- S-01: `Karta Wening` (S01-L03); `Raka Wening` (S01-L07); `Tanu Seta` (S01-L11); `Sura Jati` (S01-L14); `Wira Nala` (S01-L18); `Jaya Kerta` (S01-L22).
- S-02, urutan tetap: `Sela`; `Juru Watu`; `Tanu Kidul`; `Wong Kali`; `Pangreksa Wetan`; `Pikul Geni`.
- S-03: kunci concordance tiga kolom dan tanda `=` (bentuk dipertahankan), `~` (ejaan dinormalisasi), `↷` (bentuk/entri dipindahkan dalam riwayat salinan, urutan asli tetap jangkar).
- Hasil posisi 1–6: `Sela → Karta Wening (=)`; `Juru Watu → Raka Wening (~; Raka Weneng dinormalisasi)`; `Tanu Kidul → Tanu Seta (↷)`; `Wong Kali → Sura Jati (=)`; `Pangreksa Wetan → Wira Nala (~)`; `Pikul Geni → Jaya Kerta (↷)`.
- Lima hasil selain posisi 2 tidak boleh dinaikkan menjadi identitas terkonfirmasi.

### CL-28 dan akses
CL-28 adalah tuturan lisan Raka Wening kepada nenek maternal Sekar pada 1831 (`FIC-R`, tanggal tepat tidak ditetapkan), diteruskan nenek kepada ibu Sekar, lalu ibu kepada Sekar sebelum B32. Sekar tidak mendengar langsung dari Raka. Sumber pertama independen secara asal-usul dari S-01/S-02/S-03 dan INF-05, tetapi transmisi berlapis membatasi reliabilitas. CL-28 bukan surat, artefak, pesan bernomor, atau bukti mutlak.

Pada B50 (18 Mei 1833, 09.00–15.00 `FIC-R`), Ki Wirasentika mengatur pembacaan terawasi. Ki tetap mengendalikan fisik S-01/S-02/S-03; Jatmika dan Sekar hanya membaca/mencatat. Tidak ada serah-terima custody dan provenance upstream tetap `OPEN/UNKNOWN`.

### Batas ID dan status lama
- Tidak membuat EV, MSG, CU, atau CL baru. `EV-15` tetap `UNREGISTERED LEGACY REFERENCE / DO NOT USE`.
- `EV-09` tetap `MISSING` setelah B19; `EV-10` tetap `SUSPECTED FABRICATION`.
- `CU-005`, `CU-006`, `CU-007` tetap terpisah; jangan menggabungkan unit S-01/S-02/S-03.
- `INF-05` dan `MSG-009` tetap terpisah; CL-28 tidak menggantikan keduanya.
- Jika ada catatan lama yang menyebut comparator, CL-28, atau identitas spesifik masih `OPEN` tanpa seed literal, status itu disupersesi hanya pada lingkup keputusan FIC-R ini. Status autentikasi artefak dan custody upstream tidak disupersesi.

### Perubahan bab wajib
- B17: enam alias S-02 ditanam dalam urutan persis; catatan Jatmika hanya merekam apa yang ia lihat, bukan autentikasi mandiri.
- B27: tanam `Raka Weneng/Raka Wening` sebagai varian transliterasi; jangan simpulkan identitas.
- B30: `Juru Watu` disebut alias; `Raka Wening` baru bentuk pembanding/kandidat.
- B32: Sekar menyampaikan rantai lisan keluarga dan batas bahwa sumbernya adalah ibu.
- B50: tampilkan pembacaan aktual S-01/S-02/S-03 dalam pengawasan Ki; tak ada pemindahan benda.
- B51: Jatmika menguji concordance, menerima CL-28 sebagai jalur independen terbatas, lalu mengenali satu identitas secara privat; lima lainnya dan publikasi tetap terbuka.

### Sinkronisasi Custody Ledger
- `CU-005`, `CU-006`, dan `CU-007` tetap tiga catatan/unit custody terpisah; jangan digabung atau ditukar.
- Tambahkan akses adegan B50: Ki Wirasentika mengatur dan mempertahankan kendali fisik atas S-01/S-02/S-03 selama pembacaan terawasi; Jatmika dan Sekar hanya membaca/mencatat. Tidak terjadi transfer custody.
- Pemegang sebelum sesi B50, pembuat, provenance awal, dan rantai penguasaan sebelum akses tersebut tetap `UNKNOWN/OPEN` sejauh belum ditetapkan ledger.
- CL-28 bukan benda, tidak memerlukan CU-ID, dan tidak boleh dimasukkan ke rantai custody fisik.
