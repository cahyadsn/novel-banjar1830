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

- **Fungsi dramatik:** Penemuan bukti tersembunyi.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Wadah berisi potongan kertas tahan air ditemukan di sumur.
- **Kontinuitas kritis:** Metode penemuan harus masuk akal; kondisi wadah/kertas, lokasi, akses, dan custody dicatat; jangan klaim bahan tahan air tanpa dasar material.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B21 — Jejak Menuju Pegunungan

- **Fungsi dramatik:** Petualangan dan tekanan relasi.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Perjalanan menguji hubungan Jatmika dan Sekar sekaligus menuntut pembacaan medan.
- **Kontinuitas kritis:** Uji rute, cuaca, bekal, waktu tempuh, kondisi fisik, serta alasan kedua tokoh mengambil jalur itu.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B22 — Kesaksian Mbah Kertawana

- **Fungsi dramatik:** Konflik antara ingatan dan arsip.
- **POV kerja:** Jatmika (PROVISIONAL; konfirmasi dengan kebutuhan informasi dan POV knowledge ledger).
- **Rangkaian adegan inti:** Saksi tua mengingat detail yang bertentangan dengan catatan tertulis.
- **Kontinuitas kritis:** Catat sumber ingatan, usia saat peristiwa, waktu cerita direkam, kepentingan, dan bagian yang mungkin keliru.
- **Dependensi:** bab sebelumnya dan register yang relevan; pastikan sebab-akibat tidak melompati kejadian.
- **Exit beat:** tetapkan perubahan/pertanyaan/ancaman yang secara kausal mendorong bab berikutnya; jangan memakai cliffhanger dekoratif.
- **Status:** `PROVISIONAL`.

#### B23 — Pengkhianatan Pertama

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
