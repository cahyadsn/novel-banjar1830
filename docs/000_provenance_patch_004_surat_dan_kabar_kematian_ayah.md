# PROVENANCE-PATCH-004 — Penutupan Provenance Surat Ayah dan Kabar Kematian

**Tanggal keputusan:** 1 Januari 2027  
**Status:** `APPLIED — ROLE-CHAIN DECIDED / UPSTREAM METADATA BOUNDED; CERTIFICATION WITHHELD`  
**Acuan induk:** `000_panduan_utama.md`  
**Cakupan:** `MSG-002` / `EV-01` / `CU-001` dan `MSG-001` / `EV-02` / `CU-002`; sinkronisasi Message, Evidence, Custody, POV Knowledge, Timeline, Route, Mystery, Scene Card, dan Project Control.

## 1. Tujuan dan prinsip keputusan

Patch ini menutup provenance pada tingkat sumber, peran, dan urutan transmisi yang telah ditetapkan. Patch **tidak** mengarang identitas kurir, identitas pribadi perantara rumor, tempat serah-terima, moda, rute, kata-kata lengkap, atau alasan rinci mengapa kabar dipercaya. Detail tersebut ditetapkan sebagai `UNKNOWN / SOURCE GAP — BOUNDED`, bukan dibiarkan sebagai ruang bebas untuk diisi tanpa bukti adegan.

Seluruh tanggal dan jam yang disebut sebagai `FIC-R` adalah rekonstruksi fiktif untuk kontinuitas novel, bukan kronologi sejarah.

## 2. MSG-002 / EV-01 / CU-001 — surat ayah

### 2.1 Rantai peran yang dikunci

`Ayah Jatmika (pembuat/pemilik awal) → kurir titipan tepercaya (pembawa tunggal yang diketahui) → Raden Jatmika (penerima aktual)`.

- Ayah menulis satu surat sebelum menjalankan pemalsuan kematian dan menitipkannya kepada kurir tepercaya dengan tujuan penyerahan hanya kepada Jatmika.
- Kurir bukan perantara rumor `MSG-001`; kedua jalur tidak boleh digabungkan.
- Jatmika menerima surat fisik yang sama pada B01, 2 Mei 1833, pukul 08.30 (`FIC-R`).
- `MSG-002`, `EV-01`, `CU-001`, dan alias objek `OBJ-LETTER-01` tetap merujuk pada satu surat fisik. B04 dan B42 adalah akses lanjutan atas unit yang sama; tidak ada surat/salinan baru.

### 2.2 Batas provenance yang ditutup

- Identitas pribadi kurir: `UNKNOWN / SOURCE GAP — BOUNDED`; tidak ditetapkan sebagai tokoh bernama atau tokoh sejarah.
- Tanggal/jam penulisan dan penitipan kepada kurir: `UNKNOWN`; hanya urutan relatif “ditulis sebelum pemalsuan kematian, kemudian dititipkan” yang dikunci.
- Titik penyerahan Ayah→kurir, lintasan, moda, titik singgah, durasi, saksi penyerahan, dan kondisi pembungkus/segel: `UNKNOWN`.
- Lokasi penyerahan kurir→Jatmika: adegan penerimaan B01 dikunci pada pukul 08.30 (`FIC-R`), tetapi nama/alamat lokasi dan saksi selain penerima tidak dikunci.
- Waktu tiba 08.30 adalah waktu penerimaan Jatmika, bukan waktu surat dibuat, dititipkan, atau kurir memulai perjalanan.
- Rantai custody sebelum penerimaan tetap `PARTIAL`: Ayah→kurir diketahui pada tingkat peran; detail perpindahan kurir tidak diketahui. Setelah diterima, Jatmika menjadi kustodian; tempat penyimpanan berikutnya tetap terbuka.
- Atribusi tulisan kepada Ayah adalah keputusan provenance tingkat plot, tetapi autentikasi material/tulisan tangan tetap `AUTHENTICATION-PENDING` sampai naskah menanam pembanding yang sah.

## 3. MSG-001 / EV-02 / CU-002 — kabar kematian lisan

### 3.1 Rantai sumber dan relay yang dikunci

`Ayah (pengatur rekayasa) → perantara yang ditugasi Ayah → Nyai Sembadra (penerima kabar turunan/relay) → Jatmika (penerima aktual)`.

- Ayah mengatur penyebaran klaim palsu bahwa dirinya telah meninggal.
- Perantara menyampaikan klaim tersebut kepada Nyai Sembadra. Perantara bukan saksi kematian dan bukan kurir `MSG-002`.
- Nyai Sembadra meneruskan kabar kepada Jatmika pada B01, 2 Mei 1833, pukul 10.15 (`FIC-R`). Nyai bukan saksi kematian dan bukan sumber primer atas peristiwa kematian.
- Tidak ada dokumen, akta, surat, jenazah, atau benda pembawa dalam jalur `MSG-001`. `EV-02` hanya representasi klaim/informasi; `CU-002` tetap `NOT-APPLICABLE` untuk custody fisik.

### 3.2 Batas provenance yang ditutup

- Identitas pribadi perantara: `UNKNOWN / SOURCE GAP — BOUNDED`; identitas sengaja tidak diungkap pada tahap ini. Tidak boleh disamakan dengan kurir surat.
- Waktu dan lokasi Ayah memberi arahan kepada perantara, serta waktu/lokasi perantara menyampaikan kabar kepada Nyai: `UNKNOWN`.
- Waktu dan lokasi Nyai menerima kabar dari perantara: `UNKNOWN`; penerimaan Nyai harus terjadi sebelum relay kepada Jatmika, tetapi tidak diberi jam/tanggal spesifik.
- Waktu penerimaan Jatmika: 2 Mei 1833, 10.15 (`FIC-R`). Ini adalah waktu relay Nyai→Jatmika, bukan waktu kabar pertama kali dibuat atau mulai beredar.
- Kata-kata persis, rincian kematian, sumber palsu yang mungkin disebut, dan alasan yang membuat Nyai/Jatmika mempercayai kabar: `UNKNOWN`. Tidak boleh menambahkan klaim tentang jenazah, tempat kematian, saksi mata, atau sebab kematian.
- Tidak ditetapkan apakah Nyai mengetahui identitas pribadi perantara atau mengetahui bahwa kabar direkayasa. Pengetahuan Nyai hanya mencakup apa yang adegan eksplisit tunjukkan; batas minimum yang aman ialah ia menerima dan meneruskan kabar.

## 4. Relasi kronologis dua jalur

- Penerimaan surat oleh Jatmika terjadi pada 2 Mei 1833, 08.30 (`FIC-R`).
- Penerimaan kabar lisan oleh Jatmika dari Nyai terjadi pada 2 Mei 1833, 10.15 (`FIC-R`). Dengan demikian surat diterima 1 jam 45 menit sebelum kabar disampaikan kepadanya.
- Urutan dua waktu penerimaan ini **tidak** menentukan kapan Ayah menulis/menitipkan surat, kapan kabar direkayasa, atau kapan perantara menyampaikan kabar kepada Nyai.
- Tidak boleh menyimpulkan kedua jalur berangkat dari lokasi yang sama, memakai orang yang sama, atau memiliki hubungan koordinasi selain fakta bahwa Ayah adalah pembuat surat sekaligus pengatur rumor.
- Waktu pembacaan lebih teliti B04 (3 Mei, 16.00–17.00) dan pemeriksaan ulang B42 (14 Mei, 19.00–19.45) tetap akses atas `MSG-002` yang sama.

## 5. Status silang register

| Elemen | Keputusan final terbatas |
|---|---|
| `MSG-002` | Satu surat; Ayah→kurir titipan tepercaya→Jatmika; identitas kurir dan metadata perjalanan bounded unknown. |
| `EV-01` | Satu objek fisik; autentikasi tulisan tangan masih pending. |
| `CU-001` | Rantai peran diputuskan, tetapi custody detail pra-penerimaan dan lokasi penyimpanan pascapenerimaan tetap parsial. |
| `MSG-001` | Rumor lisan; Ayah→perantara→Nyai→Jatmika; perantara bukan saksi kematian. |
| `EV-02` | Representasi klaim, bukan bukti kematian atau dokumen fisik. |
| `CU-002` | `NOT-APPLICABLE`; tidak ada custody fisik. |
| `MSG-011` | Tetap `RETIRED / MERGED INTO MSG-002`; tidak diaktifkan kembali. |

## 6. Larangan kanonis

1. Menamai kurir atau perantara tanpa patch berbasis penanaman adegan dan cross-check karakter.
2. Menganggap kurir surat sama dengan perantara rumor.
3. Menulis Nyai sebagai saksi kematian atau sumber primer.
4. Menambahkan akta, surat kabar, jenazah, lokasi kematian, atau saksi mata yang tidak ada di kanon.
5. Mengubah jam penerimaan Jatmika menjadi jam pembuatan/pengiriman upstream.
6. Menetapkan rute, moda, jarak, atau durasi tanpa titik asal/tujuan dan audit kelayakan.
7. Menganggap pengenalan tulisan oleh Jatmika sebagai autentikasi independen.
8. Membuat `CE-002` sebagai custody fisik atau mengaktifkan ulang `MSG-011`.

## 7. Status sertifikasi

Patch menutup provenance pada tingkat peran dan menetapkan metadata upstream yang tidak diketahui sebagai bounded unknown. Patch **tidak** menutup seluruh detail perjalanan fisik surat, tidak mengautentikasi tulisan, dan tidak mengidentifikasi perantara rumor. B01, B04, dan B42 tetap `PROVISIONAL`; tidak ada Scene Card yang dinaikkan menjadi `CERTIFIED`.
