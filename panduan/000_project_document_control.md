# 000 — Project Document Control
## Master Control dan Integrasi Seluruh Dokumen Proyek
### *Misteri Banjarwatulembu: Rahasia yang Dikubur Sungai Serayu*

**Nama file kanonis:** `000_project_document_control.md`  
**Versi:** 1.2 — ekspansi Scene Card individual tahap 001  
**Tanggal penyusunan:** 1 Januari 2027  
**Status dokumen:** PROVISIONAL — inventaris Library diperbarui; sertifikasi lintas dokumen belum dilakukan  
**Acuan prinsip tertinggi:** `000_panduan_utama.md`  
**Acuan riset sejarah:** `000_riset_sejarah.md`  
**Cakupan:** seluruh dokumen aktif proyek, struktur 5 bagian/60 bab, proses integrasi, audit, dan pengendalian perubahan.

> **Pernyataan kendali:** dokumen ini mengatur bagaimana seluruh dokumen proyek ditemukan, diidentifikasi, dihubungkan, diperiksa, diperbarui, dan disertifikasi. Dokumen ini tidak mengambil alih kewenangan substantif Master Plot, Timeline, Character Matrix, Mystery Ledger, Evidence Register, Custody Ledger, Message Ledger, POV Knowledge Ledger, Route Ledger, Claim Register, atau Scene Card Matrix.

---

# BAGIAN I — MANDAT DAN KEDUDUKAN

## 1. Tujuan

`000_project_document_control.md` (selanjutnya **PDC**) menjadi pusat kendali administratif dan integrasi bagi dokumen proyek. Tujuannya:

1. memastikan hanya dokumen aktif yang sah dipakai sebagai acuan;
2. menetapkan satu pemilik data untuk setiap jenis informasi;
3. menjaga hubungan dan dependensi antardokumen;
4. mencegah duplikasi, konflik diam-diam, dan perubahan retroaktif;
5. mengatur proses patch, propagasi, regression audit, dan sertifikasi;
6. memperlihatkan gap, status, serta risiko integrasi tanpa mengarang penyelesaian;
7. menyediakan gambaran kesiapan proyek untuk melanjutkan drafting dan revisi.

PDC adalah **control plane** proyek. Ia mengendalikan proses, bukan menjadi tempat menyalin seluruh isi register.

## 2. Batas kewenangan

PDC tunduk pada `000_panduan_utama.md`. Ia tidak boleh:

- mengubah premis, tema, struktur lima bagian, atau batas sejarah secara sepihak;
- menetapkan tanggal, identitas, motif, pelaku, custody, rute, atau pengetahuan tokoh yang belum diputuskan oleh dokumen pemiliknya;
- menyelesaikan konflik historiografi melalui keputusan plot;
- mengubah status OPEN/PROVISIONAL menjadi LOCKED hanya karena suatu versi diperlukan untuk drafting;
- menggantikan detail operasional dalam dokumen khusus;
- menjadikan dokumen paling baru diubah otomatis sebagai sumber paling berwenang.

Jika PDC bertentangan dengan panduan induk, panduan induk berlaku. Jika PDC dan register bidang tertentu berbeda mengenai detail bidang itu, buat conflict record dan ikuti hierarki kanon, bukan mengubah register secara diam-diam.

## 3. Hierarki kewenangan

Urutan otoritas mengikuti Panduan Utama:

1. keputusan kanonis eksplisit yang disahkan dan memiliki jejak keputusan;
2. register/ledger kanonis relevan yang telah disahkan;
3. Scene Card yang telah disertifikasi;
4. naskah bab yang telah dikunci, sepanjang tidak bertentangan dengan tingkat lebih tinggi;
5. `000_panduan_utama.md` sebagai acuan prinsip tertinggi;
6. `000_riset_sejarah.md` sebagai pedoman dan catatan status riset;
7. catatan kerja, hipotesis, dan draf yang belum disahkan.

**Catatan:** panduan induk menetapkan prinsip tertinggi, sedangkan register khusus memegang detail operasional bidang masing-masing. Hierarki ini tidak memberi izin kepada PDC untuk mengubah isi register.

## 4. Batas sumber proyek

Sesuai Panduan Utama Bagian 43.1:

- sumber dokumen proyek yang aktif adalah file yang tersimpan langsung di folder `/banjar/` pada Library;
- file dalam subfolder arsip tidak aktif kecuali secara eksplisit dipindahkan/ditetapkan melalui keputusan pengelolaan dokumen;
- sumber eksternal, pengetahuan umum, dan hasil pencarian tidak otomatis menjadi kanon;
- riset eksternal yang diminta secara khusus harus dipisahkan dari kanon sampai diverifikasi dan dimasukkan melalui proses yang sah;
- jika data tidak ditemukan, catat `SOURCE GAP`;
- setiap konflik antardokumen aktif harus dicatat dan direkonsiliasi.

PDC sendiri harus disimpan langsung di `/banjar/` agar menjadi bagian dari sistem dokumen aktif.

---

# BAGIAN II — IDENTITAS, INVENTARIS, DAN PEMILIK DATA

## 5. Prinsip satu sumber kebenaran

Setiap jenis data mempunyai satu dokumen pemilik (*system of record*). Dokumen lain boleh mengutip ID, status, atau ringkasan yang diperlukan, tetapi tidak boleh memelihara versi paralel yang tidak disinkronkan.

| Domain data | Dokumen pemilik | Yang dikelola | Batas tanggung jawab |
|---|---|---|---|
| Prinsip, visi, batas genre/sejarah, standar produksi | `000_panduan_utama.md` | Prinsip tertinggi dan aturan proyek | Tidak memelihara detail operasional seluruh ledger. |
| Riset, historiografi, bibliografi, agenda verifikasi | `000_riset_sejarah.md` | Temuan dan status riset sejarah | Tidak otomatis menetapkan semua klaim sebagai kanon. |
| Klaim sejarah | `000_claim_register.md` | ID klaim, sumber, kepastian, konflik, dampak naratif | Tidak mengidentifikasi unit fisik bukti fiksi. |
| Struktur sebab-akibat | `000_master_plot.md` | Plot lima bagian, turning points, payoff dan konsekuensi | Tidak menggantikan kronologi rinci atau rantai bukti. |
| Kronologi cerita | `000_timeline.md` | Tanggal, waktu, urutan peristiwa Bab 1–60 | Tidak menetapkan sendiri custody atau makna clue. |
| Profil tokoh | `000_karakter.md` | Profil, latar, sifat, kemampuan, tujuan | Tidak menggantikan matriks perubahan/akses/pengetahuan. |
| Relasi dan status karakter | `000_karakter_matrix.md` | Relasi, tujuan, akses, kompetensi, leverage, perubahan | Tidak menjadi sumber tunggal tentang pengetahuan per waktu. |
| Pengetahuan tokoh | `000_pov_knowledge_ledger.md` | Apa yang diketahui, kapan, dari siapa, dan batasnya | Melihat/memegang tidak otomatis berarti memahami. |
| Misteri dan petunjuk | `000_mystery_ledger.md` | Mystery ID, clue, teori, red herring, payoff | Tidak menggantikan autentikasi objek atau custody. |
| Identitas dan autentikasi bukti | `000_evidance_register.md` | Evidence ID, unit bukti, provenance, kondisi, autentikasi, proposisi | Ejaan nama file dipertahankan sesuai kanon Library. |
| Penguasaan benda/dokumen | `000_custody_ledger.md` | Pemilik, kustodian, akses fisik, perpindahan, kondisi | Tidak menentukan kebenaran isi atau tafsir clue. |
| Pesan dan komunikasi | `000_message_ledger.md` | Pembuat, pengirim, pembawa, penerima, isi, waktu, jalur | Tidak menggantikan custody fisik surat sebagai objek. |
| Rute dan perjalanan | `000_route_ledger.md` | Titik, moda, jarak, durasi, medan, risiko, kelayakan | Rute rekonstruksi harus diberi label; bukan peta historis pasti. |
| Audit jam dan pergerakan | `000_audit_jam_per_jam_route_feasibility_bab_1-60.md` | Jadwal rinci, perpindahan tokoh, kelayakan waktu | Menguji rute/timeline; tidak menciptakan fakta baru tanpa patch. |
| Rancangan adegan | `000_scene_card_matrix.md` | Scene ID, POV, waktu, tujuan, bukti, pengetahuan, konsekuensi, status | Scene Card tersertifikasi menjadi dasar drafting adegan. |
| Integrasi seluruh dokumen | `000_project_document_control.md` | Inventaris, dependensi, patch, konflik, gate, sertifikasi | Tidak mengambil alih domain isi dokumen pemilik. |

### 5.1 Nama file yang dipertahankan

Nama `000_evidance_register.md` dipertahankan sesuai ejaan file kanonis yang tercatat di Library. Jangan menggantinya menjadi `evidence` atau membuat duplikat dengan ejaan berbeda tanpa keputusan rename formal dan pembaruan seluruh referensi.

## 6. Inventaris dokumen dan status awal

Status berikut adalah status kendali awal. Status `PROVISIONAL` tidak berarti isi dokumen buruk; artinya integrasi dan sertifikasi lintas dokumen belum dibuktikan selesai.

| ID | File | Keberadaan dalam inventaris proyek | Status kendali awal | Catatan |
|---|---|---|---|---|
| DOC-001 | `000_panduan_utama.md` | Ada sebagai unggahan Project; belum ditemukan di `/banjar/` pada snapshot Library 31-12-2026 | SOURCE GAP / perlu penempatan resmi | Dokumen induk secara substantif; belum memenuhi aturan lokasi sumber aktif Bagian 43.1 sampai tersedia langsung di `/banjar/`. |
| DOC-002 | `000_riset_sejarah.md` | Ada sebagai unggahan Project; belum ditemukan di `/banjar/` pada snapshot Library 31-12-2026 | SOURCE GAP / perlu penempatan resmi | Dokumen riset tersedia sebagai unggahan, tetapi belum menjadi file aktif menurut aturan lokasi `/banjar/`. |
| DOC-003 | `000_claim_register.md` | Ditemukan di Library `/banjar/` | PROVISIONAL | Pemilik klaim sejarah. |
| DOC-004 | `000_timeline.md` | Ditemukan di Library `/banjar/` | PROVISIONAL | Pemilik kronologi Bab 1–60. |
| DOC-005 | `000_master_plot.md` | Ditemukan di Library `/banjar/` | PROVISIONAL | Pemilik struktur plot lima bagian. |
| DOC-006 | `000_karakter.md` | Ditemukan di Library `/banjar/` | ACTIVE / belum diaudit isi | File teridentifikasi; status domain dan sinkronisasi belum disertifikasi. |
| DOC-007 | `000_karakter_matrix.md` | Ditemukan di Library `/banjar/` | ACTIVE / belum diaudit isi | Pemilik relasi/akses/perubahan karakter. |
| DOC-008 | `000_mystery_ledger.md` | Ditemukan di Library `/banjar/` | PROVISIONAL | Memiliki register patch dan gap misteri. |
| DOC-009 | `000_evidance_register.md` | Ditemukan di Library `/banjar/` | PROVISIONAL | Nama kanonis mengikuti ejaan aktual. |
| DOC-010 | `000_custody_ledger.md` | Ditemukan di Library `/banjar/` | PROVISIONAL-SYNC | Sejumlah gap P0/P1 dicatat di dalamnya. |
| DOC-011 | `000_message_ledger.md` | Ditemukan di Library `/banjar/` | PROVISIONAL | Sejumlah jalur pesan masih OPEN/P0. |
| DOC-012 | `000_pov_knowledge_ledger.md` | Ditemukan di Library `/banjar/` | ACTIVE / belum diaudit isi | Pemilik pengetahuan tokoh per waktu/sumber. |
| DOC-013 | `000_route_ledger.md` | Ditemukan di Library `/banjar/` | ACTIVE / belum diaudit isi | Pemilik rute dan kelayakan perjalanan. |
| DOC-014 | `000_audit_jam_per_jam_route_feasibility_bab_1-60.md` | Ditemukan di Library `/banjar/` | ACTIVE / belum diaudit isi | Audit waktu/pergerakan. |
| DOC-015 | `000_scene_card_matrix.md` | Ditemukan di Library `/banjar/` | ACTIVE / belum diaudit isi | Pemilik rancangan adegan dan kontinuitas per bab. |
| DOC-016 | `000_project_document_control.md` | Dokumen ini | PROVISIONAL | Control plane integrasi. |

**Aturan pembaruan inventaris:** status `VERIFY` hanya berarti keberadaan/versi aktif belum dipastikan pada pemeriksaan inventaris ini. Status tersebut bukan keputusan bahwa file tidak ada. Perbarui tabel setelah pemeriksaan folder `/banjar/` dan jangan membuat dokumen pengganti sebelum dipastikan tidak ada file kanonis.

## 7. Metadata minimum setiap dokumen aktif

Setiap dokumen aktif idealnya memiliki blok metadata di bagian awal:

- nama file kanonis;
- judul dan fungsi;
- versi dan tanggal pembaruan;
- status dokumen;
- acuan induk;
- dokumen yang menjadi dependensi;
- cakupan bab/periode;
- pemilik data dan batas kewenangan;
- ringkasan perubahan terakhir.

Metadata yang belum ada tidak boleh diisi dengan asumsi. Catat `NOT RECORDED` sampai diverifikasi.

---

# BAGIAN III — ARSITEKTUR INTEGRASI DAN ALIRAN DATA

## 8. Peta dependensi utama

```mermaid
flowchart TD
    A[000_panduan_utama.md] --> B[Project Document Control]
    R[000_riset_sejarah.md] --> C[000_claim_register.md]
    C --> T[000_timeline.md]
    M[000_master_plot.md] <--> T
    K[000_karakter.md] --> KM[000_karakter_matrix.md]
    KM <--> P[000_pov_knowledge_ledger.md]
    M --> MY[000_mystery_ledger.md]
    C --> MY
    MY <--> E[000_evidance_register.md]
    E <--> CU[000_custody_ledger.md]
    E <--> MSG[000_message_ledger.md]
    MSG <--> P
    CU <--> P
    T <--> RT[000_route_ledger.md]
    RT <--> AU[Audit jam per jam]
    M --> SC[000_scene_card_matrix.md]
    T --> SC
    KM --> SC
    P --> SC
    MY --> SC
    E --> SC
    CU --> SC
    MSG --> SC
    RT --> SC
    SC --> D[Draft bab]
    D --> Q[Audit lintas bab / regression]
    Q --> B
```

Diagram menunjukkan hubungan kerja, bukan urutan otoritas yang menggantikan Bagian 3. PDC memantau hubungan dan statusnya; data tetap disimpan pada dokumen pemilik.

## 9. Crosswalk sinkronisasi wajib

| Perubahan sumber | Dokumen yang wajib diperiksa | Pertanyaan sinkronisasi |
|---|---|---|
| Plot, turning point, payoff, atau urutan pengungkapan | Timeline, Mystery, Character Matrix, POV, Evidence, Custody, Message, Route, Scene Card | Apakah sebab-akibat, waktu, clue, akses, pengetahuan, dan bukti masih mungkin? |
| Tanggal/jam/peristiwa | Master Plot, Route, Audit jam, POV, Message, Custody, Scene Card | Apakah urutan peristiwa dan waktu diketahui konsisten? |
| Identitas/tujuan/relasi/kemampuan tokoh | Character profile, Character Matrix, POV, Mystery, Scene Card | Apakah tindakan dan akses sesuai kemampuan, motif, dan pengetahuan? |
| Clue, teori, red herring, payoff | Master Plot, Timeline, Evidence, POV, Scene Card | Apakah clue telah ditanam, sumbernya ada, dan payoff adil? |
| Identitas/kondisi/autentikasi bukti | Custody, Message, Mystery, POV, Timeline, Scene Card | Apakah unit fisik, provenance, status, isi, dan pengetahuan terpisah jelas? |
| Pemegang/lokasi/akses benda | Evidence, POV, Timeline, Scene Card | Apakah setiap akses/perpindahan punya waktu, cara, dan pelaku? |
| Pesan/surat/kabar | Evidence (bila objek fisik), Custody, POV, Timeline, Route, Scene Card | Apakah pembuat, pengirim, pembawa, penerima, waktu, isi, dan jalur lengkap? |
| Rute/moda/durasi | Timeline, Audit jam, POV, Message, Custody, Scene Card | Apakah perjalanan fisik dan pengiriman informasi layak? |
| Klaim sejarah/sumber | Riset Sejarah, Claim Register, Timeline, Master Plot, Scene Card | Apakah status kepastian dan batas klaim ikut terbawa? |
| Perubahan Scene Card | Semua register yang disentuh adegan dan naskah bab | Apakah Scene Card merefleksikan keputusan kanonis terkini? |

## 10. Aturan ID lintas dokumen

1. ID harus unik dalam domainnya dan tidak digunakan ulang setelah dinonaktifkan.
2. Evidence ID, Custody ID, Message ID, Clue ID, Claim ID, Scene ID, Timeline ID, dan Patch ID memiliki fungsi berbeda; jangan saling menggantikan.
3. Satu objek dapat memiliki Evidence ID dan satu atau lebih catatan custody; surat fisik dapat sekaligus memiliki Message ID.
4. Satu clue dapat ditopang beberapa bukti, tetapi relasinya harus ditulis eksplisit.
5. Satu peristiwa dapat muncul di beberapa dokumen; gunakan ID rujukan yang sama, bukan menulis ulang versi yang berbeda.
6. Jika objek, clue, pesan, atau klaim dipecah/digabung, buat patch yang mempertahankan riwayat ID lama.
7. Jangan menghapus jejak item yang ditolak; ubah status menjadi `REJECTED/DEACTIVATED` dan catat alasan.

## 11. Aturan status dan sertifikasi

Gunakan status Panduan Utama:

- `LOCKED / KANON` — keputusan disahkan; perubahan memerlukan patch formal;
- `CERTIFIED` — lolos audit yang ditetapkan;
- `PROVISIONAL` — keputusan kerja sementara;
- `OPEN` — belum diputuskan;
- `HELD` — pekerjaan ditahan karena masalah substantif/dependensi;
- `REJECTED / DEACTIVATED` — tidak berlaku.

Status dokumen tidak sama dengan status setiap entri. Dokumen dapat `PROVISIONAL` sementara sebagian entri di dalamnya `LOCKED`, `OPEN`, atau `HELD`. Jangan meratakan status tersebut.

### 11.1 Sertifikasi terpisah

- **Document integrity:** nama, versi, sumber, metadata, dan struktur konsisten.
- **Domain certification:** isi lolos audit bidang pemilik.
- **Cross-document certification:** semua dependensi yang relevan telah disinkronkan.
- **Scene certification:** adegan memenuhi gate drafting.
- **Chapter certification:** naskah bab lolos audit prosa, sejarah, misteri, dan kontinuitas.
- **Part certification:** rentang bagian lolos audit lintas bab.

Tidak ada sertifikasi otomatis dari keberadaan file atau dari selesainya penulisan dokumen.

---

# BAGIAN IV — PENGENDALIAN PERUBAHAN DAN KONFLIK

## 12. Definisi perubahan

Perubahan diklasifikasikan menjadi:

- **Editorial:** ejaan, format, tata letak, atau perbaikan redaksi tanpa mengubah makna kanonis.
- **Substantif lokal:** mengubah entri dalam satu domain tanpa mengubah fakta/kejadian lintas domain.
- **Lintas-domain:** memengaruhi dua atau lebih register.
- **Kanonis:** mengubah keputusan, identitas, urutan, fakta cerita, payoff, atau struktur yang telah disahkan.
- **Historis:** mengubah status klaim sejarah, sumber, atau interpretasi.
- **Struktural:** mengubah jumlah/urutan bab, bagian, POV, atau arsitektur plot.

Perubahan lintas-domain, kanonis, historis, dan struktural wajib memiliki patch formal.

## 13. Format Change Request

Setiap usulan perubahan harus memuat:

| Elemen | Isi wajib |
|---|---|
| Change ID | ID unik, misalnya `CR-001`. |
| Pemohon/tanggal | Siapa mengusulkan dan kapan. |
| Masalah | Konflik, gap, atau kebutuhan yang ditemukan. |
| Sumber | File, bagian, ID, atau bukti pendukung. |
| Kondisi sekarang | Keputusan/status yang berlaku sebelum perubahan. |
| Usulan | Perubahan yang diminta, tanpa menganggapnya sudah disahkan. |
| Alasan | Alasan logis, historis, kontinuitas, atau dramatik. |
| Dampak | Dokumen, ID, bab, adegan, tokoh, bukti, dan rute terdampak. |
| Risiko | Kontradiksi atau efek samping yang mungkin timbul. |
| Keputusan | APPROVE / REJECT / DEFER / NEEDS EVIDENCE. |
| Otorisasi | Keputusan eksplisit pemilik proyek. |

## 14. Format Canonical Patch

Setelah disetujui, patch harus memiliki:

1. Patch ID;
2. masalah yang ditemukan;
3. sumber atau bukti;
4. keputusan sebelum dan sesudah;
5. alasan keputusan;
6. daftar file, ID, bab, dan adegan terdampak;
7. perubahan wajib;
8. perubahan yang dilarang;
9. urutan propagasi;
10. hasil regression audit;
11. status sertifikasi.

Gunakan format ID khusus sesuai register bila telah ditetapkan. PDC menyimpan indeks patch dan status integrasinya, bukan menyalin seluruh isi patch bidang.

## 15. Prosedur konflik

Saat dua sumber berbeda:

1. bekukan perubahan pada item yang diperselisihkan;
2. catat kedua versi secara setara tanpa memilih diam-diam;
3. catat sumber, tanggal, status, dan asal masing-masing versi;
4. identifikasi dokumen pemilik untuk tiap klaim;
5. tentukan apakah konflik faktual, terminologis, kronologis, perspektif tokoh, atau perbedaan antara pengetahuan dan kebenaran objektif;
6. ukur dampak terhadap bab, clue, alibi, bukti, pesan, dan perjalanan;
7. ajukan opsi penyelesaian dan kebutuhan bukti;
8. sahkan keputusan atau pertahankan status OPEN/HELD;
9. propagasikan patch;
10. lakukan regression audit.

### 15.1 Conflict Record

| Field | Keterangan |
|---|---|
| Conflict ID | `CF-###`. |
| Objek konflik | Klaim, tanggal, nama, ID bukti, custody, rute, atau adegan. |
| Versi A | Isi, sumber, status, dokumen pemilik. |
| Versi B | Isi, sumber, status, dokumen pemilik. |
| Jenis konflik | Faktual / kronologis / nomenklatur / POV / custody / interpretasi / lainnya. |
| Dampak | Dokumen, bab, dan keputusan yang terpengaruh. |
| Bukti yang dibutuhkan | Sumber atau audit yang dapat menyelesaikan. |
| Keputusan | OPEN / ACCEPT A / ACCEPT B / RECONCILE / RETAIN AMBIGUITY. |
| Otorisasi dan tanggal | Jejak keputusan. |
| Patch terkait | ID patch setelah disahkan. |

## 16. Urutan propagasi patch

Ikuti urutan minimal Panduan Utama:

1. Master Plot dan/atau Timeline;
2. Character Matrix dan POV Knowledge Ledger;
3. Mystery Ledger dan clue/secret crosswalk;
4. Evidence Register dan Custody Ledger;
5. Message Ledger;
6. Route Ledger dan movement/time audit;
7. Scene Card Matrix;
8. naskah bab;
9. audit lintas bab dan sertifikasi.

Claim Register dan Riset Sejarah ikut diperbarui jika patch memengaruhi klaim atau sumber sejarah. Profil karakter ikut diperbarui jika fakta profil berubah. PDC memperbarui indeks dampak dan status patch setelah bukti propagasi tersedia.

## 17. Regression audit

Setiap patch harus diperiksa terhadap:

- bab sebelum dan sesudah lokasi perubahan;
- semua kemunculan ID terkait;
- urutan waktu dan durasi;
- rute, moda, dan kondisi medan;
- siapa mengetahui apa, kapan, dan dari siapa;
- akses, kepemilikan, custody, dan kondisi bukti;
- pesan, pembawa, penerima, dan isi;
- clue, red herring, teori, dan payoff;
- motif, kemampuan, serta batas tindakan tokoh;
- fakta sejarah dan label fiksi;
- konsekuensi dramatik dan moral.

Patch belum selesai jika hanya dokumen sumber yang berubah sementara dokumen dependennya belum diperiksa.

---

# BAGIAN V — GATE PRODUKSI DAN KELAYAKAN DRAFTING

## 18. Gate sebelum drafting

Bab/adegan dapat masuk drafting ketika kebutuhan substantif berikut telah terpenuhi atau diberi keputusan editorial eksplisit:

- fungsi adegan dalam plot jelas;
- tanggal, lokasi, dan urutan peristiwa cukup pasti untuk kebutuhan adegan;
- rute dan durasi masuk akal;
- POV dan batas pengetahuan ditentukan;
- bukti memiliki identitas dan asal yang cukup;
- akses/custody tidak memiliki lubang P0;
- pesan memiliki jalur yang masuk akal;
- clue dan payoff telah direncanakan;
- konflik lintasregister telah diselesaikan atau ditandai dengan keputusan yang aman;
- klaim sejarah memiliki sumber atau diberi batas/label rekonstruksi;
- Scene Card telah diperiksa.

**Wawancara bukan gate wajib.** Ketiadaan wawancara tidak boleh menjadi alasan tunggal untuk HOLD jika kebutuhan adegan dapat ditangani dengan sumber lain, pembatasan klaim, atau rekonstruksi fiksi yang jelas.

## 19. Kategori gap dan prioritas

| Prioritas | Definisi | Perlakuan |
|---|---|---|
| P0 | Mengancam kebenaran logika adegan: waktu mustahil, custody hilang, pengetahuan tanpa jalur, bukti tanpa asal, konflik kanon inti | Tidak boleh dilewati untuk drafting final adegan terkait. Selesaikan atau tahan adegan. |
| P1 | Penting bagi kekuatan bukti, motivasi, geografi, atau payoff, tetapi adegan tertentu mungkin dapat ditulis terbatas | Tetapkan owner/tindakan dan batas pemakaian; jangan menyajikan dugaan sebagai fakta. |
| P2 | Penyempurnaan detail, atmosfer, atau pengayaan yang tidak mengubah logika inti | Dapat ditangani pada riset/penyuntingan berikutnya. |
| P3 | Nice-to-have, tidak esensial bagi cerita | Tidak boleh menunda produksi. |

## 20. Kategori keputusan gap

- `RESOLVE` — perlu diselesaikan sebelum tahap terkait;
- `BOUND` — dapat digunakan dengan batas eksplisit;
- `FICTIONALIZE` — tetapkan sebagai rekaan, bukan klaim sejarah;
- `RETAIN AMBIGUITY` — pertahankan ketidakpastian sebagai unsur cerita bila aman;
- `DEFER` — tunda tanpa mengganggu tahap sekarang;
- `HOLD` — tahan adegan/keputusan karena masalah P0.

Gap tidak boleh disembunyikan sebagai ambiguitas artistik jika sebenarnya merusak logika bukti.

## 21. Checklist integrasi per bab

- [ ] Bab terhubung dengan Master Plot dan Timeline.
- [ ] Semua Scene ID tercatat dan statusnya jelas.
- [ ] POV dan knowledge state cocok dengan POV Knowledge Ledger.
- [ ] Profil, relasi, kompetensi, dan akses tokoh cocok dengan Character Matrix.
- [ ] Clue, teori, red herring, dan payoff cocok dengan Mystery Ledger.
- [ ] Evidence ID dan batas autentikasi cocok dengan Evidence Register.
- [ ] Custody, pemilik, kustodian, akses, dan kondisi objek cocok dengan Custody Ledger.
- [ ] Message ID, pembuat, pengirim, pembawa, penerima, dan waktu cocok dengan Message Ledger.
- [ ] Rute, moda, jarak, dan durasi cocok dengan Route Ledger serta audit jam.
- [ ] Klaim sejarah cocok dengan Claim Register dan Riset Sejarah.
- [ ] Semua konflik/patch yang berdampak telah dipropagasikan.
- [ ] Regression audit selesai untuk dependensi terkait.
- [ ] Status sertifikasi dinyatakan eksplisit.

## 22. Checklist integrasi per bagian

- [ ] Semua bab dalam bagian telah memiliki status produksi yang tercatat.
- [ ] Tujuan dramatik bagian tercapai.
- [ ] Perubahan karakter memiliki sebab dan konsekuensi.
- [ ] Misteri berkembang sesuai urutan clue/payoff.
- [ ] Timeline, route, message, evidence, custody, dan POV sinkron.
- [ ] Tidak ada konflik P0 lintas bab yang belum diputuskan.
- [ ] Patch bagian telah melewati regression audit.
- [ ] Akhir bagian mengubah taruhan/pertanyaan cerita.

---

# BAGIAN VI — DASHBOARD RISIKO DAN GAP INTEGRASI AWAL

## 23. Risiko integrasi yang telah terlihat

Tabel ini merangkum gap yang muncul pada dokumen proyek yang sudah diperiksa. Ini bukan daftar final seluruh gap; rincian dan ID resmi tetap berada di dokumen pemilik.

| Risk ID | Risiko/gap | Dokumen utama | Prioritas indikatif | Dampak | Tindakan kendali |
|---|---|---|---|---|---|
| PDC-R01 | Provenance peran surat ayah telah dikunci; metadata perjalanan dan autentikasi masih terbuka. | Message, Custody, Evidence, Timeline, POV, Route | P0 | Risiko detail adegan/rute atau autentikasi dianggap final tanpa dukungan. | Pertahankan Ayah → kurir titipan → Jatmika; tutup waktu, lokasi, moda, kondisi, dan autentikasi sebelum sertifikasi final. |
| PDC-R02 | Medium dan rantai peran kabar kematian telah diputuskan; metadata adegan masih terbuka. | Message, Evidence, POV, Timeline | P0 | Risiko rumor lisan diperlakukan sebagai dokumen atau bukti kematian. | Pertahankan Ayah → perantara → Nyai Sembadra → Jatmika; EV-02 representasi klaim; CU-002 N/A; Nyai bukan saksi. |
| PDC-R03 | Tiga bagian Serat belum memiliki riwayat custody terpisah yang lengkap. | Evidence, Custody, Mystery, Timeline, POV | P0 | Objek dapat muncul/bertemu tanpa jalur yang dapat diaudit. | Lacak setiap unit fisik secara terpisah. |
| PDC-R04 | Hubungan peta terbelah, fragmen, dan salinan belum final. | Evidence, Custody, Mystery | P0 | Risiko objek tertukar atau dianggap satu unit tanpa dasar. | Tetapkan unit fisik, parent/child, dan versi. |
| PDC-R05 | Akses tokoh pada bagian manuskrip belum lengkap. | Custody, POV, Character Matrix, Scene Card | P0 | Pengetahuan dini atau akses mustahil. | Pisahkan akses, melihat, membaca, menyalin, memahami. |
| PDC-R06 | Kematian kedua masih HELD/P0 pada dokumen pesan/misteri terkait. | Master Plot, Mystery, Evidence, Message, POV, Timeline | P0 | Tuduhan dan alibi tidak dapat diuji. | Jangan isi pelaku/motif secara asumtif; selesaikan jalur peristiwa dan informasi. |
| PDC-R07 | Identitas saksi samaran masih provisional. | Mystery, Evidence, POV, Character Matrix | P0/P1 | Twist identitas berisiko tidak adil atau bocor terlalu dini. | Tetapkan kunci identitas dan clue-to-payoff lintas bab. |
| PDC-R08 | Detail transaksi kebocoran rute belum lengkap. | Message, POV, Character Matrix, Route | P0 | Informasi rute dapat berpindah tanpa mekanisme. | Tetapkan sumber informasi, penerima, waktu, dan cara kebocoran. |
| PDC-R09 | Detail rute dan durasi utama harus diuji terhadap audit jam. | Route, Timeline, Audit jam, Scene Card | P0/P1 | Alibi/pergerakan dapat tidak mungkin. | Selesaikan rute kritis sebelum Scene Card final. |
| PDC-R10 | Resolusi 1831, besluit 1830, status Banjar, pejabat, dan pemindahan pusat masih memiliki SOURCE GAP/konflik historiografi. | Riset Sejarah, Claim Register, Timeline | P1 untuk adegan yang bergantung langsung; P2 untuk konteks | Risiko mengubah dugaan menjadi fakta sejarah. | Pertahankan status klaim; gunakan batas naratif dan jangan jadikan plot sebagai penyelesai historiografi. |
| PDC-R11 | Dua dokumen acuan (`000_panduan_utama.md` dan `000_riset_sejarah.md`) belum ditemukan di Library `/banjar/` meskipun tersedia sebagai unggahan Project. | Inventaris Library | P0 administratif / P1 integrasi | Sumber induk dan riset belum berada pada lokasi sumber aktif yang diwajibkan Panduan Utama Bagian 43.1. | Tempatkan kedua file ke `/banjar/` melalui pengelolaan Library yang sah; jangan mengubah isi atau membuat salinan bernama lain. |
| PDC-R12 | Status sertifikasi lintas dokumen belum terbukti menyeluruh. | Semua dokumen | P1 | Dokumen yang tampak lengkap bisa memiliki dependensi belum sinkron. | Jalankan audit terarah berdasarkan ID dan bab. |

## 24. Risiko sejarah yang tidak boleh ditutup oleh integrasi fiksi

PDC mempertahankan sebagai pertanyaan terbuka, mengikuti Riset Sejarah dan Claim Register:

- bunyi lengkap Resolutie 22 Agustus 1831 No. 1;
- tanggal dan dasar pembentukan formal Karesidenan Banyumas 1830, termasuk varian 18 September/18 Desember dan tanggal operasional/pelantikan yang berbeda;
- status administratif Banjar setelah Perang Jawa;
- identitas serta urutan pejabat lokal masa transisi;
- apakah pengangkatan pejabat dan jumlah regentschappen/afdelingen merupakan hal yang sama atau berbeda;
- tanggal, alasan, dan tahap fisik perpindahan pusat pemerintahan;
- lokasi tepat pusat Banjarwatulembu dan batas wilayahnya;
- identitas “Banjur” pada inventaris distrik 1830;
- penerapan kebijakan ekonomi/tenaga kerja pada desa tertentu;
- kondisi sosial dan material lokal yang belum didukung sumber sezaman.

Novel dapat memakai ruang ketidakpastian secara kreatif, tetapi manuskrip fiktif atau plot twist tidak boleh diperlakukan sebagai bukti sejarah.

## 25. Indikator kesehatan proyek

Gunakan indikator berikut pada setiap tinjauan kendali:

| Indikator | Hijau | Kuning | Merah |
|---|---|---|---|
| Inventaris dokumen | Semua file aktif teridentifikasi dan versi jelas | Ada file/versi perlu konfirmasi | Ada duplikat/rujukan ke file nonaktif tanpa keputusan |
| Kepemilikan data | Setiap domain punya satu pemilik | Ada tumpang tindih kecil | Dua dokumen memberi jawaban kanonis berbeda tanpa conflict record |
| Integritas ID | ID unik dan crosswalk konsisten | Ada rujukan belum lengkap | ID bertabrakan/objek tertukar |
| P0 | Tidak ada P0 yang memblokir adegan target | P0 dibatasi ke adegan lain | P0 memengaruhi adegan target tanpa keputusan |
| Sinkronisasi | Semua dependensi patch diperiksa | Sebagian menunggu audit | Perubahan hanya dilakukan pada satu file |
| Sejarah | Klaim diberi sumber/status | Ada klaim provisional dengan batas jelas | Dugaan ditulis sebagai fakta |
| Sertifikasi | Gate dan regression audit tercatat | Audit parsial | Status certified diklaim tanpa pemeriksaan |

Jangan menetapkan warna agregat proyek tanpa data seluruh dokumen dan bab. Indikator ini merupakan alat penilaian, bukan skor otomatis.

---

# BAGIAN VII — RITME KENDALI DAN TATA KELOLA

## 26. Siklus kerja standar

1. **Intake:** catat permintaan, gap, atau temuan sebagai Change Request/Issue.
2. **Triage:** klasifikasikan domain, prioritas, status, dan pemilik data.
3. **Impact analysis:** telusuri semua ID, dokumen, bab, dan adegan terdampak.
4. **Decision:** sahkan, tolak, tunda, atau minta bukti tambahan.
5. **Patch:** ubah dokumen pemilik data terlebih dahulu.
6. **Propagation:** perbarui dependensi menurut urutan patch.
7. **Regression:** periksa semua efek samping dan kontinuitas.
8. **Certification:** catat hasil audit dan status final patch.
9. **Index update:** perbarui inventaris, log perubahan, dan dashboard PDC.

## 27. Rapat/tinjauan kendali

Tinjauan kendali dapat dilakukan setelah:

- satu patch lintas-domain disahkan;
- satu rentang bab selesai dirancang atau ditulis;
- satu bagian novel selesai;
- ditemukan konflik sejarah yang mengubah klaim yang dipakai adegan;
- perubahan pada bukti utama, identitas saksi, kematian, atau pengungkapan akhir;
- sebelum naskah masuk penyuntingan final.

Agenda minimum:

1. perubahan sejak tinjauan terakhir;
2. konflik baru dan statusnya;
3. P0/P1 yang masih terbuka;
4. dependensi yang belum disinkronkan;
5. hasil regression audit;
6. keputusan yang dibutuhkan;
7. sertifikasi dan langkah berikutnya.

## 28. Log perubahan PDC

| Versi | Tanggal | Perubahan | Status |
|---|---|---|---|
| 1.0 | 31 Desember 2026 | Pembuatan master control: mandat, hierarki, inventaris, pemilik data, dependensi, patch, konflik, gate produksi, dan risiko integrasi awal. | PROVISIONAL |
| 1.1 | 31 Desember 2026 | Memperbarui inventaris berdasarkan pemeriksaan langsung Library `/banjar/`: 14 file ditemukan; 12 dokumen operasional dan PDC teridentifikasi; dua file acuan induk masih berada sebagai unggahan Project dan belum ditemukan di folder Library. Mengganti status VERIFY yang sudah terkonfirmasi dan memperbarui risiko PDC-R11. | PROVISIONAL |
| 1.2 | 01 Januari 2027 | Mencatat SCENE-CARD-EXPANSION-001: 14 Scene Card individual untuk 11 bab target; memperbarui matriks adegan dan menambahkan regression audit. Semua kartu tetap PROVISIONAL; sertifikasi ditahan. | PROVISIONAL |

---

# BAGIAN VIII — KEPUTUSAN OPERASIONAL DAN LANGKAH BERIKUTNYA

## 29. Keputusan operasional yang berlaku sejak dokumen ini dibuat

1. PDC menjadi indeks kendali integrasi; bukan register isi cerita.
2. Panduan Utama tetap satu-satunya panduan induk.
3. Dokumen pemilik data pada Bagian 5 menjadi rujukan operasional sesuai domain masing-masing.
4. Nama `000_evidance_register.md` dipertahankan.
5. Status `VERIFY` dalam inventaris tidak boleh ditafsirkan sebagai file tidak ada.
6. Gap P0 yang sudah tercatat tetap terbuka sampai pemilik register menutupnya melalui patch dan audit.
7. SOURCE GAP sejarah tidak boleh ditutup dengan rekaan yang disajikan sebagai fakta.
8. Setiap perubahan lintas-domain wajib memiliki Change Request, patch, propagasi, dan regression audit.
9. Tidak ada dokumen atau bab yang dinyatakan `CERTIFIED` hanya karena file telah dibuat atau disimpan.
10. Wawancara sejarah lisan bukan prasyarat drafting.

## 30. Urutan kerja integrasi yang direkomendasikan

**Tahap 1 — Verifikasi inventaris**
- pastikan seluruh file pada Bagian 6 benar-benar ada di `/banjar/`;
- catat versi, tanggal, status, dan kemungkinan duplikat;
- jangan membuat ulang file yang sudah ada.

**Tahap 2 — Audit gap P0**
- prioritaskan provenance surat ayah dan kabar kematian;
- jalur custody tiga bagian Serat dan hubungan peta/fragmen/salinan;
- akses tokoh dan knowledge state;
- kematian kedua serta jalur kabarnya;
- kebocoran rute dan kelayakan perjalanan.

**Tahap 3 — Sinkronisasi kronologi dan pergerakan**
- cocokkan Timeline, Route Ledger, audit jam per jam, Message Ledger, Custody Ledger, dan POV Knowledge Ledger;
- jangan mengunci tanggal yang masih OPEN;
- gunakan rentang waktu bila presisi belum didukung.

**Tahap 4 — Sertifikasi Scene Card**
- pastikan semua adegan target mempunyai POV, tujuan, waktu, lokasi, bukti, custody, pesan, clue, konsekuensi, sumber, dan status;
- tahan hanya adegan yang benar-benar terhalang masalah substantif.

**Tahap 5 — Drafting bertahap**
- drafting berdasarkan Scene Card yang memenuhi gate;
- lakukan audit prosa dan kontinuitas setelah tiap bab;
- catat patch sebelum meneruskan konsekuensinya ke bab lain.

**Tahap 6 — Audit bagian dan naskah penuh**
- audit clue/payoff, sejarah, rute, alibi, custody, POV, dan perubahan karakter;
- tutup seluruh patch wajib;
- siapkan catatan penulis yang membedakan fakta dan fiksi.

## 31. Kriteria PDC dapat dinaikkan menjadi CERTIFIED

PDC baru dapat dinaikkan dari `PROVISIONAL` menjadi `CERTIFIED` jika:

- inventaris seluruh file aktif di `/banjar/` telah diverifikasi;
- setiap dokumen memiliki versi/status dan pemilik data yang jelas;
- crosswalk dependensi diperiksa terhadap dokumen aktual;
- tidak ada duplikasi atau konflik nama file yang belum diputuskan;
- seluruh P0 yang memengaruhi tahap produksi saat itu memiliki keputusan/penahanan yang eksplisit;
- patch yang dinyatakan selesai memiliki bukti propagasi dan regression audit;
- dashboard status mencerminkan kondisi aktual, bukan perkiraan.

PDC tidak perlu menunggu semua pertanyaan sejarah selesai untuk memperoleh sertifikasi administratif. Namun, adegan yang bergantung pada klaim sejarah terbuka harus tetap mematuhi batas penggunaan klaim tersebut.

---

# PENUTUP — ATURAN PENGENDALIAN UTAMA

1. **Satu domain, satu pemilik data.** Hindari register paralel.
2. **Tidak ada perubahan diam-diam.** Semua konflik dan patch memiliki jejak.
3. **Tidak ada propagasi setengah jalan.** Periksa seluruh dependensi.
4. **Tidak ada sertifikasi berdasarkan asumsi.** Status harus didukung audit.
5. **Tidak ada fakta sejarah tanpa status sumber.** SOURCE GAP tetap terlihat.
6. **Tidak ada bukti tanpa identitas dan jalur.** Evidence, custody, message, dan knowledge harus selaras.
7. **Tidak ada perjalanan tanpa uji waktu dan medan.** Rute dan audit jam harus konsisten.
8. **Tidak ada POV serba tahu.** Pengetahuan tokoh harus memiliki sumber dan waktu.
9. **Tidak ada plot twist yang mengubah sejarah.** Fiksi tidak menyelesaikan sengketa historiografi.
10. **PDC mengendalikan integrasi, bukan mengambil alih cerita.** Keputusan substantif tetap berada pada dokumen pemilik dan keputusan kanonis yang sah.

**Dokumen ini menjadi pusat kendali administratif dan integrasi seluruh dokumen proyek, dengan `000_panduan_utama.md` tetap sebagai satu-satunya panduan induk.**


---

# ADDENDUM KENDALI 1.1 — SNAPSHOT INVENTARIS LIBRARY

**Tanggal pemeriksaan:** 31 Desember 2026  
**Cakupan pemeriksaan:** daftar file langsung pada Library `/banjar/`, termasuk file PDC.  
**Metode:** pemeriksaan inventaris nama dan lokasi file; bukan audit isi menyeluruh.

## A. Hasil inventaris aktual

Pada pemeriksaan ini ditemukan **14 file** langsung di `/banjar/`. Empat belas file tersebut adalah:

1. `000_audit_jam_per_jam_route_feasibility_bab_1-60.md`
2. `000_claim_register.md`
3. `000_custody_ledger.md`
4. `000_evidance_register.md`
5. `000_karakter.md`
6. `000_karakter_matrix.md`
7. `000_master_plot.md`
8. `000_message_ledger.md`
9. `000_mystery_ledger.md`
10. `000_pov_knowledge_ledger.md`
11. `000_project_document_control.md`
12. `000_route_ledger.md`
13. `000_scene_card_matrix.md`
14. `000_timeline.md`

Semua file di atas teridentifikasi keberadaannya pada tingkat nama/lokasi. Pemeriksaan ini **tidak** menyatakan seluruh isi file telah dibaca, saling sinkron, atau tersertifikasi. Status operasional masing-masing tetap mengikuti dokumen pemilik dan audit berikutnya.

## B. Dua file acuan belum berada di folder aktif

`000_panduan_utama.md` dan `000_riset_sejarah.md` tersedia sebagai unggahan Project dalam percakapan ini, tetapi keduanya tidak muncul dalam daftar Library `/banjar/` pada snapshot pemeriksaan. Ini menghasilkan ketidaksesuaian terhadap ketentuan Panduan Utama Bagian 43.1 yang menetapkan file langsung di `/banjar/` sebagai satu-satunya sumber dokumen aktif.

Perlakuan sementara:

- `000_panduan_utama.md` tetap dikenali sebagai dokumen induk substantif dan sumber instruksi proyek, tetapi penempatan Library-nya harus dibereskan agar sesuai tata kelola lokasi sumber aktif.
- `000_riset_sejarah.md` tetap dikenali sebagai dokumen riset yang tersedia, tetapi belum boleh dicatat seolah telah berada di `/banjar/`.
- Jangan membuat versi baru, mengubah nama, atau menyalin isi secara manual. Tempatkan file asli ke `/banjar/` dengan operasi Library yang mempertahankan nama dan isi.
- Sampai penempatan itu dikonfirmasi, tandai keduanya sebagai `SOURCE LOCATION GAP`; jangan menyembunyikan ketidaksesuaian ini dengan menganggap unggahan Project identik dengan file Library aktif.

## C. Status kendali setelah snapshot

| Aspek | Hasil pemeriksaan | Status
|---|---|
| Jumlah file di `/banjar/` | 14 file teridentifikasi | TERVERIFIKASI pada tingkat inventaris |
| Dokumen operasional yang disebut Panduan Utama | Semua nama dokumen operasional selain dua file acuan ditemukan | TERIDENTIFIKASI; isi belum diaudit menyeluruh |
| Panduan induk di `/banjar/` | Tidak ditemukan pada snapshot | SOURCE LOCATION GAP |
| Riset sejarah di `/banjar/` | Tidak ditemukan pada snapshot | SOURCE LOCATION GAP |
| Duplikasi nama di daftar langsung `/banjar/` | Tidak tampak dari daftar yang diperiksa | Belum ada duplikasi teridentifikasi |
| Sertifikasi lintas dokumen | Belum dilakukan oleh snapshot inventaris | NOT CERTIFIED |

## D. Tindakan berikutnya yang diwajibkan

1. Tempatkan file asli `000_panduan_utama.md` dan `000_riset_sejarah.md` ke `/banjar/` tanpa mengubah nama atau isi.
2. Perbarui DOC-001 dan DOC-002 setelah keberadaan keduanya diverifikasi ulang di Library.
3. Audit metadata, versi, status, dan pemilik data seluruh 14 file yang telah ditemukan.
4. Audit silang isi register berdasarkan crosswalk Bagian 9; jangan menyimpulkan sinkron hanya dari keberadaan file.
5. Prioritaskan gap P0 yang memengaruhi adegan target, khususnya provenance/custody bukti, jalur pesan, pengetahuan tokoh, serta kelayakan waktu dan rute.
6. Setelah pemeriksaan isi, perbarui dashboard risiko dan log patch dengan bukti audit; jangan menaikkan status menjadi CERTIFIED tanpa hasil yang tercatat.

## E. Batas kesimpulan

Snapshot ini adalah verifikasi inventaris, bukan audit substantif semua dokumen. Ia tidak membuktikan bahwa semua ID konsisten, semua klaim sejarah benar, semua rute layak, semua bab siap ditulis, atau semua risiko P0 telah selesai. Status PDC tetap **PROVISIONAL**.


## 27. PROVENANCE-PATCH-002 — status kontrol dokumen

`PDC-R01` dan `PDC-R02` tidak lagi OPEN pada tingkat keputusan provenance. Keduanya berstatus provenance-decided dengan metadata rinci masih OPEN. Kanon aktif: `MSG-002`/`EV-01`/`CU-001` untuk surat fisik Ayah → kurir titipan → Jatmika; `MSG-001`/`EV-02` untuk kabar lisan Ayah → perantara → Nyai Sembadra → Jatmika; `CU-002` tidak berlaku. Rujukan lama dalam bagian dashboard historis disupersesi oleh status ini.


## Addendum FIC-PATCH-001 — status pengendalian Bab 47–54

- Patch kanonis `FIC-PATCH-001` telah dipropagasikan ke Evidence, Custody, Mystery, Route, Scene Card, Character, Character Matrix, POV Knowledge, Timeline, Master Plot, Message, dan Claim Register.
- Bukti baru `EV-05` dan custody `CU-011` diperlakukan sebagai rekonstruksi fiktif; bukan fakta sejarah.
- Rute `RT-007` dan titik `PT-008` untuk Bab 53 diberi label epistemik `R`; parameter 4–6 km dan 2–3 jam adalah asumsi dramaturgis, bukan hasil verifikasi historis.
- Regression audit enam bab disimpan sebagai `000_regression_audit_final_enam_bab_fic_patch_001.md`.
- **Keputusan sertifikasi:** B01, B04, B42, B48, B53, dan B54 tetap `PROVISIONAL`. Tidak ada status yang dinaikkan menjadi `CERTIFIED` karena masih ada gap metadata waktu, provenance EV-05, custody pra-penemuan, jalur informasi menuju PT-008, validasi rute, dan rincian ancaman.

### Log perubahan tambahan

| Patch | Dampak | Status |
|---|---|---|
| `FIC-PATCH-001` | Menetapkan EV-05/CU-011 sebagai crosswalk CL-41; ciri identifikasi ayah–Jatmika; PT-008/RT-007 sebagai rekonstruksi fiktif; sinkronisasi lintas-ledger dan regression audit enam bab. | APPLIED; Scene Card certification WITHHELD |

## FIC-PATCH-002 — supersesi kontrol waktu dan jalur informasi

Patch ini menjadi keputusan terbaru untuk jalur informasi Bab 48–53 dan metadata waktu Bab 1/4/42/47–54. Dokumen pemilik yang wajib dibaca bersama: Timeline, Message Ledger (`MSG-016`), POV Knowledge Ledger, Character Profile/Matrix, Route Ledger (`RT-007`), Custody Ledger, Mystery Ledger, Master Plot, dan Scene Card Matrix. Tanggal/jam diberi label rekonstruksi fiktif (`FIC-R`); tidak boleh dikutip sebagai kronologi sejarah Banjar. `MSG-016` adalah pesan lisan dan tidak memiliki custody fisik. `RT-007` tetap naratif-provisional, bukan fakta sejarah. Scene Card tidak otomatis `CERTIFIED` oleh patch ini.


## PROVENANCE-PATCH-003 — kontrol provenance EV-05 dan MSG-016

**Status:** APPLIED sebagai keputusan kanonis terbatas; tidak ada sertifikasi Scene Card.

- `EV-05`/`CU-011`: provenance dibatasi pada unit ikat serat yang ditemukan/diobservasi Jatmika di ruang penyimpanan fiktif pada B47. Pembuat, waktu pembuatan, kustodian, jalur masuk, dan akses pra-penemuan tetap `UNKNOWN / SOURCE GAP — BOUNDED`. Tidak ada atribusi kepada Ayah.
- `MSG-016`: sumber awal Ayah → Ki Wirasentika (12 Mei 1833, 16.00–17.00 FIC-R); relay Ki → Jatmika (B52, 20 Mei 1833, 16.00–17.00 FIC-R) setelah syarat B51 terpenuhi. Bentuk lisan; custody `NOT-APPLICABLE`; tidak ada EV/CU/CE baru.
- B48 tetap inferensi kuat (`T`); B52 tetap relay lokasi (`H` atas identitas yang menunggu); B53 tetap konfirmasi langsung pertama Jatmika bahwa Ayah hidup; B54 tetap kesaksian tentang motif.
- Dokumen pemilik yang diperbarui: Evidence Register, Custody Ledger, Message Ledger, POV Knowledge Ledger, Mystery Ledger, Timeline, Scene Card Matrix. Regression audit terpisah disimpan sebagai `000_regression_audit_provenance_patch_003.md`.
- Batas sertifikasi: seluruh Scene Card terdampak tetap `PROVISIONAL`; RT-007 tetap rekonstruksi fiktif; tidak ada klaim fakta sejarah.

| Patch | Dampak | Status |
|---|---|---|
| `PROVENANCE-PATCH-003` | Menetapkan provenance EV-05 sebagai bounded unknown; mengunci provenance oral MSG-016 dua tahap; menyinkronkan Evidence/Custody/Message/POV/Mystery/Timeline/Scene Card. | APPLIED — regression audit PASS WITH OPEN LIMITATIONS; certification WITHHELD |

## PROVENANCE-PATCH-004 — kontrol provenance MSG-001 dan MSG-002

**Status:** `APPLIED — ROLE-CHAIN DECIDED / UPSTREAM METADATA BOUNDED; CERTIFICATION WITHHELD`.

- `MSG-002`/`EV-01`/`CU-001`: satu surat; Ayah→kurir titipan tepercaya→Jatmika. Penerimaan Jatmika 2 Mei 1833, 08.30 (`FIC-R`). Identitas kurir dan metadata perjalanan upstream tetap bounded unknown; autentikasi tulisan tangan pending.
- `MSG-001`/`EV-02`/`CU-002`: kabar lisan; Ayah→perantara→Nyai→Jatmika. Nyai menyampaikan kepada Jatmika 2 Mei 1833, 10.15 (`FIC-R`); bukan saksi kematian. Identitas perantara dan metadata upstream tetap bounded unknown; custody fisik tidak berlaku.
- Kurir surat dan perantara rumor adalah dua peran terpisah. `MSG-011` tetap retired/merged ke `MSG-002`.
- Dokumen pemilik yang diperbarui: Message Ledger, Evidence Register, Custody Ledger, POV Knowledge Ledger, Timeline, Route Ledger, Mystery Ledger, Scene Card Matrix. Patch dan regression audit tersimpan terpisah.
- B01/B04/B42 tetap `PROVISIONAL`; tidak ada sertifikasi adegan atau klaim sejarah baru.

| Patch | Dampak | Status |
|---|---|---|
| `PROVENANCE-PATCH-004` | Mengunci rantai peran surat dan rumor, jangkar penerimaan B01, serta membatasi metadata upstream sebagai bounded unknown. | APPLIED — PASS WITH OPEN LIMITATIONS; certification WITHHELD |

## TEMPORAL-PATCH-001 — kontrol perubahan dan status

**Status patch:** `APPLIED — CANONICAL FICTIONAL TIME ANCHORS CONSOLIDATED / GLOBAL CALENDAR PARTIAL / NOT CERTIFIED`.

Dokumen pemilik yang dipropagasikan: Timeline, Message, POV Knowledge, Route, Master Plot, Scene Card Matrix, Evidence Register, Custody Ledger, Mystery Ledger, dan Audit Jam-per-Jam. Dokumen patch: `000_temporal_patch_001_finalisasi_metadata_waktu.md`; regression audit: `000_regression_audit_temporal_patch_001.md`.

Jangkar FIC-R yang disinkronkan meliputi B01, B04, B42, B47–B54, serta pertemuan Ayah–Ki 12 Mei sebagai sumber MSG-016. Semua tanggal/jam bersifat fiksi naratif. Kalender B01–B60 belum lengkap; metadata upstream MSG-001/002 dan gap P0 lain tetap terbuka. B01/B04/B42/B47/B48/B49/B50/B51/B52/B53/B54 tetap PROVISIONAL. Tidak ada sertifikasi Scene Card, rute historis, atau audit jam-per-jam global.

## ROUTE-PATCH-001 — kontrol perubahan dan status

**Status:** `APPLIED — RT-007 INTERNALLY CONSISTENT / GEOGRAPHICALLY UNVERIFIED / NOT CERTIFIED`.

Dokumen patch: `000_route_patch_001_uji_kelayakan_perjalanan.md`; regression audit: `000_regression_audit_route_patch_001.md`.

Hasil terbatas: hanya RT-007/B53 memiliki titik cerita dan jangkar waktu cukup untuk diuji. Keberangkatan 07.00 dan kedatangan 09.30–10.00 konsisten dengan rentang 2–3 jam; jarak 4–6 km dan moda berjalan kaki tetap asumsi fiktif. Pertemuan 10.00–11.00 mendahului B54 11.15. Tidak ada titik antara, koordinat, penyeberangan, atau rute upstream baru dibuat.

MSG-002 tetap `NO ROUTE CLAIM`; MSG-001 tetap rantai informasi lisan tanpa rute kurir; pertemuan Ayah–Ki dan relay MSG-016 tidak diberi rute fisik. RT-001 tetap koridor umum OPEN. RT-007 tetap PROVISIONAL dan tidak tervalidasi geografis/historis. Scene Card B53 dan audit jam-per-jam Bab 1–60 tetap NOT CERTIFIED.

| Patch | Dampak | Status |
|---|---|---|
| `ROUTE-PATCH-001` | Menguji konsistensi waktu RT-007 dan menjaga semua rute upstream/koridor yang belum didukung tetap OPEN/UNKNOWN. | APPLIED — PASS WITH OPEN LIMITATIONS; certification WITHHELD |


## SCENE-CERTIFICATION-AUDIT-001 — kontrol hasil dan status

**Status:** `COMPLETED — PASS WITH OPEN LIMITATIONS; CERTIFICATION WITHHELD`.

- Cakupan audit: 60/60 bab pada `000_scene_card_matrix.md` v11 dan cross-check terhadap Panduan Utama, Timeline v8, Route Ledger v6, POV Knowledge Ledger v6, Character Matrix v2, Evidence Register v7, Custody Ledger v7, Message Ledger v9, dan Mystery Ledger v7.
- Hasil sertifikasi: `0/60 CERTIFIED`; seluruh status bab tetap `PROVISIONAL`.
- Blocker universal: rancangan masih pada tingkat ringkasan bab, belum dipecah menjadi Scene Card individual `Bxx-Sxx` dengan seluruh field wajib.
- Temuan per bab dan prioritas P0/P1 dicatat dalam `000_scene_certification_audit_001.md`.
- Tidak ada perubahan kanon atau kenaikan status register. Batas UNKNOWN/SOURCE GAP dipertahankan. RT-007 tetap FIC-R/narrative-feasible only, bukan validasi geografis/historis.

| Audit | Cakupan | Hasil | Status sertifikasi |
|---|---:|---|---|
| `SCENE-CERTIFICATION-AUDIT-001` | 60 bab | `0/60 CERTIFIED`; blocker universal scene-level decomposition dan gap P0/P1 per bab | `WITHHELD` |


## SCENE-CARD-EXPANSION-001 — kontrol ekspansi Scene Card tahap 001

**Status:** `APPLIED — 14 INDIVIDUAL SCENE CARDS CREATED / ALL PROVISIONAL`.

- Cakupan: B01, B04, B42, B47–B54.
- Hasil: 14 kartu individual, yaitu B01-S01–S03; B04-S01; B42-S01; B47-S01; B48-S01; B49-S01; B50-S01; B51-S01; B52-S01; B53-S01–S02; B54-S01.
- Scene Card Matrix diperbarui dengan seluruh field standar dan batas `OPEN`/`SOURCE GAP`.
- Tidak ada perubahan pada tanggal/jam kanonis, Message ID, Evidence ID, Custody ID, rute, pengetahuan POV, atau status autentikasi.
- B01 memisahkan surat `MSG-002` (08.30) dan rumor `MSG-001` (10.15), lalu keputusan Jatmika setelah kedua kanal diterima. B04/B42 tetap mengakses satu surat yang sama.
- B47 hanya observasi EV-05; maker/time/pre-discovery custody tetap UNKNOWN. B48 tetap inferensi. B52 tetap relay lisan MSG-016 dan pengakuan Ki sebagai kesaksian. B53 memisahkan perjalanan RT-007 dan pertemuan; B54 tetap kesaksian MSG-014.
- B49–B52 belum dipecah lebih jauh karena sumber belum mendukung subadegan terpisah tanpa mengarang detail.
- Sertifikasi: `0/14 CERTIFIED`; semua kartu `PROVISIONAL`. Temuan P1 yang ditandai mencakup pemetaan clue/object B49, evidence/version/custody B50, dan proof chain identitas B51.

| Patch | Dampak | Status |
|---|---|---|
| `SCENE-CARD-EXPANSION-001` | Membuat 14 Scene Card individual untuk 11 bab terpilih; mempertahankan batas kanon dan unknown. | APPLIED — ALL PROVISIONAL; CERTIFICATION NOT GRANTED |


## REGRESSION-AUDIT — SCENE-CARD-EXPANSION-001

**Status:** `PASS WITH OPEN LIMITATIONS — 0/14 CERTIFIED`.

- Regression audit terpisah: `000_regression_audit_scene_card_expansion_001.md`.
- 14 kartu diperiksa untuk pemisahan pesan, identitas objek, batas custody, epistemik POV, kronologi, dan batas rute.
- Seluruh pemeriksaan regresi lulus; gap yang belum diselesaikan dicatat sebagai OPEN/UNKNOWN, bukan ditutup melalui asumsi.


## SCENE-CARD-INTEGRATION-002 — integrasi dan regression audit

**Tanggal:** 1 Januari 2027  
**Dokumen utama:** `000_scene_card_matrix.md`  
**Dokumen audit:** `000_regression_audit_scene_card_integration_002.md`  
**Sumber ekspansi:** `000_scene_card_expansion_001.md` dan `000_scene_card_expansion_002.md`  
**Status:** `APPLIED — PASS WITH OPEN LIMITATIONS / CERTIFICATION WITHHELD`.

- `000_scene_card_matrix.md` diperbarui dengan integrasi kartu individual EXPANSION-002; 14 kartu EXPANSION-001 dipertahankan tanpa duplikasi.
- Rekap integrasi: 161 kartu individual pada 60 bab; seluruhnya masih PROVISIONAL; 0/60 CERTIFIED.
- Regression audit mencakup Master Plot, Timeline, Message Ledger, Evidence Register, Custody Ledger, POV Knowledge Ledger, Mystery Ledger, dan Route Ledger.
- Hasil: 8 register `PASS WITH OPEN LIMITATIONS`; tidak ditemukan regresi kanon yang disebabkan oleh integrasi.
- P0 tetap terbuka: B11, B19, B23, B41, B44, B57, B59. B11, B41, dan B44 tetap HELD untuk drafting final.
- P1 pemetaan dan kelengkapan tetap berlaku sesuai register audit.
- Tidak ada Message/Evidence/Custody/Route/Clue/POV ID baru; tidak ada perubahan tanggal FIC-R, status autentikasi, provenance, custody, pengetahuan, atau rute.
- RT-007 tetap rekonstruksi fiktif yang hanya lulus konsistensi naratif internal; bukan validasi geografis/historis.

| Operasi | Dokumen | Hasil | Status |
|---|---|---|---|
| SCENE-CARD-INTEGRATION-002 | `000_scene_card_matrix.md` | 147 kartu tambahan diintegrasikan; 14 kartu sebelumnya dipertahankan; total 161. | APPLIED |
| REGRESSION-AUDIT | `000_regression_audit_scene_card_integration_002.md` | 8 register diperiksa; PASS WITH OPEN LIMITATIONS. | COMPLETED |

**Keputusan:** integrasi selesai. Sertifikasi drafting final tetap ditahan sampai blocker P0 dan persyaratan P1 diselesaikan melalui patch pada dokumen pemilik.

## P0-RESOLUTION-PATCH-003 — keputusan dan propagasi kanonis

**Status:** APPLIED — 1 Januari 2027. Mode otorisasi OTONOM disetujui eksplisit pengguna. Patch ini menjadi keputusan kanonis eksplisit untuk B11/B19/B23.

Dokumen pemilik yang diperbarui: Master Plot, Timeline, Character Profile, Character Matrix, Evidence Register, Custody Ledger, Message Ledger, POV Knowledge Ledger, Mystery Ledger, Route Ledger, dan Scene Card Matrix. File patch: `000_p0_resolution_patch_003.md`.

ID baru yang diaktifkan: EV-06 (catatan kedua B11), EV-09 (petikan daftar saksi S-02 yang dicuri B19), EV-10 (tiruan yang ditinggalkan B19); CU-012, CU-013, CU-014. `CU-010` tetap generik. `MSG-005` dan `MSG-013` tetap satu-satunya ID pesan untuk kebocoran dan pengakuan; tidak ada objek fisik atau custody untuk kebocoran.

Status B11/B19/B23: `RESOLVED FOR DRAFTING`. Identitas penyerang B11, pencuri/pembuat tiruan B19, dan penghubung/pengamat B23 tetap anonim secara sengaja. Route feasibility B23 belum disertifikasi karena titik, jarak, moda, dan ETA tidak ditetapkan.


## REGRESSION AUDIT — P0-RESOLUTION-PATCH-003

`000_regression_audit_p0_resolution_patch_003.md` disimpan sebagai audit silang pascapropagasi. Hasil `PASS WITH OPEN LIMITATIONS`: B11/B19/B23 `RESOLVED FOR DRAFTING`; identitas pelaku anonim tetap misteri sengaja; kelayakan rute B23 belum disertifikasi. Seluruh guardrail dan ID EV-06/09/10, CU-012/013/014, MSG-005/013 telah diperiksa.


## SCENE-CERTIFICATION-AUDIT-002 — B11, B19, B23

**Tanggal:** 1 Januari 2027  
**Cakupan:** B11, B19, B23 berdasarkan P0-RESOLUTION-PATCH-003.  
**Status:** `COMPLETED — CANONICAL CONSISTENCY PASS; CERTIFICATION WITHHELD (0/3)`.

- Keputusan kanonis P0-003 dan propagasi utama konsisten; B11/B19/B23 tetap `RESOLVED FOR DRAFTING`.
- B11 belum certified karena kartu individual/staging serangan belum lengkap. B19 belum certified karena kartu individual, bounded interval, dan staging akses kamar/pencurian belum lengkap. B23 belum certified karena entri master MSG-005/MSG-GAP-05 belum dikonsolidasikan dan kelayakan rute menuju persimpangan belum dapat diuji.
- Blok status lama pada Scene Card Matrix dan Custody Ledger harus ditandai `SUPERSEDED BY P0-RESOLUTION-PATCH-003` agar tidak terbaca sebagai status aktif yang bertentangan.
- Audit rinci: `000_scene_certification_audit_002.md`. Tidak ada ID atau fakta kanonis baru; tidak ada sertifikasi yang diberikan.

| Audit | Cakupan | Hasil | Status sertifikasi |
|---|---:|---|---|
| `SCENE-CERTIFICATION-AUDIT-002` | 3 bab | Kanon konsisten dengan batasan; kartu/staging P0 belum lengkap | `0/3 CERTIFIED — WITHHELD` |


## P0-RESOLUTION-PATCH-004 — B20 / EV-11

**Status:** `APPLIED WITH OPEN LIMITATIONS` — 2 Januari 2027.

Dokumen pemilik yang dipropagasi: `000_evidance_register.md`, `000_custody_ledger.md`, `000_mystery_ledger.md`, `000_route_ledger.md`, `000_pov_knowledge_ledger.md`, dan `000_scene_card_matrix.md`. Dokumen patch: `000_b20_p0_resolution_001.md`.

- EV-11 ditetapkan sebagai satu paket komposit wadah tertutup + kelompok fragmen kertas; CU-015 mengelola custody paket.
- CE-008 mencatat recovery Jatmika; CA-009 mencatat pembukaan/pembacaan oleh Jatmika saja.
- Lokator `WELL-B20-01` dan metode tali+kait adalah staging fiktif FIC-R, bukan klaim sejarah atau rute regional tervalidasi.
- Provenance pra-penemuan, pembuat, waktu penempatan, akses historis sumur, serta sumber spesifik petunjuk menuju sumur tetap UNKNOWN/OPEN.
- EV-09/CU-013 tetap MISSING; EV-10/CU-014 tetap terpisah; pencuri dan pembuat tiruan tetap UNKNOWN.

**Gate:** B20 belum layak sertifikasi penuh. G20-02 dan custody pascarecovery G20-03 ditutup secara bounded; G20-04 ditutup sebagai pembatasan provenance/material, bukan autentikasi; G20-01 tetap P0 untuk sumber lead dan route/location; G20-05 terbatas pada akses/pembaca, sementara isi terbaca tetap belum ditetapkan; G20-06 tetap P0 karena isi fragmen yang mendorong B21 belum diputuskan. Lakukan SCENE-CERTIFICATION-AUDIT-005 setelah isi fragmen dan sumber lead disahkan.


## B20-LEAD-RESOLUTION-002 / B20-CONTENT-RESOLUTION-001

**Status:** `PARTIALLY APPLIED — CONTENT BOUNDED; LEAD SOURCE NOT CLOSED / P0`.

- CL-12 crosswalk EV-06 dinyatakan invalid karena EV-06 adalah catatan kecil B10/B11, bukan peta. Evidence ID unit peta CL-12 tetap belum ditetapkan.
- Tidak ditemukan sumber lead pra-B20 yang secara spesifik mengarahkan ke WELL-B20-01. G20-01 tetap OPEN/P0.
- Isi EV-11 dibatasi pada satu gugus kata fiktif ternormalisasi `“… watu cacah ing punggung tanah …”`; hipotesis catatan batas/tanah dan penanda batu di bentang tinggi, bukan autentikasi S-01 atau identifikasi tempat.
- B21 menerima handoff tematik saja; Route Ledger belum menyatakan titik, rute, moda, jarak, durasi, atau ETA.
- B20 belum layak untuk SCENE-CERTIFICATION-AUDIT-005 sampai sumber lead ke sumur ditetapkan secara sah dan route dependencies B21 diputuskan.
- Dokumen patch: `000_b20_lead_resolution_002_content_resolution_001.md`.

- Regression audit: `000_regression_audit_b20_lead_content_resolution_001.md` — `PASS WITH P0 OPEN`; B20 not certified.


## B20-LEAD-SOURCE-DECISION-003 / B21-ROUTE-RESOLUTION-001


**Status:** `LEAD DECIDED — FIC-R SEED IN B16; B21 ROUTE NOT CERTIFIED`.

- CL-14 diperluas dengan torehan sekunder pada tanda pohon tua B16 yang menghadap jalur menurun ke sumber air lama di kaki lereng. Jatmika hanya mencatat kemungkinan penanda lokasi; B20 mengujinya bersama Sekar.
- G20-01 sumber lead sumur ditutup sebagai keputusan editorial FIC-R, bukan temuan sejarah atau autentikasi provenance EV-11.
- EV-06 bukan peta; CL-12→EV-06 tetap invalid. EV-09/CU-013 tetap MISSING; EV-10/CU-014 tetap terpisah; EV-11/CU-015 dan custody-nya tidak berubah.
- B21-ROUTE-RESOLUTION-001 selesai fail-closed: tidak ada RT-ID atau parameter perjalanan karena titik awal/akhir, moda, jarak, durasi, medan, dan jangkar waktu belum tersedia.
- B20 boleh maju ke audit sertifikasi staging/POV/custody dengan label FIC-R seed; audit tidak boleh mengesahkan provenance pra-penemuan EV-11.
- B21 belum route-certified dan tidak boleh menyebut Mbah Kertawana sebagai tujuan perjalanan tanpa dasar terpisah.


## SCENE-CERTIFICATION-AUDIT-005 — B20

**Status:** `CERTIFIED FOR DRAFTING — BOUNDED FIC-R STAGING`.

- B20-S01 lulus: sumber lead CL-14 yang ditanam pada B16, jalur menurun dan lokator staging `WELL-B20-01`.
- B20-S02 lulus: EV-11/CU-015, CE-008; Jatmika recovery, Sekar saksi, metode tali+kait dari bibir sumur.
- B20-S03 lulus: CA-009; Jatmika sole reader; satu gugus kata FIC-R; custody tetap pada Jatmika.
- EV-09/CU-013 tetap MISSING; EV-10/CU-014 tetap terpisah.
- Sertifikasi tidak mengautentikasi provenance pra-penemuan, material, usia, pembuat, atau lokasi geografis sumur.

## B21-LOCATION-RESOLUTION-001

**Status:** `PARTIALLY RESOLVED — REGIONAL REFERENCE ONLY; PHYSICAL COMPARATOR OPEN / P0`.

- Banjarmangu adalah kawasan referensi investigasi saja, berdasarkan jangkar kawasan yang sudah ada dalam Route Ledger; bukan lokasi penanda batu yang sudah dibuktikan.
- Lokasi pembanding fisik belum dapat ditetapkan dari dokumen cerita.
- Mbah Kertawana tidak ditetapkan sebagai tujuan B21 karena lokasi tinggal/pertemuan belum tercatat.
- PT-008 tetap lokasi B53, bukan B21.
- Route calculation B21 tetap ditahan sampai titik awal, lokasi pembanding fisik, akses, dan jangkar waktu tersedia.


## B21-LOCATION-SEED-DECISION-002 / B21-ROUTE-RESOLUTION-002

**Status:** `APPLIED — FIC-R LOCATION AND NARRATIVE ROUTE`.

- `LOC-B21-01 — Pematang Watu Cacah` dipilih sebagai lokasi pembanding fiktif di kawasan referensi Banjarmangu.
- `WELL-B20-01` dibatasi sebagai sumur fiktif di kaki lereng kawasan cerita Banjarmangu untuk kesinambungan rute B20–B21.
- RT-008: berjalan kaki, 2,5–3,5 km, 1,5–2,5 jam termasuk orientasi/jeda/izin; tanggal dan jam kalender tetap OPEN.
- Scene Card Matrix dan Character Matrix telah menerima detail staging, akses, POV, dan custody.
- Lokasi mikro, izin penggarap, batu penanda, serta rute adalah FIC-R; tidak boleh diklaim sebagai situs, toponim, atau rute historis.
- EV-11/CU-015 tetap dalam custody Jatmika; EV-09/CU-013 tetap MISSING; EV-10/CU-014 tetap terpisah.
- B21 boleh masuk drafting dengan label FIC-R. Sertifikasi rute historis tidak diberikan.


## SCENE-CARD-EXPANSION-004 / SCENE-CERTIFICATION-AUDIT-006 — B21

**Status:** `B21 CERTIFIED FOR DRAFTING — FIC-R ROUTE / LIMITED ACCESS`.

- Three individual cards B21-S01–S03 have been expanded with purpose, POV, blocking, beats, access, props, custody, obstacle, and exit.
- RT-008 is used consistently: WELL-B20-01 → LOC-B21-01; walking; 2.5–3.5 km; 1.5–2.5 hours; all FIC-R.
- Character Matrix limits access to Jatmika, Sekar, and an unnamed grower who grants observation-only permission.
- EV-11/CU-015 remains with Jatmika; Sekar does not read or handle the packet.
- The stone is not collected or made into a new Evidence ID.
- B22 location/time/access remain separate; B21 only creates a narrative need to test the hypothesis through testimony.
- Two pre-resolution B21 OPEN notes in the Scene Card Matrix are marked SUPERSEDED to prevent conflicting drafting instructions.
- Historical route/location claims are not certified.


## SCENE-CARD-EXPANSION-005 / SCENE-CERTIFICATION-AUDIT-007 — B22

**Status:** `STRUCTURE EXPANDED; CERTIFICATION HELD — P0`.

- B22-S01–S03 expanded with scene function, beats, POV, access boundaries, testimony reliability, and exit.
- Mbah Kertawana's personal memory, hearsay, and retrospective interpretation must be separated for every proposition.
- Specific conflicting testimony content, meeting location/time, invitation/access route, attendee list, and Sekar's presence remain OPEN/P0.
- `INF-05` remains oral testimony. No new MSG or custody item is created.
- `EV-12` is absent from Evidence Register; CL-18 now marks the EV-12 reference `NOT REGISTERED / DO NOT USE` pending a separate decision.
- MSG-005 remains a separate post-meeting threat and oral leak by Bagus; Jatmika/Sekar do not know Bagus is the source until B46.
- No new physical evidence, named character, historical claim, or calendar time was added.
- B22 is not certified until source propositions and access chain are resolved.

## B22-WITNESS-PROPOSITION-RESOLUTION-002 — keputusan batas isi WIT-B22-01–03

Mulai patch ini, keputusan kanonis yang lebih baru untuk WIT-B22-01–03 adalah:

- **WIT-B22-01:** terkunci hanya sebagai fungsi konflik—Mbah menyatakan ada detail ingatan yang tidak selaras dengan catatan. Isi faktual, objek/peristiwa, klaim persis, isi catatan, dan klasifikasi sumber tetap `OPEN/P0`.
- **WIT-B22-02:** terkunci hanya sebagai fungsi pertanyaan uji silang—satu detail diperlakukan Jatmika sebagai hal yang perlu diperiksa, bukan jawaban atau autentikasi. Isi detail, relasinya dengan WIT-B22-01, dan hasil pemeriksaan tetap `OPEN`.
- **WIT-B22-03:** terkunci hanya sebagai fungsi batas epistemik—ingatan Mbah parsial. Kutipan persis, alasan, cakupan, dan riwayat yang menyebabkan keterbatasan itu tetap `OPEN`; jangan menciptakan penjelasan biografis/medis/psikologis.

Keputusan ini membatasi isi, bukan mengisi detail yang tidak tersedia. Gunakan `SRC-UNCERTAIN` pada tingkat indeks sampai sumber setiap klaim benar-benar dinyatakan; jangan menyimpulkan `SRC-MEM` dari kata “mengingat”. Jatmika tetap satu-satunya pendengar terkonfirmasi. INF-05 tetap kesaksian lisan; tidak ada MSG/EV/custody baru. CL-18/RH-08 tetap planted, bukan resolved secara faktual. B22 tetap belum tersertifikasi.

Rujukan: `000_b22_witness_proposition_resolution_002.md`. Addendum ini menyupersesi rumusan kerja lama yang menggambarkan WIT-B22-01/02/03 tanpa batas fungsi di atas.


## B22-SCENE-INTEGRATION-003 — integrasi beat wawancara

- Scene Card Matrix B22-S01–S03 diselaraskan dengan fungsi WIT-B22-01–03 pada `B22-WITNESS-PROPOSITION-RESOLUTION-002`.
- WIT-01 = fungsi konflik ingatan–catatan; WIT-02 = pertanyaan uji silang (tidak otomatis detail kedua); WIT-03 = pagar epistemik bahwa ingatan parsial.
- Detail faktual, kutipan, sumber spesifik, konteks peristiwa, alasan/cakupan keterbatasan ingatan, dan hasil uji tetap OPEN.
- POV: Jatmika satu-satunya pendengar terkonfirmasi; Sekar dan Bagus tidak diberi kehadiran/pengetahuan otomatis.
- INF-05 tetap oral; tidak ada MSG/EV/custody baru. MSG-005 tetap pasca-pertemuan dan terpisah.
- Regression audit: `000_regression_audit_b22_scene_integration_003.md`.
- Status: `BEAT STRUCTURE ALIGNED / FACTUAL TESTIMONY OPEN / B22 CERTIFICATION WITHHELD`.

## B22-ACCESS-CHAIN-RESOLUTION-001 — batas akses kanonis

- Pertemuan Jatmika–Mbah Kertawana terkunci hanya pada tingkat keberadaan dalam Master Plot; `INF-05` adalah kesaksian lisan dan Jatmika adalah pendengar langsung yang terkonfirmasi.
- Jalur kontak, pengundang/penghubung, alasan Mbah bersedia, lokasi, tanggal, jam, dan durasi pertemuan tetap `OPEN/P0`; jangan menambahkan hubungan atau riwayat.
- Sekar dan Bagus tidak otomatis hadir. Jatmika adalah satu-satunya pendengar terkonfirmasi, bukan bukti bahwa ia satu-satunya orang di lokasi.
- Penggarap anonim B21 bukan penghubung Mbah. MSG-005 tetap rantai terpisah setelah pertemuan; tidak membuktikan Bagus mendengar INF-05.
- B22 tidak boleh memakai LOC-B21-01, WELL-B20-01, rumah Mbah, atau lokasi lain sebagai tempat pertemuan.
- Status akses: `BOUNDED / MECHANISM OPEN-P0`; B22 tetap belum tersertifikasi. Rujuk `000_b22_access_chain_resolution_001.md`.


## B22-ACCESS-DECISION-002 — keputusan kreatif akses pertemuan

**Status:** `APPLIED — FIC-R ACCESS STAGING LOCKED / HISTORICAL CLAIMS UNCHANGED`.

- Mekanisme: Jatmika berpapasan dan mendekati Mbah secara langsung di ruang terbuka bersama yang netral di lingkungan permukiman; tidak ada penghubung, undangan tertulis, relasi lama, atau janji.
- Mbah menerima percakapan singkat secara sukarela setelah tujuan terbatas Jatmika dijelaskan. Ini alasan situasional FIC-R, bukan riwayat/motif historis atau biografis Mbah.
- Hanya Jatmika mendengar INF-05; Sekar dan Bagus tidak hadir dalam percakapan.
- Lokasi tidak diberi nama/toponim/alamat/koordinat; bukan rumah Mbah, LOC-B21-01, atau WELL-B20-01. Tanggal, jam, durasi, rute, dan moda tetap OPEN.
- INF-05 tetap oral; tidak ada MSG/EV/custody/rekaman/transkrip baru. Isi faktual WIT-B22-01–03 tetap OPEN.
- Dokumen keputusan: `000_b22_access_decision_002.md`; regression audit: `000_regression_audit_b22_access_decision_002.md`.

## B22-TESTIMONY-CONTENT-DECISION-001 — kontrol perubahan

**Status:** `APPLIED — AUTHORIAL FIC-R CONTENT LOCKED / B22 NOT CERTIFIED`.

- Substansi WIT-B22-01–03 ditetapkan sebagai konflik antara daftar tertulis yang tampak dibacakan utuh dan ingatan Mbah tentang jeda serta satu nama tertulis yang tidak terdengar dibacakan.
- Detail uji silang adalah beda `tercantum` vs `dibacakan`; identitas nama dan sebabnya tetap tidak diketahui.
- Seluruh isi baru berlabel keputusan pengarang FIC-R, bukan klaim sejarah. Tidak ada pelaku, tanggal, lokasi, riwayat saksi, artefak, Message ID, Evidence ID, atau Custody ID baru.
- INF-05 tetap oral; MSG-005 tetap terpisah. CL-18/RH-08 tetap menunggu payoff silang Bab 40/51.
- Dokumen patch: `000_b22_testimony_content_decision_001.md`. Regression audit: `000_regression_audit_b22_testimony_content_decision_001.md`.

## B22-TESTIMONY-PAYOFF-DESIGN-001 — kontrol perubahan

**Status:** `APPLIED — PAYOFF ARCHITECTURE LOCKED / AUTHENTICATION AND IDENTITY BOUNDED`.

- Bab 40 menguji tiga versi melalui MSG-009, pengamatan Jatmika atas EV-09, EV-10 sebagai suspected fabrication, dan CL-13/EV-07. Tidak menetapkan versi asli/palsu atau memverifikasi pembacaan lisan.
- Bab 51 menguji identitas alias melalui S-03, CL-23/CL-26, dan sumber independen CL-28. Identitas spesifik tetap conditional pada konvergensi; publikasi nama adalah keputusan etis terpisah.
- INF-05 ≠ MSG-009; Mbah bukan saksi B40. EV-09 tetap missing; EV-10 bukan versi autentik ketiga. Tidak ada EV/MSG/CU baru.
- B22-TESTIMONY-PAYOFF-DESIGN-001: `000_b22_testimony_payoff_design_001.md`; regression: `000_regression_audit_b22_testimony_payoff_design_001.md`.



## EV15-REFERENCE-RECONCILIATION-001 — kontrol perubahan dan sinkronisasi

**Status:** `APPLIED — EV-15 LEGACY REFERENCE DISPOSED / NO NEW ID / CL-23 EVIDENCE GATE OPEN`.

- `EV-15` pada CL-23 diidentifikasi sebagai rujukan legacy tanpa entri aktif di Evidence Register. Status: `UNREGISTERED / DO NOT USE`; bukan Evidence ID yang dapat dipakai untuk mendukung identitas.
- Mystery Ledger CL-23 diperbarui: dependensi manuskrip dinyatakan sebagai `S-02/CU-006` dan `S-03/CU-007` dengan `EV-ID PENDING`; CL-15 tetap clue penanaman alias; CL-05 hanya konteks tematik, bukan pembanding identitas independen.
- Evidence Register diberi catatan disposisi EV-15 tanpa membuat baris Evidence ID baru. Aturan alokasi EV untuk S-01/S-02/S-03 setelah unit fisik dan akses ditetapkan tetap berlaku.
- Scene Card B27 tetap terbatas pada inventarisasi/perbandingan bentuk yang benar-benar terlihat dan menahan identifikasi. Tanpa grafem/varian dan sumber akses yang ditetapkan, B27 tidak boleh memberi kesimpulan identitas.
- EV-13 dan EV-14 juga belum ditemukan sebagai entri aktif dan ditahan untuk rekonsiliasi terpisah; EV-12 telah memiliki status NOT REGISTERED / DO NOT USE. Patch ini tidak mengubah status ketiganya.
- Tidak ada EV/EVV/MSG/CU baru, nama, alias, fakta sejarah, isi S-03, atau keputusan independensi CL-28 yang dibuat.
- Dokumen keputusan: `000_ev15_reference_reconciliation_001.md`; regression audit disertakan dalam dokumen yang sama.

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

### PDC — status integrasi dan gate B51
- Catat `FIC-R-LITERAL-SEED-DECISION-001` sebagai keputusan kreatif aktif dan `FIC-R-SEED-INTEGRATION-001` sebagai patch propagasi yang diterapkan.
- Gate misteri B51: `PASS — ONE PRIVATE IDENTITY / PUBLICATION OPEN`.
- Gate produksi B51: `READY FOR SCENE-CERTIFICATION AUDIT WITH LIMITATIONS`; bukan `CERTIFIED`.
- Limitasi yang wajib tampil pada audit: provenance/custody upstream S-01/S-02/S-03 masih terbuka; CL-28 merupakan transmisi lisan berlapis; hanya posisi 2 yang mendapat corroboration independen; lima posisi lain tetap open; status EV-09 missing dan EV-10 suspected fabrication; transliterasi aksara final perlu pemeriksaan kompeten sebelum visualisasi naskah.
- B50 supervised access adalah akses adegan, bukan penyelesaian custody upstream.
- Pertahankan semua status kartu B17/B27/B30/B32/B50/B51 sebagai provisional sampai Scene Certification Audit menyatakan sebaliknya.
