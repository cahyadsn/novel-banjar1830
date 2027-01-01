# ROUTE-PATCH-001 — Uji Kelayakan Perjalanan dengan Titik dan Jangkar Waktu Tersedia

**Tanggal pelaksanaan:** 1 Januari 2027  
**Status:** `APPLIED — RT-007 INTERNALLY CONSISTENT / GEOGRAPHICALLY UNVERIFIED / NOT CERTIFIED`  
**Cakupan:** Route Ledger, Timeline, Audit Jam-per-Jam, Scene Card Matrix, dan Project Document Control.  
**Label epistemik:** Semua waktu adegan dan parameter RT-007 adalah rekonstruksi fiktif (`FIC-R`/`R`), bukan fakta sejarah Banjar.

## 1. Tujuan dan batas kerja

Patch menguji hanya perjalanan yang telah memiliki titik cerita dan jangkar waktu yang cukup untuk diuji. Patch tidak menciptakan nama tempat, koordinat, jalan, jembatan, penyeberangan, moda, titik singgah, atau perjalanan upstream yang belum ditetapkan.

Pemeriksaan dibagi menjadi:
1. konsistensi aritmetis waktu berangkat, durasi, dan waktu tiba;
2. konsistensi urutan perjalanan dengan waktu adegan berikutnya;
3. kesesuaian parameter jarak/durasi/moda sebagai asumsi rekonstruksi internal;
4. batas pengetahuan tokoh dan jalur informasi yang memungkinkan perjalanan;
5. pemisahan rute naratif fiktif dari klaim rute sejarah.

**Tidak dilakukan:** pemetaan geografis nyata, pengukuran jarak dari peta modern, penetapan koordinat PT-008, atau validasi historis jalur 1830-an. Titik awal dan akhir RT-007 sengaja hanya berupa lokasi cerita fiktif pada tingkat kawasan.

## 2. Inventaris perjalanan yang memenuhi syarat uji

| Kandidat | Titik dan waktu tersedia | Keputusan audit |
|---|---|---|
| `RT-007` / B53 | Tempat singgah sementara Jatmika di kawasan Banjarmangu → PT-008 di kawasan Banjarwatulembu; 21 Mei 1833; berangkat 07.00; tiba 09.30–10.00 | Dapat diuji secara internal sebagai rekonstruksi fiktif. Tetap PROVISIONAL. |
| Kurir `MSG-002` | Hanya waktu penerimaan Jatmika 2 Mei 1833, 08.30; titik asal, titik serah upstream, titik penerimaan spesifik, keberangkatan, moda, dan durasi tidak tersedia | `NO ROUTE CLAIM`. Tidak dapat diuji sebagai perjalanan. |
| Perantara `MSG-001` | Hanya waktu Jatmika menerima kabar dari Nyai 2 Mei 1833, 10.15; lokasi/waktu upstream dan lokasi Nyai saat menerima kabar tidak ditetapkan | `ORAL INFORMATION CHAIN — NO PHYSICAL ROUTE CLAIM`. Tidak dihitung sebagai rute kurir. |
| Ayah → Ki, sumber `MSG-016` | Pertemuan off-page 12 Mei 1833, 16.00–17.00, di ruang kerja fiktif Ki di kawasan Banjarmangu; tidak ada titik awal perjalanan yang ditetapkan | Bukan perjalanan yang dapat diuji; jangan membuat rute atau durasi. |
| Ki → Jatmika, relay `MSG-016` | Relay lisan B52, 20 Mei 1833, 16.00–17.00; lokasi adegan tidak dipakai untuk menetapkan lintasan fisik | Transmisi informasi, bukan rute kurir atau benda. Tidak memerlukan route ID. |

Koridor `RT-001` tetap koridor geografis umum OPEN; keberadaannya tidak mengubahnya menjadi rute spesifik yang dapat dipakai untuk menghitung perjalanan. RT-002–RT-006 tidak memiliki pasangan titik/waktu naratif yang cukup untuk diuji pada patch ini.

## 3. Uji internal RT-007

### 3.1 Parameter yang sudah ditetapkan

- **Tanggal:** 21 Mei 1833 (`FIC-R`).
- **Asal cerita:** tempat singgah sementara Jatmika di kawasan Banjarmangu; bangunan fiktif tanpa alamat/koordinat.
- **Tujuan cerita:** PT-008, pondok singgah tanpa nama di kawasan Banjarwatulembu; sepenuhnya fiktif dan tanpa padanan situs nyata.
- **Moda:** berjalan kaki (`MD-01`).
- **Jarak:** 4–6 km, asumsi dramaturgis `R`, bukan hasil ukur.
- **Durasi:** 2–3 jam, termasuk orientasi dan jeda singkat; asumsi dramaturgis `R`.
- **Keberangkatan:** 07.00.
- **Kedatangan:** sekitar 09.30–10.00.
- **Pertemuan:** 10.00–11.00.
- **B54:** mulai 11.15.

### 3.2 Hasil pemeriksaan waktu

| Pemeriksaan | Hasil | Alasan |
|---|---|---|
| 07.00 → 09.30 | PASS | Waktu tempuh 2 jam 30 menit berada dalam rentang 2–3 jam. |
| 07.00 → 10.00 | PASS | Waktu tempuh 3 jam berada pada batas atas rentang yang ditetapkan. |
| Kedatangan → pertemuan 10.00 | PASS WITH LIMIT | Jika tiba 09.30, ada jeda tunggu hingga 30 menit; jika tiba 10.00, pertemuan dapat dimulai saat tiba. Jeda tersebut tidak perlu diberi aktivitas baru yang belum ditetapkan. |
| Pertemuan 10.00–11.00 → B54 11.15 | PASS WITH LIMIT | Ada selang 15 menit. Audit hanya mengonfirmasi urutan waktu; tidak menambahkan perpindahan lokasi. Adegan B54 harus tetap kompatibel dengan tempat pertemuan atau menjelaskan perpindahan tanpa menuntut rute baru. |
| Jarak 4–6 km / durasi 2–3 jam | PASS AS FICTIONAL RANGE ONLY | Rentang jarak dan durasi tidak saling bertentangan secara aritmetis. Tanpa lintasan, relief, cuaca, dan kondisi jalan, kecepatan aktual tidak dapat disimpulkan. |
| Moda berjalan kaki | PASS AS NARRATIVE ASSUMPTION | Sesuai kategori perjalanan lokal dalam ledger; tidak membuktikan kondisi jalan historis atau akses faktual pada 1833. |

### 3.3 Batas fisik dan geografi

- Tidak ada titik antara yang ditetapkan.
- Tidak ada jembatan, sungai, titik penyeberangan, dusun, atau nama jalan yang boleh ditambahkan.
- Pernyataan bahwa tidak ada penyeberangan yang ditampilkan pada lintasan ini bukan pernyataan bahwa wilayah tersebut bebas sungai atau hambatan air.
- Tidak ada koordinat atau jarak aktual yang dapat diverifikasi untuk PT-008.
- Peta modern tidak boleh dipakai untuk mengubah jarak dramaturgis menjadi jarak historis.

**Kesimpulan RT-007:** konsisten secara internal dengan slot waktu cerita dan parameter rekonstruksi yang telah ditetapkan. Kelayakan geografis/historis tidak terbukti. Status tetap `PROVISIONAL — FIC-R / narrative-feasible only`, bukan `CERTIFIED`.

## 4. Batas rute upstream dan perjalanan yang belum dapat diuji

### 4.1 `MSG-002` — kurir surat

Waktu 2 Mei 1833, 08.30 adalah waktu penerimaan Jatmika. Tidak tersedia titik asal, titik serah upstream, lokasi penerimaan yang spesifik, waktu berangkat, moda, lintasan, jarak, atau durasi. Karena itu:
- tidak dibuat RT-ID baru;
- tidak dikaitkan dengan RT-004 atau koridor lain;
- tidak dihitung ETA mundur dari 08.30;
- identitas kurir dan metadata upstream tetap `UNKNOWN / SOURCE GAP — BOUNDED`.

### 4.2 `MSG-001` — kabar kematian

Ini adalah rantai informasi lisan Ayah → perantara → Nyai → Jatmika. Waktu 10.15 hanya waktu Nyai menyampaikan kabar kepada Jatmika. Tidak ada objek fisik/custody, dan tidak ada dasar untuk menetapkan perjalanan fisik perantara atau Nyai. Tidak dibuat RT-ID.

### 4.3 Pertemuan Ayah–Ki dan relay MSG-016

Pertemuan Ayah–Ki pada 12 Mei dan relay Ki–Jatmika pada 20 Mei adalah peristiwa sumber dan penerusan informasi. Tidak ada titik asal perjalanan atau detail pergerakan yang ditetapkan. Jangan menambahkan rute, moda, atau durasi hanya untuk membuat keduanya tampak lengkap.

## 5. Propagasi dan guardrails

Dokumen pemilik diperbarui dengan addendum ROUTE-PATCH-001:
- `000_route_ledger.md`
- `000_timeline.md`
- `000_audit_jam_per_jam_route_feasibility_bab_1-60.md`
- `000_scene_card_matrix.md`
- `000_project_document_control.md`

Guardrails:
1. RT-007 tidak boleh disebut sebagai rute sejarah terverifikasi.
2. Jangan menambahkan titik jalan/antara, koordinat PT-008, penyeberangan, atau fasilitas sejarah.
3. Jangan menyimpulkan waktu upstream MSG-001/MSG-002 dari waktu penerimaan Jatmika.
4. Jangan membuat RT-ID bagi rumor lisan atau relay MSG-016.
5. Jangan menaikkan status Scene Card B53 atau audit global menjadi CERTIFIED.
6. Bab lain yang belum memiliki titik dan jangkar waktu tetap OPEN/HOLD sesuai audit pemilik; hasil RT-007 tidak mensertifikasi perjalanan lain.

## 6. Keputusan

`ROUTE-PATCH-001 = APPLIED` untuk uji terbatas RT-007. Hasilnya `PASS WITH OPEN LIMITATIONS — NOT CERTIFIED`.

Tidak ada rute baru yang diciptakan. Tidak ada metadata upstream yang diisi. RT-007 tetap rekonstruksi fiktif yang konsisten secara internal, tetapi tidak tervalidasi secara geografis atau historis.

**Akhir dokumen — ROUTE-PATCH-001**
