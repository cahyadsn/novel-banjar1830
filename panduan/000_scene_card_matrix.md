# 000 — Scene Card Matrix
## *Misteri Banjarwatulembu: Rahasia yang Dikubur Sungai Serayu*

**Jenis dokumen:** Matriks rancangan adegan dan kontrol kontinuitas Bab 1–60  
**Dokumen induk:** `000_panduan_utama.md`  
**Dokumen pasangan:** `000_master_plot.md`, `000_timeline.md`, `000_karakter_matrix.md`, `000_pov_knowledge_ledger.md`, `000_mystery_ledger.md`, `000_evidance_register.md`, `000_custody_ledger.md`, `000_message_ledger.md`, `000_route_ledger.md`, serta dokumen audit terkait.  
**Status keseluruhan:** PROVISIONAL — matriks rancangan awal; bukan sertifikasi adegan atau pengganti register kanonis.  
**Cakupan:** 5 bagian, 60 bab; latar 1830–1835 dengan fokus dramatik utama pada 1833.

---

## 0. Kedudukan dan batas penggunaan

Dokumen ini menerjemahkan struktur dramatik makro menjadi rancangan kerja per bab. Ia mengatur fungsi bab, fokus POV, rangkaian gerak dramatik, objek/pengetahuan yang perlu dilacak, serta pemeriksaan kontinuitas sebelum drafting.

Urutan otoritas tetap mengikuti hierarki dalam `000_panduan_utama.md`. Scene Card yang belum disertifikasi tidak boleh mengubah timeline, master plot, karakter, misteri, atau status bukti secara sepihak. Bila ditemukan pertentangan, buat conflict record; jangan menyelesaikannya diam-diam.

**Peringatan:** judul dan fungsi bab mengikuti struktur makro panduan utama. Rincian tanggal, jam, lokasi spesifik, moda, jarak, isi dokumen, identitas pelaku, dan urutan custody yang belum ditetapkan tidak diisi dengan tebakan. Tandai `OPEN` atau `SOURCE GAP` sampai register terkait memberi dasar.

## 1. Skala status

| Status | Arti operasional |
|---|---|
| `OPEN` | Belum dirancang atau belum ada keputusan memadai. |
| `PROVISIONAL` | Rancangan kerja tersedia, masih dapat berubah setelah sinkronisasi. |
| `CERTIFIED` | Lulus pemeriksaan prasyarat dan kontinuitas untuk drafting. |
| `LOCKED` | Adegan/bab dikunci; perubahan hanya melalui patch kanonis. |
| `HELD` | Ditahan karena masalah substantif P0 pada logika, bukti, pengetahuan, waktu, atau rute. |
| `REJECTED` | Versi adegan tidak berlaku; tidak boleh dipakai kembali tanpa keputusan baru. |

## 2. ID dan format pencatatan

- ID bab: `B01` sampai `B60`.
- ID adegan: `B01-S01`, `B01-S02`, dan seterusnya. Nomor adegan final ditetapkan setelah pemecahan bab disetujui.
- ID kontinuitas: `CT-Bxx-###`.
- ID isu/konflik: `CF-Bxx-###`.
- ID patch: `PATCH-SC-YYYY-NNN`.
- Satu bab dapat memiliki 2–5 adegan; jumlah final ditentukan oleh perubahan dramatik, bukan kuota.
- Setiap adegan harus mengubah tekanan, relasi, posisi, pemahaman, atau keputusan; adegan tidak wajib menambah petunjuk baru.

## 3. Template Scene Card per adegan

Salin template ini untuk setiap adegan yang akan ditulis. Jangan mengisi tanggal atau fakta sejarah yang belum didukung.

```markdown
### Bxx-Sxx — [Judul adegan]
- **Bab/urutan:**
- **Tanggal dan waktu:** [rujuk timeline; tingkat kepastian]
- **Lokasi:** [rujuk route/geography ledger; P/D/L/R bila relevan]
- **POV:**
- **Tujuan POV:**
- **Hambatan/tekanan:**
- **Aksi dan pilihan:**
- **Perubahan pada akhir adegan:**
- **Pengetahuan awal POV:** [POV knowledge ID]
- **Informasi baru:** [isi, sumber, waktu diterima, reliabilitas]
- **Bukti/benda:** [Evidence ID; kondisi; autentikasi]
- **Custody sebelum → sesudah:** [Custody ID; perpindahan dan saksi]
- **Pesan:** [Message ID; pembuat/pengirim/pembawa/penerima]
- **Clue/secret:** [Clue ID; tafsir awal; payoff]
- **Rute/pergerakan:** [Route ID; moda; durasi; risiko]
- **Sumber sejarah/fiksi:** [Claim ID atau label REKONSTRUKSI/FIKSI]
- **Dependensi:** [bab/adegan/register yang harus sudah terjadi]
- **Exit beat:** [pertanyaan, ancaman, keputusan, atau konsekuensi]
- **Risiko kontinuitas:**
- **Status:** OPEN / PROVISIONAL / CERTIFIED / LOCKED / HELD
```

## 4. Matriks rancangan per bab

**Catatan pembacaan:** ringkasan berikut adalah kerangka fungsi dan urutan dramatik, bukan prosa final. Fokus POV awalnya Jatmika kecuali perubahan POV disahkan melalui matriks karakter dan ledger pengetahuan.

### Bagian I — Bayangan Masa Lalu — Bab 1–12

#### B01 — Surat dari Banjarmangu

- **Fungsi dramatik:** Pemicu investigasi pribadi melalui dua kanal informasi yang berbeda: kabar lisan tentang kematian ayah dan satu surat fisik dari ayah.
- **POV:** Jatmika. Seluruh adegan dibatasi pada apa yang ia dengar, lihat, pegang, dan simpulkan.
- **Rangkaian adegan / beat wajib:**
  1. Jatmika menerima kabar kematian yang disampaikan Nyai Sembadra. Nyai menyatakan kabar itu sebagai informasi yang ia terima dari orang lain; ia tidak mengaku melihat jenazah, menyaksikan kematian, atau mengetahui sebab kematian.
  2. Secara terpisah, Jatmika menerima satu surat fisik dari kurir titipan ayah. Kurir surat bukan perantara yang membawa kabar kematian. Jangan gabungkan kedua jalur atau memberi satu pembawa dua fungsi.
  3. Jatmika mengenali tulisan sebagai tulisan ayah berdasarkan pengalaman pribadinya. Ini atribusi awal, bukan autentikasi final. Ia boleh memeriksa ciri yang familier, tetapi tidak boleh menyimpulkan ayah masih hidup saat surat diterima.
  4. Jatmika menimbang ketidakselarasan antara kabar lisan dan surat, lalu memutuskan pulang/menyelidiki. Motivasi pulang tidak boleh didasarkan pada pengetahuan bahwa kabar itu palsu.
- **Dialog — batas dan subteks:** Nyai memakai penanda hearsay (“kabar yang sampai kepadaku”, “orang itu mengatakan”), bukan bahasa saksi mata (“aku melihat”, “aku tahu ia telah mati”). Jatmika boleh bertanya siapa yang menyampaikan kabar dan kapan, tetapi jawaban rinci tetap OPEN jika belum ditetapkan. Kurir hanya menyerahkan surat; jangan membuatnya menjelaskan kabar kematian atau mengungkap identitas/peran perantara rumor.
- **Contoh fungsi dialog (bukan teks wajib):** “Nyai melihat sendiri?” — “Tidak. Aku menyampaikan apa yang kudengar.” Respons Jatmika menunjukkan ia belum menerima kabar itu sebagai bukti.
- **Bukti/pesan:** `MSG-001` / `EV-02` = kabar lisan; `CU-002` = NOT-APPLICABLE untuk custody fisik. `MSG-002` / `EV-01` / `CU-001` = satu surat fisik (`OBJ-LETTER-01`).
- **Custody:** Ayah → kurir titipan → Jatmika. Setelah diterima, Jatmika menjadi kustodian; lokasi penyimpanan berikutnya tetap OPEN. Jangan menciptakan surat kedua, salinan, atau penyerahan tambahan.
- **Pengetahuan akhir Jatmika:** rumor (`R`) bahwa ayah dikabarkan meninggal; `K` bahwa ia menerima surat dan mengenali tulisan sebagai tulisan ayah; belum `K` bahwa ayah hidup atau bahwa ayah mengatur rumor.
- **Larangan:** jangan menulis kematian sebagai fakta objektif; jangan menjadikan Nyai saksi; jangan menyamakan kurir surat dengan perantara rumor; jangan mengautentikasi tulisan secara final; jangan menambahkan detail jenazah, sebab kematian, tanggal/jam, atau rute yang belum diputuskan.
- **Dependensi:** `MSG-001`, `MSG-002`, `EV-01`, `EV-02`, `CU-001`, `CU-002`, `M-01`, `PK-01`, `CL-02/CL-06`; sinkron dengan Timeline dan Route Ledger.
- **Exit beat:** Jatmika pulang bukan karena tahu ayah hidup, melainkan karena kabar yang belum terbukti dan surat yang menimbulkan pertanyaan tidak dapat ia abaikan.
- **Status:** `PROVISIONAL — provenance role synchronized; scene metadata OPEN`.

#### B02 — Jalan Menuju Banjar Lama

- **Fungsi dramatik:** Perjalanan dan pengenalan dunia cerita.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Perjalanan pulang memperlihatkan perubahan sosial serta lanskap yang mengantar Jatmika ke wilayah asal.
- **Kontinuitas kritis:** Rute, moda, durasi, cuaca, penyeberangan, dan titik singgah wajib cocok dengan route ledger; hindari jalan modern yang belum terbukti.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B03 — Rumah yang Tidak Berpenghuni

- **Fungsi dramatik:** Menetapkan ancaman dan ruang investigasi.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Rumah ayah ditemukan kosong dengan tanda bahwa seseorang telah memeriksa tempat itu.
- **Kontinuitas kritis:** Bedakan kerusakan lama dan baru; catat siapa masuk, akses pintu, benda yang berpindah, dan siapa kustodian setelah pemeriksaan.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B04 — Frasa yang Telah Ditemukan

- **Fungsi dramatik:** Mengubah petunjuk tertulis menjadi pertanyaan yang dapat diuji, tanpa memberi jawaban prematur.
- **POV:** Jatmika.
- **Rangkaian adegan / beat wajib:** Jatmika membaca lebih teliti surat fisik yang sama yang diterimanya pada Bab 1 (`MSG-002` / `EV-01` / `CU-001`). Ia mengisolasi frasa minimum yang telah dikunci — sesuatu telah “ditemukan” — lalu membandingkan kemungkinan rujukannya dengan pengetahuan yang benar-benar ia miliki. Ia belum dapat memastikan apa yang ditemukan, siapa penemunya, kapan penemuan terjadi, atau apakah frasa itu membuktikan ayah masih hidup.
- **Dialog — batas dan subteks:** Jika Jatmika membacakan frasa kepada orang lain, catat siapa hadir dan bagian yang benar-benar didengar. Dialog harus menyampaikan ketidakpastian, bukan mengubah frasa menjadi penjelasan lengkap. Tokoh lain tidak boleh mengetahui isi surat hanya karena Jatmika memegangnya.
- **Pembedaan pesan wajib:** Surat yang dibaca Jatmika adalah `MSG-002`/`EV-01`/`CU-001`. Jumlah barisnya tidak ditetapkan. `MSG-003` adalah pesan/surat tujuh baris yang tidak sampai kepada tujuan dan merupakan jalur terpisah; B04 tidak menampilkan, mengutip, atau mengungkap isi `MSG-003`.
- **Keputusan konflik:** Judul B04 diganti dari “Tujuh Baris Tulisan” menjadi “Frasa yang Telah Ditemukan” agar judul tidak menyiratkan bahwa surat ayah memiliki tujuh baris atau bahwa Jatmika membaca `MSG-003`. Konflik identitas pesan ditutup; rincian `MSG-003` tetap OPEN P0 pada Message Ledger dan tidak menahan B04 selama adegan dibatasi pada `MSG-002`.
- **Bukti/custody:** Tetap satu objek `EV-01` / `CU-001`; pembacaan ulang bukan custody event baru. Catat akses fisik sesuai Custody Ledger.
- **Pengetahuan akhir Jatmika:** `K` atas frasa yang benar-benar dibaca; `T` atas rujukannya. Ia belum tahu ayah hidup, lokasi ayah, atau mekanisme pemalsuan kematian.
- **Dependensi:** `MSG-002`, `EV-01`, `CU-001`, `CL-01`, `CL-02`, `CL-04`, `PK-03`; `MSG-003` tidak menjadi dependensi isi/aksi B04. Sinkron dengan Message, Evidence, Custody, POV Knowledge, Mystery, dan Timeline Ledger.
- **Exit beat:** satu frasa yang tampak sederhana kini menjadi pertanyaan investigatif, tetapi dua kemungkinan makna tetap terbuka.
- **Status:** `PROVISIONAL — MSG-003 identity conflict CLOSED; scene metadata and exact access details OPEN`.

#### B05 — Keris Watu Lembu

- **Fungsi dramatik:** Memperkenalkan objek petunjuk dan tafsir keliru.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Tanda pada keris tidak cocok dengan cerita keluarga dan membuka kemungkinan fungsi lain.
- **Kontinuitas kritis:** Asal, pemilik, kondisi, tanda, dan akses pemeriksaan keris harus jelas; simbol tidak boleh diberi makna pasti tanpa bukti.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B06 — Lelaki di Balik Kabut

- **Fungsi dramatik:** Meningkatkan ancaman personal.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Jatmika merasa diikuti seseorang, tetapi belum dapat memastikan identitas atau maksudnya.
- **Kontinuitas kritis:** POV hanya boleh menyatakan apa yang terlihat/didengar; jangan memastikan pelaku jika identifikasi belum sah.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B07 — Saksi yang Menghilang

- **Fungsi dramatik:** Membuat absensi menjadi petunjuk.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Saksi yang dijanjikan pertemuan tidak hadir dan meninggalkan beberapa kemungkinan penjelasan.
- **Kontinuitas kritis:** Siapa membuat janji, kapan, lewat pesan apa, siapa mengetahui jadwal, dan apakah saksi benar-benar mengonfirmasi.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B08 — Ki Wirasentika

- **Fungsi dramatik:** Memperkenalkan mentor dan sumber pengetahuan.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Ki Wirasentika menawarkan bantuan membaca catatan, sekaligus membangun ketergantungan dan pertanyaan tentang motifnya.
- **Kontinuitas kritis:** Batasi pengetahuan mentor pada sumber yang dimilikinya; bantuan tidak otomatis membuktikan kejujuran atau akses ke semua dokumen.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B09 — Nama yang Dihapus

- **Fungsi dramatik:** Menanam misteri identitas.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Jatmika menemukan nama yang hilang dari salinan daftar dan mulai membandingkan bentuk dokumen.
- **Kontinuitas kritis:** Tentukan versi daftar, pembuat salinan, waktu penghapusan, autentikasi, serta siapa pernah melihat versi lain.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B10 — Jejak di Tepi Sungai

- **Fungsi dramatik:** Menghubungkan bukti dengan geografi.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Peta mengarah ke tempat di tepi sungai yang mungkin berubah akibat aliran air.
- **Kontinuitas kritis:** Lokasi adalah rekonstruksi sampai ada dasar; jangan menyamakan peta modern dengan lanskap 1830-an.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B11 — Malam Berdarah

- **Fungsi dramatik:** Eskalasi fisik dan konsekuensi.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Serangan terjadi setelah penemuan catatan kedua; investigasi berubah menjadi ancaman nyata.
- **Kontinuitas kritis:** Urutan kejadian, posisi tokoh, luka, saksi, kesempatan, benda yang dibawa, dan alibi harus diaudit.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B12 — Peta yang Terbelah

- **Fungsi dramatik:** Titik balik Bagian I.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Bagian pertama peta ditemukan; Jatmika menghubungkan kabar ayah, dokumen, dan kemungkinan orang yang masih hidup.
- **Kontinuitas kritis:** Catat provenance peta, bagian hilang, custody, clue ID, serta alasan kesimpulan belum final.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.


### Bagian II — Jejak yang Hilang — Bab 13–24

#### B13 — Perempuan dari Desa Seberang

- **Fungsi dramatik:** Memperluas jaringan dan agensi Sekar.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Sekar menawarkan informasi yang tidak dimiliki Jatmika dan menetapkan syarat keterlibatannya.
- **Kontinuitas kritis:** Sekar harus punya tujuan dan sumber informasi sendiri; jelaskan bagaimana ia mengetahui hal yang disampaikan.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B14 — Catatan Sang Juru Tulis

- **Fungsi dramatik:** Menguji salinan dan reliabilitas dokumen.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Jatmika dan Sekar membandingkan dua salinan untuk menemukan perbedaan yang bermakna.
- **Kontinuitas kritis:** Bedakan naskah asli, salinan, penyalin, tanggal, bahan, dan kesalahan; hasil perbandingan tidak otomatis mengautentikasi dokumen.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B15 — Rumah di Tengah Hutan

- **Fungsi dramatik:** Kegagalan pencarian dan jejak yang tertinggal.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Tempat persembunyian telah dikosongkan, tetapi keadaan tempat memberi petunjuk tentang penghuni sebelumnya.
- **Kontinuitas kritis:** Lokasi, akses, lama ditinggalkan, jejak yang masih mungkin bertahan, dan siapa pertama kali menemukan tempat.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B16 — Tanda pada Pohon Tua

- **Fungsi dramatik:** Mengoreksi tafsir simbol.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Simbol ternyata menjadi penanda lokasi atau kategori, bukan lambang keluarga.
- **Kontinuitas kritis:** Makna baru harus didukung pembandingan; pastikan simbol telah ditanam sebelumnya dan tafsir lama tetap masuk akal.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B17 — Orang-Orang Tanpa Nama

- **Fungsi dramatik:** Memperbesar taruhan sosial misteri.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Daftar saksi memperlihatkan identitas yang disamarkan dan kemungkinan adanya pihak yang dilindungi.
- **Kontinuitas kritis:** Jangan menganggap daftar sebagai catatan sejarah asli; jelaskan status artefak fiksi, asal, tujuan, dan batas inferensi.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B18 — Utusan dari Selatan

- **Fungsi dramatik:** Ancaman melalui pesan.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Pesan memperingatkan mereka agar berhenti menyelidiki.
- **Kontinuitas kritis:** Message ledger wajib memuat pembuat, pembawa, rute, waktu, penerima, isi yang diketahui, dan kemungkinan pesan palsu.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B19 — Malam di Penginapan

- **Fungsi dramatik:** Pencurian dan manipulasi bukti.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Satu dokumen dicuri, tetapi salinan palsu tertinggal untuk menyesatkan penyelidik.
- **Kontinuitas kritis:** Rantai custody sebelum/sesudah pencurian; siapa punya akses kamar; pembaca harus diberi petunjuk adil tentang salinan palsu.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B20 — Rahasia dalam Sumur

**Fungsi dramatik:** Penemuan material yang mengubah arah penyelidikan. Kehilangan EV-09 dari B19 menjadi konsekuensi aktif: Jatmika memperketat akses, tidak menyamakan EV-10 dengan dokumen yang hilang, dan tidak menganggap EV-11 sebagai pengganti EV-09.

**POV:** Jatmika. Pengetahuan dibatasi pada seed visual CL-14 yang ia lihat di B16, proses recovery, dan satu gugus kata yang benar-benar terbaca.

**Status:** `CERTIFIED FOR DRAFTING — BOUNDED FIC-R STAGING`; bukan sertifikasi provenance historis atau rute regional.

#### B20-S01 — Menelusuri Petunjuk ke Sumur

- **Urutan/fungsi:** setelah B19-S03. EV-09 tetap `MISSING`; EV-10 bukan pengganti dan bukan sumber petunjuk sumur.
- **Sumber lead:** ingatan Jatmika atas torehan pendek sekunder di bawah tanda utama CL-14 pada pohon tua B16. Torehan menghadap jalur menurun menuju sumber air lama di kaki lereng. Ini seed editorial `FIC-R`, bukan tradisi lokal atau bukti historis.
- **Waktu:** setelah B19; tanggal dan jam absolut tetap OPEN.
- **Lokasi:** `WELL-B20-01` ditetapkan secara editorial sebagai sumur fiktif di kaki lereng kawasan cerita Banjarmangu (`FIC-R`). Ini jangkar regional fiktif untuk kesinambungan B21, bukan nama desa, koordinat, atau toponim historis.
- **POV/tujuan:** Jatmika menguji petunjuk visual yang ia ingat; Sekar mendampinginya dan membantu mengamati jalur. Keduanya belum mengetahui siapa pembuat tanda atau siapa yang pernah mengakses sumur.
- **Hambatan:** jalur hanya memberi dasar untuk menguji sumber air lama; tidak membuktikan adanya benda tersimpan atau provenance wadah.
- **Aksi/blocking:** Jatmika dan Sekar mengikuti jalur menurun yang ditandai secara visual dalam staging. Mereka mencapai bibir sumur `WELL-B20-01` di kaki lereng kawasan cerita Banjarmangu (`FIC-R`). Jangan menambahkan koordinat, nama desa nyata, atau ETA B20.
- **Pengetahuan:** Jatmika mengetahui bahwa torehan B16 dapat mengarah ke sumber air lama; ia belum mengetahui adanya EV-11. Sekar mengetahui jalur dan pemeriksaan melalui kehadiran langsung. Bagus tidak hadir.
- **Bukti/custody:** belum ada recovery pada scene ini. EV-09/CU-013 tetap `MISSING`; EV-10/CU-014 tetap terpisah.
- **Exit:** Jatmika memutuskan memeriksa sumur dari bibirnya; metode recovery ditampilkan pada B20-S02.
- **Status:** `PASS — LEAD SOURCE BOUNDED FIC-R`.

#### B20-S02 — Penemuan Wadah

- **Urutan/fungsi:** setelah B20-S01 menetapkan sumur sebagai lokasi pemeriksaan.
- **Waktu:** waktu recovery dan waktu penempatan wadah tetap UNKNOWN; tanggal/jam absolut OPEN.
- **Lokasi/staging:** `WELL-B20-01`, label produksi fiktif. Jatmika tetap di bibir sumur; ia mengangkat satu paket tertutup menggunakan tali dan kait sederhana. Tidak ada tokoh yang turun ke sumur. Ini `STAGING-REKONSTRUKSI FIC-R`.
- **POV/tujuan:** Jatmika menemukan dan mengamankan satu paket komposit EV-11/CU-015 tanpa menyimpulkan asal, usia, atau maknanya.
- **Hambatan:** kondisi sumur, kedalaman, material wadah, segel, kelembapan, kerusakan, dimensi, dan jumlah fragmen tidak ditetapkan.
- **Aksi/blocking:** Jatmika menangani dan mengambil paket; Sekar menyaksikan dari area bibir sumur. Sekar tidak menyentuh paket. Tidak ada alat atau teknik tambahan.
- **Pengetahuan:** Jatmika dan Sekar mengetahui hanya bahwa satu wadah tertutup berisi kelompok fragmen ditemukan. Pembuat, penempat, waktu, tujuan penyimpanan, dan akses pra-B20 tetap UNKNOWN.
- **Bukti/custody:** `CE-008` — Jatmika recovery/discoverer dan physical custodian. `CU-015` mengelola satu paket komposit. EV-11 tidak dipisah menjadi unit anak. Sekar saksi, bukan kustodian.
- **Exit:** paket tetap di bawah custody Jatmika dan dibawa ke pemeriksaan B20-S03; lokasi penyimpanan berikutnya belum ditetapkan.
- **Status:** `PASS — EV-11/CU-015 AND CE-008 CONSISTENT`.

#### B20-S03 — Pembacaan Awal Potongan Kertas

- **Urutan/fungsi:** setelah recovery dan sebelum handoff naratif B21.
- **Waktu/lokasi:** setelah B20-S02; waktu dan tempat pemeriksaan rinci OPEN.
- **POV/tujuan:** Jatmika memisahkan pembacaan langsung dari hipotesis mengenai fungsi fragmen.
- **Hambatan:** bagian teks lain tidak lengkap/tidak terbaca; bahasa/aksara asli, ejaan diplomatik, bahan, jumlah, urutan fragmen, usia, dan penulis tidak ditetapkan.
- **Aksi/blocking:** Jatmika sendiri membuka paket dan membaca hanya gugus kata `“… watu cacah ing punggung tanah …”` (transkripsi kerja ternormalisasi, `FIC-R`). Tidak ada pembacaan langsung oleh Sekar. Tidak ada kutipan tambahan.
- **Pengetahuan:** Jatmika boleh mengajukan hipotesis bahwa fragmen berkaitan dengan catatan batas/tanah dan penanda batu di bentang tinggi. Ia tidak mengetahui nama tempat, arah, jarak, pemilik, penulis, tanggal, atau hubungan dengan S-01/Serat Watu Lembu. Tidak ditetapkan bahwa ia membacakan isi kepada Sekar.
- **Bukti/custody:** `CA-009` — Jatmika sole reader. Paket tetap satu unit EV-11/CU-015 di bawah custody Jatmika setelah pemeriksaan. Lokasi penyimpanan berikutnya tetap OPEN.
- **Exit/transisi B20→B21:** gugus kata memunculkan pertanyaan untuk mencari pembanding penanda batu pada bentang tinggi. Ini handoff investigatif/tematik saja, bukan nama tujuan atau rute.
- **Status:** `PASS — BOUNDED CONTENT / ACCESS / CUSTODY`.

**Regression boundary B19→B20:** EV-09/CU-013 tetap `MISSING`; EV-10/CU-014 tetap terpisah; pencuri dan pembuat tiruan tetap `UNKNOWN`; tidak ada hubungan kausal pencurian dengan sumur; tidak ada provenance pra-penemuan, tanggal/jam, toponim, koordinat, jarak, moda, atau ETA baru.

#### B22 — Kesaksian Mbah Kertawana

- **Fungsi dramatik:** Konflik antara ingatan dan arsip.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti (keputusan pengarang FIC-R):** versi catatan yang diakses Jatmika menyajikan daftar saksi seolah dibacakan utuh; Mbah mengingat jeda dan setidaknya satu nama tertulis yang tidak terdengar dibacakan. Ia tidak dapat menyebut nama atau sebab jeda.
- **Kontinuitas kritis:** pisahkan klaim FIC-R dari fakta sejarah; catat sumber ingatan dan batas klaim. Jangan menambahkan usia saat peristiwa, tanggal, tempat, nama, pelaku, atau alasan yang belum ditetapkan.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `SUPERSEDED BY B22-TESTIMONY-CONTENT-DECISION-001`.

#### B22 — Kesaksian Mbah Kertawana

**Status:** `ACCESS AND TESTIMONY CONTENT DECIDED — FIC-R / PAYOFF AND CERTIFICATION OPEN`  
**POV:** Jatmika terbatas. Informasi Mbah hanya masuk sebagai ucapan yang didengar Jatmika; narasi tidak boleh menyatakan isi ingatan sebagai fakta objektif.  
**Lokasi pertemuan:** keputusan staging kreatif `FIC-R`: ruang terbuka bersama yang netral di lingkungan permukiman, bukan rumah Mbah, bukan LOC-B21-01, dan bukan WELL-B20-01. Tidak diberi nama/toponim, pemilik, alamat, atau koordinat; tidak menjadi klaim geografi/sejarah.  
**Waktu:** sesudah B21 dalam urutan bab; tanggal, jam, dan durasi kalender tetap `OPEN`.  
**Akses:** Jatmika mendekati Mbah secara langsung ketika berpapasan di ruang bersama tersebut; tidak ada penghubung, undangan tertulis, hubungan lama, atau janji sebelumnya. Jatmika memperkenalkan diri dan menjelaskan tujuan terbatasnya untuk menguji ketidakselarasan, bukan meminta Mbah mengesahkan teori. Mbah secara sukarela menyetujui percakapan singkat dengan batas bahwa ingatannya tidak lengkap. Ini alasan situasional yang diciptakan pengarang, bukan riwayat atau motif historis Mbah.  
**Kehadiran:** hanya Jatmika dan Mbah berada dalam percakapan kesaksian; Sekar dan Bagus bukan pendengar INF-05. Keberadaan orang lain di sekitar ruang publik tidak ditetapkan dan tidak menjadi sumber kesaksian.  
**Bukti lisan:** `INF-05` (kesaksian lisan; bukan pesan fisik). Tidak ada EV-12 yang terdaftar dalam Evidence Register dan tidak boleh diasumsikan ada rekaman/catatan kesaksian.

#### B22-S01 — Membuka Pertemuan dan Menguji Akses

- **Fungsi dramatik:** menetapkan batas percakapan dan memeriksa sumber pengetahuan sebelum Jatmika memperlakukan ucapan Mbah sebagai petunjuk.
- **Beat:** Jatmika membuka percakapan dan, bila jawaban tersedia, memilah setiap pernyataan Mbah ke dalam pengalaman pribadi (`SRC-MEM`), cerita yang diterima (`SRC-HEARSAY`), tafsir belakangan (`SRC-RETRO`), atau sumber yang belum dapat dipastikan (`SRC-UNCERTAIN`). Pertanyaan Jatmika tidak mengharuskan Mbah memiliki pengalaman langsung; jawaban yang tidak jelas tetap tidak diklasifikasikan.
- **Staging kreatif FIC-R:** Jatmika berpapasan dengan Mbah di ruang terbuka bersama yang netral di lingkungan permukiman. Ia memperkenalkan diri dan meminta percakapan langsung; tidak ada penghubung, undangan tertulis, relasi lama, atau janji. Mbah menerima secara sukarela untuk percakapan singkat setelah tujuan Jatmika dijelaskan.
- **Batas:** ruang ini tidak diberi nama/toponim/pemilik/alamat/koordinat. Jangan mengubahnya menjadi rumah Mbah, LOC-B21-01, atau WELL-B20-01. Tidak ada riwayat, motif personal, atau fakta historis Mbah yang ditambahkan. Tanggal/jam/durasi tetap `OPEN`.
- **POV:** Jatmika hanya mengetahui jawaban yang benar-benar diucapkan dan perilaku yang diamati. Ia tidak boleh mengisi jawaban Mbah melalui narasi batin atau pengetahuan pengarang.
- **Custody:** tidak ada objek baru yang diserahkan atau diterima. EV-11 tetap pada Jatmika.
- **Exit:** percakapan memiliki pagar sumber dan keterbatasan; tidak diwajibkan menghasilkan riwayat peristiwa atau klaim langsung yang belum memiliki jangkar.

#### B22-S02 — Kesaksian yang Berbeda dari Arsip

- **Fungsi dramatik:** menghadirkan konflik ingatan–catatan tanpa memenangkan salah satu versi.
- **Beat WIT-B22-01:** Mbah menyatakan ada setidaknya satu detail dalam ingatannya yang tidak selaras dengan catatan. Detail, objek/peristiwa, redaksi klaim, dan isi catatan pembanding tidak disebutkan atau disimpulkan oleh kartu ini.
- **Beat WIT-B22-02:** Jatmika memperlakukan satu detail sebagai pertanyaan yang mungkin diuji silang. Detail ini tidak otomatis merupakan detail kedua yang berbeda dari WIT-B22-01, tidak otomatis mendukungnya, dan tidak memberikan hasil autentikasi.
- **Beat WIT-B22-03:** batas bahwa ingatan Mbah bersifat parsial dipertahankan sebagai pagar epistemik. Jangan membuat kutipan, alasan lupa, kondisi kesehatan, trauma, usia, atau riwayat yang menjelaskan keterbatasan tersebut.
- **Pencatatan proposisi:** untuk tiap klaim yang kelak benar-benar diucapkan, catat redaksi secukupnya, kategori sumber jika dapat dipastikan, kondisi pengamatan jika dinyatakan, jarak waktu hanya jika dapat dihitung dari jangkar, tingkat keyakinan hanya jika diungkapkan, dan peluang uji silang yang nyata. Kolom yang tidak didukung tetap `UNKNOWN/OPEN`; jangan memaksa kelengkapan.
- **Bahasa narasi:** gunakan atribusi seperti “Mbah mengatakan” atau “menurut ingatannya”; jangan mengubah ucapan menjadi fakta objektif.
- **POV:** Jatmika mengetahui adanya ketidakselarasan dan pertanyaan yang perlu diperiksa, bukan bahwa arsip salah, Mbah benar/berbohong, atau suatu konspirasi terbukti.
- **Exit:** satu pertanyaan pemeriksaan tetap terbuka untuk pembandingan berikutnya; tidak ada jawaban final atau detail baru.

#### B22-S03 — Uji Reliabilitas dan Konsekuensi

- **Fungsi dramatik:** memperlihatkan disiplin Jatmika dalam menilai batas kesaksian; memisahkan evaluasi kesaksian dari rantai kebocoran pasca-pertemuan.
- **Beat:** Jatmika mengulang secara netral hanya bagian yang benar-benar ia dengar, lalu menguji apakah sumber, batas, atau tingkat kepastian klaim telah dijelaskan. Jika tidak dijelaskan, ia mencatatnya sebagai tidak diketahui, bukan mengisi kekosongan. Ia tidak menyimpulkan reliabilitas final.
- **Batas sumber:** jangan menyajikan jarak waktu, kondisi pengamatan, konsistensi versi, pengaruh hearsay, atau keyakinan sebagai fakta adegan kecuali Mbah benar-benar menyatakannya dan ada jangkar untuk mencatatnya. Tidak ada skor reliabilitas numerik.
- **Kehadiran:** keputusan staging kreatif menetapkan hanya Jatmika sebagai pendengar INF-05; Sekar dan Bagus tidak berada dalam percakapan kesaksian. Orang lain di sekitar ruang bersama tidak ditetapkan sebagai pendengar atau sumber informasi.
- **Pasca-pertemuan:** setelah pertemuan B22, Bagus terpisah untuk mengambil air, diancam laki-laki tak dikenal, lalu membocorkan secara lisan rencana kelompok berangkat pagi berikutnya ke selatan menuju kawasan Banjarwatulembu. Ini rantai MSG-005 yang terpisah dari INF-05; jangan membuat Bagus mengetahui isi kesaksian Mbah.
- **Batas urutan:** ancaman/kebocoran terjadi setelah pertemuan. Lokasi mengambil air, jarak, jam, dan rute lanjutan tetap `OPEN`.
- **Exit:** Jatmika menyimpan kesaksian sebagai petunjuk yang belum terverifikasi dan menunda kesimpulan sampai ada pembandingan yang sah.

#### Matriks proposisi kesaksian — fungsi terkunci, isi faktual terbuka

| ID kerja | Fungsi kanonis dalam beat | Yang boleh dinyatakan sekarang | Yang tetap terbuka |
|---|---|---|---|
| WIT-B22-01 | Penanda konflik ingatan–catatan | Mbah menyatakan ada setidaknya satu ketidakselarasan | Detail, peristiwa, redaksi klaim, isi catatan, dan sumber klaim |
| WIT-B22-02 | Pertanyaan untuk uji silang | Jatmika menandai satu detail sebagai hal yang perlu diperiksa | Detail, apakah sama/berbeda dari WIT-01, sumber, dan hasil uji |
| WIT-B22-03 | Pagar epistemik | Ingatan Mbah parsial | Kutipan, alasan, cakupan, dan riwayat keterbatasan |

`SRC-UNCERTAIN` digunakan pada tingkat indeks bila sumber klaim belum dapat ditentukan; jangan memilih `SRC-MEM` hanya karena digunakan kata “mengingat”. WIT-B22-01–03 adalah ID kerja Scene Card di bawah INF-05, bukan Message ID atau Evidence ID. Tidak ada MSG/EV/custody baru.

#### Kontinuitas B21 → B22 → B23

- B21 hanya menghasilkan kebutuhan menguji hipotesis melalui kesaksian; B21 tidak menetapkan tempat pertemuan B22.
- B22 tidak boleh menganggap penggarap anonim LOC-B21-01 sebagai Mbah Kertawana. Ruang pertemuan B22 adalah staging baru FIC-R yang terpisah dari LOC-B21-01 dan WELL-B20-01.
- Mbah tidak otomatis mengetahui EV-11, isi fragmen, sumur, pencurian EV-09, atau identitas pencuri.
- Jatmika hanya mengetahui ucapan Mbah yang didengar langsung; Sekar hanya mengetahui bagian yang ia dengar jika kehadirannya kelak dikunci.
- Setelah pertemuan, Bagus memperoleh tekanan dan menyampaikan MSG-005. Jatmika/Sekar tidak mengetahui Bagus sebagai sumber kebocoran sampai pengakuan B46.
- B23 tetap mengungkap adanya kebocoran, bukan pelaku.



### B23 — Pengkhianatan Pertama

- **Fungsi dramatik:** Membuka kebocoran dari lingkaran dekat.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Informasi perjalanan bocor dan membuat kelompok saling mencurigai.
- **Kontinuitas kritis:** Identifikasi informasi yang bocor, siapa mengetahui, kapan dan melalui kanal apa; jangan menuduh sebelum akses diuji.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B24 — Tiga Nama

- **Fungsi dramatik:** Membentuk daftar tersangka yang adil.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Tiga orang memiliki motif, tetapi hanya satu diketahui memiliki akses pada dokumen.
- **Kontinuitas kritis:** Untuk tiap kandidat catat motif, kesempatan, kemampuan, akses, dan batas kemampuan; akses bukan bukti kesalahan.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.


### Bagian III — Rahasia Tiga Dokumen — Bab 25–36

#### B25 — Arsip yang Dibakar

- **Fungsi dramatik:** Memasuki konflik dokumen yang lebih luas.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Sisa arsip memperlihatkan halaman tertentu sengaja dibakar.
- **Kontinuitas kritis:** Jangan simpulkan pembakaran selektif tanpa pola fisik; catat kondisi, konteks temuan, dan alternatif kerusakan.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B26 — Surat dari Tahun 1830

- **Fungsi dramatik:** Menghubungkan konflik keluarga dengan transisi sejarah.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Surat lama menghubungkan perubahan administrasi dengan kepentingan keluarga dalam plot fiksi.
- **Kontinuitas kritis:** Pisahkan fakta latar 1830 dari isi surat rekaan; jangan menyatakan dokumen fiksi sebagai arsip autentik.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B27 — Nama dalam Aksara Jawa

- **Fungsi dramatik:** Mengurai variasi nama dan salah salin.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Variasi penulisan nama mengungkap kemungkinan kesalahan salin atau identitas yang disamarkan.
- **Kontinuitas kritis:** Periksa kemampuan aksara, variasi ejaan, konteks bahasa, dan alternatif identifikasi; jangan menyatukan tokoh historis berdasarkan kemiripan nama.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B28 — Penjaga Rahasia

- **Fungsi dramatik:** Mendapat akses melalui pengakuan terbatas.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Penjaga arsip mengakui pernah memindahkan satu bundel.
- **Kontinuitas kritis:** Pengakuan harus punya waktu, tempat, alasan, objek spesifik, saksi, dan konsistensi dengan custody ledger.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B29 — Di Balik Pendopo

- **Fungsi dramatik:** Menanam red herring percakapan.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Percakapan yang terdengar sepotong menyesatkan Jatmika.
- **Kontinuitas kritis:** Narasi harus jujur tentang bagian yang didengar dan tidak didengar; jangan menyisipkan informasi yang POV tidak mungkin tangkap.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B30 — Orang yang Tidak Pernah Ada

- **Fungsi dramatik:** Mengungkap identitas samaran.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Identitas seorang saksi ternyata menggunakan nama samaran.
- **Kontinuitas kritis:** Bukti identifikasi harus berlapis; catat siapa tahu nama asli dan kapan, serta jangan membuat kesimpulan melampaui dokumen.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B31 — Peta Sungai

- **Fungsi dramatik:** Memakai geografi sebagai alat deduksi.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Perubahan aliran dan penanda lahan membantu membaca peta.
- **Kontinuitas kritis:** Gunakan peta sezaman atau label rekonstruksi; jangan memproyeksikan sungai/jalan modern secara presisi ke 1830-an.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B32 — Pengakuan Sekar

- **Fungsi dramatik:** Konflik kepercayaan dan rahasia keluarga.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Sekar mengakui keluarganya pernah menyimpan satu kesaksian.
- **Kontinuitas kritis:** Jelaskan siapa dalam keluarga menyimpan, kapan, mengapa Sekar tahu, dan apa yang ia tahan; jangan jadikan pengakuan sebagai bukti tunggal.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B33 — Tamu Tengah Malam

- **Fungsi dramatik:** Menegaskan bahwa targetnya bukan harta.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Seseorang memasuki rumah tanpa mengambil barang berharga.
- **Kontinuitas kritis:** Bedakan pengamatan dari dugaan; catat waktu, akses, jejak, benda yang disentuh, saksi, dan kemungkinan tujuan lain.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B34 — Bagian Kedua

- **Fungsi dramatik:** Mendapat dokumen namun belum lengkap.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Dokumen kedua ditemukan, tetapi satu halaman hilang.
- **Kontinuitas kritis:** Provenance, autentikasi, kelengkapan, hubungan dengan bagian pertama, dan custody harus terjaga.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B35 — Pengkhianatan Kedua

- **Fungsi dramatik:** Menggeser kecurigaan kepada mentor.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Jatmika mulai mencurigai Ki Wirasentika berdasarkan bukti yang tampak saling menguatkan.
- **Kontinuitas kritis:** Pastikan bukti memang diketahui Jatmika; sediakan tafsir alternatif dan jangan menetapkan mentor sebagai pelaku final.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B36 — Nama Sang Pengkhianat

- **Fungsi dramatik:** Titik balik Bagian III: teori sementara.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Bukti tampak menunjuk satu tokoh, tetapi motifnya belum jelas.
- **Kontinuitas kritis:** Teori harus menjelaskan bukti yang ada dan menyisakan satu ketidakcocokan; jangan bocorkan jawaban final.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.


### Bagian IV — Pengkhianat dari Masa Lalu — Bab 37–48

#### B37 — Kota yang Berubah

- **Fungsi dramatik:** Memperlihatkan dampak perubahan pemerintahan.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Perubahan pemerintahan memengaruhi relasi dan kepentingan tokoh.
- **Kontinuitas kritis:** Detail administrasi dan lokasi harus sesuai timeline/riset; jangan menyamakan pengangkatan 1831 dengan seluruh proses perpindahan fisik.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B38 — Utusan Kolonial

- **Fungsi dramatik:** Tekanan institusional.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Hendrik meminta dokumen dengan alasan pemeriksaan administratif.
- **Kontinuitas kritis:** Hendrik tokoh fiksi; permintaan, kewenangan, istilah jabatan, dan prosedur harus masuk akal untuk periode dan tidak menuduh tokoh nyata.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B39 — Rumah Tanpa Pintu

- **Fungsi dramatik:** Deduksi ruang tersembunyi.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Tempat penyimpanan rahasia ditemukan melalui kesalahan ukuran pada denah.
- **Kontinuitas kritis:** Denah harus telah diperkenalkan; ukurannya konsisten; akses, konstruksi, dan cara menemukan ruang harus dapat direkonstruksi.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B40 — Saksi Terakhir

- **Fungsi dramatik:** Mengonfirmasi keberadaan tiga versi.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Saksi mengungkap adanya tiga versi catatan.
- **Kontinuitas kritis:** Tentukan saksi melihat versi mana, kapan, di mana, dan bagaimana membedakannya; kesaksian bukan autentikasi otomatis.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B41 — Kematian Kedua

- **Fungsi dramatik:** Krisis dan kecurigaan menyebar.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Kematian baru membuat semua pihak saling menuduh.
- **Kontinuitas kritis:** Jangan menetapkan sebab/pelaku tanpa bukti; audit kronologi, saksi, alibi, akses, dan dampak pada penyelidikan.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B42 — Surat untuk Jatmika

- **Fungsi dramatik:** Mengubah ketidakselarasan lama menjadi dugaan yang lebih kuat, tanpa menghadirkan surat baru.
- **POV:** Jatmika.
- **Rangkaian adegan / beat wajib:** Jatmika memeriksa ulang surat fisik yang sama dari Bab 1 dan Bab 4. Ini akses lanjutan atas `MSG-002` / `EV-01` / `CU-001`; `MSG-011` adalah alias historis yang telah digabung dan dinonaktifkan, bukan pesan atau objek kedua. Pemeriksaan dapat menyoroti kembali frasa “telah ditemukan” dan membandingkannya dengan petunjuk lain yang sudah tersedia dalam cerita. Jangan menambah kalimat, tanda, segel, lampiran, atau ciri material baru tanpa pembaruan Evidence Register.
- **Dialog — batas dan subteks:** Jatmika dapat mengutarakan bahwa kabar kematian mungkin tidak benar, tetapi harus menyebutnya sebagai dugaan. Jika Sekar hadir, bedakan apakah ia membaca langsung, melihat surat, atau hanya mendengar penjelasan Jatmika; akses Sekar masih OPEN sampai dicatat di Custody/POV Ledger.
- **Inferensi yang diizinkan:** surat ditulis sebelum pemalsuan kematian; isinya tidak selaras secara sederhana dengan kabar yang diterima Jatmika. Inferensi itu memperlemah kepercayaan pada rumor, tetapi tidak membuktikan bahwa ayah hidup saat ini.
- **Inferensi yang dilarang:** lokasi ayah, waktu pasti ia masih hidup, pihak yang membantu persembunyian, identitas perantara rumor/kurir, atau mekanisme pemalsuan kematian.
- **Bukti/custody:** `MSG-002` / `EV-01` / `CU-001` saja. `MSG-011` hanya rujukan historis nonaktif (`RETIRED / MERGED INTO MSG-002`). Tidak ada custody event baru hanya karena surat dibuka atau dibaca ulang.
- **Pengetahuan akhir Jatmika:** dugaan bahwa kabar kematian mungkin palsu menguat (`T`); belum konfirmasi (`C`) bahwa ayah hidup.
- **Dependensi:** `MSG-002`, `MSG-011` (alias nonaktif), `EV-01`, `CU-001`, `CL-36`, `M-01`, `PK-19`; cocokkan dengan Mystery, Message, Evidence, Custody, POV Knowledge, Timeline, dan Route Ledger.
- **Exit beat:** Jatmika mengubah tujuan dari sekadar memahami surat menjadi mencari cara menguji kemungkinan ayah masih hidup.
- **Status:** `PROVISIONAL — object identity synchronized; access timing and reading scope OPEN; no claim that the letter independently proves father is alive`.

#### B43 — Ki Wirasentika

- **Fungsi dramatik:** Pengakuan parsial mentor.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Ki Wirasentika mengakui sebagian keterlibatannya, tetapi belum seluruhnya.
- **Kontinuitas kritis:** Pisahkan pengakuan, fakta terkonfirmasi, dan klaim yang belum diverifikasi; jangan biarkan pengakuan menyelesaikan misteri sekaligus.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B44 — Malam Pengejaran

- **Fungsi dramatik:** Aksi dan perpindahan bukti.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Jatmika dan Sekar melarikan diri membawa salinan.
- **Kontinuitas kritis:** Rute, waktu, kondisi fisik, siapa membawa tiap salinan, dan titik perpindahan custody wajib dicatat.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B45 — Tiga Bagian Menjadi Satu

- **Fungsi dramatik:** Sintesis bukti dan pola.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Mereka menyatukan sebagian besar dokumen dan menguji konsistensi antarbagian.
- **Kontinuitas kritis:** Jelaskan metode penyatuan, bagian yang hilang, versi, autentikasi, dan proposisi yang benar-benar dapat dibuktikan.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B46 — Pengakuan yang Terlambat

- **Fungsi dramatik:** Menjelaskan kebocoran Bagus.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Bagus mengungkap alasan ia membocorkan informasi.
- **Kontinuitas kritis:** Motif tidak menghapus tindakan; catat apa yang ia bocorkan, kepada siapa, kapan, serta apakah pengakuan didukung bukti lain.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B47 — Di Bawah Tanah

- **Fungsi dramatik:** Menemukan tujuan penyimpanan.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Ruang penyimpanan berisi benda-benda yang tidak bernilai uang. Pada rangkaian ini Jatmika menemukan ikat serat pada satu bundel; pola simpul balik-ganda mengingatkannya pada cara ayah dahulu mengikat catatan (`EV-05`/`CU-011`). Objek dan simpul ini adalah rekonstruksi fiktif; jangan menyatakan pembuat atau tanggalnya pasti.
- **Kontinuitas kritis:** Inventaris benda, kondisi, lokasi, akses, dan custody; makna tiap benda tidak boleh langsung diasumsikan.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL — EV-05 provenance bounded at B47 observation; maker, creation time, pre-discovery custodian and access remain UNKNOWN / SOURCE GAP`. Jatmika's access is observational unless the prose explicitly shows physical handling.

#### B48 — Orang yang Telah Mati

- **Fungsi dramatik:** Titik balik Bagian IV: dugaan tentang ayah hidup menjadi cukup kuat untuk mengubah tujuan Jatmika.
- **POV:** Jatmika.
- **Rangkaian adegan / beat wajib:** Jatmika menyatukan petunjuk yang telah ditanam sebelumnya, termasuk ketidakselarasan surat (`MSG-002` / `EV-01`) dengan kabar lisan (`MSG-001` / `EV-02`) serta ikat serat bersimpul balik-ganda yang ditemukan pada rangkaian B47 (`EV-05` / `CU-011`). Simpul itu menyerupai pola yang dahulu diajarkan ayah kepada Jatmika, tetapi dapat ditiru dan tidak mengautentikasi pembuatnya. Scene Card tidak menetapkan benda atau pesan baru. Sumber independen yang menjadi dasar adegan harus disebut dengan ID register sebelum drafting final; jika belum dapat ditunjuk, adegan tetap provisional dan tidak boleh mengklaim “bukti” yang belum ada.
- **Dialog — batas dan subteks:** Jatmika boleh berkata “mungkin ayah masih hidup” atau padanan yang jelas bersifat kemungkinan. Hindari dialog deklaratif “Ayah masih hidup” sebelum pertemuan Bab 53. Sekar atau tokoh lain hanya boleh menguatkan premis yang benar-benar mereka lihat/dengar sendiri; jangan membuat mereka mengonfirmasi sesuatu yang hanya Jatmika simpulkan.
- **Uji inferensi:** Tampilkan setidaknya satu alternatif yang masih masuk akal (misalnya surat lama tidak menjamin keadaan ayah saat ini) dan jelaskan mengapa gabungan petunjuk membuat pencarian layak dilakukan. Jangan mengubah pengulangan rumor menjadi bukti independen.
- **Batas pengetahuan:** Lokasi ayah dan mekanisme pemalsuan kematian belum diketahui. Jatmika belum berhak mengetahui siapa yang mengatur rumor, siapa yang menjadi perantara, atau siapa yang membantu ayah.
- **Pesan/bukti/custody:** `MSG-001` tetap rumor; `MSG-002` tetap satu surat; `EV-01` dan `EV-02` tidak berubah fungsi; `CU-002` tetap NOT-APPLICABLE. Petunjuk independen yang dipakai adalah `EV-05`/`CU-011` dari B47; jangan menambah objek/pesan lain. EV-05 tidak membuktikan pembuatnya.
- **Dependensi:** `M-01`, `CL-36/CL-41/CL-46`, `MSG-001/002`, `EV-01/02`, `CU-001/002`, `PK-01/19/22`; sinkron dengan Mystery, Evidence, Message, Custody, POV Knowledge, Timeline, dan Route Ledger.
- **Exit beat:** Jatmika memilih menindaklanjuti petunjuk menuju pertemuan, tetapi arah/rute/lokasi hanya ditetapkan setelah Route Ledger dan Timeline mengujinya.
- **Status:** `PROVISIONAL — provenance EV-05 bounded, not attributed; maker/time/pre-discovery custody UNKNOWN; no identity confirmation at B48`.


### Bagian V — Kebenaran yang Terkubur — Bab 49–60

#### B49 — Pintu Terakhir

- **Fungsi dramatik:** Mengembalikan investigasi ke rumah keluarga.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Petunjuk mengarah kembali ke rumah keluarga.
- **Kontinuitas kritis:** Jalur deduksi harus memakai petunjuk yang sudah ditanam; pastikan akses rumah dan perubahan benda konsisten.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B50 — Serat Watu Lembu

- **Fungsi dramatik:** Mendekati rekonstruksi manuskrip.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Manuskrip hampir lengkap dan tiga bagiannya mulai dapat dibaca bersama.
- **Kontinuitas kritis:** Manuskrip sepenuhnya fiktif; catat versi, penyalin, bahan, bagian hilang, dan status autentikasi internal cerita.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B51 — Nama yang Sebenarnya

- **Fungsi dramatik:** Mengungkap identitas saksi.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Identitas saksi yang disamarkan terungkap.
- **Kontinuitas kritis:** Rantai identifikasi harus transparan; jangan mengungkap identitas melalui intuisi tanpa dukungan clue/evidence.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B52 — Pengakuan Ki Wirasentika

- **Fungsi dramatik:** Membuka peran mentor secara lebih utuh.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Mentor menjelaskan perannya sebagai penulis dan penghapus nama.
- **Kontinuitas kritis:** Pengakuan tetap klaim sampai diuji silang; jelaskan motif, tindakan, batas pengetahuan, dan bukti pendukung.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B53 — Ayah yang Hilang

- **Fungsi dramatik:** Payoff emosional dan konfirmasi langsung pertama bahwa ayah Jatmika masih hidup.
- **POV:** Jatmika.
- **Rangkaian adegan / beat wajib:** Jatmika tiba di pondok singgah fiktif di kawasan Banjarwatulembu melalui `RT-007` (rekonstruksi R). Ia mengenali lelaki itu melalui gabungan wajah/suara yang familier dan kebiasaan ayah mengetuk dua kali dengan buku jari sebelum membetulkan satu baris. Identifikasi timbal balik terjadi melalui latihan membaca masa kecil yang hanya mereka berdua alami: ayah menyebut potongan instruksi yang dulu selalu ia hentikan sebelum jawaban; Jatmika melengkapinya, lalu ayah mengoreksi dengan pola yang sama. Ini memori personal fiktif, bukan bukti sejarah atau tanda material yang dapat dipindahkan.
- **Urutan informasi:** (1) Jatmika melihat dan mengenali secara tentatif melalui wajah/suara serta ketukan dua kali; (2) pertukaran latihan membaca masa kecil memberi pengenalan timbal balik; (3) Jatmika memperoleh konfirmasi langsung bahwa ayah hidup. Jangan membuat pertukaran itu seolah autentikasi ilmiah; kekuatannya berasal dari pengalaman langsung dan konteks personal. Jangan mendahulukan penjelasan panjang tentang pemalsuan kematian; itu fungsi Bab 54.
- **Dialog — batas dan subteks:** Ayah dapat menyebut nama Jatmika atau merespons detail hubungan yang telah ditanam sebelumnya. Jatmika boleh menuntut jawaban, marah, terkejut, atau menahan diri. Hindari dialog yang langsung menghapus konflik (“semua kulakukan demi kamu”) sebelum Bab 54. Pertemuan bukan otomatis rekonsiliasi atau pengampunan.
- **Bukti/pengetahuan:** Konfirmasi pada bab ini bersumber dari pengalaman langsung Jatmika (`SRC-EXP`), bukan surat lama atau pengakuan pihak ketiga. Ciri kebiasaan dan latihan masa kecil ditanam sebagai rekonstruksi fiktif pada Character/POV Ledger. Catat siapa hadir dan apa yang mereka saksikan; orang yang tidak hadir tidak otomatis mengetahui pertemuan.
- **Custody/pesan:** Tidak ada surat fisik baru pada B53. Petunjuk lokasi telah disampaikan secara lisan pada B52 sebagai `MSG-016`; tidak ada objek custody. Jika ada benda yang digunakan dalam identifikasi, ia harus sudah tercatat atau dibuatkan patch Evidence/Custody terlebih dahulu.
- **Dependensi:** `MSG-016` adalah petunjuk lokasi yang diterima pada B52; `MSG-014` hanya untuk penjelasan lisan B54; `M-01`, `CL-46`, `PK-22/24`, `RT-007`, PT-008, Character Matrix, Timeline, dan Route Ledger. Tanggal/jam perjalanan mengikuti FIC-PATCH-002; moda/durasi RT-007 tetap R.
- **Exit beat:** kepastian bahwa ayah hidup membuka luka baru: Jatmika kini harus mengetahui mengapa ia dibiarkan percaya bahwa ayahnya mati.
- **Status:** `PROVISIONAL — FIC-PATCH-002 menetapkan slot waktu dan jalur informasi; RT-007 tetap R dan EV-05 custody pra-penemuan tetap UNKNOWN`.

#### B54 — Kebohongan yang Menyelamatkan

- **Fungsi dramatik:** Memberi penjelasan ayah tentang keputusan memalsukan kematian, sekaligus memperlihatkan biaya moral dan celah yang masih harus diuji.
- **POV:** Jatmika.
- **Rangkaian adegan / beat wajib:** Setelah pertemuan Bab 53, ayah menjelaskan bahwa ia mengatur kabar kematiannya untuk menjauhkan Jatmika dari ancaman. Penjelasan ini adalah `MSG-014`, yakni pesan/pengakuan lisan dalam adegan, bukan bukti independen otomatis. Ayah menguraikan hanya tindakan dan motif yang telah diputuskan dalam Master Plot/Message Ledger; detail ancaman, waktu, lokasi, orang yang membantu, atau mekanisme teknis yang belum ditetapkan tidak boleh diisi spontan.
- **Rantai rumor yang harus dijelaskan secara konsisten:** Ayah mengatur rekayasa → perantara yang identitasnya belum dibuka menyampaikan klaim kematian kepada Nyai Sembadra → Nyai meneruskan kabar kepada Jatmika. Nyai bukan saksi kematian. Perantara rumor bukan kurir surat. Jangan menambah saksi jenazah, surat kematian, akta, atau bukti fisik kematian bila benda tersebut tidak tercatat di Evidence Register.
- **Pemisahan dari surat:** Ayah menulis `MSG-002` sebelum menjalankan pemalsuan kematian dan menitipkannya melalui kurir tepercaya yang berbeda dari perantara rumor. Surat itu bukan pesan yang menyampaikan kematian; ia adalah satu objek yang diterima Bab 1, dibaca lebih teliti Bab 4, dan diperiksa ulang Bab 42.
- **Dialog — konflik, bukan eksposisi datar:** Ayah menyampaikan alasan perlindungan sebagai klaimnya; Jatmika menguji konsekuensi: mengapa ia tidak diberi pilihan, mengapa Nyai harus menanggung kabar itu, dan bagaimana kebohongan tersebut memengaruhi hidupnya. Ayah tidak boleh memperoleh pengampunan otomatis. Jatmika boleh menolak sebagian penjelasan atau meminta bukti.
- **Batas epistemik:** Jatmika kini tahu ayah hidup melalui pertemuan Bab 53 (`C` untuk fakta itu), tetapi motif dan rincian peristiwa yang hanya diceritakan ayah tetap `SRC-CON`/kesaksian. Klaim tersebut perlu diuji silang jika dipakai untuk menetapkan fakta di luar pengalaman langsung.
- **Larangan:** jangan menyajikan pengakuan ayah sebagai verifikasi independen; jangan menutup semua pertanyaan tentang siapa yang membantu, ancaman apa yang nyata, atau detail rekayasa yang belum ada sumbernya; jangan menyamakan dua jalur pengiriman.
- **Dependensi:** `MSG-001`, `MSG-002`, `MSG-014`, `EV-01`, `EV-02`, `CU-001`, `CU-002`, `M-01`, `PK-01/02/03/24`; sinkron dengan Master Plot, Message, Evidence, Custody, POV Knowledge, Mystery, Timeline, Route, dan Character Matrix.
- **Exit beat:** Jatmika memahami alasan yang dikemukakan ayah, tetapi harus memutuskan apakah perlindungan dapat membenarkan kebohongan dan apa yang masih harus diverifikasi.
- **Status:** `PROVISIONAL — provenance synchronized; confession verification and threat particulars OPEN`.

#### B55 — Tiga Puluh Tahun yang Hilang

- **Fungsi dramatik:** Menyusun sejarah keluarga dan dokumen.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Asal-usul catatan keluarga dijelaskan tanpa mengubah fakta sejarah nyata.
- **Kontinuitas kritis:** Rentang waktu, usia tokoh, generasi, dan tanggal harus cocok; pisahkan sejarah keluarga fiktif dari sejarah administratif.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B56 — Pengkhianat atau Penyelamat

- **Fungsi dramatik:** Konflik moral dan penilaian ulang.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Jatmika menilai ulang tindakan Ki Wirasentika dan ayahnya.
- **Kontinuitas kritis:** Timbang manfaat, kerugian, korban, pilihan alternatif, dan apa yang belum dapat diketahui; hindari pengampunan instan.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B57 — Rahasia Terakhir

- **Fungsi dramatik:** Payoff petunjuk rumah tangga.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Halaman penting ditemukan tersimpan di antara catatan rumah tangga.
- **Kontinuitas kritis:** Petunjuk lokasi halaman harus telah ditanam; asal, penyimpanan, akses, dan kondisi halaman harus masuk akal.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B58 — Harga Sebuah Kebenaran

- **Fungsi dramatik:** Keputusan moral klimaks.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Jatmika memilih cara mengungkap dokumen dan melindungi pihak yang rentan.
- **Kontinuitas kritis:** Pilihan harus lahir dari bukti dan konsekuensi yang telah dibangun; jangan menghapus dampak bagi korban atau pihak yang dirugikan.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B59 — Sungai yang Menyimpan Rahasia

- **Fungsi dramatik:** Resolusi konflik utama.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Konflik selesai, tetapi tidak semua nama dipublikasikan.
- **Kontinuitas kritis:** Pastikan misteri utama terjawab; daftar nama yang ditahan memiliki alasan, custody, dan konsekuensi sosial.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B60 — Surat yang Belum Selesai

- **Fungsi dramatik:** Epilog dan gema tema.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Dampak pilihan Jatmika terlihat dan satu nama masih belum terungkap.
- **Kontinuitas kritis:** Jangan membatalkan penyelesaian utama; isyarat lanjutan harus kecil, fair, dan tidak membuka mekanisme baru.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.


## 5. Peta fungsi dramatik lintas bagian

| Bagian | Rentang | Perubahan utama | Gate akhir bagian |
|---|---:|---|---|
| I — Bayangan Masa Lalu | 1–12 | Dari kabar kematian ayah menuju kecurigaan bahwa dokumen lama dan orang-orang yang dianggap hilang masih terkait. | Jatmika memiliki alasan konkret untuk melanjutkan penyelidikan; peta/bukti awal memiliki provenance dan tafsir belum final. |
| II — Jejak yang Hilang | 13–24 | Jaringan penyelidikan meluas; kesaksian, salinan, dan kebocoran membentuk daftar tersangka. | Tiga kandidat dan aksesnya dapat dibandingkan tanpa menetapkan pelaku secara prematur. |
| III — Rahasia Tiga Dokumen | 25–36 | Tiga versi catatan dan identitas samaran membentuk teori sementara tentang pengkhianat. | Teori tampak kuat tetapi menyisakan ketidakcocokan yang telah ditanam dan dapat diuji. |
| IV — Pengkhianat dari Masa Lalu | 37–48 | Tekanan institusional dan konflik terbuka meruntuhkan teori sederhana; fokus beralih pada kemungkinan ayah masih hidup. | Bukti cukup untuk mengubah tujuan Jatmika, tetapi belum cukup untuk menyatakan ayah pasti hidup. |
| V — Kebenaran yang Terkubur | 49–60 | Manuskrip disatukan, identitas dan motif diuji, ayah ditemukan, lalu Jatmika memilih batas pengungkapan. | Misteri utama selesai; keputusan moral memiliki konsekuensi dan satu isyarat kecil tersisa tanpa membatalkan resolusi. |

## 6. Matriks kontinuitas wajib

| Domain | Pertanyaan audit | Sumber kebenaran operasional | Kondisi gagal / tindakan |
|---|---|---|---|
| Kronologi | Apakah tanggal, jam, urutan, musim, dan jeda antarkeadaan konsisten? | `000_timeline.md` | Konflik tanggal/jam: buat conflict record; jangan improvisasi. |
| Geografi dan rute | Apakah lokasi, jarak, medan, moda, durasi, penyeberangan, dan cuaca memungkinkan? | `000_route_ledger.md` dan audit rute | Rute tidak mungkin atau tidak bersumber: `HELD` bila memengaruhi plot. |
| POV | Apakah seluruh informasi yang dinarasikan tersedia bagi POV? | `000_pov_knowledge_ledger.md` | Pengetahuan tanpa jalur: hapus, ubah POV, atau tanam jalur informasi sebelumnya. |
| Karakter | Apakah tujuan, relasi, akses, kemampuan, luka, dan perubahan emosi konsisten? | `000_karakter_matrix.md` dan `000_karakter.md` | Perubahan tanpa sebab: revisi sebab-akibat atau catat patch. |
| Bukti | Apakah identitas, kondisi, asal, autentikasi, salinan, dan batas inferensi jelas? | `000_evidance_register.md` | Bukti tanpa provenance/autentikasi: jangan jadikan fondasi pengungkapan. |
| Custody | Siapa menguasai benda sebelum dan sesudah adegan; bagaimana perpindahannya? | `000_custody_ledger.md` | Lompatan penguasaan: `HELD` jika benda penting. |
| Pesan | Siapa membuat, mengirim, membawa, menerima, dan mengetahui isi pesan; kapan? | `000_message_ledger.md` | Pesan tiba tanpa jalur atau terlalu cepat: koreksi urutan/rute. |
| Misteri | Apakah clue telah ditanam, tafsir awal adil, red herring benar sebagai fakta, dan payoff tidak prematur? | `000_mystery_ledger.md` | Twist tanpa pendahulu: tanam ulang atau ubah pengungkapan. |
| Sejarah | Apakah nama, gelar, jabatan, tanggal, istilah, dan detail material sesuai tingkat kepastian? | `000_riset_sejarah.md` dan `000_claim_register.md` | Klaim melampaui sumber: tandai rekonstruksi/fiksi atau tahan. |
| Prosa | Apakah adegan memiliki tujuan, hambatan, pilihan, perubahan, subteks, dan exit beat? | Panduan utama Bagian VI | Adegan repetitif: gabungkan, pangkas, atau beri perubahan nyata. |

## 7. Aturan kontinuitas lintas bab

1. Setiap bab harus dimulai dari keadaan akhir bab sebelumnya: lokasi, waktu, kondisi fisik, pengetahuan, relasi, benda, dan ancaman.
2. Perpindahan waktu/lokasi harus memiliki transisi yang dapat diuji. Elipsis boleh digunakan, tetapi durasi yang hilang tidak boleh menyembunyikan perjalanan yang mustahil.
3. Benda penting tidak boleh muncul, hilang, berubah bentuk, atau berpindah tangan tanpa jejak yang dapat ditelusuri.
4. Akses terhadap dokumen tidak sama dengan pengetahuan isi dokumen. Catat apakah tokoh melihat sampul, membaca sebagian, membaca seluruhnya, atau mendengar ringkasan.
5. Pesan yang dibuat, dikirim, dibawa, diterima, dan dibaca adalah peristiwa berbeda; masing-masing dapat terjadi pada waktu berbeda.
6. Kesaksian harus dibatasi oleh posisi saksi, kemampuan melihat/mendengar, ingatan, kepentingan, dan sumber informasinya.
7. Alibi harus diuji terhadap perjalanan, medan, waktu, kondisi tubuh, dan kesempatan; jangan mengandalkan perkiraan jam presisi yang tidak masuk akal.
8. Satu petunjuk dapat mendukung satu proposisi tetapi lemah/tidak relevan untuk proposisi lain. Nyatakan proposisi yang diuji.
9. Red herring harus berupa fakta yang benar dengan tafsir yang keliru; jangan menipu pembaca dengan narator yang menyembunyikan fakta POV secara tidak adil.
10. Tokoh sejarah nyata tidak boleh diberi tindakan kriminal, rahasia, atau motif pribadi rekaan sebagai fakta. Konflik kriminal utama tetap pada tokoh fiksi.
11. Manuskrip `Serat Watu Lembu` dan dokumen rahasia cerita adalah artefak fiksi; jangan dipresentasikan sebagai arsip sejarah nyata.
12. Atmosfer atau keyakinan spiritual tidak boleh menjadi mekanisme objektif yang menyelesaikan misteri investigatif.

## 8. Gate pra-drafting dan sertifikasi

### 8.1 Gate P0 — wajib lulus
- [ ] Fungsi bab terhadap master plot jelas.
- [ ] Tanggal/waktu/lokasi memiliki rujukan atau status ketidakpastian yang dinyatakan.
- [ ] Tujuan, hambatan, aksi, pilihan, perubahan, dan exit beat tiap adegan jelas.
- [ ] POV dan jalur pengetahuan setiap informasi penting sah.
- [ ] Asal, akses, kondisi, autentikasi, dan custody bukti penting jelas.
- [ ] Pesan memiliki jalur pengiriman/penerimaan yang mungkin.
- [ ] Rute dan durasi memungkinkan menurut route ledger.
- [ ] Petunjuk dan payoff sinkron dengan mystery ledger.
- [ ] Konflik antarregister telah diselesaikan atau diberi status `HELD`.
- [ ] Fakta sejarah tidak melampaui sumber; rekonstruksi dan fiksi diberi label.

### 8.2 Audit setelah drafting
- [ ] Prosa tidak mengubah fakta Scene Card tanpa patch.
- [ ] Tidak ada pengetahuan tokoh yang muncul tanpa sumber.
- [ ] Tidak ada perpindahan benda/pesan yang hilang.
- [ ] Alibi, waktu, lokasi, dan kondisi fisik konsisten.
- [ ] Petunjuk ditanam secara wajar dan tidak terlalu menonjol.
- [ ] Dialog, gelar, istilah, pakaian, alat, dan detail material diperiksa.
- [ ] Akhir bab menghasilkan konsekuensi atau dorongan dramatik.
- [ ] Perubahan telah dipropagasikan ke semua dokumen terkait.
- [ ] Regression audit lintas bab tidak menemukan konflik baru.

### 8.3 Format sertifikasi

| Elemen | Isian |
|---|---|
| Bab/adegan | `Bxx` / `Bxx-Sxx` |
| Pemeriksa | [nama/peran] |
| Tanggal pemeriksaan | [tanggal] |
| Dokumen yang diperiksa | [daftar versi/ref] |
| P0 tersisa | [tidak ada / daftar] |
| Konflik terbuka | [ID dan keputusan] |
| Patch terkait | [ID] |
| Hasil regression audit | [lulus/gagal + catatan] |
| Status akhir | OPEN / PROVISIONAL / CERTIFIED / LOCKED / HELD |

## 9. Log konflik, gap sumber, dan patch

| ID | Bab/adegan | Masalah | Sumber/versi yang bertentangan | Dampak | Keputusan/tindakan | Status |
|---|---|---|---|---|---|---|
| CF-SC-001 | B01–B60 | Tanggal dan urutan adegan rinci belum dipetakan di matriks ini. | Menunggu sinkronisasi dengan `000_timeline.md`. | Tidak boleh mengunci jadwal bab. | Isi tanggal hanya setelah timeline dikonfirmasi. | OPEN |
| CF-SC-002 | B01–B60 | Rincian scene-level, custody, message, dan route belum seluruhnya ditetapkan. | Menunggu ledger khusus masing-masing. | Risiko lompatan bukti/perjalanan. | Pecah tiap bab menjadi Scene Card setelah ledger terkait tersedia. | OPEN |
| CF-SC-003 | B25–B36 | Tiga versi dokumen dan autentikasi rinci perlu konsisten. | `000_mystery_ledger.md` dan `000_evidance_register.md`. | Berpotensi mengganggu teori sementara. | Lakukan crosswalk clue–evidence–custody sebelum sertifikasi. | OPEN |
| CF-SC-004 | B37–B48 | Jalur bukti yang mengarah pada kemungkinan ayah masih hidup perlu diuji. | POV knowledge, message, evidence, custody. | Risiko pengungkapan terlalu dini/tidak adil. | Audit seluruh petunjuk pendahulu dan jalur pengetahuan. | OPEN |

Setiap patch baru wajib memuat: ID, masalah, bukti/sumber, keputusan sebelum-sesudah, alasan, bab/file terdampak, perubahan yang diwajibkan, perubahan yang dilarang, hasil regression audit, dan status sertifikasi.

## 10. SOURCE GAP yang tidak boleh diisi dengan tebakan

- Tanggal dan jam spesifik setiap adegan sampai `000_timeline.md` disinkronkan.
- Lokasi persis rumah, tempat persembunyian, titik penyeberangan, dan ruang penyimpanan jika belum ditetapkan dalam dokumen aktif.
- Jarak dan durasi perjalanan sebelum route ledger memberi rentang yang layak.
- Isi rinci dokumen sejarah 1830–1835 yang belum diperoleh naskah primernya.
- Nama, gelar, jabatan, dan tindakan pejabat historis di luar klaim yang telah diberi tingkat kepastian.
- Bentuk material, alat, pakaian, senjata, mata uang, dan istilah yang belum memiliki dukungan sumber.
- Mekanisme teknis pemalsuan kematian dan asal-usul manuskrip sampai rantai sebab-akibatnya diputuskan dalam dokumen misteri/bukti.

Jika sebuah gap tidak menghalangi logika adegan, adegan dapat tetap `PROVISIONAL` dengan batas yang jelas. Jika gap membuat provenance, pengetahuan, alibi, atau rute mustahil diuji, beri status `HELD` sampai diselesaikan.

## 11. Relasi dengan dokumen proyek

| Dokumen | Sinkronisasi yang diperlukan |
|---|---|
| `000_master_plot.md` | Fungsi bab, titik balik, sebab-akibat, dan ending. |
| `000_timeline.md` | Tanggal, waktu, urutan peristiwa, dan jeda. |
| `000_karakter_matrix.md` | Tujuan, relasi, akses, perubahan, dan kondisi tokoh. |
| `000_pov_knowledge_ledger.md` | Apa yang diketahui tiap tokoh, dari siapa, dan sejak kapan. |
| `000_mystery_ledger.md` | Clue, red herring, secret, tafsir, dan payoff. |
| `000_evidance_register.md` | Identitas, autentikasi, status, dan batas inferensi bukti. |
| `000_custody_ledger.md` | Perpindahan dan penguasaan fisik benda/dokumen. |
| `000_message_ledger.md` | Asal, isi, perjalanan, penerima, dan pengetahuan dari pesan. |
| `000_route_ledger.md` | Rute, moda, jarak, durasi, dan kelayakan perjalanan. |
| `000_claim_register.md` | Klaim sejarah, sumber, tingkat kepastian, dan dampak naratif. |

## 12. Riwayat dokumen

| Versi | Tanggal | Perubahan | Status |
|---|---|---|---|
| 0.1 | 31-12-2026 | Matriks awal 60 bab disusun dari struktur dramatik dalam panduan utama; rincian scene-level dan kronologi tetap provisional. | PROVISIONAL |
| 0.2 | 01-01-2027 | Sinkronisasi provenance surat dan kabar kematian ayah pada B01/B04/B42/B48/B53/B54; penambahan batas dialog, pengetahuan, custody, dan regression checks. B04 ditahan karena konflik MSG-003. | PARTIAL-SYNC / B04 HELD |
| 0.3 | 01-01-2027 | Menyelesaikan konflik MSG-003: B04 diubah menjadi “Frasa yang Telah Ditemukan”; CL-04 dipetakan ke isi MSG-002; MSG-003 tetap jalur terpisah tanpa tautan CL/EV/CU yang belum terbukti; regression audit enam bab dicatat. | CONFLICT CLOSED / SIX-CHAPTER AUDIT CONDITIONAL |
| 0.4 | 01-01-2027 | SCENE-CARD-EXPANSION-001: 14 Scene Card individual dibuat untuk B01, B04, B42, dan B47–B54; semua tetap provisional dan gap ditandai eksplisit. | APPLIED / CERTIFICATION WITHHELD |

**Prinsip penutup:** Scene Card adalah kontrak kerja antara plot, karakter, misteri, bukti, kronologi, dan prosa. Tidak ada adegan yang boleh memperoleh kepastian hanya karena terdengar dramatis. Semua detail harus dapat ditelusuri, diuji, atau secara terbuka diberi label sebagai rekonstruksi/fiksi.

## 18. PROVENANCE-PATCH-002 — sinkronisasi adegan dan dialog Bab 1/4/42/48/53/54

### 18.1 Keputusan kanonis yang wajib tampak di prosa

1. **Dua jalur informasi pada Bab 1:** `MSG-001` adalah kabar lisan yang direkayasa dan bergerak Ayah → perantara → Nyai Sembadra → Jatmika. `MSG-002` adalah satu surat fisik yang bergerak Ayah → kurir titipan → Jatmika. Kurir surat bukan perantara rumor.
2. **Batas Nyai:** Nyai meneruskan kabar yang ia terima; ia bukan saksi kematian dan tidak boleh mengaku melihat jenazah atau mengetahui sebab kematian.
3. **Batas Jatmika Bab 1:** kabar kematian berstatus rumor (`R`), bukan fakta terbukti. Jatmika mengenali tulisan surat sebagai tulisan ayah berdasarkan pengalaman, bukan autentikasi final; ia belum tahu ayah masih hidup atau bahwa ayah mengatur rumor.
4. **Satu surat fisik:** Bab 1, Bab 4, dan Bab 42 mengakses `MSG-002` / `EV-01` / `CU-001`. Bab 42 bukan surat baru. `MSG-011` adalah alias historis nonaktif yang digabung ke `MSG-002` dan tidak boleh digunakan sebagai objek/pesan terpisah.
5. **Bab 4:** frasa minimum “telah ditemukan” dapat dibaca lebih teliti; rujukan dan maknanya belum pasti. Jangan mengarang isi lengkap surat.
6. **Pemisahan `MSG-003`:** surat/pesan tujuh baris yang sengaja tidak sampai adalah jalur terpisah dari `MSG-002`. B04 hanya membaca surat ayah dan frasa “telah ditemukan”; judul B04 kini “Frasa yang Telah Ditemukan”. `MSG-003` tidak dibaca Jatmika pada Bab 4 dan tidak ditautkan ke CL-04/CL-02/CL-09/EV-02. Metadata pesan tetap OPEN P0 pada Message Ledger, tetapi tidak lagi menahan B04.
7. **Bab 42:** pemeriksaan ulang menguatkan dugaan kabar kematian mungkin palsu (`T`), tetapi tidak menunjukkan lokasi ayah atau mekanisme pemalsuan.
8. **Bab 48:** dugaan ayah hidup menjadi cukup kuat untuk mengubah tujuan Jatmika, tetapi hanya melalui petunjuk yang sudah memiliki ID dalam Mystery/Evidence Ledger. Jangan menambahkan bukti baru hanya demi membuat inferensi terasa meyakinkan.
9. **Bab 53:** pertemuan memberi konfirmasi langsung pertama bahwa ayah hidup (`SRC-EXP`). Pertemuan bukan otomatis rekonsiliasi.
10. **Bab 54:** ayah menjelaskan pemalsuan kematian dan motif perlindungan melalui `MSG-014`. Penjelasan itu adalah kesaksian/pengakuan, bukan verifikasi independen otomatis. Jatmika boleh mempertanyakan dan menolak pengampunan instan.

### 18.2 Aturan dialog dan dramatik

- Rumor disampaikan dengan bahasa hearsay: “kabar yang sampai kepadaku”, “orang itu mengatakan”, atau bentuk sepadan. Hindari bahasa saksi mata dari Nyai.
- Jatmika pada Bab 1 bertanya dan menimbang; ia tidak boleh menyuarakan pengetahuan rahasia ayah.
- Pada Bab 4 dan 42, dialog hanya boleh menyebut bagian surat yang benar-benar dibaca/didengar oleh tokoh yang hadir.
- Pada Bab 48, gunakan modalitas kemungkinan (“mungkin”, “ada alasan untuk menduga”), bukan kepastian.
- Pada Bab 53, konfirmasi berasal dari pengalaman langsung Jatmika. Jangan mendahulukan penjelasan lengkap sebelum pertemuan terjadi.
- Pada Bab 54, pengakuan ayah harus memunculkan konflik moral: perlindungan, hilangnya pilihan Jatmika, dampak terhadap Nyai, dan pertanyaan yang belum terjawab.

### 18.3 Metadata yang tetap OPEN

Waktu pembuatan/pemberangkatan surat; identitas kurir dan perantara; rute, moda, titik singgah dan durasi kurir; waktu/lokasi upstream rumor; kondisi/segel surat; autentikasi tulisan; cakupan baca rinci; akses langsung Sekar; pembuat dan custody pra-penemuan EV-05; serta detail ancaman dan mekanisme pemalsuan yang belum ditetapkan. Lokasi dan slot waktu B53 kini ditetapkan sebagai rekonstruksi fiktif melalui FIC-PATCH-002.

### 18.4 Regression checks

- Tidak ada adegan yang menyatakan ayah mati sebagai fakta objektif pada Bab 1.
- Tidak ada adegan yang menjadikan Nyai saksi atau menyatukan perantara rumor dengan kurir surat.
- Tidak ada objek surat kedua pada Bab 4 atau Bab 42.
- Tidak ada penggunaan aktif `MSG-011`.
- Tidak ada pengungkapan ayah hidup sebelum Bab 53; Bab 48 tetap dugaan kuat.
- Tidak ada pengampunan otomatis atau pengesahan semua klaim ayah pada Bab 54.
- Tidak ada isi `MSG-003` yang diketahui Jatmika sebelum jalur penerimaannya diputuskan; B04 tidak menampilkan atau mengutip pesan itu.
- Semua dialog yang memuat informasi baru memiliki sumber, penerima, dan batas pengetahuan yang cocok dengan POV Knowledge Ledger.

### 18.5 MSG-MYSTERY-PATCH-003 — keputusan Bab 4

- `MSG-002`/`EV-01`/`CU-001` adalah satu surat ayah; jumlah baris tidak ditetapkan.
- `CL-04` adalah petunjuk isi surat tersebut, bukan pesan tujuh baris.
- `MSG-003` adalah pesan terpisah yang tidak sampai; tidak dibaca/dikutip pada B04 dan belum memiliki Evidence/Custody ID.
- Judul B04 diselaraskan menjadi **Frasa yang Telah Ditemukan** pada Scene Card, Master Plot, dan Timeline.
- Konflik P0 identitas pesan ditutup. P0 lain di luar konflik ini tetap mengikuti register pemilik dan tidak otomatis ditutup oleh patch ini.

**Status patch pada Scene Card:** konflik identitas `MSG-003` vs surat ayah telah ditutup. B01/B04/B42/B48/B53/B54 telah melewati regression check terarah untuk konflik ini. Keenam Scene Card tetap `PROVISIONAL`, bukan `CERTIFIED`, karena metadata waktu/rute, akses, bukti independen Bab 48, serta detail identifikasi Bab 53 dan pengakuan Bab 54 masih memerlukan pemeriksaan/pelengkapan.

## FIC-PATCH-002 — supersesi status dan dependensi B48–54

Keputusan terbaru yang mengikat:
- **B48:** slot 16 Mei 1833, 16.00–17.00. Inferensi kuat berdasarkan MSG-002/EV-01, MSG-001/EV-02, dan EV-05; lokasi Ayah belum diketahui. Status isi: `PROVISIONAL — inferensi konsisten; EV-05 pre-discovery custody/maker UNKNOWN`.
- **B49:** 17 Mei 1833, 08.00–12.00; kembali ke rumah keluarga; belum memperoleh PT-008.
- **B50:** 18 Mei 1833, 09.00–15.00; uji silang tiga bagian; belum memperoleh PT-008.
- **B51:** 19 Mei 1833, 14.00–17.00; identitas saksi tersamar terungkap dari kunci dan bukti yang telah ditanam.
- **B52:** 20 Mei 1833, 16.00–17.00; Ki menyampaikan MSG-016 secara lisan setelah syarat B51 terpenuhi. Jatmika menerima lokasi PT-008 dan kabar bahwa seseorang akan menunggu; ia belum mengetahui orang itu Ayah. MSG-016 tidak memiliki benda pembawa/custody.
- **B53:** 21 Mei 1833, 07.00–11.00; RT-007 (R), tiba PT-008 sekitar 09.30–10.00; konfirmasi langsung setelah pengenalan timbal balik.
- **B54:** 21 Mei 1833, 11.15–13.00; MSG-014 adalah kesaksian Ayah, bukan bukti independen otomatis.

**Status:** B48–B54 tetap `PROVISIONAL`. Jalur informasi dan slot waktu naratif telah ditetapkan, tetapi RT-007 tetap rekonstruksi fiktif, custody awal EV-05 dan autentikasi simpul tetap UNKNOWN, sedangkan rincian ancaman dalam MSG-014 belum diuji silang. B01/B04/B42 memperoleh slot waktu fiktif melalui FIC-PATCH-002, tetapi metadata rute surat dan identitas kurir masih terbuka. Tidak ada perubahan ke `CERTIFIED` dalam patch ini.


### Metadata waktu FIC-R untuk B01/B04/B42

- **B01:** 2 Mei 1833, 08.30 Jatmika menerima satu surat `MSG-002` dari kurir titipan; 10.15 Nyai Sembadra menyampaikan kabar lisan `MSG-001`. Lokasi penerimaan surat dan rute kurir tetap mengikuti gap Route/Message/Custody.
- **B04:** 3 Mei 1833, 16.00–17.00; pembacaan lebih teliti atas surat yang sama, bukan MSG-003.
- **B42:** 14 Mei 1833, 19.00–19.45; pemeriksaan ulang surat yang sama, bukan objek atau custody baru.

Seluruh slot ini adalah rekonstruksi fiktif untuk kontinuitas, bukan tanggal sejarah.


## PROVENANCE-PATCH-003 — koreksi status B47–B48 dan B52–B53

- **B47:** EV-05 ditemukan/diobservasi oleh Jatmika pada 16 Mei 1833, 09.00–10.30 (`FIC-R`). Status provenance `BOUNDED`; asal pra-penemuan, pembuat, waktu pembuatan, custodian, dan akses terdahulu `UNKNOWN`. Jangan menulis Jatmika membawa objek kecuali ada tindakan eksplisit di naskah.
- **B48:** EV-05 tetap petunjuk fisik independen dari dua kanal pesan, tetapi kemiripan simpul hanya berasal dari memori personal Jatmika. Tidak ada atribusi kepada Ayah. Inferensi tetap `T`, bukan konfirmasi.
- **B52:** MSG-016 adalah relay lisan Ki kepada Jatmika; tidak ada surat atau objek. Isi yang diterima hanya lokasi PT-008 dan kabar seseorang akan menunggu. Jatmika tidak boleh menyebut orang tersebut Ayah sebagai fakta.
- **B53:** konfirmasi langsung bahwa Ayah hidup berasal dari pertemuan dan pengenalan timbal balik, bukan dari MSG-016 atau EV-05.

**Status Scene Card:** B47, B48, B52, dan B53 tetap `PROVISIONAL`. Patch menutup ketidakjelasan dengan batas provenance dan epistemik, bukan dengan mengangkat adegan menjadi `CERTIFIED`.

## PROVENANCE-PATCH-004 — batas adegan B01/B04/B42

- **B01, 2 Mei 1833, 08.30 (`FIC-R`):** Jatmika menerima satu surat `MSG-002` dari kurir titipan. Adegan wajib menjaga kurir sebagai peran yang berbeda dari perantara rumor; identitas dan rute kurir tidak perlu diungkap, tetapi mekanisme penyerahan harus dapat dipahami pembaca. Jangan menambahkan asal perjalanan, moda, atau ciri kurir yang belum diputuskan.
- **B01, 2 Mei 1833, 10.15 (`FIC-R`):** Nyai Sembadra menyampaikan `MSG-001` secara lisan. Ia bukan saksi kematian. Jatmika mengetahui kabar disampaikan, bukan kematian terbukti atau identitas perantara upstream.
- **B04:** pembacaan lebih teliti surat fisik `MSG-002` yang sama; tidak menambah dokumen atau pengetahuan tentang identitas kurir.
- **B42:** pemeriksaan ulang surat fisik yang sama; `MSG-011` tetap alias retired, bukan pesan/surat baru.
- Waktu upstream surat dan rumor tetap bounded unknown; lokasi adegan dan perjalanan tidak boleh dipalsukan presisinya. B01/B04/B42 tetap `PROVISIONAL`.

## TEMPORAL-PATCH-001 — waktu adegan dan akses POV

Metadata waktu wajib dipakai pada Scene Card terdampak:
- B01: 2 Mei 1833; `MSG-002` diterima 08.30; `MSG-001` diteruskan Nyai 10.15.
- B04: 3 Mei 16.00–17.00; pembacaan lebih teliti surat fisik yang sama.
- B42: 14 Mei 19.00–19.45; pemeriksaan ulang surat yang sama.
- B47: 16 Mei 09.00–10.30; observasi EV-05, bukan atribusi pembuat.
- B48: 16 Mei 16.00–17.00; inferensi, bukan konfirmasi.
- B49–B52: masing-masing 17 Mei 08.00–12.00; 18 Mei 09.00–15.00; 19 Mei 14.00–17.00; 20 Mei 16.00–17.00.
- B53: 21 Mei, perjalanan 07.00–sekitar 09.30/10.00, pertemuan 10.00–11.00.
- B54: 21 Mei 11.15–13.00.
Pertemuan Ayah–Ki pada 12 Mei adalah peristiwa off-page yang memberi Ki pengetahuan; jangan tampilkan sebagai pengetahuan Jatmika sampai MSG-016 diteruskan pada B52. Seluruh slot FIC-R. Scene Card tetap PROVISIONAL.

## ROUTE-PATCH-001 — batas kontinuitas perjalanan B53/B54

- **B53 / RT-007:** Jatmika berangkat dari tempat singgah fiktif di kawasan Banjarmangu pada 21 Mei 1833 pukul 07.00 dan tiba di PT-008 sekitar 09.30–10.00. Rentang 4–6 km, 2–3 jam, dan moda berjalan kaki (`MD-01`) adalah asumsi rekonstruksi fiktif, bukan data sejarah.
- Pertemuan berlangsung 10.00–11.00. Jika Jatmika tiba pada 09.30, jangan mengisi jeda tunggu hingga 10.00 dengan kejadian atau tokoh baru tanpa keputusan adegan.
- **B54:** slot mulai 11.15. Ada selang 15 menit setelah pertemuan B53; jangan mengasumsikan perjalanan ke lokasi lain. Pastikan lokasi B54 kompatibel dengan B53 atau buat keputusan perpindahan terpisah yang dapat diuji.
- Jangan menambah titik antara, jembatan, penyeberangan, nama dusun/jalan, atau koordinat PT-008. PT-008 tetap lokasi fiktif tanpa padanan situs nyata.
- MSG-002 dan MSG-001 tidak memiliki rute upstream yang dapat direkonstruksi. MSG-016 adalah relay lisan, bukan perjalanan kurir.

**Status:** B53 tetap `PROVISIONAL — narrative-feasible only`; Scene Card dan audit global tidak memperoleh sertifikasi dari patch ini.


## SCENE-CERTIFICATION-AUDIT-001 — hasil audit kesiapan Bab 1–60

- Audit selesai 1 Januari 2027 terhadap 60/60 rancangan bab.
- Hasil: `0/60 CERTIFIED`; seluruh bab tetap `PROVISIONAL`.
- Blocker universal: belum ada pemecahan konsisten menjadi Scene Card individual `Bxx-Sxx` dengan metadata per adegan sesuai template dan gate P0.
- Temuan P0/P1 per bab, cross-audit B01/B04/B42 dan B47–B54, serta daftar tindakan korektif terdapat pada `000_scene_certification_audit_001.md`.
- Tidak ada perubahan kanon, waktu, lokasi, provenance, custody, pengetahuan, atau status bukti dalam audit ini. Unknown tetap unknown; RT-007 tetap rekonstruksi fiktif yang hanya lolos uji konsistensi naratif.
- **Keputusan:** `COMPLETED — CERTIFICATION WITHHELD / 0 OF 60 CERTIFIED`.


## SCENE-CARD-EXPANSION-001 — pemecahan adegan terpilih menjadi Scene Card individual

**Status:** `APPLIED — 14 SCENE CARDS CREATED / PROVISIONAL / CERTIFICATION NOT REQUESTED`  
**Cakupan tahap ini:** B01, B04, B42, B47, B48, B49, B50, B51, B52, B53, B54.  
**Prinsip:** pemecahan mengikuti beat dan jangkar yang sudah ada. Scene Card tidak mengisi lokasi, waktu sub-adegan, dialog, benda, saksi, rute, atau tindakan custody yang belum ditetapkan. `OPEN` dan `SOURCE GAP` dipertahankan secara eksplisit. Semua tanggal/jam yang telah dikunci adalah `FIC-R`, bukan fakta sejarah.

### B01 — Surat dari Banjarmangu

#### B01-S01 — Penyerahan surat
- **Bab/urutan:** B01, beat penerimaan surat; urutan kronologis pertama pada bab.
- **Tanggal dan waktu:** 2 Mei 1833, 08.30 (`FIC-R`), waktu penerimaan Jatmika.
- **Lokasi:** `OPEN` — lokasi spesifik penerimaan belum ditetapkan.
- **POV:** Jatmika.
- **Tujuan POV:** menerima dan memahami surat yang dititipkan ayah tanpa menyimpulkan keadaan ayah saat ini.
- **Hambatan/tekanan:** asal-usul upstream surat, identitas kurir, dan kondisi autentikasi belum diketahui Jatmika/pembaca.
- **Aksi dan pilihan:** Jatmika menerima satu surat fisik dari kurir titipan tepercaya. Kurir hanya menjalankan penyerahan surat; tidak menyampaikan rumor kematian.
- **Perubahan pada akhir adegan:** Jatmika memiliki satu surat yang diatribusikan sementara kepada ayah berdasarkan pengenalan tulisan; atribusi bukan autentikasi final.
- **Pengetahuan awal POV:** belum menerima `MSG-002`; pengetahuan sebelumnya sesuai `PK-01` dan catatan penerimaan B01.
- **Informasi baru:** keberadaan dan isi surat hanya sejauh yang benar-benar dibaca pada tahap ini; cakupan baca awal `OPEN`. Waktu diterima 08.30; jangan mengarang waktu penulisan/pemberangkatan.
- **Bukti/benda:** `EV-01`, satu surat fisik `OBJ-LETTER-01`; autentikasi tulisan/material masih pending.
- **Custody sebelum → sesudah:** `CU-001`; Ayah → kurir titipan → Jatmika. Titik serah Ayah→kurir dan identitas kurir `UNKNOWN / SOURCE GAP`; setelah penerimaan Jatmika menjadi kustodian. Lokasi simpan berikutnya `OPEN`.
- **Pesan:** `MSG-002`; pengirim/penulis di tingkat atribusi plot: Ayah; pembawa: kurir titipan; penerima: Jatmika.
- **Clue/secret:** `CL-02/CL-06` sesuai keterkaitan B01 pada matriks; surat tidak membuktikan Ayah masih hidup saat diterima.
- **Rute/pergerakan:** tidak ada Route ID yang sah; `NO ROUTE CLAIM`. Jangan menghubungkan ke RT-004 atau rute lain.
- **Sumber sejarah/fiksi:** `FIC-R`; adegan dan metadata waktu fiktif untuk kontinuitas.
- **Dependensi:** `MSG-002`, `EV-01`, `CU-001`, `PK-01`, Timeline B01, Message/Evidence/Custody/Route Ledger.
- **Exit beat:** surat menjadi benda yang perlu dipahami; Jatmika belum tahu kabar kematian yang akan diterimanya kemudian.
- **Risiko kontinuitas:** menciptakan surat kedua; menampilkan identitas/rute kurir; menganggap tulisan autentik; mengaitkan kurir dengan perantara rumor; menyimpulkan Ayah hidup.
- **Status:** `PROVISIONAL`.

#### B01-S02 — Kabar yang diteruskan Nyai Sembadra
- **Bab/urutan:** B01, beat penerimaan kabar lisan; terjadi setelah penerimaan surat pada jangkar waktu.
- **Tanggal dan waktu:** 2 Mei 1833, 10.15 (`FIC-R`), waktu Nyai menyampaikan kabar kepada Jatmika.
- **Lokasi:** `OPEN` — lokasi percakapan tidak ditetapkan.
- **POV:** Jatmika.
- **Tujuan POV:** memahami kabar yang disampaikan dan menilai statusnya sebagai informasi, bukan fakta yang disaksikan.
- **Hambatan/tekanan:** Nyai bukan saksi kematian; identitas perantara, waktu/lokasi upstream, dan alasan kabar dipercaya tetap tidak diketahui.
- **Aksi dan pilihan:** Nyai menyampaikan kabar kematian yang ia terima dari orang lain. Jatmika dapat bertanya tentang sumber, tetapi jawaban rinci yang belum diputuskan tetap `OPEN`.
- **Perubahan pada akhir adegan:** Jatmika mengetahui bahwa ayahnya dikabarkan meninggal (`R`/hearsay), bukan bahwa kematian telah terbukti.
- **Pengetahuan awal POV:** Jatmika telah menerima surat pada 08.30; belum menerima rumor ini.
- **Informasi baru:** `MSG-001` diteruskan Nyai kepada Jatmika pada 10.15; reliabilitas terbatas karena hearsay. Nyai tidak mengaku melihat jenazah atau menyaksikan kematian.
- **Bukti/benda:** `EV-02` sebagai representasi klaim rumor; tidak ada benda fisik yang diserahkan.
- **Custody sebelum → sesudah:** `CU-002 = NOT-APPLICABLE`; tidak ada custody fisik.
- **Pesan:** `MSG-001`; rantai peran Ayah → perantara → Nyai Sembadra → Jatmika. Perantara rumor bukan kurir `MSG-002`; identitas upstream tetap bounded unknown.
- **Clue/secret:** `M-01`, `CL-02/CL-06` sesuai matriks; rumor tidak boleh diperlakukan sebagai bukti kematian.
- **Rute/pergerakan:** rantai informasi lisan; tidak ada rute geografis/Route ID yang dapat diklaim.
- **Sumber sejarah/fiksi:** `FIC-R`; transmisi kabar dan waktunya merupakan rekonstruksi fiktif.
- **Dependensi:** `MSG-001`, `EV-02`, `CU-002`, `PK-01`, Timeline B01, Message/Evidence/Custody/POV Ledger.
- **Exit beat:** ketidakselarasan antara surat dan rumor menjadi tekanan bagi Jatmika; belum menjadi kesimpulan bahwa rumor palsu.
- **Risiko kontinuitas:** Nyai dibuat saksi mata; rumor diberi detail jenazah/sebab/tanggal kematian; perantara disamakan dengan kurir; waktu 10.15 dipakai menghitung rute upstream.
- **Status:** `PROVISIONAL`.

#### B01-S03 — Keputusan untuk pulang dan menyelidiki
- **Bab/urutan:** B01, beat sintesis setelah kedua kanal informasi diterima.
- **Tanggal dan waktu:** Setelah 2 Mei 1833, 10.15 (`FIC-R`); jam akhir `OPEN`.
- **Lokasi:** `OPEN`.
- **POV:** Jatmika.
- **Tujuan POV:** menentukan respons terhadap dua informasi yang belum dapat dipadukan.
- **Hambatan/tekanan:** surat tidak membuktikan Ayah hidup; rumor tidak membuktikan Ayah mati; asal kedua jalur belum lengkap.
- **Aksi dan pilihan:** Jatmika menimbang surat dan kabar lisan lalu memutuskan pulang/menyelidiki. Tidak ada pengetahuan rahasia atau kesimpulan final yang boleh mendahului bukti.
- **Perubahan pada akhir adegan:** tujuan Jatmika bergeser menjadi mencari kejelasan; motivasi bukan karena ia tahu rumor palsu.
- **Pengetahuan awal POV:** `PK-01`; telah menerima `MSG-002` dan `MSG-001` pada dua waktu berbeda.
- **Informasi baru:** tidak ada pesan baru; hanya penalaran Jatmika atas informasi yang sudah diterima.
- **Bukti/benda:** `EV-01` tetap satu surat; `EV-02` tetap rumor. Tidak ada objek tambahan.
- **Custody sebelum → sesudah:** surat tetap dalam custody Jatmika menurut `CU-001`; rumor tetap `CU-002 NOT-APPLICABLE`. Lokasi penyimpanan surat `OPEN`.
- **Pesan:** tidak ada pesan baru; dependensi `MSG-001` dan `MSG-002`.
- **Clue/secret:** `M-01`, `CL-02/CL-06`; tafsir tetap terbuka.
- **Rute/pergerakan:** keputusan pulang belum cukup untuk menetapkan rute perjalanan; tidak ada Route ID/ETA.
- **Sumber sejarah/fiksi:** `FIC-R`; keputusan karakter dalam rancangan fiksi.
- **Dependensi:** B01-S01, B01-S02; `PK-01`; Message/Evidence/Custody/Timeline/Route Ledger.
- **Exit beat:** keputusan menyelidiki menggerakkan cerita menuju B02; rincian perjalanan harus menunggu Route Ledger.
- **Risiko kontinuitas:** Jatmika mengetahui Ayah hidup; Nyai dinyatakan saksi; satu pembawa mengantar kedua kanal; rute dibuat dari waktu penerimaan.
- **Status:** `PROVISIONAL`.

### B04 — Frasa yang Telah Ditemukan

#### B04-S01 — Membaca ulang frasa “telah ditemukan”
- **Bab/urutan:** B04, adegan pemeriksaan lebih teliti atas surat.
- **Tanggal dan waktu:** 3 Mei 1833, 16.00–17.00 (`FIC-R`).
- **Lokasi:** `OPEN`.
- **POV:** Jatmika.
- **Tujuan POV:** mengisolasi frasa yang dapat diuji dan membandingkan kemungkinan rujukannya.
- **Hambatan/tekanan:** referen frasa, objek yang ditemukan, penemu, dan waktu penemuan belum diketahui.
- **Aksi dan pilihan:** Jatmika membaca lebih teliti surat fisik yang sama dari B01; menimbang frasa minimum “telah ditemukan” tanpa mengubahnya menjadi penjelasan lengkap.
- **Perubahan pada akhir adegan:** ia mengetahui frasa tersebut (`K`) tetapi tafsir rujukannya tetap `T`.
- **Pengetahuan awal POV:** telah menerima surat dan rumor pada B01; belum memiliki jawaban tentang apa yang ditemukan.
- **Informasi baru:** pembacaan lebih teliti atas teks `MSG-002`; cakupan bagian lain yang dibaca/didengar `OPEN`.
- **Bukti/benda:** `EV-01`, `OBJ-LETTER-01`; surat yang sama, bukan salinan atau surat kedua.
- **Custody sebelum → sesudah:** `CU-001`; akses/pembacaan ulang tidak menciptakan custody event baru. Detail siapa hadir/menyentuh surat `OPEN`.
- **Pesan:** `MSG-002`. `MSG-003` tidak ditampilkan, dikutip, atau diketahui melalui adegan ini; `MSG-011` bukan objek terpisah.
- **Clue/secret:** `CL-01`, `CL-02`, `CL-04`; `CL-04` adalah petunjuk frasa surat, bukan pesan tujuh baris.
- **Rute/pergerakan:** tidak ada.
- **Sumber sejarah/fiksi:** `FIC-R`; isi manuskrip/teks surat adalah elemen fiksi proyek.
- **Dependensi:** B01-S01; `MSG-002`, `EV-01`, `CU-001`, `CL-01/02/04`, `PK-03`; Timeline B04.
- **Exit beat:** frasa menjadi pertanyaan investigatif; Jatmika belum tahu Ayah hidup, lokasi Ayah, atau mekanisme pemalsuan.
- **Risiko kontinuitas:** mengutip isi yang belum dikunci; menetapkan jumlah baris; memberi tokoh lain akses tanpa dicatat; menyamakan `MSG-003` dengan surat ayah.
- **Status:** `PROVISIONAL`.

### B42 — Surat untuk Jatmika

#### B42-S01 — Pemeriksaan ulang surat yang sama
- **Bab/urutan:** B42, akses lanjutan terhadap surat B01/B04.
- **Tanggal dan waktu:** 14 Mei 1833, 19.00–19.45 (`FIC-R`).
- **Lokasi:** `OPEN`.
- **POV:** Jatmika.
- **Tujuan POV:** menilai kembali frasa surat dalam terang petunjuk yang sudah tersedia, bukan menemukan surat baru.
- **Hambatan/tekanan:** ketidakselarasan lama belum mengungkap lokasi Ayah atau mekanisme pemalsuan; akses Sekar belum diputuskan.
- **Aksi dan pilihan:** Jatmika memeriksa kembali `MSG-002`/`EV-01`; membandingkan frasa “telah ditemukan” dengan petunjuk yang telah tersedia tanpa menambah tanda, kalimat, segel, lampiran, atau ciri material.
- **Perubahan pada akhir adegan:** dugaan bahwa kabar kematian mungkin tidak benar menguat (`T`), tetapi belum menjadi konfirmasi Ayah hidup (`C`).
- **Pengetahuan awal POV:** pengetahuan setelah B04 dan bab-bab sebelumnya sesuai `PK-19`; rincian petunjuk pembanding hanya yang sudah diperoleh Jatmika.
- **Informasi baru:** tidak ada pesan baru; peningkatan adalah inferensi dari surat dan petunjuk yang sudah ada.
- **Bukti/benda:** `EV-01`, satu surat fisik `OBJ-LETTER-01`.
- **Custody sebelum → sesudah:** `CU-001`; pembacaan ulang bukan custody event baru. Akses langsung Sekar/pihak lain `OPEN`.
- **Pesan:** `MSG-002`; `MSG-011` hanya alias historis `RETIRED / MERGED INTO MSG-002`.
- **Clue/secret:** `CL-36`, `M-01`, `PK-19`; tidak membuktikan lokasi atau status hidup Ayah.
- **Rute/pergerakan:** tidak ada.
- **Sumber sejarah/fiksi:** `FIC-R`; surat dan inferensi berada dalam kanon fiksi.
- **Dependensi:** B01-S01, B04-S01; `MSG-002`, `EV-01`, `CU-001`, `CL-36`, `M-01`, `PK-19`; Mystery/POV/Timeline Ledger.
- **Exit beat:** tujuan Jatmika bergeser dari memahami surat menuju mencari cara menguji kemungkinan Ayah masih hidup.
- **Risiko kontinuitas:** membuat surat kedua/MSG-011 aktif; mengklaim surat membuktikan Ayah hidup; memberi Sekar akses baca tanpa dasar; menambah detail material.
- **Status:** `PROVISIONAL`.

### B47 — Di Bawah Tanah

#### B47-S01 — Observasi ikat serat pada bundel
- **Bab/urutan:** B47, beat penemuan/observasi EV-05 dalam ruang penyimpanan.
- **Tanggal dan waktu:** 16 Mei 1833, 09.00–10.30 (`FIC-R`).
- **Lokasi:** ruang penyimpanan dalam rancangan fiksi; lokasi spesifik/denah akses `OPEN`.
- **POV:** Jatmika.
- **Tujuan POV:** mengamati ruang penyimpanan dan mengenali petunjuk yang relevan tanpa langsung menetapkan maknanya.
- **Hambatan/tekanan:** asal, pembuat, waktu pembuatan, kustodian pra-penemuan, dan akses terdahulu EV-05 tidak diketahui.
- **Aksi dan pilihan:** Jatmika mengobservasi ikat serat yang menahan satu bundel; pola simpul balik-ganda mengingatkannya pada pola yang dahulu diajarkan Ayah. Jangan menyatakan ia mengambil/memegang objek kecuali tindakan itu kelak ditetapkan eksplisit.
- **Perubahan pada akhir adegan:** Jatmika memiliki observasi dan kemiripan memori personal; belum memiliki atribusi pembuat.
- **Pengetahuan awal POV:** pengetahuan sebelum B47 sesuai `PK-22`; belum tahu siapa membuat atau mengikat EV-05.
- **Informasi baru:** observasi langsung `EV-05`; kemiripan pola berasal dari memori personal, bukan autentikasi.
- **Bukti/benda:** `EV-05`, ikat serat/simpul balik-ganda; provenance bounded, autentikasi/atribusi tidak tersedia.
- **Custody sebelum → sesudah:** `CU-011`; pra-penemuan `UNKNOWN / SOURCE GAP`. Observasi tidak otomatis berarti penguasaan/perpindahan custody.
- **Pesan:** tidak ada pesan baru.
- **Clue/secret:** `CL-41/CL-46` dan `M-01` sesuai matriks; kemiripan bukan bukti identitas pembuat.
- **Rute/pergerakan:** akses ke ruang penyimpanan belum memiliki Route ID; jalur masuk/keluar dan akses ruangan `OPEN`.
- **Sumber sejarah/fiksi:** `FIC-R`; ruang, objek, dan simpul merupakan rekonstruksi fiktif, bukan artefak sejarah terverifikasi.
- **Dependensi:** bab sebelumnya; `EV-05`, `CU-011`, `PK-22`, Mystery/Evidence/Custody/Route Ledger.
- **Exit beat:** petunjuk fisik menjadi salah satu dasar inferensi B48, tetapi tidak memberi lokasi Ayah.
- **Risiko kontinuitas:** mengatribusikan simpul kepada Ayah; menetapkan tanggal pembuatan; mengarang kustodian/akses; menyatakan Jatmika membawa objek.
- **Status:** `PROVISIONAL`.

### B48 — Orang yang Telah Mati

#### B48-S01 — Inferensi bahwa Ayah mungkin masih hidup
- **Bab/urutan:** B48, titik balik inferensial Bagian IV.
- **Tanggal dan waktu:** 16 Mei 1833, 16.00–17.00 (`FIC-R`).
- **Lokasi:** `OPEN`.
- **POV:** Jatmika.
- **Tujuan POV:** menguji apakah gabungan petunjuk cukup untuk mengubah prioritas penyelidikan.
- **Hambatan/tekanan:** tiap kanal memiliki keterbatasan; surat lama tidak menjamin keadaan Ayah saat ini; simpul dapat ditiru dan tidak mengidentifikasi pembuat.
- **Aksi dan pilihan:** Jatmika menimbang ketidakselarasan `MSG-002`/`EV-01` dan `MSG-001`/`EV-02` bersama observasi EV-05 dari B47; mempertimbangkan setidaknya satu alternatif yang masih masuk akal.
- **Perubahan pada akhir adegan:** inferensi kuat (`T`) bahwa Ayah mungkin hidup; tujuan Jatmika berubah menjadi mencari Ayah. Tidak ada konfirmasi langsung dan lokasi Ayah belum diketahui.
- **Pengetahuan awal POV:** setelah B47, `PK-22`; mengenal simpul hanya sebagai kemiripan pola.
- **Informasi baru:** tidak ada pesan baru; sintesis/penalaran `SRC-INF` atas sumber yang telah diterima.
- **Bukti/benda:** `EV-01`, `EV-02`, `EV-05`; tidak ada objek/pesan tambahan.
- **Custody sebelum → sesudah:** `CU-001` dan `CU-011` tetap sesuai status masing-masing; `CU-002 NOT-APPLICABLE`. Tidak ada custody event baru yang diasumsikan.
- **Pesan:** `MSG-001` dan `MSG-002`; keduanya tetap jalur berbeda.
- **Clue/secret:** `M-01`, `CL-36/CL-41/CL-46`; inferensi bukan payoff identitas.
- **Rute/pergerakan:** belum ada lokasi/arah pencarian yang ditetapkan; jangan membuat rute menuju PT-008 pada B48.
- **Sumber sejarah/fiksi:** `FIC-R`; inferensi tokoh dalam plot fiksi.
- **Dependensi:** B01-S01/S02, B42-S01, B47-S01; `MSG-001/002`, `EV-01/02/05`, `CU-001/002/011`, `PK-22`; Mystery/Timeline/Route Ledger.
- **Exit beat:** Jatmika memutuskan mencari petunjuk lanjutan; lokasi Ayah tetap tidak diketahui.
- **Risiko kontinuitas:** menyatakan Ayah hidup sebagai fakta; menyebut pembuat EV-05; mengulang rumor sebagai sumber independen; memberi Jatmika pengetahuan tentang pertemuan Ayah–Ki atau PT-008.
- **Status:** `PROVISIONAL`.

### B49 — Pintu Terakhir

#### B49-S01 — Meninjau ulang rumah keluarga
- **Bab/urutan:** B49, pencarian setelah inferensi B48.
- **Tanggal dan waktu:** 17 Mei 1833, 08.00–12.00 (`FIC-R`).
- **Lokasi:** rumah keluarga; rincian ruang/akses `OPEN`.
- **POV:** Jatmika (provisional sesuai fokus bab).
- **Tujuan POV:** menelusuri kembali petunjuk yang mengarah ke rumah keluarga.
- **Hambatan/tekanan:** petunjuk spesifik yang diperiksa, kondisi benda, dan jalur deduksi rinci belum dipetakan dalam Scene Card.
- **Aksi dan pilihan:** Jatmika kembali memeriksa rumah keluarga berdasarkan petunjuk yang sudah ditanam; jangan menambahkan benda, ruang rahasia, atau temuan baru tanpa register.
- **Perubahan pada akhir adegan:** pencarian bergerak melalui peninjauan ulang sumber keluarga; belum memperoleh lokasi Ayah/PT-008.
- **Pengetahuan awal POV:** inferensi kuat B48 (`T`); tidak mengetahui lokasi Ayah.
- **Informasi baru:** hasil pemeriksaan yang benar-benar ditetapkan di sumber belum dirinci; tandai `OPEN` sampai clue/evidence ID spesifik dipetakan.
- **Bukti/benda:** objek lama yang ditinjau belum diidentifikasi pada kartu ini; tidak ada EV baru yang dibuat.
- **Custody sebelum → sesudah:** akses rumah dan custody benda yang mungkin diperiksa `OPEN`; tidak ada perpindahan custody yang diasumsikan.
- **Pesan:** tidak ada pesan baru yang ditetapkan.
- **Clue/secret:** petunjuk kembali ke rumah keluarga; ID clue spesifik perlu dipetakan sebelum drafting final.
- **Rute/pergerakan:** rute menuju rumah dan perpindahan di dalam rumah belum memiliki jangkar cukup; tidak ada Route ID baru.
- **Sumber sejarah/fiksi:** `FIC-R`; rumah keluarga dan peristiwa berada dalam rancangan fiksi; jangan menyatakan situs historis nyata.
- **Dependensi:** B48-S01; Timeline B49; Master Plot B49; Mystery/Evidence/Custody/Route Ledger.
- **Exit beat:** hasil peninjauan menjadi dasar tahap uji silang manuskrip pada B50; belum membuka lokasi Ayah.
- **Risiko kontinuitas:** Jatmika memperoleh PT-008 dari rumah/EV-05; benda baru muncul tanpa provenance; akses rumah atau custody diasumsikan.
- **Status:** `PROVISIONAL — P1: clue/object-level mapping OPEN`.

### B50 — Serat Watu Lembu

#### B50-S01 — Uji silang tiga bagian Serat
- **Bab/urutan:** B50, sintesis manuskrip.
- **Tanggal dan waktu:** 18 Mei 1833, 09.00–15.00 (`FIC-R`).
- **Lokasi:** `OPEN`; ruang/tempat pembandingan belum ditetapkan.
- **POV:** Jatmika (provisional sesuai fokus bab).
- **Tujuan POV:** menguji hubungan tiga bagian Serat Watu Lembu dan batas kesimpulan yang dapat ditarik.
- **Hambatan/tekanan:** provenance, versi, penyalin, bahan, bagian hilang, dan autentikasi internal manuskrip masih harus dibatasi oleh register.
- **Aksi dan pilihan:** Jatmika melakukan uji silang atas tiga bagian yang sudah ada; tidak menciptakan bagian keempat atau menyatakan manuskrip artefak sejarah nyata.
- **Perubahan pada akhir adegan:** hubungan antarbagian menjadi lebih dapat dibaca; hasilnya menjadi dasar pemecahan kunci saksi, bukan pengetahuan lokasi Ayah.
- **Pengetahuan awal POV:** pemahaman bertahap atas manuskrip (`PK-02`); belum memperoleh identitas saksi pada awal adegan.
- **Informasi baru:** hasil perbandingan tiga bagian; klaim hanya sejauh yang benar-benar didukung teks dan pembanding.
- **Bukti/benda:** tiga bagian Serat Watu Lembu fiktif; ID evidence/versi/custody rinci harus diambil dari register sebelum prosa final.
- **Custody sebelum → sesudah:** pemegang dan perpindahan tiap bagian tidak dispesifikkan di kartu ini; rujuk Custody Ledger, jangan mengasumsikan semua bagian di tangan Jatmika.
- **Pesan:** tidak ada pesan baru.
- **Clue/secret:** `PK-02`, kunci menuju identitas saksi tersamar; ID clue spesifik harus dicocokkan sebelum final.
- **Rute/pergerakan:** tidak ada rute baru yang ditetapkan.
- **Sumber sejarah/fiksi:** manuskrip dan tiga bagiannya adalah fiksi; bukan dokumen sejarah autentik.
- **Dependensi:** B49-S01; `PK-02`; Master Plot B50; Evidence/Custody/Mystery/POV/Timeline Ledger.
- **Exit beat:** pembandingan menyiapkan identifikasi saksi pada B51; tidak mengungkap lokasi Ayah.
- **Risiko kontinuitas:** menyatakan autentikasi lebih kuat daripada bukti; menggabungkan bagian tanpa metode; mengklaim Jatmika menguasai seluruh bagian; membuka identitas tanpa rantai bukti.
- **Status:** `PROVISIONAL — P1: evidence/version/custody mapping OPEN`.

### B51 — Nama yang Sebenarnya

#### B51-S01 — Mengungkap identitas saksi tersamar
- **Bab/urutan:** B51, payoff identitas saksi.
- **Tanggal dan waktu:** 19 Mei 1833, 14.00–17.00 (`FIC-R`).
- **Lokasi:** `OPEN`.
- **POV:** Jatmika (provisional sesuai fokus bab).
- **Tujuan POV:** menguji kunci nama samaran terhadap bukti pendukung sebelum menerima identitas.
- **Hambatan/tekanan:** identitas saksi tidak boleh terungkap melalui intuisi atau satu pengakuan saja; nama dan rantai pembuktiannya belum dispesifikkan pada kartu.
- **Aksi dan pilihan:** Jatmika menerapkan kunci yang sudah ditanam dan membandingkannya dengan bukti pendukung; identitas hanya dapat dinyatakan jika lebih dari satu jalur mendukung.
- **Perubahan pada akhir adegan:** identitas saksi tersamar terungkap dalam batas bukti yang tersedia; identitas saksi lain tidak otomatis terbuka.
- **Pengetahuan awal POV:** hasil uji silang tiga bagian B50; pengetahuan sebelumnya sesuai `PK-06`.
- **Informasi baru:** kesimpulan identitas saksi melalui `SRC-DOC`/`SRC-OBJ` dan bukti pendukung independen; nama dan ID pendukung harus dipetakan sebelum drafting.
- **Bukti/benda:** kunci nama samaran dan pembanding yang telah ditanam; ID evidence spesifik `OPEN` pada kartu ini.
- **Custody sebelum → sesudah:** siapa menguasai kunci dan pembanding serta akses tokoh lain harus diambil dari Custody Ledger; tidak ada perpindahan baru diasumsikan.
- **Pesan:** tidak ada pesan baru yang ditetapkan.
- **Clue/secret:** `PK-06`; clue/ID spesifik harus dicocokkan dengan Mystery Ledger.
- **Rute/pergerakan:** tidak ada rute baru.
- **Sumber sejarah/fiksi:** identitas saksi dan rantai kunci adalah konstruksi fiksi; tidak boleh ditempelkan ke orang sejarah nyata tanpa dasar.
- **Dependensi:** B50-S01; `PK-06`; Master Plot B51; Mystery/Evidence/Custody/POV/Timeline Ledger.
- **Exit beat:** syarat yang membuka relay bersyarat dari Ki pada B52 telah terpenuhi; Jatmika belum tahu lokasi Ayah.
- **Risiko kontinuitas:** mengungkap nama tanpa dua jalur bukti; mengubah identitas saksi menjadi identitas semua pihak; mengungkap PT-008 terlalu dini.
- **Status:** `PROVISIONAL — P1: identity proof chain must be mapped`.

### B52 — Pengakuan Ki Wirasentika

#### B52-S01 — Pengakuan Ki dan relay petunjuk bersyarat
- **Bab/urutan:** B52, percakapan Ki–Jatmika setelah syarat B51 terpenuhi.
- **Tanggal dan waktu:** 20 Mei 1833, 16.00–17.00 (`FIC-R`).
- **Lokasi:** `OPEN` — lokasi percakapan tidak ditetapkan dalam jangkar yang tersedia.
- **POV:** Jatmika.
- **Tujuan POV:** memahami pengakuan Ki tentang peran penulis/penghapus nama serta menerima petunjuk berikutnya tanpa menganggap identitas orang yang menunggu telah diketahui.
- **Hambatan/tekanan:** pengakuan Ki adalah klaim yang harus diuji silang; relay lokasi tidak mengautentikasi siapa yang menunggu.
- **Aksi dan pilihan:** Ki menjelaskan perannya sesuai batas Master Plot/Message Ledger dan menyampaikan secara lisan instruksi bersyarat yang sebelumnya diberikan Ayah. Urutan internal pengakuan dan relay dalam slot satu jam ini `OPEN`; jangan menciptakan sub-jam.
- **Perubahan pada akhir adegan:** Jatmika mengetahui lokasi fiktif PT-008 dan bahwa seseorang akan menunggu; ia belum mengetahui bahwa orang itu Ayah. Ia juga mengetahui Ki mengaku terlibat, tetapi kebenaran tiap klaim tetap perlu uji silang.
- **Pengetahuan awal POV:** setelah B51; belum memiliki lokasi Ayah.
- **Informasi baru:** `MSG-016` relay lisan Ki→Jatmika pada 20 Mei 16.00–17.00; isi terbatas pada PT-008 dan kabar seseorang menunggu. Pengakuan Ki tentang peran penulis/penghapus nama merupakan `SRC-CON`, bukan bukti independen.
- **Bukti/benda:** tidak ada objek fisik baru; tidak ada surat, token, atau catatan pembawa MSG-016.
- **Custody sebelum → sesudah:** `NOT-APPLICABLE` untuk `MSG-016`; tidak dibuat CU/CE/EV baru.
- **Pesan:** `MSG-016`; Ayah→Ki pada 12 Mei 1833, 16.00–17.00 (`FIC-R`), lalu Ki→Jatmika pada B52 20 Mei 1833, 16.00–17.00 (`FIC-R`).
- **Clue/secret:** `PK-03`, `PK-06`; pengakuan mentor dan relay lokasi adalah dua fungsi informasi dalam adegan, jangan menjadikan relay bukti identitas orang yang menunggu.
- **Rute/pergerakan:** tidak ada rute fisik dalam relay; RT-007 belum dijalani sampai B53.
- **Sumber sejarah/fiksi:** `FIC-R`; pertemuan/relay dan PT-008 adalah konstruksi fiksi.
- **Dependensi:** B51-S01; pertemuan Ayah–Ki 12 Mei sebagai sumber upstream MSG-016; `MSG-016`, `PK-03/06`, Master Plot B52, Message/POV/Mystery/Timeline/Custody Ledger.
- **Exit beat:** Jatmika memutuskan mengikuti petunjuk ke PT-008, tetapi tidak tahu siapa yang akan ditemui.
- **Risiko kontinuitas:** Jatmika menyebut Ayah sebagai orang yang menunggu; MSG-016 diwujudkan sebagai surat/benda; pengakuan Ki dianggap seluruhnya terbukti; menambah rute Ayah–Ki.
- **Status:** `PROVISIONAL`.

### B53 — Ayah yang Hilang

#### B53-S01 — Perjalanan menuju PT-008
- **Bab/urutan:** B53, perjalanan sebelum pertemuan.
- **Tanggal dan waktu:** 21 Mei 1833 (`FIC-R`); berangkat 07.00; tiba sekitar 09.30–10.00.
- **Lokasi:** tempat singgah sementara Jatmika di kawasan Banjarmangu → PT-008, pondok singgah fiktif tanpa nama di kawasan Banjarwatulembu. Tidak ada alamat/koordinat atau padanan situs nyata.
- **POV:** Jatmika.
- **Tujuan POV:** mencapai titik pertemuan berdasarkan petunjuk MSG-016.
- **Hambatan/tekanan:** lintasan dan kondisi medan rinci tidak diketahui; rute adalah rekonstruksi fiktif, bukan rute historis terverifikasi.
- **Aksi dan pilihan:** Jatmika berjalan kaki melalui `RT-007`; jangan menambahkan titik antara, dusun, jalan, jembatan, penyeberangan, atau peristiwa selama jeda tunggu.
- **Perubahan pada akhir adegan:** Jatmika tiba di PT-008 sekitar 09.30–10.00; kedatangan tidak mengungkap identitas orang yang menunggu.
- **Pengetahuan awal POV:** menerima `MSG-016` pada B52; mengetahui lokasi dan bahwa seseorang akan menunggu, bukan bahwa orang itu Ayah.
- **Informasi baru:** tidak ada pesan baru; hanya progres perjalanan dan kedatangan.
- **Bukti/benda:** tidak ada benda identifikasi baru yang ditetapkan.
- **Custody sebelum → sesudah:** tidak ada perubahan custody yang ditetapkan; jangan menyatakan Jatmika membawa EV-05 atau surat sebagai alat identifikasi.
- **Pesan:** `MSG-016` adalah sumber petunjuk lokasi, bukan benda yang dibawa.
- **Clue/secret:** PT-008 sebagai lokasi yang disebut dalam relay; identitas penunggu tetap unknown.
- **Rute/pergerakan:** `RT-007`, `MD-01` berjalan kaki; 4–6 km dan 2–3 jam adalah asumsi dramaturgis `R`, bukan hasil ukur.
- **Sumber sejarah/fiksi:** `R / FIC-R`; titik awal/akhir dan parameter lintasan merupakan rekonstruksi fiktif.
- **Dependensi:** B52-S01; `MSG-016`, `RT-007`, PT-008, Timeline B53, Route Ledger.
- **Exit beat:** Jatmika tiba dan bersiap menghadapi orang yang menunggu; identitas belum diketahui sebelum interaksi.
- **Risiko kontinuitas:** mengklaim RT-007 historis; menambah detail geografis; mengungkap Ayah sebelum identifikasi; menggunakan EV-05/surat sebagai autentikator.
- **Status:** `PROVISIONAL — narrative-feasible only`.

#### B53-S02 — Pengenalan timbal balik
- **Bab/urutan:** B53, pertemuan setelah perjalanan.
- **Tanggal dan waktu:** 21 Mei 1833, 10.00–11.00 (`FIC-R`).
- **Lokasi:** PT-008, pondok singgah fiktif tanpa nama di kawasan Banjarwatulembu.
- **POV:** Jatmika.
- **Tujuan POV:** mengidentifikasi orang yang menunggu dan memastikan pengenalan timbal balik melalui pengalaman personal.
- **Hambatan/tekanan:** Jatmika belum tahu identitas orang itu; pengenalan tidak boleh menjadi autentikasi ilmiah atau pengampunan instan.
- **Aksi dan pilihan:** urutan: Jatmika melihat/mengenali secara tentatif melalui wajah dan suara familier serta kebiasaan Ayah mengetuk dua kali dengan buku jari sebelum membetulkan satu baris; pertukaran latihan membaca masa kecil memberi pengenalan timbal balik; Jatmika memperoleh konfirmasi langsung bahwa Ayah hidup.
- **Perubahan pada akhir adegan:** Jatmika mengetahui Ayah hidup melalui pengalaman langsung (`SRC-EXP`); luka relasi tetap terbuka.
- **Pengetahuan awal POV:** laporan Ki bahwa seseorang akan menunggu; belum mengetahui identitasnya.
- **Informasi baru:** konfirmasi langsung Ayah hidup; ciri ketukan dan latihan membaca adalah memori personal fiktif, bukan tanda material yang dapat dipindahkan.
- **Bukti/benda:** tidak ada bukti fisik baru; tidak ada surat baru.
- **Custody sebelum → sesudah:** tidak ada custody event baru yang ditetapkan.
- **Pesan:** tidak ada pesan baru; `MSG-016` hanya petunjuk lokasi dari B52.
- **Clue/secret:** `M-01`, `CL-46`, `PK-22/24`; payoff identitas Ayah melalui pengalaman langsung.
- **Rute/pergerakan:** RT-007 telah selesai; tidak ada perpindahan tambahan yang diasumsikan.
- **Sumber sejarah/fiksi:** `FIC-R`; wajah/suara/ciri kebiasaan dan latihan membaca adalah rekonstruksi fiktif.
- **Dependensi:** B53-S01; B52-S01; `MSG-016`, PT-008, RT-007, Character/POV/Mystery/Timeline Ledger.
- **Exit beat:** kepastian Ayah hidup membuka pertanyaan mengapa Jatmika dibiarkan percaya bahwa Ayah telah mati.
- **Risiko kontinuitas:** mendahulukan eksposisi motif; menganggap pengenalan sebagai autentikasi ilmiah; memberi orang absen pengetahuan tentang pertemuan; mengubah pertemuan menjadi rekonsiliasi.
- **Status:** `PROVISIONAL`.

### B54 — Kebohongan yang Menyelamatkan

#### B54-S01 — Penjelasan Ayah dan pertanyaan Jatmika
- **Bab/urutan:** B54, percakapan setelah konfirmasi langsung B53.
- **Tanggal dan waktu:** 21 Mei 1833, 11.15–13.00 (`FIC-R`).
- **Lokasi:** harus kompatibel dengan lokasi B53/PT-008 atau perpindahan harus diputuskan terpisah; untuk sementara `PT-008 / lokasi percakapan belum dipastikan`. Tidak ada rute perpindahan tambahan.
- **POV:** Jatmika.
- **Tujuan POV:** mendengar penjelasan Ayah sambil menguji alasan perlindungan dan dampak kebohongan.
- **Hambatan/tekanan:** Ayah adalah sumber langsung untuk motif yang ia klaim; rincian ancaman, waktu, lokasi, orang yang membantu, dan mekanisme teknis belum seluruhnya ditetapkan atau diverifikasi.
- **Aksi dan pilihan:** Ayah menjelaskan melalui `MSG-014` bahwa ia mengatur kabar kematian untuk menjauhkan Jatmika dari ancaman. Jatmika menyoal hilangnya pilihan, beban yang ditanggung Nyai, dan akibat kebohongan. Ayah tidak memperoleh pengampunan otomatis.
- **Perubahan pada akhir adegan:** Jatmika mengetahui alasan yang dikemukakan Ayah (`SRC-CON`/kesaksian); ia belum wajib menerima atau menganggap semua rincian terbukti.
- **Pengetahuan awal POV:** fakta Ayah hidup telah dikonfirmasi langsung pada B53 (`C`); motif dan rincian rekayasa belum diketahui.
- **Informasi baru:** penjelasan lisan Ayah `MSG-014`; klaim perlindungan dan rantai rumor sesuai kanon.
- **Bukti/benda:** tidak ada bukti independen baru yang ditetapkan. Jangan menambah akta kematian, surat, jenazah, atau benda pendukung yang tidak tercatat.
- **Custody sebelum → sesudah:** tidak ada custody event baru yang ditetapkan.
- **Pesan:** `MSG-014`, kesaksian lisan Ayah. Rantai rumor yang dijelaskan: Ayah mengatur rekayasa → perantara → Nyai Sembadra → Jatmika. Surat `MSG-002` ditulis sebelum pemalsuan dan dibawa kurir berbeda.
- **Clue/secret:** `M-01`, `PK-01/02/03/24`; motif perlindungan adalah klaim Ayah dan tidak otomatis membenarkan akibat.
- **Rute/pergerakan:** tidak ada rute tambahan; jangan mengasumsikan perpindahan lokasi dalam selang 15 menit antara slot B53 dan awal B54.
- **Sumber sejarah/fiksi:** `FIC-R`; percakapan dan motif adalah fiksi; tidak boleh dipakai sebagai klaim tentang orang/peristiwa sejarah nyata.
- **Dependensi:** B53-S02; `MSG-001`, `MSG-002`, `MSG-014`, `EV-01/02`, `CU-001/002`, `PK-01/02/03/24`; Master Plot, Message/Evidence/Custody/POV/Mystery/Timeline/Route/Character Matrix.
- **Exit beat:** Jatmika memahami alasan yang dikemukakan Ayah tetapi harus menilai apakah perlindungan dapat membenarkan kebohongan dan apa yang masih perlu diverifikasi.
- **Risiko kontinuitas:** pengakuan dianggap bukti independen; detail ancaman diimprovisasi; kurir disamakan dengan perantara; Nyai dijadikan saksi; pengampunan instan; perpindahan lokasi tanpa rute.
- **Status:** `PROVISIONAL`.

### Rekap hasil ekspansi tahap 001

| Bab | Scene Card | Jumlah | Status |
|---|---|---:|---|
| B01 | B01-S01–S03 | 3 | PROVISIONAL |
| B04 | B04-S01 | 1 | PROVISIONAL |
| B42 | B42-S01 | 1 | PROVISIONAL |
| B47 | B47-S01 | 1 | PROVISIONAL |
| B48 | B48-S01 | 1 | PROVISIONAL |
| B49 | B49-S01 | 1 | PROVISIONAL |
| B50 | B50-S01 | 1 | PROVISIONAL |
| B51 | B51-S01 | 1 | PROVISIONAL |
| B52 | B52-S01 | 1 | PROVISIONAL |
| B53 | B53-S01–S02 | 2 | PROVISIONAL |
| B54 | B54-S01 | 1 | PROVISIONAL |
| **Total** |  | **14** | **0 CERTIFIED** |

**Batas tahap:** ekspansi ini mengubah bentuk pencatatan Scene Card, bukan kanon register. Bab B49–B52 memiliki satu kartu masing-masing karena sumber saat ini hanya memberi satu fungsi/slot adegan yang dapat dipastikan; jangan memecahnya lagi menjadi subadegan dengan jam, lokasi, atau tindakan baru sebelum detail tersebut ditetapkan. B01 dipisah menurut dua penerimaan pesan dan keputusan setelahnya; B53 dipisah menurut perjalanan dan pertemuan. Semua kartu tetap `PROVISIONAL`; audit sertifikasi lanjutan baru layak setelah P1 mapping dan gap yang ditandai diselesaikan.

---

# SCENE-CARD-INTEGRATION-002 — integrasi ekspansi individual

**Tanggal:** 1 Januari 2027  
**Sumber ekspansi:** `000_scene_card_expansion_002.md`  
**Sumber kartu sebelumnya:** `SCENE-CARD-EXPANSION-001` (14 kartu, dipertahankan)  
**Status integrasi:** `APPLIED — 147 ADDITIONAL INDIVIDUAL SCENE CARDS / 161 TOTAL / ALL PROVISIONAL`

## A. Aturan integrasi

1. Kartu B01, B04, B42, dan B47–B54 dari EXPANSION-001 tetap menjadi kartu pemilik; tidak diduplikasi.
2. Bagian kartu individual baru dari EXPANSION-002 dimasukkan di bawah ini untuk B02–B03, B05–B41, B43–B46, dan B55–B60.
3. Identitas `Bxx-Sxx` pada ekspansi adalah ID kerja; bila ditemukan benturan dengan ID kanonis terdahulu, wajib dicatat melalui crosswalk, bukan diam-diam diganti.
4. Kartu ringkas tidak menambah waktu, tempat, objek, tindakan custody, saksi, rute, atau fakta sejarah. Status `OPEN`, `UNKNOWN`, `SOURCE GAP`, `FIC-R`, `HELD`, dan `PROVISIONAL` dipertahankan.
5. Integrasi ini tidak mengubah Master Plot, Timeline, Message, Evidence, Custody, POV Knowledge, Mystery, atau Route Ledger. Temuan regresi dicatat terpisah.

## B. Kartu individual hasil integrasi — B02–B41, B43–B46, B55–B60

## 2. Gelombang I — B02–B03 dan B05–B12

### B02 — Jalan Menuju Banjar Lama

**Fungsi bab:** Memindahkan Jatmika dari pemicu personal Bab 1 ke ruang sosial-geografis Banjar lama; memperkenalkan perubahan lanskap dan suasana tanpa mengubah perjalanan menjadi kuliah sejarah.

#### B02-S01 — Keputusan untuk Berangkat
- **Urutan:** Sesudah B01; `REL`.
- **POV:** Jatmika (kerja; tunduk pada POV Knowledge Ledger).
- **Tujuan:** Menentukan langkah pulang/menyelidiki meskipun belum tahu apakah kabar kematian benar.
- **Hambatan:** Informasi tidak lengkap; ketidakpastian tentang keadaan rumah dan ayah.
- **Aksi:** Jatmika menyiapkan perjalanan dan memilih membawa surat `MSG-002` sebagai benda yang perlu dijaga. Persiapan tidak boleh menambahkan barang penting yang belum ada dalam Character/Custody Ledger.
- **Perubahan:** Keputusan investigasi menjadi tindakan konkret.
- **Bukti/pesan/custody:** `EV-01`/`CU-001` tetap satu surat fisik; jangan membuat salinan atau perpindahan kustodian tambahan.
- **Pengetahuan:** Jatmika tetap hanya mengetahui kabar `MSG-001` sebagai rumor dan tulisan surat sebagai atribusi awal.
- **Risiko:** Jangan menyiratkan ia telah menyimpulkan ayah hidup.
- **Exit:** Perjalanan dimulai; tujuan langsung adalah pulang dan memeriksa keadaan, bukan mengejar lokasi ayah.
- **Status:** PROVISIONAL.

#### B02-S02 — Medan dan Perjalanan
- **Urutan:** Sesudah B02-S01; lama perjalanan OPEN.
- **POV:** Jatmika.
- **Tujuan:** Menempuh perjalanan pulang sambil mengamati perubahan lingkungan.
- **Hambatan:** Kondisi jalan, medan, sungai, cuaca, dan moda belum memiliki parameter kanonis lengkap.
- **Aksi:** Tampilkan perjalanan hanya pada titik-titik yang didukung Route Ledger. Detail lanskap boleh bersifat inderawi, tetapi jangan menamai jalan/jembatan modern sebagai fitur 1830-an.
- **Informasi baru:** Jatmika menangkap kesan perubahan sosial dan geografis; kesan bukan bukti administratif.
- **Rute:** `OPEN` sampai Route Ledger memberi titik, moda, rentang jarak/durasi dan risiko. Jangan memberi angka tempuh.
- **Risiko:** Perjalanan tidak boleh selesai sebelum durasi yang masuk akal; jangan membuat tokoh berada di dua tempat.
- **Exit:** Jatmika mendekati kawasan asal; ketegangan bergeser dari kabar abstrak ke kemungkinan menemukan rumah yang berubah.
- **Status:** PROVISIONAL; metadata rute OPEN.

#### B02-S03 — Ambang Banjar Lama
- **Urutan:** Menjelang akhir B02; lokasi spesifik OPEN.
- **POV:** Jatmika.
- **Tujuan:** Mengorientasikan diri terhadap kawasan yang dikenalnya.
- **Hambatan:** Ingatan pribadi tidak selalu cocok dengan keadaan sekarang; lanskap historis tidak boleh diproyeksikan dari peta modern.
- **Aksi:** Jatmika mengenali hanya fitur yang secara wajar pernah ia ketahui; narasi membedakan ingatan, pengamatan, dan cerita orang.
- **Perubahan:** Rumah/ruang keluarga menjadi sasaran pemeriksaan segera.
- **Exit:** Ia tiba di sekitar rumah ayah; Bab 3 dapat dimulai setelah perjalanan selesai.
- **Status:** PROVISIONAL.

### B03 — Rumah yang Tidak Berpenghuni

**Fungsi bab:** Menetapkan rumah sebagai ruang investigasi dan menunjukkan kemungkinan akses pihak lain tanpa menuduh pelaku.

#### B03-S01 — Kedatangan di Rumah
- **Urutan:** Setelah perjalanan B02; tanggal/jam OPEN.
- **POV:** Jatmika.
- **Tujuan:** Memastikan keadaan rumah dan mencari tanda keberadaan ayah.
- **Hambatan:** Rumah kosong; tidak ada saksi yang langsung menjelaskan keadaan.
- **Aksi:** Jatmika mengamati bagian luar sebelum masuk. Catat pintu, jendela, jalur masuk dan keadaan sekitar hanya sebagai observasi, bukan kesimpulan.
- **Informasi baru:** Rumah tidak berpenghuni pada saat kedatangan.
- **Bukti:** Belum tetapkan benda tertentu sebagai EV baru. Observasi keadaan ruang tidak otomatis menjadi artefak terpisah.
- **Custody:** Tidak ada perpindahan benda yang diasumsikan.
- **Exit:** Jatmika memilih memeriksa bagian dalam.
- **Status:** PROVISIONAL.

#### B03-S02 — Pemeriksaan Ruang
- **POV:** Jatmika.
- **Tujuan:** Menentukan apakah rumah ditinggalkan biasa atau pernah diperiksa orang lain.
- **Hambatan:** Jejak lama dan baru sulit dibedakan; waktu kejadian tidak diketahui.
- **Aksi:** Jatmika membandingkan keadaan yang terlihat dengan ingatan pribadi. Ia mencatat ketidakcocokan tanpa mengklaim siapa penyebabnya.
- **Perubahan:** Hipotesis “rumah kosong” berkembang menjadi “mungkin pernah dimasuki/diperiksa”.
- **Pengetahuan:** Hanya `T`; bukan pengetahuan tentang pelaku, motif, atau waktu.
- **Custody:** Setiap benda yang disentuh/dipindah harus dicocokkan dengan Custody Ledger; bila tidak ada catatan, jangan menulis pengambilan.
- **Exit:** Ada alasan untuk memeriksa jejak dan benda secara lebih teliti.
- **Status:** PROVISIONAL.

#### B03-S03 — Ruang yang Menyimpan Pertanyaan
- **POV:** Jatmika.
- **Tujuan:** Menentukan apa yang dapat diperiksa berikutnya.
- **Hambatan:** Ketiadaan saksi dan tidak adanya kepastian mengenai benda yang hilang.
- **Aksi:** Jatmika mengidentifikasi satu atau beberapa anomali yang memang sudah didukung kerangka cerita; detail benda spesifik harus diambil dari Evidence/Custody Ledger, bukan diciptakan di kartu ini.
- **Perubahan:** Rumah menjadi lokasi investigasi, bukan bukti langsung kejahatan.
- **Exit:** Ia beralih pada petunjuk keluarga/objek yang telah dikenal, membuka jalur B05.
- **Risiko:** Jangan menyatakan “rumah digeledah oleh antagonis” sebagai fakta.
- **Status:** PROVISIONAL; objek dan akses spesifik OPEN.

### B05 — Keris Watu Lembu

**Fungsi bab:** Memperkenalkan keris sebagai objek petunjuk; menanam tafsir awal yang masuk akal tetapi belum final.

#### B05-S01 — Objek dan Riwayat Keluarga
- **Urutan:** Sesudah B03; `REL`.
- **POV:** Jatmika.
- **Tujuan:** Memahami hubungan keris dengan cerita keluarga.
- **Hambatan:** Riwayat keris berasal dari ingatan/cerita yang reliabilitasnya belum ditetapkan.
- **Aksi:** Jatmika mengamati keris dan membandingkan ciri yang tampak dengan cerita yang pernah didengar.
- **Bukti/custody:** Identitas, pemilik, lokasi simpan, kondisi dan kustodian wajib disalin dari Evidence/Custody Ledger. Jangan menetapkan siapa menyerahkan keris jika ledger belum menyebutnya.
- **Informasi baru:** Ada ketidakcocokan antara tanda yang terlihat dan cerita keluarga.
- **Exit:** Jatmika memutuskan menguji tanda, bukan menerima makna turun-temurun.
- **Status:** PROVISIONAL; provenance keris harus diverifikasi.

#### B05-S02 — Pemeriksaan Tanda
- **POV:** Jatmika.
- **Tujuan:** Mengamati tanda secara lebih teliti.
- **Hambatan:** Pengetahuan simbolik terbatas; tanda dapat memiliki lebih dari satu fungsi.
- **Aksi:** Pemeriksaan visual dan perbandingan terbatas. Tidak menggunakan metode forensik modern.
- **Clue:** Tanda sebagai petunjuk kategori/jejak masih berupa tafsir; jangan menyatakan makna final.
- **Perubahan:** Keris tidak lagi semata-mata benda warisan; ia menjadi pertanyaan.
- **Exit:** Jatmika membutuhkan pembanding atau pengetahuan orang lain.
- **Status:** PROVISIONAL.

#### B05-S03 — Tafsir Awal yang Keliru
- **POV:** Jatmika.
- **Tujuan:** Membentuk hipotesis pertama.
- **Hambatan:** Data tidak cukup untuk membedakan lambang keluarga, penanda pemilik, atau penanda lain.
- **Aksi:** Jatmika mengajukan tafsir sementara dan menemukan satu ketidakcocokan.
- **Pengetahuan:** `T`, bukan `K`.
- **Risiko:** Red herring harus fair; jangan membuat simbol sengaja menipu tanpa dasar yang dapat ditinjau ulang.
- **Exit:** Pertanyaan tentang siapa yang memperhatikan Jatmika/objek mulai terasa, mengantar B06.
- **Status:** PROVISIONAL.

### B06 — Lelaki di Balik Kabut

**Fungsi bab:** Meningkatkan ancaman personal tanpa mengungkap identitas penguntit.

#### B06-S01 — Gangguan dalam Pengamatan
- **POV:** Jatmika.
- **Tujuan:** Menentukan apakah ia benar-benar sedang diikuti.
- **Hambatan:** Jarak, kabut/cuaca dan keterbatasan pandangan.
- **Aksi:** Jatmika melihat atau mendengar indikasi kehadiran orang lain; narasi hanya menyebut hal yang dapat ditangkap inderanya.
- **Informasi baru:** Ada kemungkinan seseorang mengamati atau mengikuti.
- **Exit:** Jatmika mengubah perilaku untuk menguji pengamatan.
- **Status:** PROVISIONAL.

#### B06-S02 — Uji Kesadaran
- **POV:** Jatmika.
- **Tujuan:** Membedakan kebetulan dari penguntitan.
- **Hambatan:** Tidak ada identifikasi wajah atau bukti motif.
- **Aksi:** Ia mengubah arah/berhenti/mengamati hanya jika pergerakan itu tidak menciptakan rute mustahil. Detail rute harus diuji.
- **Rute:** OPEN; tidak menambahkan RT baru.
- **Perubahan:** Kewaspadaan meningkat, tetapi identitas orang tetap UNKNOWN.
- **Exit:** Jatmika menyadari penyelidikan mungkin telah menarik perhatian.
- **Status:** PROVISIONAL.

#### B06-S03 — Ancaman Tanpa Nama
- **POV:** Jatmika.
- **Tujuan:** Memutuskan apakah akan melanjutkan penyelidikan.
- **Hambatan:** Ketidakpastian dan risiko yang belum terukur.
- **Aksi:** Jatmika memilih meneruskan pencarian dengan lebih hati-hati.
- **Larangan:** Jangan menamai penguntit, motif, atau afiliasinya.
- **Exit:** Ia tetap mengejar janji/pertemuan dengan saksi, mengantar B07.
- **Status:** PROVISIONAL.

### B07 — Saksi yang Menghilang

**Fungsi bab:** Menjadikan ketidakhadiran saksi sebagai petunjuk dan memperlihatkan rapuhnya jaringan informasi.

#### B07-S01 — Persiapan Pertemuan
- **POV:** Jatmika.
- **Tujuan:** Mendapat keterangan dari saksi yang dijanjikan.
- **Hambatan:** Metadata janji—siapa mengatur, kapan, dan melalui pesan apa—belum lengkap.
- **Aksi:** Tampilkan hanya mekanisme janji yang tercatat dalam Message Ledger. Bila belum tercatat, adegan harus menghindari detail pembuat/pembawa/jam.
- **Pesan:** ID dan jalur OPEN bila belum diputuskan.
- **Exit:** Jatmika menunggu atau mendatangi titik yang telah didukung.
- **Status:** PROVISIONAL; pesan dan lokasi OPEN.

#### B07-S02 — Kursi Kosong
- **POV:** Jatmika.
- **Tujuan:** Memastikan apakah saksi terlambat, batal, atau tidak pernah berniat datang.
- **Hambatan:** Tidak ada konfirmasi langsung.
- **Aksi:** Jatmika memeriksa keadaan sekitar dan bertanya secara terbatas kepada orang yang hadir, bila saksi tersebut memang ada.
- **Informasi baru:** Saksi tidak hadir pada waktu yang diharapkan; alasan UNKNOWN.
- **Perubahan:** Ketidakhadiran menambah beberapa hipotesis, bukan membuktikan penculikan.
- **Exit:** Jatmika menelusuri siapa yang terakhir berhubungan dengan saksi.
- **Status:** PROVISIONAL.

#### B07-S03 — Jejak yang Tidak Menjawab
- **POV:** Jatmika.
- **Tujuan:** Menentukan langkah penyelidikan selanjutnya.
- **Hambatan:** Kesaksian pihak lain mungkin hearsay atau berkepentingan.
- **Aksi:** Jatmika membedakan apa yang dilihat sendiri dari kabar orang.
- **Exit:** Ia membutuhkan pembaca catatan yang lebih berpengalaman; membuka B08.
- **Status:** PROVISIONAL.

### B08 — Ki Wirasentika

**Fungsi bab:** Memperkenalkan mentor sebagai sumber bantuan sekaligus ketergantungan; menanam ketegangan tanpa membocorkan pengakuan akhir.

#### B08-S01 — Pertemuan dengan Ki
- **POV:** Jatmika.
- **Tujuan:** Mendapat bantuan membaca atau memahami catatan.
- **Hambatan:** Jatmika belum tahu batas pengetahuan dan kepentingan Ki.
- **Aksi:** Ki menawarkan bantuan yang spesifik pada bahan yang benar-benar ditunjukkan kepadanya.
- **Pengetahuan Ki:** Tidak otomatis mengetahui seluruh isi surat, peta, atau manuskrip.
- **Exit:** Jatmika menerima bantuan secara bersyarat atau mengizinkan pemeriksaan terbatas.
- **Status:** PROVISIONAL.

#### B08-S02 — Pembacaan Terbatas
- **POV:** Jatmika.
- **Tujuan:** Menguji kemampuan Ki dan memperoleh petunjuk.
- **Hambatan:** Bahan yang tersedia mungkin tidak lengkap; interpretasi Ki dapat selektif.
- **Aksi:** Ki memberi satu pembacaan terbatas, bukan eksposisi menyeluruh. Bagian yang dibaca/diperlihatkan harus dicatat dalam Evidence/Custody/POV Ledger.
- **Perubahan:** Jatmika memperoleh arah baru, tetapi tidak memiliki alasan untuk mempercayai Ki sepenuhnya.
- **Exit:** Ki menjadi mitra yang berguna sekaligus sumber pertanyaan.
- **Status:** PROVISIONAL.

#### B08-S03 — Harga Bantuan
- **POV:** Jatmika.
- **Tujuan:** Menetapkan batas hubungan kerja.
- **Hambatan:** Ketergantungan pada keahlian Ki berhadapan dengan kecurigaan.
- **Aksi:** Jatmika memutuskan apa yang boleh diperlihatkan atau disimpan.
- **Risiko:** Jangan membuat Ki mengakses benda yang tidak diserahkan/diperlihatkan.
- **Exit:** Perbandingan dokumen mengarah pada nama yang hilang, B09.
- **Status:** PROVISIONAL.

### B09 — Nama yang Dihapus

**Fungsi bab:** Menanam misteri identitas melalui perbedaan versi daftar.

#### B09-S01 — Membaca Salinan
- **POV:** Jatmika.
- **Tujuan:** Memahami daftar yang sedang diperiksa.
- **Hambatan:** Status daftar, pembuat, tanggal dan hubungan dengan dokumen lain belum tentu diketahui.
- **Aksi:** Jatmika mengidentifikasi bagian yang tampak tidak lengkap; narasi menyebutnya salinan/versi hanya jika Evidence Register mendukung.
- **Bukti:** ID dan versi dokumen harus mengikuti Evidence Register; jangan membuat naskah asli baru.
- **Exit:** Ia memutuskan membandingkan bentuk dan susunan nama.
- **Status:** PROVISIONAL.

#### B09-S02 — Ruang Kosong pada Nama
- **POV:** Jatmika.
- **Tujuan:** Menentukan apakah nama hilang karena penghapusan, kesalahan salin, atau bentuk daftar yang berbeda.
- **Hambatan:** Satu versi tidak cukup untuk menentukan sebab.
- **Aksi:** Bandingkan ciri fisik dan susunan yang benar-benar tersedia.
- **Informasi baru:** Ada ketidakcocokan nama; waktu dan pelaku penghapusan UNKNOWN.
- **Perubahan:** Misteri bergeser dari “siapa” menjadi “bagaimana nama itu dihilangkan”.
- **Exit:** Jatmika membutuhkan konteks lokasi atau peta.
- **Status:** PROVISIONAL.

#### B09-S03 — Hipotesis Nama
- **POV:** Jatmika.
- **Tujuan:** Menyusun hipotesis kerja.
- **Hambatan:** Variasi ejaan dan kemungkinan nama samaran.
- **Aksi:** Jatmika menahan kesimpulan; catat varian grafis tanpa menyamakan identitas.
- **Exit:** Ia menguji petunjuk melalui geografi, B10.
- **Status:** PROVISIONAL.

### B10 — Jejak di Tepi Sungai

**Fungsi bab:** Menghubungkan petunjuk dokumen dengan geografi; menjadikan medan sebagai objek investigasi, bukan peta modern yang dianggap identik dengan 1830-an.

#### B10-S01 — Membaca Penanda
- **POV:** Jatmika.
- **Tujuan:** Memahami penanda pada peta/catatan.
- **Hambatan:** Peta dapat berupa artefak fiksi atau salinan; orientasi dan skala belum tentu pasti.
- **Aksi:** Jatmika membandingkan fitur yang disebut dalam bahan dengan pengetahuan medan yang ia miliki.
- **Bukti:** Provenance, versi dan custody peta wajib mengikuti Evidence/Custody Ledger.
- **Exit:** Ia memilih memeriksa kawasan tepi sungai yang disebut oleh petunjuk.
- **Status:** PROVISIONAL.

#### B10-S02 — Pemeriksaan Medan
- **POV:** Jatmika.
- **Tujuan:** Menguji apakah penanda dapat merujuk lokasi nyata.
- **Hambatan:** Aliran sungai dan bentang alam dapat berubah; lokasi spesifik belum diverifikasi.
- **Aksi:** Pengamatan lapangan terbatas; jangan menetapkan koordinat, jembatan, jalan, atau tebing tanpa dasar.
- **Rute:** OPEN; perjalanan tidak boleh diberi durasi/jarak tanpa Route Ledger.
- **Informasi baru:** Petunjuk mungkin merujuk fitur alam yang berubah; bukan identifikasi lokasi final.
- **Exit:** Temuan catatan kedua menjadi penghubung ke eskalasi B11.
- **Status:** PROVISIONAL.

#### B10-S03 — Batas Pembacaan
- **POV:** Jatmika.
- **Tujuan:** Memutuskan apakah petunjuk cukup untuk pencarian lanjutan.
- **Hambatan:** Ketidakcocokan antara peta dan medan.
- **Aksi:** Jatmika mencatat dua kemungkinan, menahan klaim tunggal.
- **Exit:** Investigasi menghasilkan penemuan catatan kedua sesuai urutan kanonis sebelum serangan B11.
- **Status:** PROVISIONAL.

### B11 — Malam Berdarah

**Fungsi bab:** Mengubah ancaman investigasi menjadi ancaman fisik dan memberi konsekuensi nyata. Kartu ini sengaja tidak mengunci korban, pelaku, mekanisme, atau waktu kalender karena gap P0 masih harus diselesaikan pada pemiliknya.

#### B11-S01 — Setelah Catatan Kedua
- **Urutan wajib:** Penemuan catatan kedua mendahului serangan; jangan dibalik.
- **POV:** Jatmika (kerja; validasi POV Ledger).
- **Tujuan:** Memahami catatan kedua dan menentukan tindakan berikutnya.
- **Hambatan:** Informasi belum lengkap; kemungkinan ada pihak lain yang menginginkan catatan.
- **Aksi:** Jatmika dan pihak yang hadir meninjau temuan sebatas akses mereka.
- **Bukti/custody:** Identitas catatan, siapa menemukan, siapa menyentuh, dan siapa menyimpan harus berasal dari Evidence/Custody Ledger.
- **Exit:** Perubahan situasi memaksa tokoh berpindah/bertindak; detail waktu dan rute OPEN.
- **Status:** PROVISIONAL; temporal/identity gap OPEN.

#### B11-S02 — Serangan
- **Urutan:** Setelah B11-S01.
- **POV:** Jatmika; tidak berpindah ke pikiran pelaku.
- **Tujuan POV:** Bertahan dan memahami ancaman langsung.
- **Hambatan:** Serangan mendadak; visibilitas dan posisi tokoh harus sesuai staging yang kelak disahkan.
- **Aksi:** Tulis hanya tindakan yang dapat dilihat/didengar/dirasakan Jatmika. Hindari urutan taktis terperinci yang belum disahkan.
- **Korban/pelaku:** OPEN; jangan menamai atau mengunci.
- **Bukti:** Luka, benda jatuh, jejak, atau saksi hanya boleh masuk bila Evidence Register menetapkan statusnya.
- **Exit:** Serangan berhenti/terputus; Jatmika menghadapi akibat yang dapat ia amati.
- **Status:** HELD untuk drafting final sampai gap P0 diselesaikan.

#### B11-S03 — Akibat dan Alibi
- **POV:** Jatmika.
- **Tujuan:** Menilai keadaan setelah serangan.
- **Hambatan:** Kepanikan, luka, saksi terbatas dan informasi yang belum lengkap.
- **Aksi:** Bedakan observasi langsung, kabar saksi, dan dugaan. Catat posisi tokoh, kondisi fisik, barang yang masih ada, dan custody.
- **Perubahan:** Penyelidikan kini memiliki biaya fisik; kepercayaan dan akses berubah.
- **Exit:** Bukti/fragmen yang tersisa mengarahkan ke peta terbelah B12.
- **Status:** HELD sampai korban, saksi, waktu, dan bukti diselesaikan.

### B12 — Peta yang Terbelah

**Fungsi bab:** Titik balik Bagian I; temuan peta menghubungkan rangkaian petunjuk tetapi tidak membuktikan ayah masih hidup.

#### B12-S01 — Menilai Temuan
- **POV:** Jatmika.
- **Tujuan:** Menentukan apa yang sebenarnya ditemukan setelah rangkaian B11.
- **Hambatan:** Keadaan fisik temuan dan custody pascaserangan harus konsisten.
- **Aksi:** Jatmika memeriksa bagian peta yang memang berada dalam aksesnya.
- **Bukti/custody:** ID, kondisi, asal dan perpindahan peta mengikuti Evidence/Custody Ledger; jangan membuat bagian tambahan.
- **Exit:** Ia menyadari peta tidak lengkap.
- **Status:** PROVISIONAL.

#### B12-S02 — Membaca Bagian yang Ada
- **POV:** Jatmika.
- **Tujuan:** Menghubungkan penanda peta dengan petunjuk sebelumnya.
- **Hambatan:** Bagian yang hilang membuat orientasi dan tafsir belum pasti.
- **Aksi:** Membandingkan peta dengan tanda keris, daftar nama, dan catatan yang telah tersedia; setiap hubungan harus ditulis sebagai hipotesis bila belum dibuktikan.
- **Clue:** Gunakan hanya CL ID yang telah terdaftar; jangan membuat ID baru.
- **Perubahan:** Potongan-potongan misteri tampak berhubungan, tetapi belum menjadi jawaban.
- **Exit:** Jatmika menyusun pencarian lanjutan.
- **Status:** PROVISIONAL.

#### B12-S03 — Plot Point I
- **POV:** Jatmika.
- **Tujuan:** Memilih melanjutkan penyelidikan dengan pemahaman bahwa persoalan melampaui kabar kematian.
- **Hambatan:** Ia belum tahu siapa yang menghapus nama, apa yang disimpan, atau apakah ayah hidup.
- **Aksi:** Jatmika memutuskan bekerja lebih sistematis dan mencari bantuan/akses yang diperlukan.
- **Perubahan:** Skala konflik melebar dari rumah tangga menjadi jaringan dokumen dan orang.
- **Exit:** Kebutuhan akan informasi lokal membuka B13 dan keterlibatan Sekar.
- **Larangan:** Jangan menjadikan B12 konfirmasi ayah hidup; konfirmasi langsung tetap B53.
- **Status:** PROVISIONAL.

## 3. Gelombang II — B13–B24 (urutan ekspansi berikutnya)

Kartu di bawah merupakan pemecahan individual tingkat kerja. Detail yang belum dimiliki register sengaja tidak diisi dengan fakta rekaan.

### B13 — Perempuan dari Desa Seberang
- **B13-S01 — Tawaran Sekar:** Sekar memperkenalkan informasi yang tidak dimiliki Jatmika. POV kerja Jatmika; sumber informasi Sekar wajib dijelaskan. Tujuan: menentukan apakah kerja sama berguna. Hambatan: syarat dan ketidakpercayaan. Exit: Jatmika meminta dasar informasi, bukan langsung menerima.
- **B13-S02 — Syarat Keterlibatan:** Sekar menetapkan batas/tujuan sendiri. Aksi harus memperlihatkan agensi, bukan menjadikannya alat eksposisi. Informasi baru hanya sebatas yang ia ketahui. Exit: kesepakatan kerja terbatas.
- **B13-S03 — Dua Jalur Pengetahuan:** Jatmika dan Sekar membedakan apa yang masing-masing ketahui. Catat sumber/waktu di POV Ledger. Exit: mereka memilih menguji dokumen bersama. Status PROVISIONAL.

### B14 — Catatan Sang Juru Tulis
- **B14-S01 — Menetapkan Dua Versi:** Identifikasi dokumen yang dibandingkan dari Evidence Register; jangan menyebutnya asli/salinan sebelum dasar ada.
- **B14-S02 — Membandingkan Perbedaan:** Periksa urutan, ejaan, bagian hilang, dan ciri material yang dapat diamati. Hasil tidak otomatis mengautentikasi.
- **B14-S03 — Batas Kesimpulan:** Jatmika dan Sekar mencatat perbedaan yang bermakna dan pertanyaan baru. Custody akses harus dicatat. Exit: pencarian menuju tempat persembunyian. Status PROVISIONAL.

### B15 — Rumah di Tengah Hutan
- **B15-S01 — Menentukan Tujuan:** Dasar lokasi dan jalur harus berasal dari clue/peta yang telah tersedia.
- **B15-S02 — Tiba di Tempat Kosong:** Tempat telah ditinggalkan; jangan menentukan kapan atau oleh siapa tanpa bukti.
- **B15-S03 — Membaca Sisa Kehadiran:** Amati jejak yang mungkin bertahan; bedakan observasi dari tafsir. Exit: kelompok menyadari pihak lain mungkin bergerak lebih dahulu. Status PROVISIONAL; route/custody OPEN.

### B16 — Tanda pada Pohon Tua
- **B16-S01 — Meninjau Simbol:** Tanda yang sudah ditanam diperiksa kembali. Jatmika melihat satu torehan pendek sekunder di bawah tanda utama; arahnya menghadap jalur menurun ke sumber air lama di kaki lereng (`FIC-R`).
- **B16-S02 — Membandingkan Konteks:** Jatmika menguji tafsir lambang keluarga terhadap kemungkinan penanda lokasi/kategori.
- **B16-S03 — Koreksi Tafsir:** Kesimpulan simbol sebagai penanda lokasi/kategori tetap provisional. Jatmika hanya mencatat kemungkinan bahwa torehan sekunder mengarah ke sumber air lama; ia belum mengidentifikasi sumur atau dugaan penyimpanan benda. Exit tetap pencarian daftar saksi. Status PROVISIONAL; detail lead FIC-R.

### B17 — Orang-Orang Tanpa Nama
- **B17-S01 — Daftar Saksi:** Tetapkan artefak sebagai bagian fiksi; identitas dokumen dan custody mengikuti Evidence/Custody Ledger.
- **B17-S02 — Pola Penghilangan:** Jatmika mengamati nama samaran/identitas yang disamarkan tanpa menganggap semua orang bersekongkol.
- **B17-S03 — Taruhan Perlindungan:** Muncul hipotesis bahwa anonimitas dapat melindungi saksi atau menutupi manipulasi. Exit: pesan ancaman B18. Status PROVISIONAL.

### B18 — Utusan dari Selatan
- **B18-S01 — Pesan Tiba:** Gunakan Message ID yang telah ada; jika identitas pesan/jalur belum diputuskan, tahan detail pembawa dan waktu.
- **B18-S02 — Membaca Ancaman:** Penerima hanya mengetahui isi yang benar-benar disampaikan; jangan mengungkap pembuat sebagai fakta.
- **B18-S03 — Menelusuri Asal:** Jatmika menguji kemungkinan pesan palsu, relay, atau pengamatan jaringan. Exit: kelompok mengubah pengamanan dokumen. Status PROVISIONAL; message metadata OPEN.

### B19 — Malam di Penginapan
- **B19-S01 — Penempatan Dokumen:** Catat kustodian dan akses sebelum pencurian.
- **B19-S02 — Pencurian:** Aksi hanya boleh mengikuti staging yang disahkan; jangan membuat pelaku diketahui POV tanpa jalur.
- **B19-S03 — Salinan Palsu:** Sisa dokumen diuji sebagai kemungkinan umpan, bukan langsung dipastikan palsu. Custody sebelum/saat/sesudah pencurian wajib lengkap. Status PROVISIONAL; P0 bila rantai custody belum jelas.

### B20 — Rahasia dalam Sumur
- **B20-S01 — Petunjuk ke Sumur:** Dasar penelusuran harus telah ditanam.
- **B20-S02 — Penemuan Wadah:** Wadah tahan air dan potongan kertas dicatat sebagai objek hanya sesuai Evidence Register; waktu penempatan UNKNOWN.
- **B20-S03 — Pembacaan Awal:** Isi potongan tidak boleh melampaui apa yang terbaca. Exit: kebutuhan menelusuri jejak menuju pegunungan. Status PROVISIONAL.

### B21 — Jejak Menuju Pegunungan

**Status:** `EXPANDED — READY FOR CERTIFICATION / FIC-R`  
**Lokasi:** `LOC-B21-01 — Pematang Watu Cacah`, lokasi mikro fiktif pada punggung/pematang lahan garapan di kawasan referensi Banjarmangu.  
**Rute:** `RT-008`, `WELL-B20-01` → `LOC-B21-01`, berjalan kaki (`MD-01`), jarak dramaturgis 2,5–3,5 km, durasi 1,5–2,5 jam termasuk orientasi, jeda, dan permintaan izin. Tidak ada jam kalender absolut.  
**POV:** Jatmika terbatas; informasi Sekar hanya masuk melalui dialog/perilaku yang dapat diamati.  
**Kustodi:** EV-11/CU-015 tetap dibawa Jatmika dalam paket tertutup; tidak dibuka ulang, diserahkan, atau dibaca Sekar.  
**Label:** lokasi, jalur, penggarap, dan batu pembanding adalah FIC-R, bukan klaim sejarah.

#### B21-S01 — Menyusun Perjalanan

- **Fungsi dramatik:** mengubah pembacaan awal EV-11 menjadi hipotesis yang dapat diuji, tanpa mengubahnya menjadi kepastian.
- **Tujuan Jatmika:** mencari pembanding visual/topografis untuk frasa “… watu cacah ing punggung tanah …”.
- **Tujuan Sekar:** membantu menguji kelayakan tujuan dan akses secara praktis; ia tidak menafsirkan fragmen sebagai ahli atau mengaku mengenal lokasi.
- **Lokasi/waktu:** titik keberangkatan `WELL-B20-01`, setelah peristiwa B20; tanggal dan jam tetap OPEN.
- **Blocking awal:** Jatmika menjaga paket EV-11 tetap bersama dirinya. Sekar berada di sisi Jatmika dan meninjau jalur kaki yang telah ditetapkan secara fiktif.
- **Pemicu:** gugus kata EV-11 yang terbaca Jatmika pada B20-S03, ditambah hipotesis catatan batas/tanah yang masih provisional.
- **Beat:**
  1. Jatmika mengulang hanya frasa yang telah disahkan; tidak menambahkan kata yang tidak terbaca.
  2. Ia membedakan “pembanding” dari “identifikasi”: lokasi yang dipilih tidak disebut secara eksplisit dalam fragmen.
  3. Sekar mempertanyakan apakah batu di punggung lahan bisa diamati tanpa melanggar hak penggarap.
  4. Mereka memutuskan menuju `LOC-B21-01` melalui RT-008 dan meminta izin sebelum mengamati.
- **Akses/props:** EV-11 tetap dalam custody Jatmika; tidak ada peta baru, surat, alat modern, atau bukti baru.
- **Pengetahuan POV:** Jatmika mengetahui hipotesisnya; Sekar mengetahui tujuan pencarian yang disampaikan kepadanya. Keduanya belum tahu siapa pembuat batu, umurnya, atau fungsinya.
- **Hambatan:** petunjuk tidak menyebut nama tempat; pemilihan Pematang Watu Cacah adalah keputusan investigatif fiktif, bukan deduksi pasti.
- **Exit beat:** keduanya memulai perjalanan dengan status hipotesis, bukan keyakinan bahwa lokasi tersebut pasti benar.

#### B21-S02 — Perjalanan dan Kerja Sama

- **Fungsi dramatik:** menguji kerja sama dan memperlihatkan biaya fisik perjalanan tanpa menambah kejadian misteri yang tidak didukung.
- **Lokasi:** koridor RT-008 dari kaki lereng menuju punggung lahan; segmen tanah tidak rata dan tanjakan ringan-menengah dalam rekonstruksi fiktif.
- **Blocking:** Jatmika membawa EV-11 dekat tubuhnya; Sekar berjalan berdampingan atau sedikit di depan ketika memeriksa pijakan. Tidak ada pemisahan yang membuat custody tidak terpantau.
- **Beat:**
  1. Mereka meninggalkan area sumur dan mengikuti jalur kaki yang telah dipilih.
  2. Tanjakan dan tanah tidak rata memaksa tempo berjalan stabil; jeda singkat digunakan untuk orientasi dan memulihkan napas.
  3. Jatmika menolak membuka paket di perjalanan; Sekar tidak meminta atau mengambilnya.
  4. Percakapan menguji perbedaan antara petunjuk tertulis dan kesimpulan yang ingin mereka tarik.
  5. Mereka tiba di tepi lahan garapan, bukan langsung memasuki petak.
- **Rute/waktu:** RT-008; 2,5–3,5 km dan 1,5–2,5 jam termasuk jeda/izin. Angka adalah rentang dramaturgis FIC-R. Jangan menambahkan ETA absolut.
- **Risiko:** tanah licin bila basah; cuaca tidak ditetapkan. Tidak ada penyeberangan sungai yang ditampilkan.
- **Akses:** tidak ada hak akses otomatis. Mereka berhenti di batas lahan dan mencari penggarap untuk meminta izin.
- **Pengetahuan POV:** pengalaman medan hanya memberi informasi tentang kesulitan jalur, bukan tentang umur/fungsi batu atau riwayat sumur.
- **Custody:** EV-11/CU-015 tetap bersama Jatmika; Sekar tidak menjadi kustodian dan tidak membaca isi.
- **Exit beat:** mereka mencapai batas lahan dan menunda pemeriksaan sampai izin diperoleh.

#### B21-S03 — Pembanding di Pematang

- **Fungsi dramatik:** memberi pembanding konkret, tetapi mempertahankan ketidakpastian isi EV-11 dan sejarah batu.
- **Lokasi:** tepi petak lahan di `LOC-B21-01 — Pematang Watu Cacah`.
- **Tokoh hadir:** Jatmika, Sekar, dan seorang penggarap anonim yang hanya berfungsi memberi izin situasional; tidak diberi nama, latar, atau pengetahuan rahasia.
- **Blocking:** Sekar menyampaikan permintaan dengan sopan; Jatmika menjelaskan bahwa mereka hanya ingin mengamati batu dari batas. Penggarap mengizinkan pengamatan terbatas. Ketiganya tetap di tepi lahan; batu tidak disentuh.
- **Beat:**
  1. Penggarap menanyakan maksud kedatangan; Sekar menjelaskan tujuan secara terbatas tanpa mengungkap isi dokumen rahasia.
  2. Setelah izin, Jatmika dan Sekar mengamati batu tetap yang berada pada punggung/batas dua petak.
  3. Jatmika membandingkan bentuk dan posisinya dengan hipotesis “watu cacah ing punggung tanah”, tetapi tidak menyatakan kecocokan sebagai bukti.
  4. Sekar mengingatkan bahwa kemiripan visual tidak memberi tahu siapa yang meletakkan batu atau kapan.
  5. Mereka tidak menggali, menyentuh, mengukur dengan alat modern, memindahkan, atau mengambil sampel.
- **Akses:** izin hanya untuk pengamatan visual dari batas; tidak menjadi akses permanen dan tidak memberi hak atas lahan.
- **Props/evidence:** batu tetap merupakan fitur lokasi FIC-R, bukan EV. EV-11 tetap paket terpisah dalam custody Jatmika.
- **POV:** Jatmika dan Sekar hanya mengetahui apa yang mereka lihat dan dengar langsung. Penggarap tidak mengonfirmasi sejarah atau hubungan batu dengan fragmen.
- **Hambatan/hasil:** pembanding mempersempit pertanyaan, tetapi tidak mengautentikasi EV-11, S-01, Serat Watu Lembu, atau lokasi asal paket.
- **Exit beat:** mereka menyadari perlu membandingkan temuan visual dengan kesaksian manusia yang relevan. Ini menjadi dorongan menuju B22, tetapi B21 tidak menetapkan lokasi pertemuan, waktu, atau isi kesaksian Mbah Kertawana.
- **Status:** `READY FOR DRAFTING — FIC-R ROUTE / LIMITED ACCESS`.

#### Kontinuitas B20 → B21 → B22

- **B20 → B21:** satu-satunya dasar motivasi adalah gugus kata EV-11 yang dibaca Jatmika. Lokasi B21 dipilih sebagai pembanding fiktif; fragmen tidak menyebut nama tempat.
- **Custody:** EV-11/CU-015 tetap di tangan Jatmika sepanjang B21. Tidak ada transfer custody atau akses baca baru.
- **B21 → B22:** B21 berakhir dengan kebutuhan menguji hipotesis melalui kesaksian. B22 tetap mengikuti Character Matrix untuk identitas, lokasi, dan akses Mbah Kertawana; jangan menganggap penggarap anonim adalah Mbah Kertawana atau menganggap B22 berlangsung di LOC-B21-01.
- **Batas waktu:** RT-008 memiliki durasi dramaturgis, tetapi tidak menetapkan jam tiba atau jeda antarhari. Sinkronkan waktu B22 sebelum memberi jam absolut.
- **Batas misteri:** EV-09 tetap `MISSING`; EV-10 tetap terpisah; identitas pencuri/pembuat tiruan tetap UNKNOWN.


### B22 — Kesaksian Mbah Kertawana
- **B22-S01 — Pertemuan Saksi:** Usia, lokasi, dan akses saksi mengikuti Character Matrix; jangan mengarang riwayat melihat.
- **B22-S02 — Kesaksian Bertentangan:** Pisahkan ingatan langsung, cerita keluarga, dan kabar yang didengar.
- **B22-S03 — Uji Reliabilitas:** Jatmika tidak menjadikan satu kesaksian sebagai putusan; catat kontradiksi. Exit: kebutuhan menguji kebocoran informasi. Status PROVISIONAL.

### B23 — Pengkhianatan Pertama
- **B23-S01 — Rute Terbaca:** Pihak lawan mengetahui rute; jangan menyebut Bagus sebagai pembocor sebelum pengetahuan tokoh dan bukti mengizinkan.
- **B23-S02 — Akibat Kebocoran:** Kelompok menghadapi perubahan posisi/risiko; urutan waktu dan akses informasi harus jelas.
- **B23-S03 — Penyempitan Kepercayaan:** Jatmika menyusun daftar siapa yang mungkin tahu. Exit: tiga nama/motif B24. Status PROVISIONAL; jangan retroaktif mengungkap Bagus.

### B24 — Tiga Nama
- **B24-S01 — Pemetaan Motif:** Tiga nama/motif hanya mengikuti Mystery Ledger.
- **B24-S02 — Uji Akses:** Pisahkan motif dari kesempatan dan akses; akses dokumen bukan bukti bersalah.
- **B24-S03 — Plot Point II:** Jatmika memiliki teori tersangka tetapi bukti belum cukup. Exit: penyelidikan beralih pada arsip yang terbakar. Status PROVISIONAL.

## 4. Gelombang III — B25–B36

### B25 — Arsip yang Dibakar
- **B25-S01 — Tiba di Sisa Arsip:** Lokasi dan akses harus jelas.
- **B25-S02 — Pemeriksaan Kerusakan:** Amati pola kerusakan tanpa menyimpulkan pelaku/waktu pembakaran.
- **B25-S03 — Selektivitas sebagai Hipotesis:** Jatmika menilai apakah ada bagian yang sengaja disisakan; exit menuju surat tahun 1830. Status PROVISIONAL; pelaku/waktu OPEN.

### B26 — Surat dari Tahun 1830
- **B26-S01 — Menemukan Dokumen:** Tahun 1830 adalah waktu dokumen, bukan waktu adegan; tanggal tepat OPEN.
- **B26-S02 — Membaca Isi Fiktif:** Surat keluarga/plot adalah artefak fiksi; jangan mengarang isi besluit/resolusi sejarah.
- **B26-S03 — Menghubungkan Konteks:** Pisahkan fakta administratif yang bersumber dari riset dari kepentingan keluarga fiktif. Exit: variasi nama B27. Status PROVISIONAL.

### B27 — Nama dalam Aksara Jawa
- **B27-S01 — Menginventarisasi Varian:** Catat bentuk grafis yang benar-benar tampak.
- **B27-S02 — Membandingkan Ejaan:** Kesalahan salin mungkin, bukan otomatis dua orang yang sama/berbeda.
- **B27-S03 — Menahan Identifikasi:** Kesimpulan identitas ditunda sampai ada jalur bukti lain. Exit: penjaga arsip B28. Status PROVISIONAL.

### B28 — Penjaga Rahasia
- **B28-S01 — Konfrontasi Terbatas:** Jatmika meminta penjelasan perpindahan bundel.
- **B28-S02 — Pengakuan Perpindahan:** Penjaga mengakui pernah memindahkan bundel; rincian tanggal/tempat/alasan hanya jika ledger menetapkan.
- **B28-S03 — Jejak Custody:** Pengakuan dibandingkan dengan catatan lain; tidak otomatis mengautentikasi bundel. Exit: percakapan yang terdengar di B29. Status PROVISIONAL.

### B29 — Di Balik Pendopo
- **B29-S01 — Posisi Mendengar:** Tetapkan jarak, akses, dan siapa hadir.
- **B29-S02 — Percakapan Sepotong:** Jatmika mendengar fragmen, bukan keseluruhan konteks.
- **B29-S03 — Tafsir Keliru:** Ia menyusun kesimpulan yang masuk akal namun salah; pembaca harus memiliki petunjuk untuk meninjau ulang. Exit: menelusuri nama yang tak pernah ada. Status PROVISIONAL.

### B30 — Orang yang Tidak Pernah Ada
- **B30-S01 — Penelusuran Nama:** Jatmika mencari jejak identitas.
- **B30-S02 — Nama Samaran:** Bukti menunjukkan nama dalam daftar mungkin samaran; metode pembuktian mengikuti Mystery/Evidence Ledger.
- **B30-S03 — Identitas Belum Terbuka:** Jatmika tahu daftar tidak literal, belum tahu identitas lengkap. Exit: peta sungai. Status PROVISIONAL.

### B31 — Peta Sungai
- **B31-S01 — Membuka Peta:** Pastikan versi dan custody.
- **B31-S02 — Membandingkan Penanda Lahan:** Peta historis, peta modern dan rekonstruksi dipisahkan.
- **B31-S03 — Koreksi Geografi:** Lokasi/arah diperbaiki tanpa klaim presisi palsu. Exit: pengakuan Sekar B32. Status PROVISIONAL.

### B32 — Pengakuan Sekar
- **B32-S01 — Tekanan pada Relasi:** Jatmika menguji ketidaksesuaian yang telah ditanam.
- **B32-S02 — Pengakuan Keluarga:** Sekar menyatakan keluarganya menyimpan satu kesaksian untuk melindungi saksi; detail siapa/objek/waktu mengikuti ledger.
- **B32-S03 — Revisi Kecurigaan:** Motif perlindungan muncul tetapi tidak menghapus konsekuensi penahanan informasi. Exit: tamu tengah malam. Status PROVISIONAL.

### B33 — Tamu Tengah Malam
- **B33-S01 — Gangguan:** Seseorang masuk; identitas UNKNOWN.
- **B33-S02 — Tujuan yang Tidak Jelas:** Tidak ada barang berharga diambil; jangan simpulkan tujuan.
- **B33-S03 — Akses dan Jejak:** Catat apa yang benar-benar berubah dan siapa mengetahuinya. Exit: bagian kedua manuskrip. Status PROVISIONAL; akses/custody OPEN.

### B34 — Bagian Kedua
- **B34-S01 — Penemuan Bagian:** ID/versi mengikuti Evidence Register.
- **B34-S02 — Membaca Ketidaklengkapan:** Bagian itu memperkuat sekaligus membatasi teori.
- **B34-S03 — Kebutuhan Bagian Ketiga:** Kelompok menentukan pertanyaan yang belum terjawab. Exit: akses lama Ki menjadi relevan. Status PROVISIONAL.

### B35 — Pengkhianatan Kedua
- **B35-S01 — Meninjau Akses Ki:** Hanya akses yang tercatat, bukan dugaan.
- **B35-S02 — Ketidakcocokan:** Jatmika membandingkan penjelasan Ki dengan jejak.
- **B35-S03 — Retaknya Kepercayaan:** Kecurigaan meningkat, tetapi bukti belum lengkap. Exit: B36 false resolution. Status PROVISIONAL.

### B36 — Nama Sang Pengkhianat
- **B36-S01 — Menyatukan Petunjuk:** Teori tampak mengarah pada satu tokoh.
- **B36-S02 — False Resolution:** Narasi memberi rasa jawaban, tetapi satu detail tetap tidak cocok.
- **B36-S03 — Retakan Teori:** Pertanyaan yang tersisa mencegah kesimpulan final. Ki bukan dalang tunggal yang telah terbukti. Exit: konflik bergeser ke ruang kuasa B37. Status PROVISIONAL.

## 5. Gelombang IV — B37–B46

### B37 — Kota yang Berubah
- **B37-S01 — Mengalami Perubahan:** Perubahan pemerintahan hadir melalui pengalaman tokoh, bukan kuliah sejarah.
- **B37-S02 — Kepentingan yang Bertabrakan:** Kepentingan sosial-politik fiktif ditampilkan dengan batas sumber; jangan mengklaim tata kota modern telah ada pada 1833.
- **B37-S03 — Konsekuensi bagi Dokumen:** Jatmika menyadari dokumen dapat menjadi alat kuasa. Exit: permintaan Hendrik.

### B38 — Utusan Kolonial
- **B38-S01 — Permintaan Hendrik:** Hendrik adalah tokoh fiktif; alasan permintaan dokumen harus jelas dalam plot.
- **B38-S02 — Menimbang Respons:** Jatmika memilih memberi, menolak atau mengulur sesuai Master Plot; tidak ada keputusan baru dari kartu ini.
- **B38-S03 — Batas Akses:** Catat apa yang diperlihatkan/diserahkan dan siapa hadir. Exit: pencarian ruang simpan B39. Status PROVISIONAL.

### B39 — Rumah Tanpa Pintu
- **B39-S01 — Menguji Denah:** Denah dan versi bukti diidentifikasi.
- **B39-S02 — Kesalahan Ukuran:** Ukuran dibandingkan secara historis masuk akal; jangan gunakan alat/metode modern.
- **B39-S03 — Menemukan Tempat Simpan:** Lokasi dan akses harus punya jalur; penemuan tidak otomatis memindahkan custody. Exit: saksi terakhir. Status PROVISIONAL.

### B40 — Saksi Terakhir
- **B40-S01 — Mendapat Kesaksian:** Sumber dan kesempatan saksi dibatasi.
- **B40-S02 — Tiga Versi Catatan:** Saksi menyebut tiga versi; klaim perlu dibandingkan dengan bukti material.
- **B40-S03 — Teori Tunggal Runtuh:** Jatmika memahami versi-versi tidak boleh disatukan. Exit: krisis B41. Status PROVISIONAL.

### B41 — Kematian Kedua
- **B41-S01 — Peristiwa dan Penemuan:** Korban, waktu, tempat dan saksi belum boleh diisi sebelum keputusan kanonis.
- **B41-S02 — Reaksi dan Tuduhan:** Setiap tokoh hanya menuduh berdasarkan pengetahuan yang dimiliki.
- **B41-S03 — Akibat Investigasi:** Bukti dan custody dicatat; pelaku/motif tidak boleh diciptakan dalam Scene Card. **HELD** sampai gap P0 pada Timeline, Mystery, Evidence, POV dan Character Matrix ditutup.

### B42 — Surat untuk Jatmika
- **Status:** Dipertahankan dari EXPANSION-001.
- **Batas:** Pemeriksaan ulang satu surat `MSG-002`/`EV-01`/`CU-001` pada 14 Mei 1833, 19.00–19.45 FIC-R; bukan surat kedua dan bukan `MSG-011` aktif.

### B43 — Ki Wirasentika
- **B43-S01 — Pengakuan Parsial:** Ki mengakui sebagian keterlibatan; isi tepat mengikuti Mystery/Message Ledger.
- **B43-S02 — Menguji Batas Pengakuan:** Jatmika membedakan pengakuan, bukti pendukung, dan hal yang masih ditutup.
- **B43-S03 — Konsekuensi Relasi:** Kepercayaan retak; pengakuan belum menyelesaikan misteri. Exit: pengejaran B44. Status PROVISIONAL.

### B44 — Malam Pengejaran
- **B44-S01 — Ancaman Memaksa Bergerak:** Pemicu dan siapa mengetahui ancaman harus jelas.
- **B44-S02 — Pelarian dengan Salinan:** Custody salinan tidak boleh terputus; rute, moda, jarak, durasi dan simultanitas wajib diuji.
- **B44-S03 — Setelah Pengejaran:** Catat kondisi fisik, barang, dan lokasi akhir. **HELD untuk drafting final** jika route/time/custody P0 belum terselesaikan.

### B45 — Tiga Bagian Menjadi Satu
- **B45-S01 — Menyusun Bahan:** Identitas tiga bagian/versi mengikuti Evidence Register.
- **B45-S02 — Perbandingan Silang:** Kelompok membandingkan, bukan langsung mengesahkan keaslian.
- **B45-S03 — Halaman yang Hilang:** Sebagian besar pola terbaca, tetapi halaman penting tetap hilang sampai B57. Exit: Bagus harus menjelaskan kebocoran. Status PROVISIONAL.

### B46 — Pengakuan yang Terlambat
- **B46-S01 — Bagus Mengambil Tanggung Jawab:** Pengakuan kebocoran disampaikan sesuai Message Ledger.
- **B46-S02 — Tekanan dan Ketakutan:** Motif dipisahkan dari fakta tindakan; tekanan harus telah ditanam sebelum payoff.
- **B46-S03 — Dampak Kepercayaan:** Kelompok menilai akibat, bukan memberi pengampunan otomatis. Exit: fase penemuan B47. Status PROVISIONAL.

## 6. Gelombang V — B47–B54

Kartu-kartu ini tidak diduplikasi. Rujukan normatif adalah `000_scene_card_expansion_001.md` dan patch temporal/provenance yang sudah tersimpan. Crosswalk yang wajib dipertahankan:

| Bab | Jangkar | Batas utama |
|---|---|---|
| B47 | 16 Mei 1833, 09.00–10.30 FIC-R | Penemuan/observasi EV-05; pembuat dan custody pra-penemuan UNKNOWN. |
| B48 | 16 Mei 1833, 16.00–17.00 FIC-R | Inferensi kuat ayah mungkin hidup; bukan konfirmasi dan bukan lokasi ayah. |
| B49 | 17 Mei 1833, 08.00–12.00 FIC-R | Pemeriksaan ulang rumah; belum memperoleh PT-008. |
| B50 | 18 Mei 1833, 09.00–15.00 FIC-R | Uji silang tiga bagian; jangan mengesahkan autentikasi melebihi ledger. |
| B51 | 19 Mei 1833, 14.00–17.00 FIC-R | Identitas saksi tersamar; syarat relay MSG-016 terpenuhi. |
| B52 | 20 Mei 1833, 16.00–17.00 FIC-R | Ki menyampaikan MSG-016; petunjuk lokasi bukan konfirmasi identitas Ayah. |
| B53 | 21 Mei 1833, 07.00–11.00 FIC-R | RT-007 rekonstruksi fiktif; tiba sekitar 09.30–10.00; konfirmasi langsung pertama. |
| B54 | 21 Mei 1833, 11.15–13.00 FIC-R | MSG-014 adalah kesaksian Ayah, bukan bukti independen otomatis. |

## 7. Gelombang VI — B55–B60

### B55 — Tiga Puluh Tahun yang Hilang
- **B55-S01 — Menata Riwayat:** Ayah/keluarga memberi penjelasan riwayat fiktif; jangan menyajikannya sebagai fakta sejarah Banjar.
- **B55-S02 — Menguji Cerita:** Jatmika membandingkan kesaksian dengan dokumen yang tersedia; perbedaan tetap terlihat.
- **B55-S03 — Menentukan Batas:** Riwayat yang belum terbukti tetap sebagai kesaksian. Exit: penilaian moral B56. Status PROVISIONAL.

### B56 — Pengkhianat atau Penyelamat
- **B56-S01 — Menimbang Tindakan Ki:** Pisahkan motif, tindakan, akibat dan bukti.
- **B56-S02 — Menimbang Tindakan Ayah:** Perlindungan tidak menghapus kebohongan atau dampaknya.
- **B56-S03 — Perubahan Jatmika:** Ia menolak jawaban moral hitam-putih. Exit: petunjuk halaman terakhir B57. Status PROVISIONAL.

### B57 — Rahasia Terakhir
- **B57-S01 — Petunjuk Rumah Tangga:** Pola kebiasaan/catatan yang ditanam sebelum bab ini harus dirujuk.
- **B57-S02 — Penemuan Halaman:** Identitas, provenance, custody dan kondisi halaman mengikuti Evidence/Custody Ledger.
- **B57-S03 — Verifikasi:** Kunci diuji silang; jangan membuat halaman menjadi jawaban ajaib tanpa penanaman. Exit: risiko publikasi B58. Status PROVISIONAL; provenance P0 jika belum jelas.

### B58 — Harga Sebuah Kebenaran
- **B58-S01 — Mengukur Risiko:** Jatmika memetakan siapa terancam oleh pengungkapan penuh.
- **B58-S02 — Menilai Pilihan:** Publikasi penuh, pengungkapan terbatas, dan penyimpanan bukti dibandingkan sesuai Master Plot.
- **B58-S03 — Keputusan Moral:** Jatmika memilih bentuk pengungkapan dengan konsekuensi. Exit: pelaksanaan B59. Status PROVISIONAL.

### B59 — Sungai yang Menyimpan Rahasia
- **B59-S01 — Menyiapkan Salinan:** Salinan lengkap dan terbatas dibedakan; tidak boleh tertukar.
- **B59-S02 — Penyerahan Terbatas:** Penerima, isi, cara, waktu dan saksi harus ditetapkan di Message/Custody/Evidence Ledger sebelum prosa final.
- **B59-S03 — Konsekuensi:** Sebagian kesaksian/hak dipulihkan, sebagian nama tetap dilindungi. Salinan lengkap tetap disimpan sebagai bukti. Status PROVISIONAL.

### B60 — Surat yang Belum Selesai
- **B60-S01 — Jeda Epilog:** Jarak waktu setelah B59 masih OPEN sampai Timeline memutuskan.
- **B60-S02 — Dampak Keputusan:** Tampilkan akibat yang benar-benar mengikuti keputusan B59, bukan ringkasan yang mengulang.
- **B60-S03 — Nama yang Tersisa:** Isyarat satu nama belum terungkap tanpa membatalkan penyelesaian misteri utama. Status PROVISIONAL.

## C. Rekap integrasi

| Cakupan | Kartu | Status | Catatan |
|---|---:|---|---|
| EXPANSION-001: B01, B04, B42, B47–B54 | 14 | PROVISIONAL | Dipertahankan; tidak diduplikasi. |
| EXPANSION-002: B02–B03, B05–B41, B43–B46, B55–B60 | 147 | PROVISIONAL | Kartu individual dimasukkan; B11 dan B41 HELD. |
| **Total terintegrasi** | **161** | **0 CERTIFIED** | Seluruh 60 bab memiliki kartu individual atau crosswalk kartu yang dipertahankan. |

## D. Batas hasil

- `B11`, `B41`, dan `B44` tetap `HELD` untuk drafting final sampai blocker P0 ditutup.
- `B19`, `B23`, `B57`, dan `B59` memiliki dependensi P0 yang harus ditutup sebelum adegan terkait dapat disertifikasi.
- `B02`, `B03`, `B05`, `B07`–`B10`, `B12` dan kelompok P1 lain tetap provisional.
- B47–B54 tetap mengikuti keputusan EXPANSION-001 dan patch provenance/route yang telah ada; tidak ada perubahan atas MSG-016, EV-05/CU-011, atau RT-007.
- Integrasi bukan persetujuan terhadap setiap detail adegan sebagai kanon baru dan bukan sertifikasi kesiapan drafting.

**Keputusan:** `SCENE-CARD-INTEGRATION-002 — APPLIED; REGRESSION AUDIT REQUIRED; CERTIFICATION WITHHELD (0/60).`



---

# P0-RESOLUTION-PATCH-001 — sinkronisasi Scene Card B11, B19, B23

**Tanggal:** 1 Januari 2027  
**Status:** PARTIALLY APPLIED — kartu disinkronkan dengan batas owner ledger; tidak ada kartu yang dinaikkan menjadi CERTIFIED.

## B11 — Malam Berdarah

- B11-S01 tetap menempatkan penemuan catatan kedua sebelum serangan.
- Catatan kedua belum memiliki pemetaan sah ke EV/CU aktif. Pemilik, kustodian, penemu, pemegang, pembaca, dan lokasi simpan tetap `UNKNOWN/OPEN`.
- B11-S02 tidak boleh menetapkan korban, pelaku, staging, atau bukti fisik yang belum tercatat pada Evidence/Custody Ledger.
- B11-S03 hanya boleh memuat observasi langsung POV Jatmika, kesaksian yang benar-benar diterima, dan inferensi yang ditandai.
- **Status:** `HELD`; P0 belum selesai.

## B19 — Malam di Penginapan

- Dokumen yang hilang dan objek yang tertinggal diperlakukan sebagai dua unit konseptual terpisah; belum diberi CU/EV baru.
- Pemilik, pembuat, kustodian sebelum/saat/sesudah peristiwa, akses kamar, penemu salinan, dan waktu pencurian tetap `OPEN`.
- “Salinan palsu” bukan fakta autentikasi yang sudah dibuktikan; Scene Card harus menyebutnya sebagai dugaan sampai pembandingan yang ditanam dan diuji.
- Referensi EV-10 pada Mystery Ledger adalah referensi yatim terhadap Evidence Register versi yang diperiksa; jangan dipakai sebagai ID tervalidasi.
- **Status:** `HELD` untuk drafting final sampai identitas unit dan rantai custody diselesaikan.

## B23 — Pengkhianatan Pertama

- Bagus adalah pembocor pada tingkat fakta plot, tetapi identitasnya baru diketahui Jatmika melalui pengakuan Bab 46.
- B23 hanya menunjukkan pihak lain mengetahui rute; jangan menampilkan Jatmika menyimpulkan Bagus sebagai pelaku.
- Sumber rute yang diperoleh Bagus, bagian rute yang bocor, waktu, penerima, medium/perantara, serta tekanan masih `OPEN`.
- MSG-005 tetap peristiwa informasi, bukan objek fisik; tidak ada CU/CE baru.
- **Status:** `PROVISIONAL`; P0 metadata kebocoran tetap OPEN.

## Regression boundary

Tidak mengubah urutan B11, tidak mengungkap Bagus sebelum Bab 46, tidak menetapkan penerima MSG-005, tidak mengubah rute/tanggal, dan tidak menciptakan EV/CU/CE/CA/MSG ID. Scene Card tidak boleh mengisi UNKNOWN yang ditetapkan owner ledger.


---

# P0-RESOLUTION-PATCH-002 — hasil resolusi B19, B23, dan pemeriksaan ulang B11

**Tanggal:** 1 Januari 2027  
**Status:** `PARTIALLY APPLIED — REGRESSION BOUNDARIES RECORDED; P0 CLOSURE WITHHELD`.

## B19 — Malam di Penginapan

- Pertahankan dua unit konseptual: dokumen yang hilang dan objek yang tertinggal.
- Belum ada dasar untuk memberi nama, isi, pemilik, pembuat, kustodian, penemu, atau ID EV/CU kepada kedua unit.
- “Salinan palsu” adalah hipotesis, bukan hasil autentikasi.
- `CU-010` bukan otomatis dokumen B19; `EV-10` belum menjadi ID aktif yang tervalidasi.
- Kartu B19-S01–S03 tetap mengatur penempatan, pencurian, dan pengujian objek tertinggal, tetapi tidak boleh mengarang staging atau rantai akses.
- **Status:** `HELD — OBJECT IDENTITY / CUSTODY P0 OPEN`.

## B23 — Pengkhianatan Pertama

- Bagus adalah pembocor pada tingkat fakta plot; Jatmika tidak mengetahuinya pada B23.
- `MSG-005` tetap peristiwa informasi. Rute yang bocor, waktu Bagus memperoleh informasi, penerima, medium/perantara, waktu transmisi, dan sumber tekanan belum ditetapkan.
- B23-S01–S03 hanya boleh memperlihatkan fakta bahwa pihak lain mengetahui rute, akibat yang benar-benar dialami kelompok, dan daftar kemungkinan yang disusun Jatmika.
- Pengakuan Bab 46 (`MSG-013`) tetap menjadi titik pengetahuan Jatmika tentang Bagus.
- **Status:** `PROVISIONAL — TRANSMISSION CHAIN P0 OPEN`.

## B11 — Malam Berdarah

- Urutan `penemuan catatan kedua → serangan → penilaian akibat` dipertahankan.
- Catatan kedua belum memiliki identitas EV/CU sah; tidak boleh disamakan dengan bagian manuskrip atau peta lain.
- Korban, pelaku, saksi, waktu kalender/jam, posisi tokoh, bukti fisik, luka, akses, dan alibi tetap `OPEN`.
- B11-S03 tidak boleh menampilkan alibi sebagai fakta teruji sebelum Timeline, Character Matrix, POV Knowledge Ledger, dan bukti independen diselaraskan.
- **Status:** `HELD — P0 NOT CLOSED`.

## Regression audit — P0-RESOLUTION-PATCH-002

| Pemeriksaan | Hasil |
|---|---|
| Dua objek B19 tidak dilebur | PASS |
| Salinan B19 tidak disebut palsu sebagai fakta terverifikasi | PASS |
| EV-10/CU-010 tidak dipakai tanpa validasi | PASS |
| Bagus tetap pembocor, tetapi tidak diketahui Jatmika sebelum B46 | PASS |
| MSG-005 tidak diubah menjadi objek fisik tanpa dasar | PASS |
| Urutan B11 tetap penemuan catatan → serangan → akibat | PASS |
| Korban/saksi/waktu/alibi B11 dikunci tanpa sumber | FAIL-SAFE — tetap OPEN |
| B19, B23, B11 siap sertifikasi final | NOT PASSED |

**Kesimpulan:** patch diterapkan sebagai keputusan batas dan pencegahan kontradiksi, bukan sebagai penutupan substantif seluruh P0. Tidak ada bab yang dinaikkan ke `CERTIFIED`.

## P0-RESOLUTION-PATCH-003 — Scene Card B11/B19/B23 (override kanonis)

### B11 — Malam Berdarah
- **B11-S01:** setelah penemuan EV-06 pada akhir B10-S03, Jatmika meninjau satu lembar kecil terlipat yang sama (CU-012) di celah batu tetap di tepi sungai. Bagus telah melihatnya setelah catatan diangkat; ia tidak memegangnya. Teks terbaca: “Jangan ukur dari air yang berjalan. Batu yang tetap menyimpan hitungan. Nama berada di sisi yang tidak disalin.”
- **B11-S02:** pada malam yang sama di lokasi tersebut, satu penyerang tak dikenal berusaha merebut EV-06. Jatmika mengalami luka sayat dangkal pada lengan bawah kiri. Bagus membantu dan menjadi satu-satunya saksi langsung selain Jatmika. Penyerang gagal dan melarikan diri. Ki Wirasentika tidak hadir.
- **B11-S03:** Jatmika tetap memegang EV-06; ia dan Bagus hanya dapat menyatakan apa yang mereka lihat/alami. Tidak ada barang bukti yang ditinggalkan penyerang. Identitas penyerang sengaja ditahan. **Status: RESOLVED FOR DRAFTING.**

### B19 — Malam di Penginapan
- **B19-S01:** EV-09, satu lembar salinan kerja/petikan daftar kesaksian S-02, ditemukan B17; Jatmika menyimpannya dalam kantong dokumen pada tas. Sekar mengetahui keberadaan dan membaca entri yang dibuka bersama; Bagus mengetahui ada daftar tetapi tidak membaca isinya.
- **B19-S02:** Jatmika dan Sekar meninggalkan kamar untuk memeriksa kegaduhan di halaman. Pintu samping tidak terkancing sempurna; pencuri tak dikenal masuk, mengambil EV-09, dan meletakkan EV-10 di tempat yang sama.
- **B19-S03:** Jatmika menemukan EV-10. Ia membandingkannya dengan catatan pribadi B17: EV-10 tidak memiliki takik sudut kanan bawah, tidak memuat koreksi margin, dan menukar urutan alias keempat/kelima. EV-09 tetap hilang. Pembuat/pencuri tidak diketahui. **Status: RESOLVED FOR DRAFTING.**

### B23 — Pengkhianatan Pertama
- **B23-S01:** setelah B22, Bagus yang hadir dalam pembicaraan rencana perjalanan mengetahui kelompok akan berangkat pagi berikutnya ke arah selatan dan kembali ke kawasan Banjarwatulembu.
- **B23-S02:** Bagus telah diancam secara fisik oleh laki-laki tak dikenal dan menyampaikan informasi tersebut secara lisan kepada penghubung anonim; penghubung meneruskannya kepada pengamat di persimpangan jalur selatan.
- **B23-S03:** Jatmika/Sekar melihat tanda bahwa rute diketahui pihak lain dan menyempitkan akses; mereka tidak mengetahui Bagus sebagai pembocor. Pengakuan tetap B46. **Status: RESOLVED FOR DRAFTING.**

**Regression boundary:** tidak menamai penyerang/pencuri/penghubung; tidak mengungkap Bagus sebelum B46; tidak menambah rute/ETA; tidak melebur EV-06, EV-09, EV-10, S-02, peta, atau MSG-003.



---

## SCENE-CERTIFICATION-AUDIT-002 — B11, B19, B23

**Status:** `COMPLETED — CANONICAL CONSISTENCY PASS; CERTIFICATION WITHHELD (0/3)`.

- P0-RESOLUTION-PATCH-003 tetap menjadi keputusan kanonis terbaru untuk B11/B19/B23; status `RESOLVED FOR DRAFTING` dipertahankan.
- Tidak ada bab yang dinaikkan menjadi `CERTIFIED`. B11 memerlukan kartu individual dan staging serangan yang lebih lengkap; B19 memerlukan kartu individual serta penutupan akses/staging pencurian; B23 memerlukan konsolidasi MSG-005 dan keputusan apakah perjalanan menuju persimpangan ditampilkan sehingga dapat diuji melalui Route Ledger.
- Blok P0-001/P0-002 yang masih memuat status HELD/OPEN harus dibaca sebagai catatan historis yang disupersesi oleh P0-003 pada aspek yang diputuskan. Penanda supersesi eksplisit masih diperlukan.
- Audit lengkap dan tindakan korektif tersimpan pada `000_scene_certification_audit_002.md`.

---

# SCENE-CARD-STAGING-PATCH-001 — staging mikro B11 dan B19

**Tanggal:** 1 Januari 2027  
**Status:** `APPLIED TO SCENE CARD MATRIX — STAGING COMPLETED; CANONICAL IDENTITY/CUSTODY UNCHANGED`  
**Otoritas:** P0-RESOLUTION-PATCH-003; `000_panduan_utama.md` §§39–41; Evidence Register; Custody Ledger; POV Knowledge Ledger; SCENE-CERTIFICATION-AUDIT-002.  
**Cakupan:** B11-S01–S03 dan B19-S01–S03 saja.

## 0. Mandat dan batas patch

Patch ini hanya melengkapi blocking, orientasi ruang, posisi relatif tokoh, urutan gerak, batas pengamatan POV, dan transisi antar-scene. Patch ini **tidak** mengubah identitas tokoh/objek, kepemilikan, kustodian, akses yang telah diputuskan, status hilang, atau keputusan misteri P0-003.

Semua detail tata ruang mikro yang tidak tercatat dalam ledger diberi label **`STAGING-REKONSTRUKSI`**: keputusan koreografi fiksi untuk membuat adegan dapat ditulis, bukan klaim geografi atau arsitektur historis terverifikasi. Tidak ada ukuran, koordinat, jam kalender, jarak perjalanan, moda, atau ETA baru.

## 1. B11 — Malam Berdarah

### B11-S01 — Peninjauan EV-06 sebelum serangan
- **Waktu/batas:** malam yang sama dengan akhir B10-S03; berlangsung setelah EV-06 ditemukan dan sebelum serangan. Jam absolut tetap UNKNOWN.
- **Lokasi dan orientasi:** celah batu tetap di tepi sungai yang telah ditetapkan. `STAGING-REKONSTRUKSI`: permukaan batu yang menjadi tempat Jatmika meninjau catatan berada di sisi darat dari bibir air; celah menghadap ke ruang terbuka tepi sungai. Jangan menetapkan nama sungai, koordinat, bentuk tebing, atau jalur akses historis.
- **Posisi awal:** Jatmika berada paling dekat dengan celah batu dan memegang EV-06. Bagus berada cukup dekat untuk melihat lembar setelah Jatmika mengangkatnya, tetapi tidak menyentuh atau mengambilnya. Tidak ada tokoh ketiga di staging ini.
- **Tujuan/hambatan:** Jatmika ingin memahami petunjuk dan menentukan apakah catatan perlu segera dibawa; keterbatasan isi dan risiko diamati pihak lain menahan kesimpulannya.
- **Aksi/blocking:** Jatmika mengangkat dan membaca EV-06; Bagus mengamati dari posisinya. Jatmika mempertahankan lembar dalam penguasaan fisiknya sepanjang scene. Tidak ada penyerahan, penyimpanan baru, atau pembacaan oleh Bagus yang melampaui akses yang sudah ditetapkan.
- **Informasi baru:** teks EV-06 sebagaimana dikunci P0-003. Tafsir tentang “batu yang tetap” dan “sisi yang tidak disalin” tetap pertanyaan, bukan jawaban lokasi atau identitas.
- **Bukti/custody:** EV-06/CU-012; penemu dan kustodian Jatmika. Bagus hanya saksi akses visual. Tidak ada objek tambahan.
- **Exit beat:** perhatian Jatmika terputus oleh tanda/gerak yang mengawali ancaman; transisi langsung ke B11-S02 tanpa menyatakan ia telah mengetahui identitas atau motif personal penyerang.
- **Status:** `STAGING COMPLETE — RESOLVED FOR DRAFTING`.

### B11-S02 — Upaya merebut catatan
- **Waktu/batas:** sesudah B11-S01, di lokasi yang sama dan pada malam yang sama. Durasi dan jam absolut UNKNOWN.
- **Lokasi dan orientasi:** staging tetap pada ruang tepi sungai di sekitar celah batu. `STAGING-REKONSTRUKSI`: ruang terbuka di sisi darat memberi ruang gerak terbatas bagi tiga orang; jangan membuat jalur pengejaran atau jarak tempuh.
- **Posisi saat ancaman muncul:** Jatmika tetap menjadi pemegang EV-06 dan berada dekat celah batu. Bagus berada di dekatnya, dalam jarak yang memungkinkan bantuan langsung. Penyerang tak dikenal muncul dari sisi luar bidang perhatian mereka; titik kedatangan, wajah, pakaian, dan ciri pengenal tidak ditetapkan.
- **Tujuan/hambatan:** penyerang berusaha merebut EV-06; Jatmika berusaha mempertahankannya dan melindungi diri. Adegan tidak boleh mengisyaratkan tujuan pembunuhan.
- **Aksi/blocking:** serangan berlangsung singkat dan kacau. Jatmika menahan upaya perebutan; lengan bawah kirinya tersayat dangkal dalam perlawanan. Bagus membantu Jatmika melepaskan diri dari tekanan. Penyerang gagal memperoleh EV-06 lalu melarikan diri. Jangan menambahkan senjata spesifik, benda jatuh, barang bukti, saksi tambahan, atau koreografi taktis yang tidak diperlukan.
- **Batas POV:** Jatmika hanya mengalami/menangkap gerak, suara, sentuhan, rasa sakit, dan keberadaan sosok penyerang secara terbatas. Bagus tidak menjadi POV; tidak ada akses ke pikiran atau identitas penyerang.
- **Kondisi fisik:** Jatmika mengalami luka sayat dangkal pada lengan bawah kiri; bukan cedera yang mengancam nyawa dan tidak membatasi perjalanan jangka panjang. Jangan menambahkan luka Bagus atau penyerang.
- **Bukti/custody:** EV-06 tetap pada Jatmika; penyerang tidak berhasil mengambilnya. Tidak ada barang bukti yang ditinggalkan. CU-012 tidak berubah kustodi.
- **Exit beat:** penyerang menghilang dari jangkauan pengamatan; fokus adegan beralih dari mempertahankan lembar ke memastikan keadaan Jatmika dan keberadaan EV-06.
- **Status:** `STAGING COMPLETE — RESOLVED FOR DRAFTING`.

### B11-S03 — Pemeriksaan akibat dan keputusan keluar
- **Waktu/batas:** segera setelah penyerang melarikan diri; masih malam yang sama. Tidak ada jeda panjang atau perpindahan lokasi yang disisipkan.
- **Posisi awal:** Jatmika dan Bagus tetap di sekitar celah batu/ruang serangan. Jatmika memeriksa luka lengan bawah kiri dan memastikan EV-06 masih berada dalam penguasaannya. Bagus tetap bersama Jatmika.
- **Tujuan/hambatan:** Jatmika menilai apakah ia dapat melanjutkan penyelidikan dan apa yang dapat disimpulkan dari serangan; rasa sakit dan keterbatasan pengamatan menghalangi kepastian.
- **Aksi/blocking:** Jatmika memeriksa luka secara sederhana dan memastikan lembar masih ada; Bagus memberi kesaksian langsung tentang hal yang ia lihat/alami. Keduanya tidak dapat mengenali penyerang. Mereka tidak menemukan benda yang ditinggalkan penyerang karena tidak ada barang bukti semacam itu dalam kanon.
- **Pengetahuan baru:** serangan ditujukan untuk merebut EV-06; Jatmika dan Bagus mengetahui upaya itu gagal. Mereka tidak mengetahui siapa penyerang, siapa yang mengutusnya, atau luas jaringan yang terlibat.
- **Bukti/custody:** EV-06/CU-012 tetap pada Jatmika. Tidak ada objek baru, perpindahan custody, atau pesan fisik. Luka adalah kondisi tubuh Jatmika, bukan ID bukti baru.
- **Konsekuensi:** Jatmika harus memperhitungkan ancaman fisik dan menjaga catatan; Bagus menjadi saksi langsung, bukan tersangka atau pelaku.
- **Exit beat/transisi B11→B12:** setelah memastikan EV-06 tetap aman dan kondisi Jatmika memungkinkan, investigasi berlanjut ke rangkaian temuan B12. B12 tidak boleh mengklaim bahwa serangan meninggalkan peta/fragmen atau bahwa EV-06 berubah menjadi objek lain.
- **Status:** `STAGING COMPLETE — RESOLVED FOR DRAFTING`.

## 2. B19 — Malam di Penginapan

### B19-S01 — Penempatan dan kondisi sebelum kamar ditinggalkan
- **Waktu/batas:** setelah custody EV-09 ditetapkan pada B17 dan sebelum kegaduhan halaman yang memicu Jatmika/Sekar keluar kamar. Jam kalender dan durasi sejak B17 tidak ditetapkan di sini.
- **Lokasi dan orientasi:** kamar penginapan yang ditempati Jatmika dan Sekar. `STAGING-REKONSTRUKSI`: kamar memiliki pintu utama ke area dalam penginapan dan pintu samping yang membuka ke sisi luar/lorong samping; pintu samping tidak terkancing sempurna. Ini tata ruang fiksi untuk staging, bukan klaim bentuk penginapan historis tertentu.
- **Posisi benda:** tas perjalanan Jatmika berada di dalam kamar. EV-09 berada di kantong dokumen di dalam tas, sesuai CU-013. Jangan memindahkan EV-09 ke meja, pakaian, atau tempat lain sebelum pencurian.
- **Posisi tokoh/akses:** Jatmika mengetahui dan menguasai tas serta kantong dokumen. Sekar mengetahui keberadaan kantong dan pernah membaca entri yang dibuka bersama. Bagus mengetahui Jatmika membawa daftar/berkas, tetapi tidak mengetahui posisi persis kantong dan tidak membaca isi EV-09. `STAGING-REKONSTRUKSI`: Bagus tidak berada di kamar saat Jatmika dan Sekar meninggalkannya; ia berada di area umum penginapan. Posisi ini tidak memberinya akses tambahan ke EV-09.
- **Tujuan/hambatan:** Jatmika dan Sekar bermaksud menjaga dokumen sambil menanggapi kegaduhan di halaman; gangguan mendadak memecah perhatian mereka.
- **Aksi/blocking:** sebelum keluar, EV-09 tetap di dalam kantong dokumen pada tas. Jatmika dan Sekar meninggalkan kamar untuk memeriksa kegaduhan. Mereka tidak menyerahkan EV-09 kepada siapa pun dan tidak meminta Bagus menjaganya. Pintu samping tetap tidak terkancing sempurna.
- **Bukti/custody:** EV-09/CU-013; kustodian sebelum pencurian Jatmika. EV-10 belum hadir dalam pengetahuan tokoh pada scene ini.
- **Exit beat:** kamar menjadi tidak dijaga; kesempatan akses terbuka tanpa menetapkan siapa yang memanfaatkannya.
- **Status:** `STAGING COMPLETE — RESOLVED FOR DRAFTING`.

### B19-S02 — Pencurian EV-09 dan penempatan EV-10
- **Waktu/batas:** selama interval Jatmika dan Sekar berada di luar kamar untuk memeriksa kegaduhan halaman; terjadi setelah mereka keluar dan sebelum mereka kembali. Durasi tepat UNKNOWN. Jangan menetapkan jam atau berapa lama pencuri berada di kamar.
- **Lokasi dan orientasi:** kamar yang sama. Pintu samping menjadi akses masuk/keluar yang sudah tidak terkancing sempurna; jangan membuat kerusakan pintu, kunci rusak, atau tanda paksa baru.
- **Posisi benda:** tas perjalanan tetap berada di dalam kamar. EV-09 diambil dari kantong dokumen dalam tas. EV-10 diletakkan di tempat EV-09 semula disimpan, yaitu kantong dokumen yang sama. Jangan menggambarkan EV-10 sebagai EV-09 yang berubah atau sebagai salinan yang dibawa dari luar oleh tokoh bernama.
- **Posisi tokoh:** Jatmika dan Sekar berada di halaman/area kegaduhan, bukan di kamar. Bagus berada di area umum penginapan dan tidak diberi akses ke kamar atau kantong. Pelaku adalah pencuri tak dikenal; identitas, rupa, asal, dan jalur sebelum/sesudah interval tidak ditetapkan.
- **Aksi/blocking:** pencuri tak dikenal masuk melalui pintu samping, mengambil EV-09 dari kantong dokumen, lalu menempatkan EV-10 di tempat yang sama dan keluar melalui akses samping. Urutan ini adalah fakta staging kanonis P0-003; jangan menambahkan saksi, alat, bantuan orang dalam, atau bukti pelaku.
- **Batas pengetahuan:** aksi pencurian tidak ditampilkan sebagai pengetahuan langsung Jatmika/Sekar/Bagus. Jika adegan ditulis dari POV Jatmika, peristiwa ini harus disampaikan melalui hasil yang ia temukan setelah kembali, bukan melalui narasi mahatahu yang membocorkan identitas pencuri.
- **Bukti/custody:** EV-09 keluar dari penguasaan Jatmika dan status pascapencurian `MISSING`; kustodian/lokasi berikutnya UNKNOWN. EV-10 ditinggalkan di tempat EV-09 semula disimpan; pembuat dan custody sebelum ditinggalkan UNKNOWN. CU-013 dan CU-014 tetap terpisah; CU-010 tidak terlibat.
- **Exit beat:** Jatmika dan Sekar kembali ke kamar setelah kegaduhan; mereka belum tahu bahwa pertukaran objek telah terjadi sampai memeriksa tas/kantong.
- **Status:** `STAGING COMPLETE — RESOLVED FOR DRAFTING`.

### B19-S03 — Penemuan dan pembandingan EV-10
- **Waktu/batas:** setelah Jatmika dan Sekar kembali dari halaman dan sebelum mereka meninggalkan penginapan/beralih ke B20. Penemuan terjadi dalam pemeriksaan pertama setelah kembali; tidak ada interval panjang yang disisipkan.
- **Lokasi dan orientasi:** kamar yang sama; pemeriksaan berpusat pada tas perjalanan dan kantong dokumen. Pintu samping tetap menjadi konteks akses, tetapi Jatmika tidak melihat pelaku keluar atau memperoleh identitas darinya.
- **Posisi tokoh:** Jatmika memeriksa tas dan menemukan EV-10 di tempat penyimpanan EV-09. Sekar berada cukup dekat untuk mengikuti pemeriksaan/pembandingan sesuai akses yang telah ditetapkan. Bagus tidak menjadi pemeriksa, tidak membaca isi EV-10, dan tidak mengetahui hasil pembandingan kecuali kelak diberi informasi melalui adegan terpisah yang sah.
- **Tujuan/hambatan:** Jatmika ingin mengetahui apakah EV-09 masih ada dan apakah lembar yang tertinggal adalah lembar yang sama; ia hanya memiliki catatan pribadi dari B17 sebagai pembanding, bukan autentikasi final terhadap S-02.
- **Aksi/blocking:** Jatmika menyadari EV-09 tidak ada dan menemukan satu lembar berbeda di tempat semula. Ia membandingkan dengan catatan pribadi B17: lembar yang ditemukan tidak memiliki takik sudut kanan bawah, tidak memuat koreksi margin, dan menukar urutan dua alias pada entri keempat/kelima. Sekar dapat menyaksikan pembandingan yang dilakukan bersama, tetapi kesimpulan tetap terbatas pada perbedaan yang tampak.
- **Informasi baru/kesimpulan:** Jatmika menyimpulkan EV-10 kemungkinan tiruan/umpan dan EV-09 telah hilang. Ia belum mengetahui pembuat EV-10, pencuri EV-09, kapan EV-10 dibuat, atau di mana EV-09 berada. Jangan menyebut EV-09 sebagai naskah induk asli.
- **Bukti/custody:** EV-10/CU-014 ditemukan dan diambil Jatmika. EV-09/CU-013 tetap `MISSING`; tidak ada pemulihan. Catatan pribadi B17 tetap catatan pembanding, bukan EV/CU baru dalam patch ini. EV-10 tidak menggantikan identitas EV-09.
- **Exit beat/transisi B19→B20:** kehilangan EV-09 dan keberadaan lembar pengganti menaikkan urgensi untuk menelusuri petunjuk berikutnya. B20 hanya boleh dimulai dari petunjuk yang sudah ditanam di Master Plot/Mystery Ledger; jangan menyatakan pencuri meninggalkan petunjuk menuju sumur.
- **Status:** `STAGING COMPLETE — RESOLVED FOR DRAFTING`.

## 3. Regression audit khusus staging

| Kontrol | Hasil | Catatan |
|---|---|---|
| B11 penemuan EV-06 mendahului serangan | PASS | Urutan B10-S03 → B11-S01 → B11-S02 → B11-S03 dipertahankan. |
| Korban, saksi, penyerang, dan ketidakhadiran Ki | PASS | Jatmika korban; Bagus satu-satunya saksi langsung selain Jatmika; penyerang anonim; Ki tidak hadir. |
| Luka dan kemampuan Jatmika | PASS | Luka dangkal lengan bawah kiri; tidak dibuat cedera tambahan atau hambatan perjalanan jangka panjang. |
| EV-06/CU-012 | PASS | Jatmika tetap penemu/pemegang/kustodian; Bagus hanya melihat dan membantu. |
| Tidak ada barang bukti serangan | PASS | Tidak ada benda jatuh/tertinggal atau jejak baru yang diberi status bukti. |
| B19 EV-09/EV-10 | PASS | Dua unit berbeda; EV-09 dicuri dan MISSING; EV-10 ditemukan Jatmika di tempat semula. |
| Akses Bagus | PASS | Bagus mengetahui keberadaan daftar, bukan isi atau posisi kantong; tidak diberi akses kamar. |
| Akses kamar | PASS WITH LIMITATION | Pintu samping tidak terkancing sempurna; tata ruang mikro berlabel STAGING-REKONSTRUKSI, bukan fakta sejarah. |
| Identitas pencuri/pembuat | PASS | Tetap anonim/UNKNOWN; tidak ada atribusi kepada Bagus atau tokoh bernama lain. |
| CU-010 dan ID baru | PASS | CU-010 tidak dialihkan; tidak ada ID EV/CU/MSG/CL baru. |
| Waktu/rute | PASS | Hanya interval relatif; tidak ada tanggal/jam kalender, jarak, moda, atau ETA baru. |
| Batas POV | PASS | Pengetahuan tokoh dibatasi pada akses/pengamatan yang sah. |

## 4. Status setelah patch

- B11-S01–S03 dan B19-S01–S03: `STAGING COMPLETE / RESOLVED FOR DRAFTING`.
- Identitas dan custody P0-003 tetap utuh; patch ini tidak membuka ulang keputusan yang sudah dikunci.
- Sertifikasi final bab **belum otomatis diberikan**. Audit sertifikasi ulang tetap harus memeriksa seluruh field Scene Card, sinkronisasi owner ledger, dan kontinuitas B10→B11→B12 serta B17→B19→B20.
- Catatan HELD/OPEN dalam blok P0-001/P0-002 yang bertentangan dengan keputusan P0-003 tetap merupakan catatan historis dan `SUPERSEDED BY P0-RESOLUTION-PATCH-003` pada aspek identitas/custody. Patch staging ini tidak menghapus riwayat versi tersebut.

`SCENE-CARD-STAGING-PATCH-001 — APPLIED; B11/B19 STAGING COMPLETE; CANONICAL IDENTITY/CUSTODY UNCHANGED; CERTIFICATION NOT GRANTED.`


---

## SCENE-CERTIFICATION-AUDIT-003 — B11 & B19

**Tanggal:** 1 Januari 2027  
**Status:** `COMPLETED — B11 CERTIFIED; B19 CERTIFIED WITH HANDOFF LIMITATION`.

- **B11:** `CERTIFIED FOR DRAFTING`. B11-S01–S03 lulus uji kartu individual, akses, staging, custody EV-06/CU-012, POV Jatmika, kondisi fisik, dan transisi B10→B11→B12. EV-06 tetap pada Jatmika; Bagus hanya melihat dan membantu; penyerang tetap anonim; Ki tidak hadir; tidak ada barang bukti tertinggal.
- **B19:** `CERTIFIED FOR DRAFTING — HANDOFF LIMITATION`. B19-S01–S03 lulus uji akses kamar, posisi tas/kantong, interval kamar kosong, pencurian EV-09, penempatan/penemuan EV-10, custody CU-013/CU-014, dan batas POV. EV-09 tetap `MISSING`; EV-10 unit terpisah; Bagus tidak diberi akses kamar atau isi daftar.
- **Kontinuitas B10→B11→B12:** PASS WITH GUARDRAIL. B12 tidak boleh menyatakan serangan meninggalkan peta/fragmen atau EV-06 berubah menjadi objek lain.
- **Kontinuitas B17→B19→B20:** PASS WITH HANDOFF LIMITATION. B20 hanya boleh melanjutkan petunjuk yang telah ditanam pada Master Plot/Mystery Ledger; jangan menambah petunjuk dari pencuri/EV-10 atau menyatakan EV-09 pulih tanpa dasar terpisah.
- **Regression:** identitas/custody P0-003 tetap unchanged; tidak ada ID, tanggal/jam kalender, jarak, moda, ETA, atau fakta sejarah baru.
- Rincian audit lengkap berada pada `000_scene_certification_audit_003.md`.


---

## SCENE-CARD-EXPANSION-003 — B20

- B20-S01–S03 telah diekspansi menjadi kartu individual dengan tujuan, hambatan, aksi, pengetahuan, bukti/custody, exit beat, dan status.
- Status seluruh kartu: `HELD / P0`; ekspansi struktur selesai, sertifikasi tidak diberikan.
- EV-09/CU-013 tetap `MISSING`; EV-10/CU-014 tetap terpisah dan tidak menjadi petunjuk sumur.
- EV-11/CU untuk wadah/potongan belum dapat dipakai sebagai identitas operasional sampai Evidence/Custody Ledger memvalidasi unit dan rantainya.
- Lihat `000_scene_certification_audit_004.md` untuk gate dan regression audit.


## P0-RESOLUTION-PATCH-004 — propagasi B20 / EV-11 ke Scene Card

**Status:** APPLIED WITH OPEN LEAD/ROUTE LIMITATION. Addendum ini mengendalikan B20-S01–S03 apabila ada uraian lama yang bertentangan.

### B20-S01 — Menelusuri Petunjuk ke Sumur
- Lokator kerja: `WELL-B20-01`; bukan toponim historis atau koordinat.
- Jatmika dan Sekar memeriksa sumur berdasarkan petunjuk pra-B20 yang telah ditanam. Sumber spesifik petunjuk tetap OPEN; jangan mengarang sumber atau menghubungkannya dengan EV-10/EV-09.
- EV-09 tetap MISSING dan memengaruhi kehati-hatian Jatmika; catatan pribadi hanya pembanding terbatas.
- Status: `HELD — P0 LEAD PROVENANCE / REGIONAL ROUTE OPEN`.

### B20-S02 — Penemuan Wadah
- Objek yang ditemukan adalah satu paket komposit `EV-11/CU-015`: wadah tertutup bersama kelompok fragmen kertas; tidak dipisah menjadi ID anak.
- Jatmika mengambil paket dari bibir sumur menggunakan tali dan kait sederhana; ia tidak turun ke sumur. Detail ini adalah `STAGING-REKONSTRUKSI FIC-R`.
- Sekar menyaksikan dari bibir sumur, tanpa menyentuh paket. Jatmika menjadi kustodian tunggal setelah recovery (`CE-008`).
- Waktu penempatan, pembuat, pemilik sebelumnya, kondisi material rinci, dan akses pra-B20 tetap UNKNOWN.
- Status: `PROVISIONALLY RESOLVED — CUSTODY AFTER RECOVERY SET; PRE-RECOVERY PROVENANCE UNKNOWN`.

### B20-S03 — Pembacaan Awal Potongan Kertas
- Jatmika sendiri membuka dan membaca paket (`CA-009`). Sekar tidak membaca fragmen pada B20.
- Isi tidak boleh ditulis melebihi tanda/teks yang secara eksplisit dicatat sebagai terbaca. Tidak ada kutipan, nama, angka, arah, atau instruksi yang diciptakan dalam patch ini.
- EV-11 tetap satu unit; custody tetap pada Jatmika setelah pemeriksaan. Lokasi penyimpanan selanjutnya OPEN.
- Status: `HELD — P0 CONTENT / LEAD-TO-B21 DEPENDENCY`.

**Regression guardrails:** EV-09/CU-013 tetap MISSING; EV-10/CU-014 tetap unit terpisah dan berada pada Jatmika sesuai custody B19; identitas pencuri/pembuat tiruan tetap UNKNOWN; tidak ada hubungan EV-11 dengan EV-09/EV-10; Bagus tidak diberi akses; tidak ada tanggal/jam absolut, toponim historis, jarak, moda perjalanan, ETA, atau isi fragmen baru.


## B20-LEAD-RESOLUTION-002 / B20-CONTENT-RESOLUTION-001 — koreksi kartu B20

### B20-S01 — Menelusuri Petunjuk ke Sumur
- Audit clue tidak menemukan sumber pra-B20 yang secara spesifik mengarahkan Jatmika/Sekar ke `WELL-B20-01`.
- CL-10/CL-12 dan EV-06 tidak boleh dipakai sebagai pembuktian lokasi sumur; EV-06 bukan peta dan crosswalk CL-12→EV-06 invalid.
- B20-S01 tetap `HELD — P0 LEAD PROVENANCE`. Adegan tidak boleh menyatakan bahwa sumur ditemukan melalui deduksi dari clue tertentu sebelum sumber lead diputuskan.

### B20-S03 — Pembacaan Awal Potongan Kertas
- Jatmika adalah pembaca tunggal (`CA-009`).
- Gugus kata yang terbaca dibatasi pada `“… watu cacah ing punggung tanah …”` (transkripsi kerja ternormalisasi, FIC-R); terjemahan kerja: “… batu penanda hitungan di punggung tanah/rusuk lereng …”.
- Bagian lain tidak terbaca/tidak lengkap. Jangan menambahkan nama, angka, arah, tanggal, koordinat, kutipan lain, atau atribusi penulis.
- Jatmika mengajukan hipotesis catatan batas/tanah dan penanda batu di bentang tinggi; hubungan dengan S-01/Serat Watu Lembu belum terbukti.
- Exit ke B21 hanya berupa pertanyaan investigatif menuju pembanding di kawasan tinggi; bukan rute atau tujuan geografis yang sudah ditetapkan.
- Status: `CONTENT BOUNDED / SCENE HELD — P0 LEAD SOURCE`.

### B21 — catatan pra-resolusi (SUPERSEDED)
- Handoff tematik EV-11 pernah hanya berupa hipotesis umum; status tujuan/rute OPEN pada tahap tersebut.
- Catatan ini digantikan oleh `SCENE-CARD-EXPANSION-004` setelah LOC-B21-01 dan RT-008 diputuskan. Larangan menetapkan lokasi Mbah Kertawana sebagai tujuan tetap berlaku.


## B20-LEAD-SOURCE-DECISION-003 — integrasi seed CL-14

### B16 — Tanda pada Pohon Tua
- Tambahan staging FIC-R: torehan pendek sekunder di bawah tanda utama menghadap jalur menurun menuju sumber air lama di kaki lereng.
- Jatmika mencatat kemungkinan penanda lokasi; ia tidak mengetahui identitas sumur, riwayat akses, atau keberadaan paket.
- Tidak ada objek baru yang diambil dan tidak ada Evidence ID baru.

### B20-S01 — Menelusuri Petunjuk ke Sumur
- Sumber lead: ingatan Jatmika atas torehan sekunder CL-14 yang ditanam di B16.
- Jatmika dan Sekar menguji jalur menurun tersebut; mereka mencapai sumur yang diberi lokator produksi `WELL-B20-01`.
- Petunjuk ini tidak membuktikan akses pra-B20, pembuat tanda, waktu penempatan, atau provenance EV-11.
- EV-09 tetap MISSING; EV-10 tidak menjadi sumber lead.

### B20-S02/S03
- EV-11/CU-015, CE-008, CA-009, pembaca tunggal Jatmika, dan batas isi fragmen tidak berubah.
- Status B20: `LEAD SOURCE DECIDED — FIC-R`; provenance EV-11 tetap UNKNOWN.

### B21 — catatan pra-resolusi (SUPERSEDED)
- Handoff isi EV-11 dan status rute OPEN merupakan keadaan sebelum `B21-LOCATION-SEED-DECISION-002` dan `B21-ROUTE-RESOLUTION-002`.
- Digantikan oleh `SCENE-CARD-EXPANSION-004`; larangan menganggap Mbah Kertawana sebagai tujuan B21 tetap berlaku.


## SCENE-CERTIFICATION-AUDIT-005 — keputusan B20

- B20-S01: `PASS — LEAD SOURCE BOUNDED FIC-R`.
- B20-S02: `PASS — EV-11/CU-015, CE-008, staging, witness access`.
- B20-S03: `PASS — CA-009, sole reader Jatmika, bounded text, custody`.
- B20 overall: `CERTIFIED FOR DRAFTING — BOUNDED FIC-R STAGING`.
- Certification does not authenticate EV-11 provenance/material, identify prior custodians, or certify regional route/location.
- B21 remains outside this certification and requires independent location and route decisions.


## B21-LOCATION-SEED-DECISION-002 / B21-ROUTE-RESOLUTION-002

# B21-LOCATION-SEED-DECISION-002 — lokasi pembanding fiktif Banjarmangu

**Status:** `APPLIED — FIC-R LOCATION SELECTED`  
**Cakupan:** lokasi pembanding B21, akses karakter, dan batas penggunaan geografis.  
**Acuan:** `000_panduan_utama.md`, `000_riset_sejarah.md`, Master Plot, Scene Card Matrix, Character Matrix, Route Ledger.  
**Label epistemik:** `FIC-R` untuk lokasi mikro, penanda batu, izin akses, dan jalur adegan. Banjarmangu sebagai kawasan geografis nyata hanya dipakai sebagai konteks topografi umum.

## 1. Dasar kawasan

Banjarmangu dipilih sebagai kawasan referensi karena sudah tercatat di Route Ledger dan Master Plot. Sumber pemerintah menggambarkan wilayah kecamatan sebagai dataran tinggi/perbukitan; laporan daerah juga menegaskan adanya kombinasi zona perbukitan utara dan bagian lembah yang lebih landai. Ini cukup untuk mendukung latar fiktif berupa jalur kaki lereng menuju punggung/pematang lahan, tetapi tidak membuktikan lokasi penanda batu tertentu.

## 2. Keputusan lokasi mikro

- **ID lokasi cerita:** `LOC-B21-01` (ID lokasi fiktif, bukan Evidence ID atau RT-ID).
- **Nama kerja:** **Pematang Watu Cacah**.
- **Posisi naratif:** punggung/pematang lahan garapan di kawasan referensi Banjarmangu, pada elevasi relatif lebih tinggi daripada sumur B20.
- **Bentuk lokasi:** batas dua petak lahan garapan yang bertemu pada punggung tanah; satu batu tetap berfungsi sebagai penanda batas/ukur setempat dalam rekonstruksi fiktif.
- **Fungsi pembanding:** memberi Jatmika dan Sekar kesempatan membandingkan gagasan “watu cacah ing punggung tanah” dengan bentuk penanda batu pada bentang lahan. Ini pembanding visual/topografis, bukan autentikasi EV-11 atau bukti bahwa batu tersebut sama dengan batu dalam fragmen.
- **Batas toponim:** “Pematang Watu Cacah” adalah nama kerja internal novel. Jangan menyatakannya sebagai nama desa, situs, punden, tempat keramat, situs arkeologi, atau toponim historis nyata.
- **Batas objek:** batu tidak diambil, digali, dipindahkan, diberi tanda baru, atau dijadikan EV. Tidak dibuat Evidence ID baru.

## 3. Relasi dengan B20

Untuk membuat rute B21 dapat diuji secara internal, `WELL-B20-01` kini dibatasi sebagai sumur fiktif pada kaki lereng di kawasan cerita Banjarmangu yang sama. Penetapan regional ini adalah keputusan kontinuitas FIC-R; tidak memberi koordinat, desa, riwayat sumur, akses pra-B20, atau provenance EV-11.

Jalur B21 bergerak dari sumur di kaki lereng menuju Pematang Watu Cacah pada punggung lahan. Ini hubungan ruang fiktif untuk kontinuitas novel, bukan klaim jalur 1830-an yang ditemukan dalam sumber sejarah.

## 4. Akses dan karakter

- Jatmika dan Sekar mendekati lokasi melalui jalur kaki yang dipakai warga/penggarap dalam rekonstruksi.
- Mereka berhenti di tepi lahan dan meminta izin kepada seorang penggarap yang tidak diberi nama. Tidak dibuat tokoh bernama atau riwayat baru.
- Izin hanya untuk mengamati batu dari batas lahan; tidak memberi hak menggali, memindahkan, mengukur dengan alat modern, atau mengambil sampel.
- Sekar menggunakan kecakapan sosial dan pengamatan lokal yang sudah menjadi bagian profilnya untuk menyampaikan permintaan secara sopan; ini bukan bukti ia sebelumnya mengenal pemilik lahan.
- Jatmika memimpin pembandingan teks/hipotesis dengan bentuk lokasi; ia tidak memiliki akses otomatis.
- Tidak ada peran atau akses baru untuk Ki Wirasentika, Bagus, atau Mbah Kertawana. Lokasi ini bukan rumah/tempat tinggal Mbah Kertawana.

## 5. Pengetahuan dan batas inferensi

- Jatmika mengetahui bahwa satu batu tetap berada pada batas/punggung lahan dan dapat dibandingkan secara visual dengan hipotesis EV-11.
- Sekar mengetahui hal yang sama melalui pengamatan langsung.
- Mereka belum mengetahui siapa yang meletakkan batu, kapan, apakah batu itu pernah dipakai menghitung bidang, atau apakah ada hubungan historis dengan EV-11/S-01.
- Tidak ada kesimpulan bahwa penanda itu membuktikan isi fragmen.
- EV-11 tetap satu paket komposit EV-11/CU-015 dalam custody Jatmika; tidak dibuka ulang dan tidak diserahkan kepada penggarap.
- EV-09/CU-013 tetap `MISSING`; EV-10/CU-014 tetap terpisah.

## 6. Keputusan

`B21-LOCATION-SEED-DECISION-002 = APPLIED — LOC-B21-01 / FIC-R`.

Lokasi pembanding fisik kini dipilih untuk kebutuhan cerita. Kelayakan rute diuji terpisah melalui `B21-ROUTE-RESOLUTION-002`. Tidak ada klaim sejarah atau autentikasi bukti yang timbul dari keputusan lokasi ini.


# B21-ROUTE-RESOLUTION-002 — perjalanan fiktif WELL-B20-01 ke LOC-B21-01

**Status:** `APPLIED — NARRATIVE ROUTE FEASIBLE / FIC-R; NOT HISTORICALLY CERTIFIED`  
**RT-ID:** `RT-008`  
**Moda:** `MD-01` — berjalan kaki.  
**Jangkar waktu:** setelah B20; tanggal kalender dan jam keberangkatan tetap OPEN.

## 1. Titik dan koridor

| Elemen | Keputusan |
|---|---|
| Titik awal | `WELL-B20-01`, sumur fiktif di kaki lereng kawasan cerita Banjarmangu |
| Titik akhir | `LOC-B21-01`, Pematang Watu Cacah, punggung/pematang lahan garapan fiktif |
| Koridor | jalur kaki dari kaki lereng, mengikuti akses lokal menuju punggung lahan |
| Titik antara | tidak diberi nama; satu bagian jalur tanah tidak rata dan satu area jeda/orientasi |
| Moda | berjalan kaki (`MD-01`) |
| Jarak dramaturgis | `2,5–3,5 km` |
| Durasi bergerak dan orientasi | `1,5–2,5 jam`, termasuk jeda singkat dan permintaan izin di tepi lahan |
| ETA/jam kalender | tidak ditetapkan; tanggal dan jam B21 tetap OPEN |
| Penyeberangan | tidak ada penyeberangan sungai yang ditampilkan; ini bukan klaim tidak ada sungai di kawasan |
| Medan | jalur kaki menanjak/bergelombang, tanah tidak rata, segmen licin bila basah |
| Muatan | Jatmika membawa paket EV-11/CU-015 dalam custody pribadi; Sekar tidak mengambil atau membaca fragmen |

## 2. Dasar kelayakan

Sumber pemerintah dan kajian geografi menggambarkan Banjarmangu sebagai kawasan dataran tinggi/perbukitan dengan relief beragam; beberapa bagian berada di zona berbukit dan lereng cukup curam. Karena itu, lintasan fiktif dari kaki lereng ke punggung lahan masuk akal sebagai adegan berjalan kaki, dengan tempo lambat dan risiko pijakan. Angka jarak/durasi di atas adalah asumsi dramaturgis FIC-R, bukan pengukuran peta atau klaim rute 1830-an.

## 3. Uji waktu internal

- Rentang 1,5–2,5 jam cocok untuk lintasan pendek-menengah dengan tanjakan, orientasi, dan berhenti meminta izin.
- Jangan menggambarkan perjalanan sebagai lari cepat atau perpindahan seketika.
- Jika adegan membutuhkan kedatangan pada jam tertentu, Timeline harus terlebih dahulu menetapkan waktu keberangkatan yang kompatibel; patch ini tidak menciptakan jam absolut.
- Tidak ada dasar untuk menyatakan Jatmika dan Sekar tiba sebelum/ sesudah peristiwa B22 pada jam tertentu. Urutan bab tetap B21 sebelum B22.

## 4. Risiko dan blocking

1. Jalur menanjak dan tanah tidak rata memperlambat langkah; Sekar dapat mengingatkan soal pijakan, tanpa berubah menjadi pemandu ahli geologi.
2. Jika hujan atau tanah basah dipilih saat drafting, durasi dapat bergerak ke ujung atas rentang; cuaca aktual tetap tidak ditetapkan.
3. Mereka berhenti di tepi lahan, meminta izin, lalu mengamati batu dari batas. Tidak ada akses paksa atau pelanggaran lahan.
4. Batu tidak disentuh/dipindahkan; tidak ada sampel atau Evidence ID baru.
5. EV-11 tetap dalam custody Jatmika sepanjang perjalanan. Sekar tidak menjadi kustodian atau pembaca.

## 5. Keputusan akhir

`RT-008 = NARRATIVE FEASIBLE — FIC-R ONLY`.

B21 kini memiliki titik awal, titik akhir fiktif, moda, rentang jarak, durasi, dan risiko yang cukup untuk drafting. RT-008 tidak boleh dikutip sebagai rute historis terverifikasi, tidak memiliki koordinat, dan tidak membuktikan lokasi penanda batu nyata.


## SCENE-CARD-EXPANSION-004 — B21

### B21 — Jejak Menuju Pegunungan

**Status:** `EXPANDED — READY FOR CERTIFICATION / FIC-R`  
**Lokasi:** `LOC-B21-01 — Pematang Watu Cacah`, lokasi mikro fiktif pada punggung/pematang lahan garapan di kawasan referensi Banjarmangu.  
**Rute:** `RT-008`, `WELL-B20-01` → `LOC-B21-01`, berjalan kaki (`MD-01`), jarak dramaturgis 2,5–3,5 km, durasi 1,5–2,5 jam termasuk orientasi, jeda, dan permintaan izin. Tidak ada jam kalender absolut.  
**POV:** Jatmika terbatas; informasi Sekar hanya masuk melalui dialog/perilaku yang dapat diamati.  
**Kustodi:** EV-11/CU-015 tetap dibawa Jatmika dalam paket tertutup; tidak dibuka ulang, diserahkan, atau dibaca Sekar.  
**Label:** lokasi, jalur, penggarap, dan batu pembanding adalah FIC-R, bukan klaim sejarah.

#### B21-S01 — Menyusun Perjalanan

- **Fungsi dramatik:** mengubah pembacaan awal EV-11 menjadi hipotesis yang dapat diuji, tanpa mengubahnya menjadi kepastian.
- **Tujuan Jatmika:** mencari pembanding visual/topografis untuk frasa “… watu cacah ing punggung tanah …”.
- **Tujuan Sekar:** membantu menguji kelayakan tujuan dan akses secara praktis; ia tidak menafsirkan fragmen sebagai ahli atau mengaku mengenal lokasi.
- **Lokasi/waktu:** titik keberangkatan `WELL-B20-01`, setelah peristiwa B20; tanggal dan jam tetap OPEN.
- **Blocking awal:** Jatmika menjaga paket EV-11 tetap bersama dirinya. Sekar berada di sisi Jatmika dan meninjau jalur kaki yang telah ditetapkan secara fiktif.
- **Pemicu:** gugus kata EV-11 yang terbaca Jatmika pada B20-S03, ditambah hipotesis catatan batas/tanah yang masih provisional.
- **Beat:**
  1. Jatmika mengulang hanya frasa yang telah disahkan; tidak menambahkan kata yang tidak terbaca.
  2. Ia membedakan “pembanding” dari “identifikasi”: lokasi yang dipilih tidak disebut secara eksplisit dalam fragmen.
  3. Sekar mempertanyakan apakah batu di punggung lahan bisa diamati tanpa melanggar hak penggarap.
  4. Mereka memutuskan menuju `LOC-B21-01` melalui RT-008 dan meminta izin sebelum mengamati.
- **Akses/props:** EV-11 tetap dalam custody Jatmika; tidak ada peta baru, surat, alat modern, atau bukti baru.
- **Pengetahuan POV:** Jatmika mengetahui hipotesisnya; Sekar mengetahui tujuan pencarian yang disampaikan kepadanya. Keduanya belum tahu siapa pembuat batu, umurnya, atau fungsinya.
- **Hambatan:** petunjuk tidak menyebut nama tempat; pemilihan Pematang Watu Cacah adalah keputusan investigatif fiktif, bukan deduksi pasti.
- **Exit beat:** keduanya memulai perjalanan dengan status hipotesis, bukan keyakinan bahwa lokasi tersebut pasti benar.

#### B21-S02 — Perjalanan dan Kerja Sama

- **Fungsi dramatik:** menguji kerja sama dan memperlihatkan biaya fisik perjalanan tanpa menambah kejadian misteri yang tidak didukung.
- **Lokasi:** koridor RT-008 dari kaki lereng menuju punggung lahan; segmen tanah tidak rata dan tanjakan ringan-menengah dalam rekonstruksi fiktif.
- **Blocking:** Jatmika membawa EV-11 dekat tubuhnya; Sekar berjalan berdampingan atau sedikit di depan ketika memeriksa pijakan. Tidak ada pemisahan yang membuat custody tidak terpantau.
- **Beat:**
  1. Mereka meninggalkan area sumur dan mengikuti jalur kaki yang telah dipilih.
  2. Tanjakan dan tanah tidak rata memaksa tempo berjalan stabil; jeda singkat digunakan untuk orientasi dan memulihkan napas.
  3. Jatmika menolak membuka paket di perjalanan; Sekar tidak meminta atau mengambilnya.
  4. Percakapan menguji perbedaan antara petunjuk tertulis dan kesimpulan yang ingin mereka tarik.
  5. Mereka tiba di tepi lahan garapan, bukan langsung memasuki petak.
- **Rute/waktu:** RT-008; 2,5–3,5 km dan 1,5–2,5 jam termasuk jeda/izin. Angka adalah rentang dramaturgis FIC-R. Jangan menambahkan ETA absolut.
- **Risiko:** tanah licin bila basah; cuaca tidak ditetapkan. Tidak ada penyeberangan sungai yang ditampilkan.
- **Akses:** tidak ada hak akses otomatis. Mereka berhenti di batas lahan dan mencari penggarap untuk meminta izin.
- **Pengetahuan POV:** pengalaman medan hanya memberi informasi tentang kesulitan jalur, bukan tentang umur/fungsi batu atau riwayat sumur.
- **Custody:** EV-11/CU-015 tetap bersama Jatmika; Sekar tidak menjadi kustodian dan tidak membaca isi.
- **Exit beat:** mereka mencapai batas lahan dan menunda pemeriksaan sampai izin diperoleh.

#### B21-S03 — Pembanding di Pematang

- **Fungsi dramatik:** memberi pembanding konkret, tetapi mempertahankan ketidakpastian isi EV-11 dan sejarah batu.
- **Lokasi:** tepi petak lahan di `LOC-B21-01 — Pematang Watu Cacah`.
- **Tokoh hadir:** Jatmika, Sekar, dan seorang penggarap anonim yang hanya berfungsi memberi izin situasional; tidak diberi nama, latar, atau pengetahuan rahasia.
- **Blocking:** Sekar menyampaikan permintaan dengan sopan; Jatmika menjelaskan bahwa mereka hanya ingin mengamati batu dari batas. Penggarap mengizinkan pengamatan terbatas. Ketiganya tetap di tepi lahan; batu tidak disentuh.
- **Beat:**
  1. Penggarap menanyakan maksud kedatangan; Sekar menjelaskan tujuan secara terbatas tanpa mengungkap isi dokumen rahasia.
  2. Setelah izin, Jatmika dan Sekar mengamati batu tetap yang berada pada punggung/batas dua petak.
  3. Jatmika membandingkan bentuk dan posisinya dengan hipotesis “watu cacah ing punggung tanah”, tetapi tidak menyatakan kecocokan sebagai bukti.
  4. Sekar mengingatkan bahwa kemiripan visual tidak memberi tahu siapa yang meletakkan batu atau kapan.
  5. Mereka tidak menggali, menyentuh, mengukur dengan alat modern, memindahkan, atau mengambil sampel.
- **Akses:** izin hanya untuk pengamatan visual dari batas; tidak menjadi akses permanen dan tidak memberi hak atas lahan.
- **Props/evidence:** batu tetap merupakan fitur lokasi FIC-R, bukan EV. EV-11 tetap paket terpisah dalam custody Jatmika.
- **POV:** Jatmika dan Sekar hanya mengetahui apa yang mereka lihat dan dengar langsung. Penggarap tidak mengonfirmasi sejarah atau hubungan batu dengan fragmen.
- **Hambatan/hasil:** pembanding mempersempit pertanyaan, tetapi tidak mengautentikasi EV-11, S-01, Serat Watu Lembu, atau lokasi asal paket.
- **Exit beat:** mereka menyadari perlu membandingkan temuan visual dengan kesaksian manusia yang relevan. Ini menjadi dorongan menuju B22, tetapi B21 tidak menetapkan lokasi pertemuan, waktu, atau isi kesaksian Mbah Kertawana.
- **Status:** `READY FOR DRAFTING — FIC-R ROUTE / LIMITED ACCESS`.

#### Kontinuitas B20 → B21 → B22

- **B20 → B21:** satu-satunya dasar motivasi adalah gugus kata EV-11 yang dibaca Jatmika. Lokasi B21 dipilih sebagai pembanding fiktif; fragmen tidak menyebut nama tempat.
- **Custody:** EV-11/CU-015 tetap di tangan Jatmika sepanjang B21. Tidak ada transfer custody atau akses baca baru.
- **B21 → B22:** B21 berakhir dengan kebutuhan menguji hipotesis melalui kesaksian. B22 tetap mengikuti Character Matrix untuk identitas, lokasi, dan akses Mbah Kertawana; jangan menganggap penggarap anonim adalah Mbah Kertawana atau menganggap B22 berlangsung di LOC-B21-01.
- **Batas waktu:** RT-008 memiliki durasi dramaturgis, tetapi tidak menetapkan jam tiba atau jeda antarhari. Sinkronkan waktu B22 sebelum memberi jam absolut.
- **Batas misteri:** EV-09 tetap `MISSING`; EV-10 tetap terpisah; identitas pencuri/pembuat tiruan tetap UNKNOWN.


## SCENE-CARD-EXPANSION-005 — B22

### B22 — Kesaksian Mbah Kertawana

**Status:** `ACCESS AND TESTIMONY CONTENT DECIDED — FIC-R / PAYOFF AND CERTIFICATION OPEN`  
**POV:** Jatmika terbatas. Informasi Mbah hanya masuk sebagai ucapan yang didengar Jatmika; narasi tidak boleh menyatakan isi ingatan sebagai fakta objektif.  
**Lokasi pertemuan:** keputusan staging kreatif `FIC-R`: ruang terbuka bersama yang netral di lingkungan permukiman, bukan rumah Mbah, bukan LOC-B21-01, dan bukan WELL-B20-01. Tidak diberi nama/toponim, pemilik, alamat, atau koordinat; tidak menjadi klaim geografi/sejarah.  
**Waktu:** sesudah B21 dalam urutan bab; tanggal, jam, dan durasi kalender tetap `OPEN`.  
**Akses:** Jatmika mendekati Mbah secara langsung ketika berpapasan di ruang bersama tersebut; tidak ada penghubung, undangan tertulis, hubungan lama, atau janji sebelumnya. Jatmika memperkenalkan diri dan menjelaskan tujuan terbatasnya untuk menguji ketidakselarasan, bukan meminta Mbah mengesahkan teori. Mbah secara sukarela menyetujui percakapan singkat dengan batas bahwa ingatannya tidak lengkap. Ini alasan situasional yang diciptakan pengarang, bukan riwayat atau motif historis Mbah.  
**Kehadiran:** hanya Jatmika dan Mbah berada dalam percakapan kesaksian; Sekar dan Bagus bukan pendengar INF-05. Keberadaan orang lain di sekitar ruang publik tidak ditetapkan dan tidak menjadi sumber kesaksian.  
**Bukti lisan:** `INF-05` (kesaksian lisan; bukan pesan fisik). Tidak ada EV-12 yang terdaftar dalam Evidence Register dan tidak boleh diasumsikan ada rekaman/catatan kesaksian.

#### B22-S01 — Membuka Pertemuan dan Menguji Akses

- **Fungsi dramatik:** memastikan siapa yang berbicara, bagaimana Jatmika memperoleh kesempatan mendengar, dan batas apa yang diakui saksi sebelum substansi kesaksian disampaikan.
- **Beat:** Jatmika mengonfirmasi identitas panggilan saksi tanpa mengungkap identitas saksi tersamarkan lain; menanyakan apakah Mbah mengalami sendiri atau mendengar dari orang lain; meminta Mbah membedakan ingatan langsung, cerita yang diterima, dan tafsir belakangan.
- **Batas staging:** mekanisme akses mengikuti B22-ACCESS-DECISION-002; substansi kesaksian mengikuti keputusan FIC-R pada B22-TESTIMONY-CONTENT-DECISION-001.
- **POV:** Jatmika hanya mengetahui jawaban yang benar-benar diucapkan dan perilaku yang diamati.
- **Custody:** tidak ada objek baru yang diserahkan atau diterima. EV-11 tetap pada Jatmika kecuali ada adegan transfer terpisah yang belum diputuskan.
- **Exit:** saksi menyatakan batas ingatan dan kategori sumber sebelum memberi detail yang dapat diuji.

#### B22-S02 — Kesaksian yang Berbeda dari Arsip

- **Fungsi dramatik:** menghadirkan konflik antara ingatan lisan dan catatan tanpa memenangkan salah satunya.
- **Beat (keputusan pengarang FIC-R):** versi catatan yang diakses Jatmika menyajikan daftar saksi seolah dibacakan utuh dalam satu rangkaian. Mbah mengingat ada jeda/terhentinya pembacaan dan setidaknya satu nama yang tercantum dalam daftar tertulis tidak terdengar dibacakan. Ia tidak dapat menyebut nama itu atau menjelaskan sebab jeda.
- **Setiap proposisi kelak wajib dicatat sebagai:** (a) apa yang Mbah klaim; (b) apakah ia melihat/mengalami sendiri; (c) jarak waktu peristiwa ke ingatan; (d) apakah detail diterima dari orang lain; (e) kondisi pengamatan; (f) tingkat keyakinan; (g) bukti silang yang mungkin menguatkan/menyangkal.
- **Bahasa narasi:** “Mbah mengatakan/mengingat…” bukan “peristiwa itu terjadi…”. Substansi ini adalah FIC-R, bukan fakta sejarah.
- **POV:** Jatmika dapat mengetahui bahwa kesaksian berbeda dari catatan; ia belum dapat menyimpulkan arsip salah, Mbah berbohong, atau ada konspirasi.
- **Exit:** satu detail yang dapat diuji menjadi pertanyaan lanjutan; bukan jawaban final.

#### B22-S03 — Uji Reliabilitas dan Konsekuensi

- **Fungsi dramatik:** menilai bobot kesaksian dan menanam konsekuensi kebocoran informasi tanpa mencampur kedua jalur.
- **Beat:** Jatmika mengulang secara netral proposisi yang ia dengar, menguji beda antara nama yang tercantum dan nama yang dibacakan, lalu menanyakan apakah Mbah dapat menyebut nama atau sebab jeda. Jawaban terbatas: tidak. Sekar tidak hadir dalam percakapan menurut B22-ACCESS-DECISION-002.
- **Reliabilitas:** ingatan parsial, jarak waktu, pengaruh cerita orang lain, kondisi pengamatan, dan konsistensi internal harus ditampilkan. Tidak ada penilaian bahwa Mbah sengaja berbohong tanpa bukti.
- **Pasca-pertemuan:** setelah pertemuan B22, Bagus terpisah sebentar untuk mengambil air dan diancam laki-laki tak dikenal; ia membocorkan secara lisan rencana kelompok berangkat pagi berikutnya ke selatan menuju kawasan Banjarwatulembu. Ini adalah rantai MSG-005, bukan bagian dari kesaksian Mbah dan bukan bukti Mbah mengetahui rute yang dibocorkan.
- **Batas urutan:** ancaman/kebocoran terjadi setelah pertemuan, bukan sebelum atau selama kesaksian. Lokasi mengambil air, jarak dari tempat pertemuan, jam, dan rute lanjutan masih OPEN.
- **Exit:** Jatmika menyimpan kesaksian sebagai petunjuk berisiko dan memilih pembandingan dokumen/saksi lain; ia tidak langsung mengubah teori menjadi kesimpulan.

#### Matriks proposisi kesaksian — wajib dilengkapi sebelum drafting substansi

| ID kerja | Proposisi | Dasar Mbah | Status |
|---|---|---|---|
| WIT-B22-01 | Catatan memberi kesan daftar dibacakan utuh; Mbah mengingat jeda dan satu nama tertulis yang tidak terdengar dibacakan | SRC-MEM — keputusan pengarang FIC-R | LOCKED — FIC-R |
| WIT-B22-02 | Perbedaan antara nama yang tercantum dan nama yang benar-benar dibacakan menjadi pertanyaan uji silang | SRC-MEM untuk apa yang didengar; sebab SRC-UNCERTAIN | LOCKED — TESTABLE DETAIL / RESULT OPEN |
| WIT-B22-03 | Mbah tidak dapat menyebut nama yang tidak terdengar atau menjelaskan sebab jeda | SRC-RETRO — keputusan pengarang FIC-R | LOCKED — EPISTEMIC LIMIT |

Tidak ada ID bukti baru yang dibuat. ID kerja di atas bukan Evidence ID atau Message ID.

#### Kontinuitas B21 → B22 → B23

- B21 hanya menghasilkan kebutuhan menguji hipotesis melalui kesaksian; B21 tidak menetapkan tempat pertemuan B22.
- B22 tidak boleh menganggap penggarap anonim LOC-B21-01 sebagai Mbah Kertawana. Ruang pertemuan B22 adalah staging baru FIC-R yang terpisah dari LOC-B21-01 dan WELL-B20-01.
- Mbah tidak otomatis mengetahui EV-11, isi fragmen, sumur, pencurian EV-09, atau identitas pencuri.
- Jatmika hanya mengetahui ucapan Mbah yang didengar langsung; Sekar hanya mengetahui bagian yang ia dengar jika kehadirannya kelak dikunci.
- Setelah pertemuan, Bagus memperoleh tekanan dan menyampaikan MSG-005. Jatmika/Sekar tidak mengetahui Bagus sebagai sumber kebocoran sampai pengakuan B46.
- B23 tetap mengungkap adanya kebocoran, bukan pelaku.

## B22-WITNESS-PROPOSITION-RESOLUTION-002 — keputusan batas isi WIT-B22-01–03

Mulai patch ini, keputusan kanonis yang lebih baru untuk WIT-B22-01–03 adalah:

- **WIT-B22-01:** terkunci hanya sebagai fungsi konflik—Mbah menyatakan ada detail ingatan yang tidak selaras dengan catatan. Isi faktual, objek/peristiwa, klaim persis, isi catatan, dan klasifikasi sumber tetap `OPEN/P0`.
- **WIT-B22-02:** terkunci hanya sebagai fungsi pertanyaan uji silang—satu detail diperlakukan Jatmika sebagai hal yang perlu diperiksa, bukan jawaban atau autentikasi. Isi detail, relasinya dengan WIT-B22-01, dan hasil pemeriksaan tetap `OPEN`.
- **WIT-B22-03:** terkunci hanya sebagai fungsi batas epistemik—ingatan Mbah parsial. Kutipan persis, alasan, cakupan, dan riwayat yang menyebabkan keterbatasan itu tetap `OPEN`; jangan menciptakan penjelasan biografis/medis/psikologis.

Keputusan ini membatasi isi, bukan mengisi detail yang tidak tersedia. Gunakan `SRC-UNCERTAIN` pada tingkat indeks sampai sumber setiap klaim benar-benar dinyatakan; jangan menyimpulkan `SRC-MEM` dari kata “mengingat”. Jatmika tetap satu-satunya pendengar terkonfirmasi. INF-05 tetap kesaksian lisan; tidak ada MSG/EV/custody baru. CL-18/RH-08 tetap planted, bukan resolved secara faktual. B22 tetap belum tersertifikasi.

Rujukan: `000_b22_witness_proposition_resolution_002.md`. Addendum ini menyupersesi rumusan kerja lama yang menggambarkan WIT-B22-01/02/03 tanpa batas fungsi di atas.

## B22-ACCESS-CHAIN-RESOLUTION-001 — batas akses kanonis

- Pertemuan Jatmika–Mbah Kertawana terkunci hanya pada tingkat keberadaan dalam Master Plot; `INF-05` adalah kesaksian lisan dan Jatmika adalah pendengar langsung yang terkonfirmasi.
- Jalur kontak, pengundang/penghubung, alasan Mbah bersedia, lokasi, tanggal, jam, dan durasi pertemuan tetap `OPEN/P0`; jangan menambahkan hubungan atau riwayat.
- Sekar dan Bagus tidak otomatis hadir. Jatmika adalah satu-satunya pendengar terkonfirmasi, bukan bukti bahwa ia satu-satunya orang di lokasi.
- Penggarap anonim B21 bukan penghubung Mbah. MSG-005 tetap rantai terpisah setelah pertemuan; tidak membuktikan Bagus mendengar INF-05.
- B22 tidak boleh memakai LOC-B21-01, WELL-B20-01, rumah Mbah, atau lokasi lain sebagai tempat pertemuan.
- Status akses: `BOUNDED / MECHANISM OPEN-P0`; B22 tetap belum tersertifikasi. Rujuk `000_b22_access_chain_resolution_001.md`.


## B22-ACCESS-DECISION-002 — keputusan kreatif mekanisme pertemuan

**Status:** `APPLIED — FIC-R ACCESS STAGING LOCKED / HISTORICAL CLAIMS UNCHANGED`.

- Jatmika mendekati Mbah secara langsung ketika berpapasan di ruang terbuka bersama yang netral di lingkungan permukiman. Tidak ada penghubung, undangan tertulis, relasi lama, atau janji sebelumnya.
- Jatmika menjelaskan bahwa ia hendak menguji satu ketidakselarasan antara ingatan dan catatan; ia tidak meminta Mbah membenarkan teori atau memberi jawaban tertentu.
- Mbah menerima secara sukarela percakapan singkat dengan batas bahwa ingatannya parsial. Ini motivasi situasional untuk kebutuhan adegan, bukan penjelasan biografis, psikologis, atau historis tentang Mbah.
- Hanya Jatmika mendengar INF-05. Sekar dan Bagus tidak hadir dalam percakapan kesaksian. Orang lain di sekitar ruang bersama tidak ditetapkan sebagai pendengar.
- Ruang pertemuan tidak diberi nama/toponim, pemilik, alamat, koordinat, atau identitas bangunan. Ini lokasi staging FIC-R, bukan lokasi sejarah. Bukan rumah Mbah, LOC-B21-01, atau WELL-B20-01.
- Tanggal, jam, durasi, rute, moda, dan titik air pasca-pertemuan tetap OPEN. Urutan B22 → Bagus mengambil air → ancaman/MSG-005 → kebocoran B23 tidak berubah.
- INF-05 tetap kesaksian lisan. Tidak dibuat MSG, EV, rekaman, transkrip, atau custody baru. WIT-B22-01–03 tetap hanya fungsi konflik, uji silang, dan batas epistemik; substansi faktual tetap OPEN.

Rujukan: `000_b22_access_decision_002.md`.

## B22-TESTIMONY-CONTENT-DECISION-001 — substansi konflik ingatan–arsip (FIC-R)

**Status:** `APPLIED — AUTHORIAL FIC-R CONTENT LOCKED / NOT HISTORICAL CLAIM`.

- **WIT-B22-01:** versi catatan yang diakses Jatmika menyajikan daftar saksi seolah dibacakan utuh dalam satu rangkaian. Mbah menyatakan ia mengingat jeda/terhentinya pembacaan dan setidaknya satu nama yang tercantum pada daftar tertulis tidak terdengar dibacakan.
- **WIT-B22-02:** pertanyaan uji silang adalah perbedaan antara nama yang `tercantum` dan nama yang benar-benar `dibacakan`. Mbah tidak dapat menyebut nama yang tidak terdengar; Jatmika tidak boleh menyimpulkan penghapusan sengaja atau pemalsuan.
- **WIT-B22-03:** Mbah mengingat jeda dan batas pendengarannya, tetapi tidak mengingat nama maupun sebabnya. Tidak ada penjelasan medis, psikologis, atau biografis.
- Ketiga proposisi merupakan keputusan pengarang untuk dunia fiksi (`FIC-R`), bukan fakta sejarah atau klaim tentang saksi nyata. `SRC-MEM` dipakai untuk apa yang Mbah dengar dalam dunia fiksi; `SRC-RETRO` hanya untuk refleksi batas ingatannya.
- Catatan pembanding tetap versi yang telah diakses Jatmika; tidak dibuat Evidence ID, artefak, transkrip, atau custody baru. `INF-05` tetap oral.
- B22-S02 menampilkan konflik; B22-S03 menguji batas klaim. Identitas nama, sebab jeda, pembaca, pelaku, tanggal, tempat, dan hasil verifikasi tetap OPEN.
- Rujuk `000_b22_testimony_content_decision_001.md` dan regression audit terkait. B22 belum tersertifikasi.

## B22-TESTIMONY-PAYOFF-DESIGN-001 — sinkronisasi B40 dan B51 (FIC-R)

**Status:** `PAYOFF ARCHITECTURE LOCKED / SCENE CARDS STILL PROVISIONAL`.

### B40 — Saksi Terakhir
- **B40-S01:** saksi `MSG-009` adalah sumber terpisah dari Mbah/INF-05. Identitas, akses, dan waktu pengamatan saksi tetap mengikuti Message Ledger; ia hanya boleh menyatakan versi yang benar-benar pernah dilihat/dipegang.
- **B40-S02:** uji silang memakai tiga jalur: (a) catatan pribadi Jatmika dari pengamatan EV-09 di B17, (b) pembanding EV-10 dengan takik/koreksi margin/urutan alias yang berbeda, dan (c) klaim tiga versi dari MSG-009 dibandingkan dengan CL-13/EV-07 dan DOC-THREE-VERSIONS. Catatan pribadi bukan autentikasi mandiri; EV-10 bukan versi ketiga yang autentik.
- **B40-S03:** hasilnya hanya bahwa variasi versi perlu dipertahankan dan diuji melalui S-03. Tidak ada keputusan versi asli/palsu, pembuat, motif, atau bukti langsung tentang pembacaan lisan Mbah. Exit B41 tetap krisis, bukan payoff identitas.

### B51 — Nama yang Sebenarnya
- **B51-S01:** setelah integrasi B50, S-03 menyediakan kunci alias dan jejak perubahan/pemindahan bentuk nama sebagai keputusan pengarang FIC-R.
- **B51-S02:** identitas alias hanya boleh diputuskan melalui konvergensi kunci S-03, variasi nama CL-23/CL-26, dan jalur independen CL-28. Jika CL-28 mengulang isi dokumen atau asal pengetahuannya tidak jelas, jangan hitung sebagai penguat independen.
- **B51-S03:** identifikasi alias tidak membuktikan nama tersebut pernah/tidak pernah dibacakan. Publikasi nama tetap keputusan etis terpisah.
- **Batas:** tidak ada EV/MSG/CU baru; EV-09 tetap missing; EV-10 tetap suspected fabrication; INF-05 tetap oral; identitas spesifik dan autentikasi penuh tetap conditional/open.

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

### Sinkronisasi Scene Card Matrix — perubahan wajib pada kartu terkait
**B17-S01–S03**
- Tanam enam bentuk alias S-02 sesuai urutan literal. Jatmika dapat mencatat bentuk yang terlihat; jangan menyebut catatan itu autentikasi mandiri atau menyiratkan ia telah mengetahui identitas.

**B27-S01–S03**
- Tanam `Raka Weneng` dan `Raka Wening` sebagai varian ejaan/transliterasi. Jatmika mencatat anomali dan menahan kesimpulan sampai kunci serta sumber lain diuji.

**B30-S01–S03**
- Tegaskan `Juru Watu` sebagai alias dan `Raka Wening` sebagai bentuk nama pembanding/kandidat. Hindari reveal final.

**B32-S01–S03**
- Sekar menjelaskan rantai pengetahuan CL-28: nenek maternal menerima tuturan Raka; ibu menerima dari nenek; Sekar menerima dari ibu. Sekar tidak mengklaim mendengar langsung Raka.

**B50-S01**
- Ki Wirasentika mengatur pembacaan terawasi S-01/S-02/S-03; ia tetap memegang kendali fisik. Jatmika/Sekar membaca dan mencatat saja. Waktu tetap 18 Mei 1833, 09.00–15.00 FIC-R.

**B51-S01**
- Jatmika membaca concordance enam posisi; posisi 2 muncul sebagai `Juru Watu → Raka Wening`. Lima posisi lain tetap belum teridentifikasi.

**B51-S02**
- Sekar menguraikan provenance CL-28 dan transmisi berlapis; Jatmika memeriksa independensi asal-usul dari manuskrip/INF-05 serta batas reliabilitas.

**B51-S03**
- Jatmika menyimpulkan satu identitas secara privat. Ia tidak mengumumkan nama, tidak mengesahkan biografi/status sipil, dan tidak membuka lima identitas lain.

**Status kartu:** tetap `PROVISIONAL` sampai audit Scene Certification khusus B51 selesai. Patch ini bukan sertifikasi otomatis atas Scene Card.
