# EV15 / S03 / CL28 / B51 — Paket Resolusi dan Triangulasi
**Tanggal:** 2 Januari 2027  
**Status:** `EV-15 RECONCILED / LITERAL WORKSHEET COMPLETED AS INVENTORY-ONLY / CL-28 NOT INDEPENDENT / B51 SPECIFIC IDENTITY BLOCKED`  
**Klasifikasi:** keputusan kontinuitas dan desain kreatif internal dunia fiksi (`FIC-R`); bukan klaim sejarah.  
**Acuan induk:** `000_panduan_utama.md`

## 0. Ringkasan eksekutif

Empat langkah diperiksa dalam urutan dependensi. Hasilnya tidak menghasilkan identitas tertentu karena sumber literal yang diperlukan memang belum tersedia.

| Langkah | Putusan | Dampak |
|---|---|---|
| `EV15-REFERENCE-RECONCILIATION-001` | `COMPLETED — EV-15 UNREGISTERED LEGACY REFERENCE / DO NOT USE` | Tidak ada penggantian EV-15 dengan ID lain; CL-23 bergantung pada S-02/S-03 yang EV-ID-nya masih pending. |
| `S03-LITERAL-KEY-WORKSHEET-001` | `COMPLETED — INVENTORY ONLY / NO LITERAL PAIR AVAILABLE` | Lembar kerja mencatat hanya data yang sungguh tersedia; tidak mengisi alias, nama pembanding, atau grafem yang hilang. |
| `CL28-PROVENANCE-RESOLUTION-001` | `DECIDED — NOT INDEPENDENT ON CURRENT CANON` | CL-28 tetap clue perlindungan keluarga, bukan corroboration identitas. |
| `B51-IDENTITY-TRIANGULATION-001` | `COMPLETED — NO SPECIFIC IDENTITY QUALIFIES` | CL-44 tetap terbuka; B51 tidak boleh menyebut nama tertentu sebagai hasil pembuktian. |

**Putusan utama:** mekanisme kunci S-03 telah dikunci sebagai concordance tiga kolom oleh `S03-KEY-CONTENT-DECISION-001`, tetapi mekanisme bukan data. Karena enam alias S-02 dan nama pembanding S-01 tidak tersedia secara literal dalam dokumen yang diperiksa, worksheet tidak dapat menghasilkan pasangan. Tidak ada jalur independen CL-28 yang dapat dibuktikan. Maka tidak ada konvergensi tiga jalur.

---

## 1. EV15-REFERENCE-RECONCILIATION-001 — verifikasi status dan asal rujukan

### 1.1 Hasil verifikasi

Langkah ini **sudah pernah diselesaikan dan tercatat** dalam `000_ev15_reference_reconciliation_001.md`; pekerjaan sekarang merupakan verifikasi dan penerapan hasil, bukan membuat rekonsiliasi kedua yang bertentangan.

- `EV-15` hanya ditemukan sebagai rujukan legacy pada CL-23.
- Tidak ada entri EV-15 yang sah di Evidence Register maupun definisi unit, klasifikasi, autentikasi, status, atau provenance pada ledger terkait.
- EV-13 dan EV-14 juga tidak dapat dipakai sebagai pengganti; keduanya tidak memiliki entri aktif yang mengesahkan pemetaan.
- Unit yang relevan bagi CL-23 tetap `S-02/CU-006` dan `S-03/CU-007`, dengan Evidence ID fisik `PENDING`.
- `EV-09` adalah satu petikan/salinan kerja S-02 yang berisi enam entri alias dan satu koreksi margin; EV-09 hilang setelah B19. Ia bukan keseluruhan S-02 dan tidak memberi akses ke enam string alias dalam sumber yang tersedia.
- `CL-05` hanya konteks tematik; bukan pembanding identitas mandiri.

### 1.2 Disposisi final

`EV-15 = UNREGISTERED LEGACY REFERENCE / DO NOT USE`

EV-15 tidak dialokasikan ulang, tidak dinormalisasi ke EV-13/EV-14, dan tidak diberi entri baru. CL-23 dipertahankan sebagai clue dengan dependensi pembanding terbuka; rujukan EV-15 tidak boleh dipakai sebagai bukti atau citation.

### 1.3 Dampak

| Elemen | Status |
|---|---|
| CL-23 | `PLANTED / COMPARATOR OPEN` |
| S-02 / CU-006 | `EV-ID PENDING; LITERAL FORMS NOT AVAILABLE IN AUDITED MATERIAL` |
| S-03 / CU-007 | `EV-ID PENDING; KEY MECHANISM LOCKED, PROVENANCE OPEN` |
| EV-09 | `MISSING AFTER B19` |
| EV-13 / EV-14 | `UNRESOLVED; NOT SUBSTITUTES FOR EV-15` |

---

## 2. S03-LITERAL-KEY-WORKSHEET-001 — lembar penerapan kunci

### 2.1 Aturan kunci yang digunakan

Mengikuti `S03-KEY-CONTENT-DECISION-001`, kunci S-03 adalah concordance tiga kolom, bukan sandi substitusi:

1. bentuk alias pada S-02;
2. bentuk nama pembanding pada bagian/daftar lain Serat, terutama S-01 jika benar-benar tersedia;
3. tanda riwayat salin/perubahan yang menyatakan bentuk dipertahankan, diselaraskan, atau dipindahkan.

Urutan posisi S-02 menjadi jangkar. Pencocokan perlu menggabungkan posisi dan ciri ejaan berulang; satu kemiripan bunyi atau satu grafem tidak cukup. Hasil kunci paling jauh berstatus `KEY-INDICATED`, bukan `IDENTITY-CONFIRMED`.

### 2.2 Inventaris literal yang benar-benar tersedia

| Sumber | Data literal yang tersedia | Data yang tidak tersedia | Nilai kerja |
|---|---|---|---|
| S-01 / CU-005 | Hanya klasifikasi sebagai Bagian I — Catatan Tanah; fungsi umum mencakup daftar bidang, penanda batas, perbedaan catatan lapangan dan salinan, serta entri yang berubah. | Tidak ada teks entri nama, bentuk aksara, nomor baris, atau nama pembanding yang dapat dipasangkan. | Belum dapat mengisi kolom pembanding. |
| S-02 / CU-006 | Ditetapkan sebagai Bagian II — Daftar Kesaksian; terdapat enam posisi/entri alias dalam petikan kerja EV-09 dan satu koreksi margin. | Enam string alias, bentuk ejaan, bunyi koreksi, dan keseluruhan isi S-02 tidak tersedia. | Enam posisi dapat dijadikan slot worksheet, bukan pasangan nama. |
| EV-09 | Satu petikan/salinan kerja S-02; enam entri alias; satu koreksi margin; memiliki takik sudut kanan bawah. | Isi tekstual literal tidak tersedia di bahan audit; unit hilang setelah B19. | Tidak boleh direkonstruksi dari catatan Jatmika. |
| Catatan B17 Jatmika | Mencatat urutan enam entri dan keberadaan koreksi margin. | Bukan salinan lengkap; tidak mengautentikasi EV-09 atau S-02 secara mandiri. | Penghubung tekstual terbatas saja. |
| S-03 / CU-007 | Fungsi catatan perubahan/penyalinan dan mekanisme concordance tiga kolom telah diputuskan. | Belum ada transkripsi baris kunci, contoh pasangan, pembuat, waktu, pemegang, provenance, dan custody lengkap. | Aturan tersedia; data penerapan belum tersedia. |
| CL-23 | Fungsi variasi ejaan/aksara Jawa dan kemungkinan kesalahan salin. | Bentuk grafem dan varian aktual tidak tercatat; EV-15 tidak sah. | Tidak menghasilkan pembanding literal. |

### 2.3 Worksheet enam posisi

`[TIDAK TERSEDIA]` berarti sumber yang diaudit tidak memuat string literal tersebut. Penanda ini bukan teks yang terdapat dalam manuskrip fiktif.

| Posisi S-02 | Alias literal S-02 | Nama pembanding S-01 | Tanda perubahan S-03 | Hasil |
|---:|---|---|---|---|
| 1 | `[TIDAK TERSEDIA]` | `[TIDAK TERSEDIA]` | `[TIDAK TERSEDIA]` | `NOT TESTABLE` |
| 2 | `[TIDAK TERSEDIA]` | `[TIDAK TERSEDIA]` | `[TIDAK TERSEDIA]` | `NOT TESTABLE` |
| 3 | `[TIDAK TERSEDIA]` | `[TIDAK TERSEDIA]` | `[TIDAK TERSEDIA]` | `NOT TESTABLE` |
| 4 | `[TIDAK TERSEDIA]` | `[TIDAK TERSEDIA]` | `[TIDAK TERSEDIA]` | `NOT TESTABLE` |
| 5 | `[TIDAK TERSEDIA]` | `[TIDAK TERSEDIA]` | `[TIDAK TERSEDIA]` | `NOT TESTABLE` |
| 6 | `[TIDAK TERSEDIA]` | `[TIDAK TERSEDIA]` | `[TIDAK TERSEDIA]` | `NOT TESTABLE` |

### 2.4 Uji aturan

| Kriteria | Hasil | Alasan |
|---|---|---|
| Urutan enam posisi S-02 dapat dipertahankan sebagai struktur | `PASS — STRUCTURAL ONLY` | Jumlah dan posisi disebut; isi string tidak ada. |
| Pencocokan posisi + ciri ejaan berulang | `NOT TESTABLE` | Tidak ada dua kolom literal yang dapat dibandingkan. |
| Status perubahan salinan dari S-03 | `NOT TESTABLE` | Mekanisme telah ditetapkan, tetapi tanda/baris aktual tidak tersedia. |
| Konsistensi lintas lebih dari satu entri | `NOT TESTABLE` | Tidak ada pasangan literal. |
| Hasil `KEY-INDICATED` | `NOT PRODUCED` | Tidak ada data yang dapat dimasukkan ke aturan. |
| Hasil `IDENTITY-CONFIRMED` | `NOT PERMITTED` | Kunci tidak mengautentikasi identitas sipil. |

**Putusan worksheet:** `COMPLETED — INVENTORY ONLY; ZERO AUDITABLE LITERAL PAIRS`. Ini bukan kegagalan format worksheet; ini hasil audit atas ketersediaan data.

### 2.5 Batas penggunaan dalam adegan

B50 boleh memperkenalkan mekanisme concordance. B51-S01 boleh membaca struktur aturan. B51-S02 tidak boleh memeragakan pasangan alias–nama yang belum ditanam. B51-S03 harus menyatakan batas hasil: aturan pemetaan tersedia, tetapi data literal dan corroboration belum cukup untuk menyebut identitas tertentu.

---

## 3. CL28-PROVENANCE-RESOLUTION-001 — putusan independensi kesaksian keluarga Sekar

### 3.1 Proposisi yang benar-benar tertanam

CL-28/B32 hanya menetapkan bahwa keluarga Sekar pernah menyimpan satu kesaksian untuk melindungi seorang saksi. Materi yang diperiksa tidak menetapkan:
- siapa saksi awal;
- anggota keluarga mana yang menerima atau menyimpan;
- apakah sumber awal menyaksikan langsung atau mengulang hearsay;
- medium kesaksian (lisan, tulisan, salinan, atau bentuk lain);
- kapan dan di mana kesaksian diterima/disimpan;
- isi persis dan apakah isi itu menyebut alias, nama administratif, atau identitas asli;
- siapa yang mengakses atau meneruskan;
- apakah jalurnya terpisah dari S-02, S-03, EV-09, dan INF-05.

### 3.2 Uji independensi

| Syarat independensi | Status | Dampak |
|---|---|---|
| Sumber awal dapat diidentifikasi | `FAIL / UNKNOWN` | Tidak dapat menguji kedekatan sumber dengan peristiwa. |
| Dasar pengetahuan sumber (langsung/tidak langsung) diketahui | `FAIL / UNKNOWN` | Tidak dapat mengukur hearsay atau pengetahuan langsung. |
| Medium dan bentuk asli dapat dibedakan | `FAIL / UNKNOWN` | Tidak ada objek atau rekaman yang dapat diperiksa. |
| Waktu penerimaan dan penyimpanan diketahui | `FAIL / UNKNOWN` | Tidak dapat menyusun urutan transmisi. |
| Rantai transmisi sampai Sekar diketahui | `FAIL / UNKNOWN` | Tidak dapat menyingkirkan kontaminasi oleh sumber lain. |
| Akses keluarga dan Sekar dapat dibatasi | `FAIL / UNKNOWN` | POV dan kemungkinan perubahan isi tidak dapat diuji. |
| Isi dapat dibandingkan dengan klaim identitas | `FAIL / UNKNOWN` | Tidak ada proposisi spesifik yang dapat diuji silang. |
| Terpisah dari S-02/S-03/INF-05 | `NOT DEMONSTRATED` | Independensi tidak boleh diasumsikan. |

### 3.3 Keputusan

`CL-28 = FAMILY-PROTECTION TESTIMONY / PROVENANCE UNRESOLVED / NOT INDEPENDENT`

Keputusan ini berarti **independensi tidak terbukti pada kanon yang tersedia**, bukan bahwa keluarga Sekar pasti menyalin atau meminjam dari sumber lain. CL-28 tetap berfungsi sebagai clue moral: keluarga menyimpan kesaksian demi perlindungan, dan tindakan melindungi itu sendiri menimbulkan pertanyaan tentang hak, risiko, dan penghapusan nama.

CL-28 tidak dihitung sebagai corroboration identitas pada B51. Jangan menambahkan saksi, anggota keluarga, medium, kutipan, tanggal, atau jalur transmisi sebagai fakta lama. Jika penulis kelak ingin membuatnya independen, itu harus menjadi keputusan FIC-R baru dan ditanam secara eksplisit sebelum payoff, lengkap dengan sumber, dasar pengetahuan, medium, waktu, rantai transmisi, dan pemisahan dari sumber lain.

---

## 4. B51-IDENTITY-TRIANGULATION-001 — uji kelayakan identitas tertentu

### 4.1 Tiga jalur yang dirancang

| Jalur | Fungsi yang dirancang | Bukti aktual tersedia | Hasil |
|---|---|---|---|
| A — S-03 concordance | Menyelaraskan alias S-02, nama pembanding S-01, dan tanda perubahan salinan. | Mekanisme terkunci; data literal dan provenance S-03 belum tersedia. | `MECHANISM PASS / APPLICATION FAIL` |
| B — CL-23 + CL-26 | Menguji variasi grafem/ejaan dan proposisi nama samaran/identitas administratif. | CL-23 tidak memiliki grafem aktual; EV-15 tidak terdaftar. CL-26 tidak memberi alias atau identitas spesifik. | `FUNCTION PRESENT / COMPARATOR FAIL` |
| C — CL-28 | Memberi corroboration independen dari jalur keluarga Sekar. | Sumber, medium, isi, waktu, dan transmisi tidak diketahui. | `INDEPENDENCE NOT ESTABLISHED` |

INF-05 tetap terpisah: Mbah mengingat jeda pembacaan dan satu nama tertulis yang tidak terdengar dibacakan. Kesaksian itu tidak mengidentifikasi nama yang dimaksud dan tidak dapat mengisi pasangan alias–identitas. MSG-009 juga tetap jalur saksi B40 yang berbeda; tidak boleh digabung dengan INF-05.

### 4.2 Matriks keputusan

| Tes | Ambang minimum | Hasil |
|---|---|---|
| Ada alias literal yang dapat diperiksa | String alias dapat ditelusuri ke S-02 atau sumber yang sah | `FAIL` |
| Ada nama pembanding literal | Bentuk nama aktual pada S-01 atau sumber yang sah | `FAIL` |
| Kunci diterapkan konsisten | Lebih dari satu entri, posisi dan ciri ejaan berulang, tanpa kontradiksi | `NOT TESTABLE` |
| Varian aksara dapat diuji | Grafem dan urutan salin tersedia | `FAIL` |
| CL-28 independen | Provenance dan jalur transmisi terbukti terpisah | `FAIL / NOT ESTABLISHED` |
| Jalur tidak bergantung pada satu bukti rapuh | Konvergensi sumber dengan asal-usul yang dapat dibedakan | `FAIL` |
| Identitas administratif dibedakan dari nama asli | Hubungan keduanya memiliki dasar eksplisit | `FAIL` |

### 4.3 Putusan akhir

`B51-IDENTITY-TRIANGULATION-001 = COMPLETED — NO SPECIFIC IDENTITY QUALIFIES`

`CL-44 = IDENTITY PAYOFF DESIGNED / SPECIFIC IDENTITY OPEN`  
`SPECIFIC ALIAS–IDENTITY PAIR = NOT ESTABLISHED`  
`B51 FINAL IDENTITY REVEAL = BLOCKED`

Tidak ada identitas yang boleh diputuskan atau diumumkan sebagai hasil pembuktian. B51 tetap dapat menjadi payoff proses: pembacaan aturan, demonstrasi bahwa sistem pencatatan mengandung penyelarasan/perubahan, pengujian batas data, dan keputusan etis untuk tidak mempublikasikan nama.

---

## 5. Propagasi kanonis dan instruksi sinkronisasi

| Dokumen/ledger | Instruksi sinkronisasi |
|---|---|
| Mystery Ledger | CL-23 tetap `COMPARATOR OPEN`; CL-28 `NOT INDEPENDENT ON CURRENT CANON`; CL-44 `SPECIFIC IDENTITY OPEN`. |
| Evidence Register | Catat EV-15 sebagai `UNREGISTERED LEGACY REFERENCE / DO NOT USE`; S-01/S-02/S-03 tetap kelompok manuskrip fiktif tanpa EV-ID final sampai unit dan provenance ditetapkan. Jangan membuat EV baru. |
| Custody Ledger | CU-005/006/007 tetap ID custody terpisah; tidak mengarang pemilik, pembuat, waktu, atau perpindahan. CU-006 dan CU-007 tetap provenance/access open. |
| Scene Card Matrix | B50 hanya menanam mekanisme; B51-S01 membaca aturan, B51-S02 menguji hanya data yang benar-benar ada, B51-S03 menyatakan hasil terbatas. Tidak ada nama final. |
| POV Knowledge Ledger | Jatmika/Sekar hanya mengetahui apa yang mereka lihat/baca dan sumber yang benar-benar mereka terima. Sekar tidak otomatis mengetahui identitas saksi; INF-05 tidak memberi nama. |
| Message Ledger | Tidak ada perubahan pada INF-05/MSG-009; keduanya tetap jalur terpisah. Tidak ada MSG baru. |
| Master Plot | B51 payoff proses dan batas etis; bukan reveal identitas spesifik. |
| Project Document Control | Catat empat keputusan dan status blocked di bawah; tautkan dokumen ini sebagai paket resolusi. |

## 6. Regression audit

| Pemeriksaan | Hasil |
|---|---|
| EV-15 tidak digunakan sebagai bukti aktif | `PASS` |
| EV-15 tidak dipetakan ke EV-13/EV-14 atau ID lain | `PASS` |
| Tidak mengarang enam alias S-02 | `PASS` |
| Tidak mengarang nama pembanding S-01 | `PASS` |
| Tidak mengarang grafem CL-23 | `PASS` |
| Tidak mengarang isi koreksi margin EV-09 | `PASS` |
| Tidak memperlakukan catatan Jatmika sebagai autentikasi EV-09 | `PASS` |
| CL-28 tidak diangkat menjadi independen tanpa provenance | `PASS` |
| INF-05 tidak dipakai sebagai identifikasi alias | `PASS` |
| MSG-009 tidak digabung dengan INF-05 | `PASS` |
| Tidak membuat EV/EVV/MSG/CU/nama/saksi baru | `PASS` |
| Identitas spesifik B51 dinyatakan belum layak | `PASS` |
| B51 final identity reveal dibuka | `FAIL / CORRECTLY BLOCKED` |

## 7. Kesimpulan operasional

- `EV15-REFERENCE-RECONCILIATION-001 = VERIFIED COMPLETED`
- `EV-15 = UNREGISTERED LEGACY REFERENCE / DO NOT USE`
- `S03-LITERAL-KEY-WORKSHEET-001 = COMPLETED — INVENTORY ONLY / ZERO AUDITABLE PAIRS`
- `S-03 KEY MECHANISM = LOCKED — THREE-COLUMN CONCORDANCE`
- `CL28-PROVENANCE-RESOLUTION-001 = DECIDED — NOT INDEPENDENT ON CURRENT CANON`
- `B51-IDENTITY-TRIANGULATION-001 = COMPLETED — NO SPECIFIC IDENTITY QUALIFIES`
- `CL-44 = SPECIFIC IDENTITY OPEN`
- `B51 FINAL IDENTITY REVEAL = BLOCKED`
- `NO NEW EV / EVV / MSG / CU / NAME / WITNESS = PASS`

**Langkah berikutnya yang sah:** bila identitas spesifik tetap dibutuhkan, lakukan keputusan kreatif FIC-R terpisah untuk menanam teks literal S-01/S-02/S-03 dan provenance CL-28, lalu integrasikan ke B27/B32/B50 sebelum mengulang triangulasi. Sampai penanaman itu dilakukan, jangan mengisi worksheet dengan nama rekaan atau mengubah status B51.
