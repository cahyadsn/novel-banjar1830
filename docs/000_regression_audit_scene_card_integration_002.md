# REGRESSION-AUDIT — SCENE-CARD-INTEGRATION-002

**Proyek:** Banjarwatulembu — *Misteri Banjarwatulembu: Rahasia yang Dikubur Sungai Serayu*  
**Tanggal:** 1 Januari 2027  
**Dokumen utama:** `000_scene_card_matrix.md` v1.1  
**Sumber ekspansi:** `000_scene_card_expansion_002.md`  
**Cakupan regression:** Master Plot, Timeline, Message Ledger, Evidence Register, Custody Ledger, POV Knowledge Ledger, Mystery Ledger, dan Route Ledger.  
**Hasil:** `PASS WITH OPEN LIMITATIONS — CERTIFICATION WITHHELD (0/60)`.

## 1. Tujuan dan metode

Audit menguji apakah integrasi kartu individual mengubah atau merusak kanon lintas-ledger, khususnya urutan sebab-akibat, waktu, jalur pesan, identitas bukti, custody, batas pengetahuan POV, fungsi clue/payoff, serta rute. Pemeriksaan dilakukan dengan membandingkan kartu hasil integrasi dengan keputusan dan addendum yang masih aktif dalam dokumen pemilik.

Kriteria hasil:
- **PASS:** tidak ditemukan kontradiksi akibat integrasi; batas yang sudah ditetapkan tetap dijaga.
- **PASS WITH OPEN LIMITATIONS:** tidak ada regresi kanon yang terbukti, tetapi gap sumber/metadata yang sudah ada tetap menghalangi sertifikasi.
- **FAIL:** integrasi menciptakan kontradiksi, ID ganda, pengetahuan dini, perpindahan tanpa custody, atau rute/waktu yang tidak kompatibel.
- **NOT TESTABLE:** sumber tidak menyediakan data untuk menguji klaim tertentu; dicatat sebagai gap, bukan dianggap lulus.

## 2. Ringkasan hasil

| Register | Hasil regresi | Temuan utama | Dampak sertifikasi |
|---|---|---|---|
| Master Plot | PASS WITH OPEN LIMITATIONS | Struktur lima bagian dan fungsi kausal 60 bab dipertahankan; kartu tidak berwenang mengubah plot makro. | Tetap PROVISIONAL |
| Timeline | PASS WITH OPEN LIMITATIONS | Jangkar FIC-R yang sudah ada tidak digeser; bab lain tetap relatif/OPEN. | Tetap PROVISIONAL |
| Message Ledger | PASS WITH OPEN LIMITATIONS | MSG-001/002 terpisah; MSG-003 tidak dipakai untuk payoff; MSG-011 retired; MSG-016 tetap relay lisan; MSG-014 tetap kesaksian. | Tetap PROVISIONAL |
| Evidence Register | PASS WITH OPEN LIMITATIONS | Tidak ada Evidence ID baru atau kenaikan autentikasi; EV-01/02/04/05 tetap dibatasi. | Tetap PROVISIONAL |
| Custody Ledger | PASS WITH OPEN LIMITATIONS | CU-001 satu surat; CU-002 non-custody; CU-011 observasional; gap custody manuskrip/fragmen tetap terbuka. | Tetap NOT CERTIFIED |
| POV Knowledge Ledger | PASS WITH OPEN LIMITATIONS | B48 inferensi, B52 relay/hearsay, B53 konfirmasi langsung, B54 penjelasan kesaksian. | Tetap PROVISIONAL |
| Mystery Ledger | PASS WITH OPEN LIMITATIONS | CL-41 tidak dinaikkan menjadi bukti konklusif; CL-46 payoff tetap B53–54; false resolution tetap sementara. | Tetap PROVISIONAL |
| Route Ledger | PASS WITH OPEN LIMITATIONS | RT-007 dipertahankan sebagai rekonstruksi fiktif; tidak ada rute baru untuk surat/rumor/relay. | Tetap NOT CERTIFIED |

**Kesimpulan kuantitatif:** 8 register diuji; 0 FAIL yang disebabkan oleh integrasi teridentifikasi; 8 hasil `PASS WITH OPEN LIMITATIONS`; 0/60 bab tersertifikasi.

## 3. Audit per register

### 3.1 Master Plot — PASS WITH OPEN LIMITATIONS

**Uji:** fungsi bab, urutan sebab-akibat, titik balik lima bagian, misteri utama, dan batas karakter/antagonisme.

**Hasil:**
1. B01–B12 tetap berfungsi sebagai pemicu dan investigasi awal; B02 tidak diberi tanggal/rute baru dan B03 tidak mengidentifikasi penggeledah.
2. B13–B24 tetap memperluas jaringan saksi, dokumen, pencurian, dan kebocoran; kartu tidak menetapkan Bagus sebagai pelaku kebocoran sebelum pengakuan Bab 46.
3. B25–B36 tetap membangun teori sementara dan false resolution; kartu tidak mengunci Ki sebagai dalang tunggal.
4. B37–B48 tetap mengubah taruhan dan menguatkan kemungkinan ayah hidup; B48 tidak menjadi konfirmasi.
5. B49–B60 tetap menuju pengungkapan dan keputusan moral; pengungkapan terbatas tidak disederhanakan menjadi publikasi semua nama.

**Batas:** Master Plot sendiri masih PROVISIONAL. Kartu ringkas pada beberapa bab tidak menggantikan kebutuhan menetapkan pemicu, kemampuan, motif, dan akibat secara rinci. Tidak ada perubahan plot makro disahkan oleh integrasi ini.

### 3.2 Timeline — PASS WITH OPEN LIMITATIONS

**Jangkar yang wajib dipertahankan:**
- B01: 2 Mei 1833, surat 08.30 dan kabar lisan 10.15.
- B04: 3 Mei 1833, 16.00–17.00.
- Pertemuan Ayah–Ki: 12 Mei 1833, 16.00–17.00.
- B42: 14 Mei 1833, 19.00–19.45.
- B47: 16 Mei 1833, 09.00–10.30; B48: hari yang sama, 16.00–17.00.
- B49: 17 Mei 08.00–12.00; B50: 18 Mei 09.00–15.00; B51: 19 Mei 14.00–17.00; B52: 20 Mei 16.00–17.00.
- B53: 21 Mei 07.00–11.00; RT-007 berangkat 07.00 dan tiba sekitar 09.30–10.00; pertemuan 10.00–11.00.
- B54: 21 Mei 11.15–13.00.

**Hasil:** tidak ada kartu baru yang menggeser jangkar tersebut. Bab tanpa tanggal tetap berada dalam urutan relatif T1–T9. B54 tidak diberi perpindahan lokasi baru dalam jeda 15 menit setelah slot B53.

**Batas:** kalender bab di luar jangkar tersebut masih OPEN. Waktu penulisan/pemberangkatan MSG-002, waktu upstream MSG-001, pembuatan EV-05, dan custody pra-penemuan tetap UNKNOWN/OPEN.

### 3.3 Message Ledger — PASS WITH OPEN LIMITATIONS

| ID | Uji regresi | Hasil |
|---|---|---|
| MSG-001 | Kabar lisan Ayah → perantara → Nyai Sembadra → Jatmika; Nyai bukan saksi kematian. | PASS |
| MSG-002 | Satu surat fisik Ayah melalui kurir titipan kepada Jatmika; tidak diberi rute/ETA upstream. | PASS |
| MSG-003 | Pesan tujuh baris yang tidak sampai; tidak dijadikan isi atau petunjuk B04/B48/B53. | PASS |
| MSG-011 | Tetap retired/merged ke MSG-002; bukan surat kedua pada B42. | PASS |
| MSG-012 | Pengakuan parsial Ki tidak diperluas menjadi pengakuan semua kejahatan. | PASS |
| MSG-013 | Pengakuan Bagus tetap terbatas; penerima, isi bocoran, waktu dan cara masih OPEN/P0. | OPEN — bukan regresi |
| MSG-014 | Penjelasan Ayah pada B54 tetap kesaksian lisan, bukan bukti independen otomatis. | PASS |
| MSG-015 | Keputusan pengungkapan terbatas; penerima, bentuk dan distribusi masih OPEN. | OPEN — bukan regresi |
| MSG-016 | Relay lisan dua tahap Ayah → Ki (12 Mei) → Jatmika (20 Mei); bukan benda fisik dan bukan bukti Ayah hidup. | PASS |

**Batas:** rincian adegan dan metadata pesan yang belum ada tidak boleh dilengkapi lewat Scene Card semata.

### 3.4 Evidence Register — PASS WITH OPEN LIMITATIONS

- `EV-01`: satu surat fisik yang sama di B01/B04/B42; autentikasi tulisan/material tetap pending. Tidak ada EV baru untuk pembacaan ulang.
- `EV-02`: representasi klaim lisan, bukan objek fisik dan bukan bukti bahwa Ayah meninggal.
- `EV-03`: tanda pemeriksaan rumah tidak mengidentifikasi pelaku atau motif.
- `EV-04`: keris/tanda tidak membuktikan kepemilikan, garis keluarga, atau keterlibatan kriminal.
- `EV-05`: ikat serat/simpul balik-ganda hanya mendukung observasi dan kemiripan pola berdasarkan memori Jatmika; pembuat, waktu pembuatan, provenance pra-penemuan dan custodian tetap UNKNOWN.

**Hasil:** tidak ada Evidence ID baru, penggabungan objek, perubahan autentikasi, atau peningkatan status bukti akibat integrasi.

**Batas P1:** pemetaan objek/versi/provenance masih harus dirinci untuk B05, B09–B12, B20, B25–B35, B45 dan B50.

### 3.5 Custody Ledger — PASS WITH OPEN LIMITATIONS

- `CU-001`: satu surat fisik `EV-01`/`MSG-002`, rantai peran Ayah → kurir titipan → Jatmika. Pembacaan B04/B42 adalah akses ulang, bukan custody event atau objek baru.
- `CU-002`: `NOT-APPLICABLE` untuk rumor lisan `MSG-001`; tidak ada kustodian fisik.
- `CU-011`: titik awal rantai terbatas pada lokasi temuan B47; Jatmika hanya memiliki observational access kecuali prosa kelak secara eksplisit memperlihatkan pengangkatan/pemindahan.
- Tidak ada custody baru yang disahkan untuk keris, tiga bagian Serat, peta terbelah, salinan palsu, fragmen sumur, bundel arsip, atau halaman terakhir.

**Blocker P0 tetap:** B19 pencurian dan salinan palsu; identitas unit serta rantai tiga bagian Serat dan fragmen; B57 halaman terakhir; B59 penyerahan salinan terbatas. `B41` dan `B44` juga memerlukan custody bukti/salinan sesuai keputusan peristiwa.

### 3.6 POV Knowledge Ledger — PASS WITH OPEN LIMITATIONS

| Titik | Pengetahuan Jatmika yang diizinkan | Larangan regresi |
|---|---|---|
| B01 | Menerima surat dan hearsay kabar kematian melalui dua kanal terpisah. | Tidak tahu Ayah mengatur rumor; Nyai bukan saksi. |
| B04/B42 | Membaca/memeriksa surat yang sama. | Tidak mengubah surat menjadi dua objek atau menyimpulkan Ayah masih hidup. |
| B47 | Mengobservasi EV-05 dan mengingat kemiripan simpul. | Tidak mengetahui pembuat, waktu, custodian, atau mengambil objek otomatis. |
| B48 | Inferensi kuat bahwa Ayah mungkin hidup. | Tidak mengetahui lokasi Ayah atau mengautentikasi EV-05. |
| B51 | Mengungkap identitas saksi tersamar. | Belum mengetahui jalur menuju Ayah sebelum relay B52. |
| B52 | Mengetahui Ki menyampaikan lokasi PT-008 dan seseorang akan menunggu (`H`). | Tidak mengetahui orang yang menunggu adalah Ayah. |
| B53 | Mengonfirmasi Ayah hidup melalui pertemuan/pengenalan langsung (`K`). | Tidak otomatis mengetahui seluruh motif/ancaman. |
| B54 | Mendengar penjelasan Ayah (`MSG-014`). | Tidak memperlakukan motif sebagai bukti independen atau pembenaran otomatis. |

**Batas:** B08 dan bab-bab lain yang memerlukan akses dokumen/saksi tetap membutuhkan pemetaan sumber pengetahuan individual.

### 3.7 Mystery Ledger — PASS WITH OPEN LIMITATIONS

- M-01 tetap bergerak dari dua kanal informasi B01 menuju inferensi B48, relay lokasi B52, konfirmasi langsung B53, dan kesaksian motif B54.
- `CL-41` tetap hipotesis pada B48; EV-05 bukan autentikasi pembuat atau bukti langsung Ayah hidup.
- `CL-36` dan `CL-46` tetap dibayar bertahap; konfirmasi hidup hanya pada pertemuan B53.
- Pengakuan Ki (`CL-37`/`CL-45`) tetap parsial; Ki bukan dalang tunggal dan motif perlindungan tidak menghapus dampak.
- False resolution B36 tetap teori sementara; B41 tidak boleh menjadi payoff pelaku sebelum korban, waktu, sebab, bukti dan pelaku ditetapkan.
- Identitas saksi B51 tidak otomatis berarti semua nama boleh dipublikasikan pada B58–B59.

**Batas:** identitas rinci saksi, hubungan tiap clue dengan Evidence ID, detail pengungkapan B57, dan payoff B59 tetap membutuhkan keputusan di ledger terkait.

### 3.8 Route Ledger — PASS WITH OPEN LIMITATIONS

- `RT-007` tetap satu-satunya perjalanan yang saat ini diuji dengan endpoint dan jangkar waktu: kawasan Banjarmangu → PT-008, 21 Mei 1833, berangkat 07.00, tiba 09.30–10.00; 4–6 km, 2–3 jam, berjalan kaki adalah asumsi rekonstruksi fiktif (`R`), bukan validasi geografis/historis.
- `PT-008` tetap titik cerita fiktif tanpa koordinat atau padanan situs nyata.
- `MSG-002` tidak diberi rute kurir; `MSG-001` tidak diberi rute fisik; `MSG-016` adalah relay lisan, bukan perjalanan kurir.
- B02, B10, B21 dan B44 tidak memperoleh titik, moda, jarak, durasi, penyeberangan, atau ETA baru.

**Batas:** B02/B21/B44 tetap route-dependent dan belum dapat disertifikasi. `RT-001` masih koridor umum OPEN; RT-007 hanya lolos konsistensi naratif internal.

## 4. Temuan integrasi per prioritas

### P0 — blocker yang tetap terbuka

1. **B11:** korban, peristiwa serangan, waktu, pelaku, saksi, akses, bukti dan alibi belum ditetapkan. Tetap HELD.
2. **B19:** custody sebelum/saat/setelah pencurian, identitas dokumen asli dan salinan palsu belum lengkap.
3. **B23:** jalur kebocoran informasi Bagus, waktu, penerima dan pengetahuan pihak lawan belum lengkap.
4. **B41:** korban, sebab, waktu, pelaku, motif, saksi, bukti dan custody belum diputuskan. Tetap HELD.
5. **B44:** rute pengejaran, simultanitas, kondisi fisik dan custody salinan belum dapat diuji. Tetap HELD.
6. **B57:** provenance/custody halaman terakhir serta cara penyamaran perlu ditanam dan diuji.
7. **B59:** penerima, isi, waktu, cara penyerahan dan saksi untuk salinan terbatas belum ditetapkan.

### P1 — blocker pemetaan/kelengkapan kartu

- B02: rute, moda, durasi, titik singgah, musim/cuaca.
- B03: akses rumah, benda yang disentuh/dipindah, waktu pemeriksaan.
- B05: provenance, pemilik, akses keris.
- B07: janji saksi dan Message ID.
- B08: batas pengetahuan Ki dan bahan yang benar-benar dilihat.
- B09–B10: versi daftar, autentikasi, dasar peta/lokasi dan rute pemeriksaan.
- B12: identitas/provenance bagian peta.
- B13–B18: sumber informasi, jalur pesan dan akses tokoh.
- B20–B22: provenance wadah/fragmen, rute dan reliabilitas kesaksian.
- B25–B30: provenance arsip/surat 1830/bundel dan batas tafsir nama.
- B32–B35: kesaksian keluarga, akses dan custody manuskrip.
- B38–B40: akses Hendrik, denah, saksi dan tiga versi catatan.
- B45–B46: autentikasi bagian manuskrip dan jalur pengakuan Bagus.

## 5. Konflik yang tidak ditemukan dan batas audit

Tidak ditemukan konflik baru yang disebabkan oleh integrasi pada delapan register yang diuji. Pernyataan ini **bukan** berarti seluruh metadata adegan telah lengkap. Beberapa kartu dalam EXPANSION-002 masih berupa desain individual tingkat kerja (tiga beat ringkas), sehingga lulusnya uji non-kontradiksi tidak sama dengan lulus template penuh atau sertifikasi.

Audit ini tidak:
- mengubah keputusan kanonis atau status autentikasi;
- menambah MSG/EV/CU/RT/CL/PK ID;
- mengesahkan fakta sejarah baru;
- mengisi tanggal kalender atau rute bab yang masih OPEN;
- mensertifikasi adegan atau naskah prosa final.

## 6. Keputusan akhir

**`SCENE-CARD-INTEGRATION-002`: APPLIED.**  
**Regression:** `PASS WITH OPEN LIMITATIONS`.  
**Sertifikasi:** `0/60 CERTIFIED`; seluruh bab tetap `PROVISIONAL`, dengan B11, B41, dan B44 `HELD` untuk drafting final sampai blocker P0 ditutup.

**Tindakan lanjutan yang disarankan:** tutup blocker P0 secara berurutan melalui patch pada ledger pemilik (bukan dengan menambal Scene Card saja), lalu jalankan regression audit khusus untuk setiap patch sebelum mengajukan sertifikasi per adegan.

**Akhir dokumen — REGRESSION-AUDIT SCENE-CARD-INTEGRATION-002**
