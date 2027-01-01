# 000 — B20-P0-RESOLUTION-001
## Rahasia dalam Sumur — identitas, provenance, akses, dan custody EV-11

**Tanggal:** 2 Januari 2027  
**Status:** `APPLIED WITH OPEN LIMITATIONS`  
**Mode:** keputusan editorial konservatif; detail rekonstruksi ditandai `FIC-R / STAGING-REKONSTRUKSI`.  
**Acuan induk:** `000_panduan_utama.md`.  
**Pemilik data:** Evidence Register, Custody Ledger, Route Ledger, POV Knowledge Ledger, Mystery Ledger, Scene Card Matrix.

## 1. Mandat

Menutup gap identitas unit EV-11, menetapkan provenance yang dapat dipertanggungjawabkan tanpa mengarang asal-usul, membatasi akses sumur dan akses tokoh, serta mencatat custody sejak recovery. Patch tidak boleh mengubah EV-09/CU-013 atau EV-10/CU-014 dan tidak boleh mengungkap identitas pencuri/pembuat tiruan B19.

## 2. Keputusan kanonis

### 2.1 Identitas wadah dan isi

- `EV-11` adalah **satu paket komposit**: wadah tertutup bersama kelompok fragmen kertas di dalamnya, ditemukan dan diperlakukan sebagai satu unit.
- `CU-015` adalah satu rantai custody untuk paket tersebut. Tidak dibuat EV/EVV/CU anak karena fragmen belum dipisahkan atau diperiksa sebagai unit mandiri.
- Material, ukuran, warna, bentuk rinci, jumlah fragmen, keadaan basah/kering, segel, tulisan, bahasa, dan usia tetap UNKNOWN.
- “Tahan air” bukan fakta material. Itu hanya deskripsi kerja dalam CL-17 sampai ada observasi yang sah.

### 2.2 Provenance

- Titik awal provenance yang diketahui adalah recovery fiktif dalam B20 dari sumur berlokator produksi `WELL-B20-01`.
- Pembuat wadah, pembuat/penulis fragmen, pemilik sebelumnya, kustodian sebelumnya, waktu penempatan, alasan penempatan, dan jalur masuk ke sumur semuanya `UNKNOWN / SOURCE GAP — BOUNDED`.
- Tidak ada hubungan yang terbukti antara EV-11 dengan EV-09, EV-10, S-02, atau pihak yang melakukan pencurian B19.
- Temuan hanya membuktikan bahwa paket ditemukan dan diperoleh Jatmika dalam adegan B20; tidak membuktikan siapa yang menyembunyikan atau apa fungsi historisnya.

### 2.3 Akses sumur dan metode recovery

- `WELL-B20-01` adalah label produksi fiktif, bukan nama geografis nyata, koordinat, atau identifikasi lokasi sejarah.
- Staging: Jatmika dan Sekar mencapai bibir sumur; Jatmika tetap di atas dan mengangkat paket dengan tali serta kait sederhana. Tidak ada tokoh turun ke sumur. Sekar menyaksikan dari bibir sumur.
- Metode ini `FIC-R / STAGING-REKONSTRUKSI`, bukan klaim bahwa alat atau metode tersebut terdokumentasi pada lokasi nyata.
- Akses sebelum B20 tidak diketahui. Tidak ada dasar untuk menyatakan sumur terkunci, dijaga, eksklusif, atau hanya dapat dicapai satu tokoh. Akses historis tidak dapat dipakai untuk menyusun tersangka.
- Sumber spesifik petunjuk pra-B20 yang mengarahkan tokoh ke sumur belum dapat ditelusuri ke satu Scene/Clue/Route entry yang memadai. Patch ini tidak menciptakan petunjuk baru dan tidak memakai EV-10 sebagai petunjuk.

### 2.4 Custody dan akses pemeriksaan

| ID | Peristiwa | Tokoh | Keputusan |
|---|---|---|---|
| `CU-015` | Unit custody | Jatmika setelah recovery | Satu paket EV-11; tidak dipisahkan. |
| `CE-008` | B20-S02 recovery | Jatmika | Discoverer dan kustodian fisik awal; Sekar saksi saja. |
| `CA-009` | B20-S03 open/read | Jatmika | Pembaca tunggal; hanya bagian yang benar-benar terbaca. |

Tidak ada penyerahan atau perpindahan lanjutan yang ditetapkan. Lokasi simpan setelah B20 tetap OPEN. Sekar tidak menyentuh, membuka, atau membaca isi paket. Bagus tidak hadir dan tidak memiliki akses.

## 3. Dampak pada tiga Scene Card

- **B20-S01:** menggunakan lokator `WELL-B20-01`; sumber petunjuk pra-B20 tetap P0/OPEN. EV-09 yang hilang meningkatkan kehati-hatian, bukan menjadi petunjuk ke sumur.
- **B20-S02:** recovery paket EV-11/CU-015 oleh Jatmika; Sekar saksi; metode tali+kait sebagai staging fiktif; custody pascarecovery ditetapkan.
- **B20-S03:** Jatmika pembaca tunggal; isi tidak boleh diperluas melebihi yang ditetapkan secara eksplisit kemudian. Lokasi simpan berikutnya tetap OPEN.

## 4. Propagasi lintas dokumen

| Dokumen | Propagasi |
|---|---|
| Evidence Register | EV-11 ditetapkan sebagai paket komposit; provenance dan autentikasi dibatasi. |
| Custody Ledger | CU-015, CE-008, CA-009 ditambahkan. |
| Mystery Ledger | CL-17 diperbarui; klaim tahan air dan hubungan ke EV-09/EV-10 dibatasi. |
| Route Ledger | WELL-B20-01 dan metode recovery diberi label FIC-R; tidak ada rute regional yang diklaim. |
| POV Knowledge Ledger | Jatmika penemu/pembaca; Sekar saksi recovery; Bagus tidak hadir. |
| Scene Card Matrix | B20-S01–S03 diperbarui dengan keputusan dan batas baru. |
| Project Document Control | Patch, status, dan gate tersisa dicatat. |

## 5. Regression audit

| Kontrol | Hasil | Catatan |
|---|---|---|
| EV-09/CU-013 tetap MISSING | PASS | Tidak dipulihkan, tidak dialihkan, tidak diberi lokasi baru. |
| EV-10/CU-014 tetap terpisah | PASS | Tidak menjadi sumber petunjuk sumur. |
| Identitas pencuri/pembuat tiruan tetap UNKNOWN | PASS | Tidak ada ciri atau atribusi baru. |
| EV-11 identitas operasional | PASS WITH LIMITATION | Satu paket komposit; bahan/isi rinci belum diketahui. |
| Provenance pra-penemuan | BOUNDED UNKNOWN | Tidak ada pencipta/penempat/jalur yang direka. |
| Custody setelah recovery | PASS WITH LIMITATION | Jatmika memegang; Sekar saksi; lokasi simpan selanjutnya OPEN. |
| Akses sumur | PASS AS FIC-R STAGING | Tidak turun ke sumur; akses historis pra-B20 tetap UNKNOWN. |
| Sumber petunjuk menuju sumur | FAIL/P0 OPEN | Belum ada cross-reference spesifik yang sah. |
| Isi fragmen dan transisi B20→B21 | FAIL/P0 OPEN | Tidak ada teks/arah/rute yang ditetapkan. |
| Konsistensi Timeline | PASS WITH OPEN TIME | B20 tetap setelah B19 dalam T3; tanggal/jam absolut tidak ditambahkan. |

## 6. Gate sertifikasi tersisa

1. `G20-01` masih P0: identifikasi sumber petunjuk pra-B20 dan hubungannya dengan `WELL-B20-01`; Route Ledger tetap tidak mengesahkan rute regional.
2. `G20-05` hanya tertutup untuk identitas pembaca/akses; isi yang benar-benar terbaca tetap harus ditetapkan di Evidence Register/Scene Card sebelum ditulis.
3. `G20-06` masih P0: hubungan isi fragmen dengan tujuan B21 dan rute pegunungan belum dapat diuji.
4. Lokasi simpan setelah B20 harus ditetapkan sebelum adegan berikutnya memerlukan perpindahan EV-11.

## 7. Keputusan akhir

`B20-P0-RESOLUTION-001 — APPLIED WITH OPEN LIMITATIONS.`

Identitas paket EV-11, custody sejak recovery, akses fisik B20, dan batas pengetahuan telah ditetapkan. Provenance pra-penemuan tetap bounded unknown. B20 **belum** dinyatakan `CERTIFIED FOR DRAFTING`; lakukan `SCENE-CERTIFICATION-AUDIT-005` hanya setelah sumber petunjuk dan isi fragmen/arah B21 memiliki dasar kanonis. Tidak ada perubahan pada EV-09/CU-013, EV-10/CU-014, atau identitas pencuri/pembuat tiruan.
