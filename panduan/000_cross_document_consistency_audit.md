# 000 — Cross-Document Consistency Audit
## Audit Integrasi Menyeluruh (*Cross-Document Consistency Audit*)
### *Misteri Banjarwatulembu: Rahasia yang Dikubur Sungai Serayu*

**Nama file kanonis:** `000_cross_document_consistency_audit.md`  
**Versi:** 1.0  
**Tanggal penyusunan:** 1 Januari 2027  
**Status dokumen:** PROVISIONAL — laporan audit integrasi awal; belum merupakan sertifikasi seluruh bab atau seluruh ID  
**Acuan induk:** `000_panduan_utama.md`  
**Acuan kendali:** `000_project_document_control.md`  
**Acuan sejarah:** `000_riset_sejarah.md`  
**Cakupan cerita:** 5 bagian, 60 bab; latar 1830–1835 dengan fokus dramatik utama 1833

---

# BAGIAN I — MANDAT, METODE, DAN BATAS AUDIT

## 1. Tujuan

Dokumen ini mencatat pemeriksaan konsistensi lintas dokumen proyek untuk menemukan:

1. konflik antarversi dan duplikasi informasi;
2. celah sebab-akibat dalam plot;
3. ketidaklengkapan kronologi, rute, dan waktu perjalanan;
4. lompatan provenance, custody, dan akses terhadap benda atau dokumen;
5. pesan atau kabar yang tidak memiliki jalur asal–pembawa–penerima;
6. pengetahuan tokoh yang belum memiliki sumber dan waktu perolehan;
7. misteri, petunjuk, red herring, dan payoff yang belum dapat diaudit;
8. klaim sejarah yang melampaui sumber atau belum memiliki tingkat kepastian;
9. ketidaksinkronan Scene Card dengan register pemilik;
10. risiko perubahan yang dapat merusak kontinuitas Bab 1–60.

Audit ini berfungsi sebagai dokumen kontrol. Ia tidak mengambil alih kewenangan substantif Master Plot, Timeline, Character Matrix, Mystery Ledger, Evidence Register, Custody Ledger, Message Ledger, POV Knowledge Ledger, Route Ledger, Claim Register, maupun Scene Card Matrix.

## 2. Prinsip dan hierarki

Audit mengikuti ketentuan `000_panduan_utama.md`:

- keputusan kanonis eksplisit dan terlacak mengungguli catatan kerja;
- register kanonis menjadi pemilik detail operasional sesuai bidangnya;
- Scene Card hanya menjadi acuan adegan setelah disertifikasi;
- konflik tidak boleh diselesaikan diam-diam;
- perubahan tidak boleh dilakukan secara retroaktif tanpa patch dan pemeriksaan dampak;
- status OPEN, PROVISIONAL, atau HELD tidak boleh dinaikkan menjadi LOCKED/CERTIFIED hanya demi kelancaran drafting;
- ketidakpastian sejarah harus dipertahankan sebagai ketidakpastian sampai ada dasar yang memadai;
- wawancara bukan syarat kesiapan penulisan dan bukan dependensi wajib.

Hierarki kanon tetap mengikuti Panduan Utama Bagian 0.2. PDC mengatur proses integrasi, bukan mengganti hierarki tersebut.

## 3. Metode audit

Pemeriksaan dilakukan melalui:

1. pemeriksaan inventaris dan identitas dokumen;
2. pemeriksaan aturan otoritas, status, ID, patch, dan propagasi;
3. pemeriksaan silang pada titik cerita berisiko tinggi;
4. pemeriksaan keterhubungan plot–timeline–misteri–bukti–custody–pesan–POV–rute;
5. pencatatan gap tanpa mengarang penyelesaian;
6. penetapan prioritas dan dokumen pemilik tindak lanjut.

**Batas pemeriksaan:** versi ini merupakan audit arsitektur, inventaris, dan pemeriksaan silang terarah pada titik risiko utama. Versi ini **belum** merupakan pemeriksaan baris demi baris atas seluruh isi setiap dokumen, seluruh ID, seluruh adegan, atau seluruh 60 bab. Karena itu, status “tidak ditemukan” tidak boleh ditafsirkan sebagai bukti bahwa suatu konflik tidak ada di bagian yang belum diperiksa.

## 4. Definisi prioritas

| Prioritas | Definisi | Konsekuensi |
|---|---|---|
| **P0 — Kritis** | Mengganggu logika inti misteri, validitas bukti, alibi, pengetahuan, atau kemungkinan peristiwa. | Wajib diselesaikan atau diberi keputusan editorial formal sebelum drafting final adegan terdampak. |
| **P1 — Tinggi** | Berpotensi menimbulkan konflik kontinuitas, klaim sejarah keliru, atau kebingungan identitas/rujukan. | Wajib ditangani sebelum sertifikasi bab/bagian terkait. |
| **P2 — Menengah** | Masalah metadata, format, dokumentasi, atau keterbacaan kendali yang tidak langsung merusak logika cerita. | Dapat ditangani dalam siklus harmonisasi dokumen. |
| **OBS — Observasi** | Catatan untuk pemeriksaan lanjutan; belum terbukti sebagai konflik. | Pantau dan verifikasi saat audit rinci. |

## 5. Status temuan

- **OPEN:** belum diputuskan atau belum ada bukti cukup.
- **PROVISIONAL:** ada solusi kerja, tetapi belum disahkan/diuji menyeluruh.
- **HELD:** pekerjaan pada titik tersebut ditahan karena dependensi substantif.
- **PROPOSED:** tindakan koreksi diusulkan, belum disetujui.
- **CERTIFIED:** hanya boleh digunakan setelah bukti pemeriksaan dan regression audit dicatat.

---

# BAGIAN II — INVENTARIS DAN PEMILIK INFORMASI

## 6. Dokumen yang termasuk dalam arsitektur audit

| No. | Nama dokumen kanonis | Pemilik informasi | Fungsi dalam audit | Status integrasi awal |
|---:|---|---|---|---|
| 1 | `000_panduan_utama.md` | Prinsip/kanon induk | Batas cerita, hierarki, standar audit dan sejarah | Acuan induk |
| 2 | `000_riset_sejarah.md` | Riset sejarah | Sumber, historiografi, konteks, ketidakpastian | Acuan riset; klaim tetap perlu dirujuk ke Claim Register |
| 3 | `000_project_document_control.md` | Kendali dokumen | Inventaris, otoritas, dependensi, patch, sertifikasi | PROVISIONAL |
| 4 | `000_master_plot.md` | Struktur plot | Sebab-akibat, turning point, payoff, struktur lima bagian | Perlu sinkronisasi dengan gap P0 |
| 5 | `000_timeline.md` | Kronologi | Urutan peristiwa Bab 1–60 | PROVISIONAL; fase relatif T0–T9 masih digunakan |
| 6 | `000_karakter.md` | Profil karakter | Identitas, latar, sifat, kemampuan dan riwayat tokoh | Perlu pemeriksaan silang dengan Matrix/POV |
| 7 | `000_karakter_matrix.md` | Relasi dan perubahan karakter | Tujuan, relasi, akses, pengetahuan, perubahan | Perlu crosswalk identitas dan akses |
| 8 | `000_pov_knowledge_ledger.md` | Pengetahuan tokoh | Apa yang diketahui/diyakini tiap tokoh, kapan dan dari mana | Perlu ditautkan ke jalur pesan/bukti |
| 9 | `000_mystery_ledger.md` | Desain misteri | Clue, teori, red herring, payoff, status pengungkapan | Memuat beberapa gap OPEN/HELD |
| 10 | `000_claim_register.md` | Klaim sejarah | Klaim, sumber, kepastian, dampak naratif | Perlu verifikasi klaim dan pemetaan bab |
| 11 | `000_evidance_register.md` | Identitas bukti | Unit bukti, klasifikasi, autentikasi, kondisi, status | Ejaan nama file dipertahankan sebagai kanonis |
| 12 | `000_custody_ledger.md` | Rantai penguasaan | Pemegang, lokasi, akses, perpindahan dan serah-terima | Ada gap rantai beberapa objek |
| 13 | `000_message_ledger.md` | Jalur pesan | Pembuat, isi, pengirim, pembawa, penerima, waktu | Ada gap provenance dan penyebaran kabar |
| 14 | `000_route_ledger.md` | Rute | Titik, moda, jarak, durasi, medan dan kelayakan | Koridor teridentifikasi; angka/durasi kanonis belum lengkap |
| 15 | `000_audit_jam_per_jam_route_feasibility_bab_1-60.md` | Audit gerak/waktu | Audit pergerakan, simultanitas, alibi dan perjalanan | Audit versi 0.1; butuh integrasi tanggal/rute |
| 16 | `000_scene_card_matrix.md` | Rancangan adegan | POV, waktu, lokasi, aksi, pengetahuan, bukti, custody, konsekuensi | PROVISIONAL; belum seluruhnya tersertifikasi |

**Catatan lokasi sumber:** Panduan Utama dan Riset Sejarah tersedia sebagai sumber Project yang diperiksa dalam konteks audit, sedangkan PDC mencatat keduanya sebagai acuan induk/riset dan menetapkan `/banjar/` sebagai lokasi sumber aktif. Pada saat inventaris yang mendasari audit awal, kedua file sumber tersebut belum terkonfirmasi sebagai file langsung di folder Library `/banjar/`. Status lokasi harus direkonsiliasi di inventaris PDC; jangan menganggap keberadaan file di permukaan Project otomatis memenuhi aturan lokasi aktif yang ditetapkan Panduan Utama.

## 7. Aturan satu pemilik informasi

| Jenis informasi | Dokumen pemilik | Dokumen yang hanya merujuk/menyelaraskan |
|---|---|---|
| Prinsip, struktur dasar, batas sejarah dan standar produksi | Panduan Utama | Seluruh dokumen |
| Sumber sejarah dan historiografi | Riset Sejarah | Claim Register, Timeline, Scene Card |
| Status klaim sejarah | Claim Register | Riset Sejarah, Master Plot, Timeline, Scene Card |
| Struktur sebab-akibat dan perkembangan plot | Master Plot | Timeline, Mystery, Scene Card |
| Tanggal dan urutan kejadian | Timeline | Master Plot, Route, Message, Custody, POV, Scene Card |
| Profil personal tokoh | Karakter | Character Matrix, POV |
| Relasi, tujuan, akses, perubahan | Character Matrix | POV, Mystery, Scene Card |
| Pengetahuan dan keyakinan tokoh | POV Knowledge Ledger | Message, Evidence, Custody, Scene Card |
| Clue, teori, red herring, payoff | Mystery Ledger | Master Plot, Timeline, Evidence, POV |
| Identitas dan status unit bukti | Evidence Register | Custody, Message, Mystery, POV |
| Pemegang/lokasi/akses benda | Custody Ledger | Evidence, POV, Timeline, Scene Card |
| Asal dan perjalanan pesan | Message Ledger | Custody, Timeline, Route, POV |
| Rute dan kelayakan perjalanan | Route Ledger | Audit Jam, Timeline, Message, Custody |
| Audit gerak dan waktu per bab | Audit Jam | Timeline, Route, POV, Scene Card |
| Implementasi adegan | Scene Card Matrix | Semua register yang relevan |

Tidak boleh dibuat salinan paralel yang dapat berkembang menjadi versi berbeda. Jika informasi perlu tampil di beberapa dokumen, gunakan ID dan rujukan yang sama.

---

# BAGIAN III — RINGKASAN HASIL AUDIT

## 8. Kesimpulan umum

Arsitektur dokumen proyek sudah mencakup hampir seluruh domain yang diperlukan untuk mengendalikan novel misteri sejarah 5 bagian/60 bab. Pembagian pemilik informasi dan aturan patch di PDC serta Panduan Utama memberi fondasi yang baik.

Namun, **kelengkapan jenis dokumen belum sama dengan kelengkapan isi dan konsistensi kanon**. Beberapa hubungan paling penting dalam misteri masih belum dapat ditelusuri secara utuh: asal kabar kematian ayah, jalur surat, rantai penguasaan bagian-bagian Serat, sumber kebocoran rute Bagus, kematian kedua, serta mekanisme pengungkapan dan penyerahan dokumen pada akhir cerita.

**Putusan audit versi 1.0: BELUM SIAP UNTUK SERTIFIKASI MENYELURUH ATAU DRAFTING FINAL SELURUH 60 BAB.**  
Proyek dapat melanjutkan konsolidasi kanon, penutupan gap P0, dan audit rinci. Bab yang tidak bergantung pada gap P0 dapat tetap dikembangkan secara terbatas dengan status yang jelas.

## 9. Dashboard temuan

| ID audit | Temuan | Prioritas | Dokumen utama | Status |
|---|---|---:|---|---|
| CDA-P0-01 | Provenance surat ayah dan jalur pesan belum lengkap | P0 | Message, Custody, Evidence, Timeline, POV | OPEN |
| CDA-P0-02 | Asal, medium, dan jalur kabar kematian ayah belum tegas | P0 | Message, Evidence, POV, Timeline | OPEN |
| CDA-P0-03 | Custody tiga bagian Serat S-01/S-02/S-03 belum lengkap secara individual | P0 | Custody, Evidence, Mystery, POV | OPEN |
| CDA-P0-04 | Hubungan unit peta, fragmen, dan salinan belum final | P0 | Evidence, Custody, Mystery | OPEN |
| CDA-P0-05 | Kematian kedua pada Bab 41 belum dapat diuji secara penuh | P0 | Mystery, Master Plot, Timeline, Character Matrix, Evidence, POV | HELD |
| CDA-P0-06 | Kebocoran rute Bagus pada Bab 23–24 belum memiliki jalur informasi lengkap | P0 | Message, POV, Route, Timeline, Mystery | OPEN |
| CDA-P0-07 | Pengungkapan ayah masih memerlukan pemisahan identitas dan provenance surat | P0 | Mystery, Message, Evidence, Custody, Timeline, POV | PROVISIONAL |
| CDA-P0-08 | Penyerahan/pengungkapan terbatas Bab 57–60 belum memiliki rantai dokumen yang lengkap | P0 | Master Plot, Evidence, Custody, Message, POV | OPEN |
| CDA-P0-09 | Tanggal kalender dan kelayakan waktu/rute belum terkunci | P0 | Timeline, Route, Audit Jam, Scene Card | OPEN |
| CDA-P1-01 | Identitas saksi samaran belum memiliki crosswalk final | P1 | Mystery, Character Matrix, Evidence, POV | OPEN |
| CDA-P1-02 | Format Message ID tidak seragam | P1 | Evidence, Message, PDC | PROPOSED |
| CDA-P1-03 | Sejumlah klaim sejarah masih memiliki gap sumber primer/identifikasi | P1 | Riset Sejarah, Claim Register, Timeline, Scene Card | OPEN |
| CDA-P1-04 | Scene Card masih provisional dan belum tersertifikasi menyeluruh | P1 | Scene Card, seluruh register pemilik | PROVISIONAL |
| CDA-P1-05 | Lokasi aktif Panduan Utama dan Riset Sejarah perlu dikonfirmasi dalam inventaris `/banjar/` | P1 | PDC, Library inventory | OPEN |
| CDA-P2-01 | Metadata versi, tanggal, status dan log perubahan perlu diharmonisasi | P2 | Seluruh dokumen, terutama PDC | PROPOSED |

---

# BAGIAN IV — TEMUAN P0: GAP KRITIS

## 10. CDA-P0-01 — Provenance surat ayah

**Masalah:** Surat yang berkaitan dengan ayah Jatmika belum memiliki jalur asal dan perpindahan yang cukup lengkap untuk diaudit dari pembuat sampai penerima.

**Rujukan awal:** MSG-001/MSG-002; EV-01/EV-02; CU-001/CU-002 (ID perlu diperiksa terhadap bentuk kanonis dalam register masing-masing).

**Pertanyaan yang wajib dijawab oleh dokumen pemilik:**

- Siapa pembuat surat dan apakah pembuat benar-benar menulisnya pada waktu yang dinyatakan?
- Apakah surat asli, salinan, kutipan, atau versi yang disalin ulang?
- Siapa yang pertama kali menguasai benda fisik?
- Siapa pengirim, pembawa, perantara, dan penerima?
- Kapan dan di mana setiap perpindahan terjadi?
- Apakah penerima membaca seluruh isi, hanya melihat surat, atau menerima ringkasan lisan?
- Bagian mana yang dapat diverifikasi dari fisik surat dan bagian mana yang hanya berasal dari keterangan tokoh?

**Tindakan:** buat satu rekonstruksi terpadu untuk unit fisik surat dan satu rekonstruksi terpisah untuk pesan/informasi yang dikandungnya. Jangan menyamakan Message ID dengan Evidence ID atau Custody ID.

**Dokumen wajib diperbarui:** Message Ledger → Evidence Register (jika objek fisik) → Custody Ledger → Timeline → Route Ledger (jika perjalanan relevan) → POV Knowledge Ledger → Scene Card.

**Status:** OPEN.

## 11. CDA-P0-02 — Kabar kematian ayah

**Masalah:** Kabar kematian berisiko diperlakukan sebagai fakta objektif atau sebagai benda bukti, padahal medium dan sumber pertamanya belum dipisahkan secara memadai.

**Pertanyaan wajib:**

- Kabar disampaikan lisan, tertulis, melalui utusan, atau melalui beberapa kanal?
- Siapa sumber pertama yang menyatakan ayah meninggal?
- Apakah sumber itu menyaksikan kematian, melihat jenazah, menerima kabar dari orang lain, atau hanya mengulang rumor?
- Kapan kabar pertama kali diterima Jatmika?
- Apakah isi kabar berubah selama berpindah tangan?
- Bukti apa yang tersedia pada saat Jatmika mempercayai atau meragukannya?

**Tindakan:** pisahkan peristiwa kematian, klaim tentang kematian, dan penerimaan kabar oleh Jatmika. Jika kabar hanya lisan, jangan membuat Evidence ID untuk “benda kabar”; catat pesan/kesaksian sesuai struktur register.

**Status:** OPEN.

## 12. CDA-P0-03 — Custody tiga bagian Serat

**Masalah:** Tiga bagian Serat Watu Lembu (S-01, S-02, S-03) memerlukan rantai custody individual. Tidak cukup mencatat bahwa “Serat” secara umum berada pada tokoh atau lokasi tertentu.

**Pertanyaan wajib untuk setiap unit:**

- Apa identitas fisik unit: lembar, bundel, salinan, fragmen, atau bagian jilid?
- Apa ciri pembeda dan kondisi unit?
- Siapa pemegang awal yang diketahui?
- Siapa yang pernah melihat, membaca, menyalin, memindahkan, menyembunyikan, atau mengubahnya?
- Kapan dan dengan cara apa perpindahan terjadi?
- Apakah tokoh memegang unit asli atau salinan?
- Apakah tiga bagian pernah berada di lokasi yang sama? Jika ya, kapan dan melalui jalur apa?

**Tindakan:** buat tabel custody terpisah untuk S-01, S-02, dan S-03. Hubungkan unit fisik ke Evidence ID masing-masing. Jangan menyimpulkan ketiganya pernah menjadi satu bundel tanpa bukti naratif yang ditanam.

**Status:** OPEN.

## 13. CDA-P0-04 — Peta terbelah, fragmen, dan salinan

**Masalah:** Hubungan antara peta yang terbelah, fragmen, dan salinan belum final. Ada risiko beberapa unit berbeda dianggap satu benda atau satu salinan dianggap sebagai asli.

**Tindakan:** tetapkan *object family tree* yang memuat:
- ID setiap unit fisik;
- hubungan parent/child atau sumber/salinan;
- siapa yang membuat salinan dan kapan;
- perubahan, kehilangan, pemotongan, atau penyatuan;
- perbedaan isi yang diketahui;
- status autentikasi masing-masing.

**Larangan:** jangan menggabungkan dua Evidence ID hanya karena isi atau bentuknya mirip. Jika unit digabung atau dipecah, gunakan patch formal dan pertahankan jejak ID lama.

**Status:** OPEN.

## 14. CDA-P0-05 — Kematian kedua, Bab 41

**Masalah:** Mystery Ledger menandai kematian kedua sebagai HOLD/P0. Identitas korban, pelaku, motif, bukti, saksi, kesempatan, dan jalur pengetahuan belum cukup lengkap untuk menguji sebab-akibat dan alibi.

**Tindakan:** jangan mengarang pelaku atau motif demi menutup tabel. Pemilik dokumen harus menyusun:
1. identitas korban dan statusnya dalam Character Matrix;
2. rentang waktu kejadian dalam Timeline;
3. daftar orang yang memiliki kesempatan dan batas kemampuan;
4. bukti langsung/tidak langsung dan provenance-nya;
5. siapa menemukan korban dan bagaimana kabar menyebar;
6. siapa mengetahui apa, dari siapa, dan kapan;
7. rute serta waktu gerak tokoh yang berpotensi menjadi alibi;
8. konsekuensi clue/payoff pada Mystery Ledger.

**Dokumen wajib diperiksa:** Master Plot, Timeline, Mystery, Character Matrix, Evidence, Custody, Message, POV, Route, Audit Jam, dan Scene Card Bab 41 serta bab yang menyiapkan dan menindaklanjutinya.

**Status:** HELD sampai dependensi substantif diselesaikan.

## 15. CDA-P0-06 — Kebocoran rute Bagus, Bab 23–24 dan pengakuan Bab 46

**Masalah:** Fakta bahwa Bagus membocorkan informasi rute belum cukup bila tidak diketahui bagaimana ia memperoleh informasi, kepada siapa ia menyampaikannya, melalui kanal apa, kapan, dan di bawah tekanan apa.

**Tindakan:** rekonstruksi rantai informasi:
- sumber informasi rute;
- waktu Bagus memperoleh informasi;
- apakah ia mengetahui rute lengkap atau sebagian;
- pihak yang menerima informasi;
- medium dan perantara;
- waktu penerima mengetahui;
- hubungan tekanan/ketakutan Bagus dengan keputusan membocorkan;
- bukti atau kesaksian yang memungkinkan pengakuan Bab 46 dipercaya atau diragukan.

**Status:** OPEN.

## 16. CDA-P0-07 — Pengungkapan ayah masih hidup

**Masalah:** Rangkaian petunjuk Bab 1–4, 42, 48, 53, dan 54 harus membedakan surat awal, surat kemudian, salinan, atau pesan yang berbeda. Tanpa pemisahan tersebut, pengungkapan ayah masih hidup dapat terasa bergantung pada informasi baru yang tidak ditanam.

**Urutan kerja yang tercatat dalam Mystery Ledger:** keraguan Bab 1–4; petunjuk Bab 42/48; konfirmasi Bab 53; motif Bab 54. Urutan ini perlu dipertahankan kecuali ada patch kanonis yang sah.

**Tindakan:** buat crosswalk setiap surat/pesan dengan Message ID, Evidence ID (bila fisik), Custody ID, tanggal, pembuat, pembawa, penerima, isi yang dapat diketahui, dan bab pertama kali dibaca/didengar oleh tiap POV.

**Status:** PROVISIONAL.

## 17. CDA-P0-08 — Penyerahan terbatas Bab 57–60

**Masalah:** Keputusan Jatmika untuk mengungkapkan atau menyerahkan sebagian kebenaran merupakan payoff moral utama. Mekanisme operasionalnya belum cukup spesifik untuk diuji.

**Tindakan:** tetapkan:
- versi dokumen yang diserahkan;
- apakah asli, salinan, kutipan, atau ringkasan;
- siapa penerima dan mengapa dipilih;
- isi yang disertakan dan bagian yang ditahan;
- siapa yang membuat salinan;
- siapa yang menyaksikan atau mengesahkan;
- custody sebelum dan sesudah penyerahan;
- risiko terhadap saksi/keluarga;
- jalur pesan dan pengetahuan para penerima;
- konsekuensi yang terlihat pada Bab 60.

**Status:** OPEN.

## 18. CDA-P0-09 — Kalender, waktu, dan kelayakan rute

**Masalah:** Timeline masih memakai fase relatif T0–T9. Fase relatif berguna untuk struktur, tetapi belum menggantikan tanggal kalender, jeda antarperistiwa, waktu tempuh, dan pemeriksaan simultanitas yang dibutuhkan untuk alibi dan perjalanan pesan.

Route Ledger menetapkan koridor utama, tetapi jarak dan durasi kanonis belum cukup terkunci untuk sertifikasi pergerakan.

**Tindakan:**
1. tetapkan tanggal kalender atau rentang tanggal dengan label kepastian;
2. pertahankan T0–T9 sebagai indeks fase bila masih berguna, tetapi tautkan ke tanggal;
3. buat rentang durasi rute, bukan angka presisi palsu;
4. periksa moda, medan, penyeberangan, cuaca, waktu berangkat, waktu tiba, istirahat, dan keterbatasan fisik;
5. uji apakah tokoh dapat berada di dua tempat dalam waktu yang sama;
6. uji apakah pesan dapat tiba sebelum penerima bertindak;
7. sinkronkan hasil ke Timeline, Route, Audit Jam, POV, Message, Custody, dan Scene Card.

**Status:** OPEN.

---

# BAGIAN V — TEMUAN P1 DAN P2

## 19. CDA-P1-01 — Identitas saksi samaran

**Masalah:** Identitas saksi samaran belum memiliki crosswalk final. Payoff Bab 51 masih provisional dan menyentuh beberapa bab terdahulu.

**Tindakan:** buat tabel identitas yang memuat identitas asli, nama samaran/alias, kapan alias digunakan, siapa yang mengetahui hubungan tersebut, sumber pengenalan, serta bab/adegan terkait. Pastikan tidak ada POV mengetahui identitas asli sebelum memperoleh jalur informasi.

**Bab/dokumen terkait:** Mystery, Character Matrix, Evidence, POV; Bab 17, 27, 30, 40, dan 51.

**Status:** OPEN.

## 20. CDA-P1-02 — Ketidakseragaman Message ID

**Masalah:** terdapat bentuk `MSG-01`/`MSG-02` pada satu register dan `MSG-001`/`MSG-002` pada Message Ledger.

**Tindakan:** tentukan satu format kanonis berdasarkan daftar ID pada dokumen pemilik dan PDC. Jangan melakukan *find-and-replace* tanpa memeriksa seluruh rujukan. ID lama harus dipetakan ke ID kanonis dan riwayatnya tetap terlacak.

**Status:** PROPOSED.

## 21. CDA-P1-03 — Klaim sejarah yang belum tertutup

Isu yang tetap perlu ditangani melalui Riset Sejarah dan Claim Register meliputi:

1. bunyi lengkap Resolutie Gouverneur-Generaal Buitenzorg tanggal 22 Agustus 1831 No. 1;
2. hubungan resolusi tersebut dengan pengangkatan Dipoyudo IV dan pemindahan pusat pemerintahan;
3. perbedaan tanggal keputusan, izin, dan perpindahan fisik pusat pemerintahan;
4. status administratif serta batas wilayah Banjar sekitar 1830;
5. identitas “Banjur” dalam inventaris laporan distrik 1830;
6. lokasi tepat pusat pemerintahan Banjarwatulembu;
7. nama, gelar, dan urutan pejabat lokal pada masa transisi;
8. bobot faktor banjir/luapan Serayu dibanding faktor lain;
9. rute, penyeberangan, dan kondisi jalan pada masa cerita;
10. detail sosial/material yang belum memiliki dukungan sumber sezaman.

**Aturan:** jangan mengubah daftar arsip atau keterangan katalog menjadi klaim tentang isi arsip yang belum dibaca. Jangan menggunakan peta 1910/1922 sebagai bukti langsung tata ruang 1831. Jangan menganggap “Banjur” otomatis berarti Banjar.

**Status:** OPEN.

## 22. CDA-P1-04 — Sertifikasi Scene Card

Scene Card Matrix belum boleh dianggap tersertifikasi menyeluruh hanya karena seluruh bab telah memiliki rancangan. Setiap kartu harus diuji terhadap standar Panduan Utama, setidaknya:
- waktu dan lokasi;
- POV dan pengetahuan awal;
- sumber informasi baru;
- benda, Evidence ID dan custody;
- Message ID dan jalur pesan;
- clue/secret ID dan payoff;
- tujuan, hambatan, aksi, konsekuensi dan exit beat;
- status sumber sejarah atau label fiksi.

**Tindakan:** jalankan audit regresi per bab setelah P0 yang memengaruhi bab tersebut ditutup. Catat status tiap Scene Card secara eksplisit.

**Status:** PROVISIONAL.

## 23. CDA-P1-05 — Lokasi sumber aktif

Panduan Utama menyatakan bahwa sumber dokumen proyek harus berada langsung di `/banjar/` Library. PDC mencatat lokasi tersebut sebagai folder aktif, tetapi inventaris audit awal belum mengonfirmasi Panduan Utama dan Riset Sejarah sebagai dua file langsung di folder itu.

**Tindakan:** verifikasi inventaris Library dan selaraskan metadata PDC. Jangan mengubah isi atau status kedua sumber hanya karena lokasi belum sinkron. Bila dipindahkan/diunggah, pastikan satu versi aktif dan tidak menimbulkan duplikat.

**Status:** OPEN.

## 24. CDA-P2-01 — Harmonisasi metadata

Samakan format metadata minimum pada seluruh dokumen:
- nama file kanonis;
- versi;
- tanggal penyusunan/pembaruan;
- status;
- pemilik informasi;
- acuan induk;
- dokumen terkait;
- riwayat perubahan/patch;
- status audit terakhir.

Nama `000_evidance_register.md` dipertahankan sesuai nama kanonis yang tercatat. Jangan membuat `000_evidence_register.md` sebagai duplikat tanpa keputusan rename formal.

**Status:** PROPOSED.

---

# BAGIAN VI — KEPUTUSAN KANON YANG HARUS DILINDUNGI

## 25. Batas yang tidak boleh berubah sebagai efek samping audit

Audit ini tidak mengubah:
1. struktur dasar 5 bagian dan 60 bab;
2. periode cerita 1830–1835 dengan fokus dramatik utama pada 1833;
3. status *Serat Watu Lembu* sebagai manuskrip fiktif;
4. prinsip bahwa misteri diselesaikan melalui bukti, penalaran, tindakan manusia, dan konsekuensi;
5. batas antara fakta sejarah, interpretasi, dan fiksi;
6. prinsip bahwa ketidakpastian sejarah tidak boleh ditutup dengan klaim rekaan;
7. keputusan moral akhir Jatmika sebagai persoalan pengungkapan terbatas, bukan sekadar menemukan benda.

## 26. Jawaban misteri yang masih bersifat kerja/provisional

Catatan kerja yang harus tetap diuji terhadap bukti dan seluruh register:
- ayah Jatmika masih hidup dan kematiannya dipalsukan;
- Serat Watu Lembu merupakan manuskrip fiktif yang memuat catatan tanah, daftar saksi, dan perubahan pada salinan, bukan peta harta karun;
- Ki Wirasentika mengubah/mengarahkan sebagian identitas atau petunjuk, tetapi bukan dalang tunggal seluruh kejahatan;
- Bagus membocorkan informasi di bawah tekanan/ketakutan;
- Jatmika memilih pengungkapan terbatas.

Daftar ini **bukan pengesahan baru**. Status masing-masing tetap mengikuti Mystery Ledger dan keputusan kanonis yang memiliki jejak. Jangan menaikkan statusnya hanya karena dicantumkan dalam laporan audit.

---

# BAGIAN VII — CROSSWALK DEPENDENSI DAN URUTAN PATCH

## 27. Crosswalk perubahan

| Jika yang berubah | Dokumen wajib diperiksa | Uji utama |
|---|---|---|
| Plot, turning point, payoff | Master Plot, Timeline, Mystery, Character Matrix, POV, Evidence, Custody, Message, Route, Scene Card | Sebab-akibat, urutan clue, akses, pengetahuan, bukti |
| Tanggal/jam/peristiwa | Timeline, Master Plot, Route, Audit Jam, Message, Custody, POV, Scene Card | Urutan, durasi, simultanitas, alibi |
| Identitas/relasi/tujuan tokoh | Karakter, Character Matrix, POV, Mystery, Scene Card | Konsistensi kemampuan, motif, akses dan perubahan |
| Clue, teori, red herring, payoff | Mystery, Master Plot, Timeline, Evidence, POV, Scene Card | Petunjuk ditanam, sumber tersedia, payoff adil |
| Identitas/kondisi/autentikasi bukti | Evidence, Custody, Message, Mystery, POV, Timeline, Scene Card | Unit fisik, provenance, isi, status, akses |
| Pemegang/lokasi benda | Custody, Evidence, POV, Timeline, Scene Card | Tidak ada lompatan custody |
| Surat/kabar/pesan | Message, Evidence (jika fisik), Custody, POV, Timeline, Route, Scene Card | Pembuat, pengirim, pembawa, penerima, waktu, isi |
| Rute/moda/durasi | Route, Audit Jam, Timeline, Message, Custody, POV, Scene Card | Kelayakan perjalanan, alibi dan pengiriman informasi |
| Klaim sejarah/sumber | Riset Sejarah, Claim Register, Timeline, Master Plot, Scene Card | Kepastian dan batas fakta/fiksi |
| Perubahan Scene Card | Semua register yang disentuh adegan dan naskah bab | Kartu merefleksikan keputusan kanonis terbaru |

## 28. Urutan propagasi patch

Urutan minimal:
1. keputusan kanonis dan/atau sumber pemilik;
2. Master Plot/Timeline untuk perubahan plot atau waktu;
3. Character Matrix dan POV Knowledge Ledger;
4. Mystery Ledger;
5. Evidence Register dan Custody Ledger;
6. Message Ledger;
7. Route Ledger dan Audit Jam;
8. Scene Card Matrix;
9. naskah bab yang terdampak;
10. regression audit seluruh dependensi;
11. sertifikasi oleh pemilik proses.

Urutan dapat disesuaikan bila jenis patch memiliki sumber pemilik yang berbeda, tetapi semua dependensi harus diperiksa. Jangan menyatakan patch selesai hanya karena dokumen utama sudah diedit.

## 29. Format patch wajib

| Elemen | Isi minimum |
|---|---|
| Patch ID | ID unik sesuai konvensi PDC |
| Masalah | Gap, konflik, atau kemustahilan yang ditemukan |
| Sumber | Dokumen, ID, adegan, atau riset pendukung |
| Sebelum → sesudah | Keputusan eksplisit; jangan menyamarkan perubahan |
| Alasan | Logika cerita, sejarah, waktu, geografi, atau karakter |
| Bab/scene terdampak | Daftar lengkap |
| ID terdampak | TL, CL, EV, CU, MSG, RT, Scene ID, dan lainnya |
| Perubahan wajib | Seluruh dokumen yang harus diperbarui |
| Perubahan dilarang | Kanon yang tidak boleh berubah sebagai efek samping |
| Regression audit | Bab sebelum/sesudah dan semua referensi ID |
| Status | PROPOSED / APPROVED / REJECTED / CERTIFIED |

---

# BAGIAN VIII — RENCANA PENUTUPAN TEMUAN

## 30. Tahap kerja yang direkomendasikan

| Tahap | Fokus | Keluaran wajib | Gate kelulusan |
|---:|---|---|---|
| 1 | Konsolidasi sumber dan ID | Inventaris aktif; crosswalk ID; lokasi sumber terverifikasi | Tidak ada duplikasi sumber aktif atau ID ambigu |
| 2 | Penutupan misteri P0 | Keputusan tertulis untuk kematian kedua, ayah, Bagus, saksi samaran, payoff akhir | Setiap misteri memiliki sumber, urutan, dan status yang jelas |
| 3 | Rekonstruksi bukti dan pesan | Peta unit fisik, provenance, custody, message chain | Tidak ada benda/pesan muncul tanpa jalur |
| 4 | Kalender dan geografi | Timeline kalender, Route Ledger terukur, Audit Jam | Tidak ada simultanitas mustahil atau pesan tiba terlalu cepat |
| 5 | Regression audit Bab 1–60 | Scene Card diperiksa terhadap seluruh register | Semua P0 pada bab terkait tertutup; semua status tercatat |
| 6 | Sertifikasi | Laporan hasil, daftar residual risk, persetujuan pemilik dokumen | Bukti audit tersedia; tidak ada P0 terbuka pada lingkup sertifikasi |

## 31. Urutan kerja prioritas per kelompok

**Kelompok A — sumber dan pesan ayah:** CDA-P0-01, P0-02, P0-07.  
**Kelompok B — objek manuskrip dan peta:** CDA-P0-03, P0-04.  
**Kelompok C — peristiwa dan alibi:** CDA-P0-05, P0-06, P0-09.  
**Kelompok D — payoff moral akhir:** CDA-P0-08.  
**Kelompok E — konsistensi identitas dan sejarah:** CDA-P1-01 sampai P1-05.  
**Kelompok F — harmonisasi administratif:** CDA-P2-01.

Kelompok A dan B perlu diselesaikan sebelum audit penuh alur bukti. Kelompok C memerlukan hasil dari Timeline/Route/Message. Kelompok D bergantung pada hasil rekonstruksi objek dan pengetahuan. Kelompok E dan F dapat berjalan paralel sepanjang tidak mengubah kanon tanpa patch.

---

# BAGIAN IX — REGRESSION AUDIT BAB 1–60

## 32. Checklist wajib setiap bab

Untuk setiap bab, auditor harus memeriksa dan mencatat:

- [ ] Nomor bab, bagian, Scene ID dan versi kartu benar.
- [ ] Tanggal, jam, musim, dan urutan peristiwa konsisten dengan Timeline.
- [ ] Lokasi, rute, moda, jarak, dan durasi masuk akal.
- [ ] Tidak ada tokoh berada di dua tempat yang tidak mungkin secara simultan.
- [ ] POV hanya mengetahui informasi yang sudah diperoleh.
- [ ] Setiap informasi baru memiliki sumber dan waktu penerimaan.
- [ ] Identitas, usia, gelar, relasi, tujuan dan kemampuan tokoh konsisten.
- [ ] Setiap benda memiliki identitas unit dan kondisi yang jelas.
- [ ] Perpindahan benda memiliki pelaku, waktu, lokasi dan cara.
- [ ] Surat/pesan memiliki pembuat, pengirim, pembawa, penerima dan jalur.
- [ ] Clue telah ditanam sebelum payoff.
- [ ] Red herring memiliki dasar yang adil.
- [ ] Kesimpulan tokoh tidak melampaui bukti yang tersedia.
- [ ] Klaim sejarah memiliki sumber dan tingkat kepastian.
- [ ] Fakta, interpretasi, dan fiksi tidak tercampur.
- [ ] Konsekuensi adegan mengalir ke bab berikutnya.
- [ ] Patch terkait telah dipropagasikan ke seluruh dokumen pemilik.
- [ ] Status bab/adegan dicatat secara eksplisit.

## 33. Register progres per bagian

| Bagian | Bab | Fokus regression audit | Status |
|---|---:|---|---|
| I — Bayangan Masa Lalu | 1–12 | Kabar kematian ayah, surat awal, petunjuk awal, sumber pengetahuan Jatmika | BELUM DISERTIFIKASI |
| II — Jejak yang Hilang | 13–24 | Jaringan saksi, pergerakan, kebocoran rute Bagus Bab 23–24 | BELUM DISERTIFIKASI |
| III — Rahasia Tiga Dokumen | 25–36 | Identitas dan custody S-01/S-02/S-03, peta/fragmen/salinan, perubahan teori | BELUM DISERTIFIKASI |
| IV — Pengkhianat dari Masa Lalu | 37–48 | Kematian kedua Bab 41, petunjuk ayah Bab 42/48, pengakuan Bagus Bab 46 | BELUM DISERTIFIKASI |
| V — Kebenaran yang Terkubur | 49–60 | Saksi samaran Bab 51, konfirmasi ayah Bab 53, motif Bab 54, pengungkapan terbatas Bab 57–60 | BELUM DISERTIFIKASI |

**Catatan:** tabel ini adalah rencana dan status audit, bukan klaim bahwa setiap bab telah diperiksa baris demi baris.

---

# BAGIAN X — KRITERIA SERTIFIKASI DAN PENUTUP

## 34. Syarat sertifikasi dokumen

Dokumen ini baru dapat dinaikkan menjadi CERTIFIED setelah:

1. seluruh temuan P0 dalam lingkup audit memiliki keputusan dan bukti penutupan;
2. temuan P1 yang memengaruhi logika atau fakta telah ditangani;
3. seluruh ID lintas dokumen telah diperiksa dan dipetakan;
4. tanggal, rute, durasi, dan simultanitas telah diuji;
5. Scene Card Bab 1–60 telah melewati regression audit sesuai lingkup yang dinyatakan;
6. perubahan telah dipropagasikan ke dokumen pemilik;
7. tidak ada konflik terbuka yang disembunyikan;
8. residual risk dicatat dengan alasan dan dampak;
9. pemilik dokumen terkait menyetujui hasil pemeriksaan.

## 35. Kesimpulan akhir versi 1.0

1. Arsitektur dokumen sudah memadai sebagai kerangka kendali proyek.
2. Konsistensi operasional belum dapat dinyatakan tuntas.
3. Temuan paling berbahaya berada pada provenance pesan/surat, custody manuskrip, kematian kedua, kebocoran rute, pengungkapan ayah, penyerahan dokumen akhir, dan kalender/rute.
4. Klaim sejarah harus tetap mengikuti status sumber pada Riset Sejarah dan Claim Register; jangan mengisi kekosongan melalui kebutuhan plot.
5. Prioritas berikutnya adalah menutup gap P0, kemudian melakukan regression audit Bab 1–60.
6. Tidak ada perubahan kanon yang disahkan oleh laporan ini. Seluruh koreksi harus melalui patch formal dan persetujuan dokumen pemilik.

**Status keseluruhan:** `PROVISIONAL — NOT CERTIFIED`.

---

## LOG PERUBAHAN

| Versi | Tanggal | Perubahan | Status |
|---|---|---|---|
| 1.0 | 1 Januari 2027 | Penyusunan laporan audit integrasi awal, inventaris 16 dokumen, temuan prioritas, crosswalk dan rencana regression audit | PROVISIONAL |

**Akhir dokumen — `000_cross_document_consistency_audit.md`**


---

# ADDENDUM AUDIT INTEGRASI — PEMERIKSAAN ULANG INVENTARIS DAN KONSISTENSI
## Versi 1.1 — 1 Januari 2027

**Status:** `PROVISIONAL — NOT CERTIFIED`  
**Cakupan pemeriksaan ulang:** seluruh 16 dokumen aktif yang terdaftar langsung di `/banjar/` pada saat audit ini.  
**Metode tambahan:** pembacaan dokumen aktif, pemeriksaan metadata dan status, pencarian silang ID/adegan/ketergantungan, serta perbandingan terhadap temuan versi 1.0.  
**Batas:** ini merupakan audit isi terarah lintas dokumen. Ini belum merupakan verifikasi setiap baris dan setiap ID dari seluruh 16 dokumen, belum merupakan audit terhadap naskah bab final, dan tidak menyertifikasi adegan.

## 36. Perubahan cakupan dan koreksi inventaris

Pemeriksaan ulang Library `/banjar/` mengonfirmasi keberadaan 16 dokumen aktif berikut:

1. `000_panduan_utama.md`
2. `000_riset_sejarah.md`
3. `000_project_document_control.md`
4. `000_master_plot.md`
5. `000_timeline.md`
6. `000_karakter.md`
7. `000_karakter_matrix.md`
8. `000_pov_knowledge_ledger.md`
9. `000_mystery_ledger.md`
10. `000_claim_register.md`
11. `000_evidance_register.md`
12. `000_custody_ledger.md`
13. `000_message_ledger.md`
14. `000_route_ledger.md`
15. `000_audit_jam_per_jam_route_feasibility_bab_1-60.md`
16. `000_scene_card_matrix.md`

**Koreksi terhadap CDA-P1-05 versi 1.0:** Panduan Utama dan Riset Sejarah sekarang telah terkonfirmasi berada langsung di `/banjar/`. Temuan lokasi sumber aktif dinyatakan `CLOSED — VERIFIED` untuk inventaris saat audit ini. Penutupan ini hanya menyangkut lokasi file, bukan kebenaran atau sertifikasi isinya. PDC perlu mempertahankan daftar inventaris yang sama dan memeriksa ulang bila file dipindah/diubah.

## 37. Ringkasan hasil pemeriksaan ulang

| Area | Hasil pemeriksaan | Status |
|---|---|---|
| Otoritas dan batas kanon | Panduan Utama menetapkan hierarki, pemisahan fakta/interpretasi/fiksi, dan larangan menyelesaikan konflik diam-diam. PDC mengatur pemilik data dan propagasi perubahan. | `PASS WITH CONDITIONS` |
| Inventaris aktif | Enam belas dokumen inti teridentifikasi di `/banjar/`, termasuk kedua dokumen acuan. | `PASS` |
| Struktur novel | Lima bagian dan 60 bab konsisten menjadi kerangka makro. | `PASS — STRUCTURAL ONLY` |
| Plot dan timeline | Hubungan sebab-akibat dan urutan makro tersedia, tetapi kalender adegan dan sejumlah dependensi masih relatif/OPEN. | `OPEN` |
| Profil, akses, pengetahuan karakter | Dokumen profil, matriks, dan POV ledger tersedia; beberapa jalur pengetahuan masih bergantung pada pesan/bukti yang belum lengkap. | `OPEN` |
| Misteri dan payoff | CL serta red herring telah dipetakan, tetapi beberapa payoff penting masih `PLANTED`, `OPEN`, atau `HOLD`. | `OPEN / HOLD` |
| Identitas bukti dan custody | Register tersedia, tetapi S-01/S-02/S-03 serta beberapa unit surat/peta belum memiliki rantai fisik lengkap. | `OPEN / P0` |
| Pesan dan distribusi informasi | Message Ledger memiliki MSG-001 sampai MSG-015, tetapi jalur sumber/pembawa/penerima beberapa pesan belum selesai. | `OPEN / P0` |
| Rute dan jam | Lima koridor dan kerangka uji tersedia; jarak/durasi spesifik serta waktu keberangkatan/kedatangan belum terkunci. | `OPEN / P0` |
| Scene Card | Matriks 60 bab tersedia sebagai rancangan, bukan sertifikasi adegan. | `PROVISIONAL` |
| Klaim sejarah | Riset dan Claim Register menjaga ketidakpastian, tetapi sumber primer kunci belum diperiksa langsung. | `PROVISIONAL / SOURCE GAP` |

**Kesimpulan:** kelengkapan arsitektur dokumen baik; konsistensi operasional belum cukup untuk menyatakan seluruh cerita lolos audit. Dokumen tersedia, tetapi hubungan antar-ID dan urutan peristiwa yang menopang misteri inti masih memiliki lubang yang berdampak langsung.

## 38. Temuan tambahan dan koreksi status

### CDA-P1-05 — Lokasi sumber aktif

- **Status versi 1.0:** OPEN.
- **Hasil versi 1.1:** `CLOSED — VERIFIED`.
- **Dasar:** `000_panduan_utama.md` dan `000_riset_sejarah.md` kini tercantum sebagai file langsung di `/banjar/`.
- **Batas penutupan:** hanya memverifikasi keberadaan dan lokasi Library. Tidak berarti semua dokumen telah disinkronkan atau disertifikasi.

### CDA-P1-06 — Ketidakselarasan namespace Message ID dan Evidence cross-reference

**Prioritas:** P1, dengan subdampak P0 pada surat ayah/kabar kematian.

**Temuan:**
- `000_message_ledger.md` menggunakan `MSG-001` untuk kabar kematian ayah dan `MSG-002` untuk surat tulisan tangan ayah.
- `000_evidance_register.md` pada cross-reference EV-01/EV-02 masih merujuk `MSG-01` dan `MSG-02`, tanpa nol padding yang sama dan berisiko dibaca sebagai ID berbeda.
- Audit lama dan sejumlah rujukan turunannya memakai bentuk `MSG-001/MSG-002`; Evidence Register memakai `MSG-01/MSG-02`.
- `EV-01` dan `EV-02` adalah Evidence ID, bukan Message ID. EV-02 juga belum pasti merupakan benda fisik karena bentuk kabar kematian belum ditentukan.

**Dampak:** tautan silang dapat gagal, pembaca dapat menganggap ada pesan tambahan/ID ganda, dan kabar lisan berisiko keliru diperlakukan sebagai objek bukti fisik.

**Tindakan wajib:**
1. Pertahankan `MSG-001` sampai `MSG-015` sebagai format Message ID kanonis kecuali ada keputusan eksplisit lain.
2. Ubah cross-reference di Evidence Register menjadi `MSG-001` dan `MSG-002` bila memang mengacu pada dua pesan tersebut.
3. Jangan membuat Evidence ID untuk kabar lisan hanya untuk menyamakan struktur. Pertahankan EV-02 sebagai placeholder konseptual sampai bentuk fisiknya diputuskan; jika tidak ada objek fisik, hapus tautan sebagai objek melalui patch dan pindahkan klaim/kesaksian ke Message/POV.
4. Lakukan pencarian global atas `MSG-01`, `MSG-02`, dan semua varian sebelum menutup temuan.
5. Jangan mengubah nomor Evidence ID atau Custody ID sebagai efek samping koreksi Message ID.

**Status:** `OPEN — PATCH REQUIRED`.

### CDA-P1-07 — Keterangan ketersediaan Message Ledger yang usang

**Temuan:** `000_custody_ledger.md` menyebut `000_message_ledger.md (jika/ketika tersedia)`, padahal Message Ledger sekarang sudah menjadi dokumen aktif di `/banjar/` dan menjadi dependensi nyata dalam arsitektur PDC.

**Dampak:** metadata dependensi memberi kesan bahwa dokumen belum tersedia dan dapat membuat pembaca mengabaikan sinkronisasi pesan–objek.

**Tindakan:** ganti frasa kondisional itu dengan rujukan aktif tanpa mengubah isi substantif custody. Audit pula kalimat kondisional serupa di dokumen lain.

**Status:** `OPEN — METADATA PATCH`.

### CDA-P1-08 — Perbedaan skema identitas objek antara Evidence dan Custody

**Temuan:** Evidence Register menggunakan `EV-01` sampai `EV-04` sebagai entri awal; Custody Ledger memakai `CU-...`, `CE-...`, dan `CA-...` serta mencatat S-01/S-02/S-03 sebagai unit custody yang belum dimulai. Beberapa dokumen audit menyebut pasangan ID lama atau placeholder sebelum relasi Evidence–Custody final diputuskan.

**Dampak:** risiko menganggap Evidence ID, Custody ID, Custody Event ID, dan Custody Access ID sebagai satu jenis pengenal; risiko tautan ke objek yang salah.

**Tindakan:**
- Tetapkan crosswalk satu-ke-satu atau satu-ke-banyak yang eksplisit untuk setiap unit fisik.
- Pisahkan identitas konseptual manuskrip dari unit fisik lembar/bundel/salinan.
- Jangan mengarang pasangan EV–CU hanya berdasarkan kemiripan nama.
- Periksa semua rujukan `CU-001/CU-002` dalam audit versi 1.0 terhadap isi ledger terbaru sebelum menggunakannya sebagai tautan final.

**Status:** `OPEN — P0 untuk objek inti; P1 untuk harmonisasi skema`.

## 39. Temuan P0 yang dikonfirmasi ulang

| ID | Temuan | Bukti pemeriksaan ulang | Dampak | Status |
|---|---|---|---|---|
| CDA-P0-01 | Provenance surat ayah | MSG-002 belum menetapkan tanggal, pembuat/pengirim aktual, pembawa, penerimaan, serta relasi dengan MSG-011; EV-01 masih authentication-pending. | Pemicu cerita dan twist ayah belum dapat diaudit. | `OPEN` |
| CDA-P0-02 | Kabar kematian ayah | MSG-001 memerlukan sumber pertama, medium, pembawa, waktu, dan penerima; EV-02 belum dipastikan sebagai objek fisik. | Pengetahuan awal Jatmika dapat melampaui jalur yang tersedia. | `OPEN` |
| CDA-P0-03 | Tiga bagian Serat | CU-005/CU-006/CU-007 mencatat S-01/S-02/S-03 sebagai `PENDING`/`NOT-STARTED`; custody individual belum ada. | Bagian manuskrip dapat berpindah atau menyatu tanpa jejak. | `OPEN` |
| CDA-P0-04 | Peta, fragmen, salinan | Hubungan unit fisik dan parent/copy belum final pada Evidence/Custody. | Autentikasi dan inferensi peta tidak dapat diuji. | `OPEN` |
| CDA-P0-05 | Kematian kedua Bab 41 | Audit jam-per-jam dan Message Ledger masih menahan korban, sebab, waktu, lokasi, pelaku, saksi, bukti, dan jalur kabar. | Alibi, tuduhan, dan payoff tidak dapat diuji. | `HELD` |
| CDA-P0-06 | Kebocoran rute Bagus | MSG-005/MSG-013 belum menetapkan sumber rute, waktu Bagus mendapatkannya, penerima, medium, dan waktu kebocoran. | Pengakuan Bab 46 belum punya rekonstruksi yang dapat diverifikasi. | `OPEN` |
| CDA-P0-07 | Ayah hidup | MSG-002 vs MSG-011 belum diputuskan sebagai surat sama/berbeda/salinan; MSG-014 adalah penjelasan lisan, bukan bukti independen otomatis. | Twist dapat tampak muncul dari informasi baru yang tidak ditanam. | `PROVISIONAL — HOLD UNTIL CROSSWALK` |
| CDA-P0-08 | Pengungkapan terbatas Bab 55–60 | MSG-015 belum menetapkan bentuk, penerima, distribusi, isi yang dibuka/ditahan, dan kustodian salinan. | Konsekuensi akhir tidak terlacak. | `OPEN` |
| CDA-P0-09 | Kalender/rute | Timeline masih memakai fase relatif T0–T9; Route Ledger tidak mengunci jarak/durasi; audit per jam menyatakan NOT CERTIFIED. | Alibi dan simultanitas belum dapat dibuktikan. | `OPEN` |
| CDA-P0-10 | Pengejaran Bab 44 | Rute, posisi awal, jeda, dan pergerakan tokoh belum dapat dihitung terhadap alibi. | Risiko lompatan ruang-waktu. | `OPEN / HOLD` |

P0-01 sampai P0-09 dari versi 1.0 tetap berlaku. P0-10 dipisahkan agar pengejaran Bab 44 tidak tenggelam di bawah temuan kalender umum.

## 40. Audit silang sejarah dan batas faktual

Pemeriksaan ulang terhadap `000_riset_sejarah.md` dan `000_claim_register.md` menunjukkan bahwa dokumen riset mempertahankan beberapa batas penting:
- 18 Desember 1830 dipakai sebagai tanggal kerja pembentukan formal Karesidenan Banyumas dengan status kuat-sementara, bukan kepastian primer;
- 18 September 1830 dan 1 November 1830 tetap dicatat sebagai versi yang harus dibedakan dari tanggal besluit, pengangkatan, pelantikan, atau mulai bertugas;
- Resolutie 22 Agustus 1831 No. 1 belum tersedia sebagai teks primer yang telah dibaca;
- jumlah *regentschappen*, jumlah pejabat bupati, dan jumlah *afdelingen* tidak boleh disamakan;
- status Banjarwatulembu, identitas pejabat transisi, tanggal perpindahan fisik, dan alasan pemindahan pusat pemerintahan masih mengandung konflik historiografis;
- “Banjur” dalam inventaris distrik 1830 belum boleh otomatis disamakan dengan Banjar;
- laporan ANRI yang tercatat dalam inventaris membuktikan keberadaan arsip pada tingkat katalog, bukan isi yang belum dibaca;
- detail lokal mengenai Cultuurstelsel, pungutan, tanaman, kerja, pasar, wabah, dan kondisi desa tidak boleh diturunkan langsung dari konteks Jawa/Banyumas umum.

**Putusan:** Claim Register dan Riset Sejarah searah pada prinsip kehati-hatian, tetapi setiap adegan yang menggunakan klaim administratif atau sosial lokal tetap harus menunjuk Claim ID spesifik. Jangan menyederhanakan konflik tanggal/pejabat menjadi satu narasi final. Audit ini tidak melakukan verifikasi eksternal baru dan tidak menaikkan kelas kepastian klaim sejarah.

## 41. Pemeriksaan struktur lima bagian dan 60 bab

Struktur lima bagian/60 bab konsisten di Panduan Utama, Master Plot, Timeline, Mystery Ledger, POV Knowledge Ledger, Route Ledger, dan Scene Card Matrix. Kesamaan jumlah bab hanya menunjukkan keselarasan kerangka, bukan bahwa setiap adegan telah memiliki tanggal, lokasi, bukti, atau jalur pengetahuan yang lengkap.

Kelompok pemeriksaan regresi yang tetap wajib:

| Bagian | Bab | Fokus audit paling kritis | Status |
|---|---:|---|---|
| I — Bayangan Masa Lalu | 1–12 | MSG-001/002, surat ayah, kabar kematian, rute awal, sumber pengetahuan Jatmika | `NOT CERTIFIED` |
| II — Jejak yang Hilang | 13–24 | jaringan saksi, pesan dari selatan, pencurian, MSG-005 dan kebocoran rute | `NOT CERTIFIED` |
| III — Rahasia Tiga Dokumen | 25–36 | surat 1830, S-01/S-02/S-03, peta/fragmen/salinan, custody dan autentikasi | `NOT CERTIFIED` |
| IV — Pengkhianat dari Masa Lalu | 37–48 | kematian kedua Bab 41, surat Bab 42, pengakuan Ki, pengakuan Bagus Bab 46, petunjuk ayah | `NOT CERTIFIED` |
| V — Kebenaran yang Terkubur | 49–60 | saksi samaran, pertemuan ayah Bab 53, penjelasan Bab 54, halaman terakhir dan distribusi akhir | `NOT CERTIFIED` |

## 42. Rencana patch terurut

Patch berikut adalah rekomendasi; belum ada yang dianggap disetujui hanya karena tercantum di audit.

| Urutan | Patch usulan | Dokumen pemilik | Isi minimum | Dependensi |
|---:|---|---|---|---|
| 1 | `CDA-PATCH-01` — Message namespace | Evidence, Message, PDC | Seragamkan `MSG-001` dst.; validasi semua cross-reference | Tidak mengubah isi pesan |
| 2 | `CDA-PATCH-02` — surat dan kabar ayah | Message, Evidence, Custody, POV, Timeline | Pisahkan MSG-001/002/011; tentukan relasi EV-01/EV-02; sumber dan waktu pengetahuan | Bukti dan custody |
| 3 | `CDA-PATCH-03` — object family tree | Evidence, Custody, Mystery | Identitas unit S-01/02/03, peta, fragmen, salinan dan hubungan parent/copy | Tidak boleh mengasumsikan custody |
| 4 | `CDA-PATCH-04` — kematian kedua | Master Plot, Mystery, Timeline, Character Matrix, Evidence, Message, POV, Route, Scene Card | Korban, sebab, rentang waktu, tempat, kesempatan, saksi, bukti, kabar | P0 sebelum alibi |
| 5 | `CDA-PATCH-05` — kebocoran Bagus | Message, POV, Route, Timeline, Mystery | Sumber rute, waktu akses, kanal, penerima, tekanan, pengakuan | P0 sebelum payoff |
| 6 | `CDA-PATCH-06` — ayah dan saksi samaran | Mystery, Character Matrix, Evidence, Message, Custody, POV | Crosswalk identitas, surat, saksi, pertemuan, bukti independen | P0/P1 |
| 7 | `CDA-PATCH-07` — kalender dan rute | Timeline, Route, Audit Jam, Scene Card | Kalender relatif/absolut, rentang perjalanan, overlap dan alibi | P0 |
| 8 | `CDA-PATCH-08` — akhir cerita | Master Plot, Evidence, Custody, Message, POV, Scene Card | Halaman terakhir, siapa membaca, salinan, penerima, distribusi, biaya moral | P0 |
| 9 | `CDA-PATCH-09` — metadata | Custody, seluruh dokumen yang terdampak | Hapus keterangan kondisional yang usang; samakan versi/status/ID | P1/P2 |

## 43. Putusan kesiapan akhir versi 1.1

**Status keseluruhan: `PROVISIONAL — NOT CERTIFIED`.**

Yang lolos:
- inventaris 16 dokumen aktif di `/banjar/`;
- struktur lima bagian/60 bab sebagai kerangka;
- pembagian pemilik informasi secara konseptual;
- prinsip pemisahan fakta sejarah, klaim, interpretasi, dan fiksi;
- adanya register/ledger untuk plot, waktu, karakter, misteri, bukti, custody, pesan, rute, dan adegan.

Yang belum lolos:
- konsistensi namespace lintas ID pesan dan tautan bukti;
- provenance surat dan kabar kematian ayah;
- custody individual tiga bagian Serat serta relasi peta/fragmen/salinan;
- desain operasional kematian kedua dan alibi;
- jalur kebocoran rute Bagus;
- kalender dan rute jam-per-jam;
- identitas saksi samaran serta crosswalk petunjuk;
- distribusi dokumen/pesan pada pengungkapan akhir;
- sertifikasi Scene Card dan regresi seluruh 60 bab.

**Keputusan operasional:**
1. Jangan memulai drafting final untuk adegan yang bergantung pada P0-01 sampai P0-10.
2. Bab yang tidak bergantung pada gap P0 boleh dikembangkan sebagai draf terbatas dengan status provisional dan tanpa mengunci detail yang belum diputuskan.
3. Setiap patch harus dicatat pada PDC dan seluruh dokumen turunan diperiksa sesuai crosswalk.
4. Setelah patch prioritas 1–8 selesai, lakukan regression audit ulang per bagian dan per ID sebelum menyatakan bab atau dokumen `CERTIFIED`.
5. Audit versi 1.0 tetap dipertahankan sebagai baseline temuan; addendum 1.1 ini mengoreksi status inventaris dan menambahkan hasil pemeriksaan ulang. Jika ada perbedaan, gunakan status terbaru yang dinyatakan eksplisit dalam addendum ini.

## 44. Catatan versi

| Versi | Tanggal | Perubahan | Status |
|---|---|---|---|
| 1.0 | 1 Januari 2027 | Audit integrasi awal, inventaris, temuan P0/P1/P2, dan rencana tindak lanjut. | PROVISIONAL |
| 1.1 | 1 Januari 2027 | Pemeriksaan ulang 16 dokumen Library `/banjar/`; penutupan CDA-P1-05 terkait lokasi sumber aktif; penambahan temuan namespace MSG, metadata dependensi Message Ledger, crosswalk Evidence–Custody, serta penguatan P0 Bab 41/44. | PROVISIONAL — NOT CERTIFIED |

**Akhir dokumen — `000_cross_document_consistency_audit.md`**


# BAGIAN X — Addendum audit pasca PROVENANCE-PATCH-002

**Status addendum:** hasil audit terbaru; mengungguli temuan CDA-P0-01, CDA-P0-02, dan CDA-P0-07 yang ditulis sebelum patch.

| Temuan lama | Status baru | Putusan kanonis |
|---|---|---|
| CDA-P0-01 — provenance surat ayah | PROVENANCE CLOSED; METADATA OPEN | Satu surat `MSG-002`/`EV-01`/`CU-001`; Ayah → kurir titipan → Jatmika. Identitas kurir, waktu, rute, kondisi, dan autentikasi masih OPEN. |
| CDA-P0-02 — asal/medium kabar kematian | PROVENANCE CLOSED; SCENE METADATA OPEN | `MSG-001`/`EV-02` adalah kabar lisan; Ayah mengatur → perantara → Nyai Sembadra → Jatmika; `CU-002` NOT-APPLICABLE. |
| CDA-P0-07 — hubungan MSG-002/MSG-011 | IDENTITY CLOSED | `MSG-011` retired/merged into `MSG-002`; Bab 42 memeriksa surat yang sama. |

Nomor `MSG-01`/`MSG-02` pada versi lama Mystery Ledger dan audit lama wajib dibaca sebagai referensi pra-normalisasi; rujukan aktif yang berlaku adalah `MSG-001` dan `MSG-002`. `EV-01`/`EV-02` bukan Message ID. `EV-02` adalah representasi klaim lisan, bukan benda fisik. Temuan lain pada audit lama (custody manuskrip, kematian kedua, kebocoran Bagus, kalender/rute, dan pengungkapan akhir) tetap berlaku sesuai status masing-masing.

**Hasil audit ulang terbatas M-01:** PASS WITH OPEN METADATA. Tidak ada dua rantai provenance aktif yang bertentangan setelah propagasi ke Message, Evidence, Custody, POV, Timeline, Route, Mystery, Master Plot, Scene Card, dan Project Document Control.
