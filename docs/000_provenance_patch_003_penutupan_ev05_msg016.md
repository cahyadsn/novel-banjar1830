# PROVENANCE-PATCH-003 — Penutupan Provenance EV-05 dan MSG-016

**Tanggal keputusan:** 1 Januari 2027  
**Status:** `APPLIED — PROVENANCE-BOUNDED / ORAL-RELAY; CERTIFICATION WITHHELD`  
**Acuan induk:** `000_panduan_utama.md`  
**Cakupan:** EV-05/CU-011 dan MSG-016; sinkronisasi lintas-ledger yang terdampak.

## 1. Masalah yang diaudit

FIC-PATCH-001 telah menetapkan EV-05 sebagai ikat serat bersimpul balik-ganda pada bundel di ruang penyimpanan, tetapi pembuat, waktu pembuatan, custodian, dan akses pra-penemuan belum diketahui. FIC-PATCH-002 telah menetapkan MSG-016 sebagai transmisi lisan Ayah → Ki Wirasentika → Jatmika, tetapi belum merinci secara terpadu provenance sumber pertama, isi minimum, relay, dan batas pengetahuan penerima.

## 2. Keputusan kanonis EV-05

- Satu unit fiktif: ikat serat yang menahan bundel benda; simpul balik-ganda. Tidak ada detail bahan/ukuran/usia baru.
- Peristiwa pertama yang dapat dipastikan: Jatmika mengobservasi ikat pada B47, 16 Mei 1833, 09.00–10.30 (`FIC-R`).
- Provenance pra-penemuan: `UNKNOWN / SOURCE GAP — BOUNDED`. Pembuat, waktu pembuatan, custodian, siapa mengikat, jalur masuk bundel, dan akses terdahulu tidak diketahui.
- Rantai custody yang sah: `PRE-DISCOVERY UNKNOWN → located/observed in fictional storage room (B47) → Jatmika observes/examines`.
- Jatmika hanya mengingat kemiripan pola dari pengalaman masa lalu (`SRC-MEM`); itu bukan pembanding material independen atau bukti atribusi kepada Ayah.
- Status: `PROVENANCE-BOUNDED / AUTHENTICATION-LIMITED`. CL-41 tetap inferensi `T`; B48 tidak boleh mengklaim Ayah membuat simpul atau masih hidup berdasarkan EV-05.

## 3. Keputusan kanonis MSG-016

- Bentuk: pesan lisan bersyarat; tidak ada surat, catatan, token, atau objek pembawa.
- Tahap pertama: Ayah menyampaikan instruksi langsung kepada Ki Wirasentika pada 12 Mei 1833, 16.00–17.00 (`FIC-R`) di ruang kerja Ki di kawasan Banjarmangu (lokasi bangunan fiktif).
- Isi minimum: apabila Jatmika mengungkap identitas saksi tersamar pada B51, Ki boleh memberitahunya tentang PT-008 dan menyampaikan bahwa seseorang akan menunggu di sana. Ayah tidak meminta Ki menyebut identitas orang yang menunggu.
- Tahap kedua: setelah syarat B51 terpenuhi, Ki menyampaikan lokasi PT-008 dan informasi bahwa seseorang akan menunggu kepada Jatmika pada B52, 20 Mei 1833, 16.00–17.00 (`FIC-R`).
- Jalur: Ayah → Ki → Jatmika. Tidak ada perantara ketiga atau pembawa fisik.
- Ki mengetahui Ayah hidup sejak pertemuan langsung 12 Mei. Jatmika pada B52 hanya mengetahui ucapan Ki tentang lokasi dan janji menunggu; ia belum mengetahui bahwa orang yang menunggu adalah Ayah.
- Status: `PROVENANCE-DECIDED / ORAL-RELAY / FIC-R`; custody `NOT-APPLICABLE`. Tidak dibuat EV/CU/CE baru.

## 4. Propagasi lintas dokumen

| Dokumen | Perubahan |
|---|---|
| `000_evidance_register.md` | Entri EV-05 dan status autentikasi/provenance diperbarui; addendum patch ditambahkan. |
| `000_custody_ledger.md` | CU-011 diberi titik awal rantai terbatas; MSG-016 ditegaskan non-custody. |
| `000_message_ledger.md` | Indeks, kartu MSG-016, dan peta pengetahuan penerima diperjelas sebagai oral relay dua tahap; Sekar/Bagus tidak diberi pengetahuan tanpa jalur. |
| `000_pov_knowledge_ledger.md` | Pengetahuan Jatmika/Ki dibedakan per waktu dan sumber. |
| `000_mystery_ledger.md` | CL-41 diperbarui agar provenance EV-05 tidak dipakai untuk atribusi. |
| `000_timeline.md` | Slot waktu dan urutan minimum EV-05/MSG-016 dicatat sebagai FIC-R. |
| `000_scene_card_matrix.md` | Status B47/B48/B52/B53 diperjelas; tidak ada kenaikan sertifikasi. |
| `000_project_document_control.md` | Patch, dampak, dan status sertifikasi dicatat. |

## 5. Perubahan yang dilarang

1. Menyebut Ayah sebagai pembuat/pemilik/pengikat EV-05 tanpa bukti baru.
2. Mengarang waktu pembuatan, umur, bahan, custodian, atau jalur masuk EV-05.
3. Menyatakan Jatmika membawa EV-05 jika adegan hanya menunjukkan observasi.
4. Mengubah MSG-016 menjadi surat atau membuat custody fisik.
5. Menganggap MSG-016 membuktikan Ayah hidup atau orang yang menunggu adalah Ayah.
6. Menyamakan Ki dengan perantara rumor MSG-001 atau kurir surat MSG-002.
7. Mengubah tanggal/jam FIC-R menjadi klaim sejarah.

## 6. Status sebelum/sesudah

| Elemen | Sebelum | Sesudah |
|---|---|---|
| EV-05 provenance | Maker/custody pra-penemuan UNKNOWN; belum dibatasi sebagai keputusan lintas-ledger | `PROVENANCE-BOUNDED`; unknown dipertahankan secara eksplisit |
| CU-011 | Rantai pra-penemuan UNKNOWN; akses Jatmika berpotensi ambigu | Rantai dimulai pada lokasi temuan; akses observasional kecuali ada handling eksplisit |
| MSG-016 | Oral relay telah ditetapkan, tetapi status sumber/relay belum seragam di seluruh ledger | `PROVENANCE-DECIDED / ORAL-RELAY`; dua tahap, isi minimum, dan batas POV dikunci |
| CL-41/B48 | Inferensi kuat; EV-05 provenance gap belum dibatasi | Inferensi tetap `T`; atribusi EV-05 dilarang |
| B52 | Petunjuk lokasi dan janji menunggu | Tetap; Jatmika tidak mengetahui identitas orang yang menunggu |
| B53 | Konfirmasi langsung pertama | Tidak berubah |

## 7. Regression audit

- Identitas EV-05 ↔ CU-011: `PASS`.
- Tidak ada EV/CU baru untuk MSG-016: `PASS`.
- Sumber MSG-016 Ayah → Ki → Jatmika: `PASS`.
- B48 inferensi, B52 relay, B53 konfirmasi langsung: `PASS`.
- Tidak ada atribusi EV-05 kepada Ayah: `PASS`.
- Tidak ada klaim sejarah dari FIC-R: `PASS`.
- Scene Card certification: `WITHHELD`; seluruh adegan terdampak tetap `PROVISIONAL`.

**Kesimpulan:** patch diterapkan. Penutupan provenance EV-05 berarti batas unknown ditetapkan dan tidak lagi boleh diisi secara spekulatif; bukan berarti pembuat atau rantai pra-penemuannya berhasil diidentifikasi. Provenance MSG-016 dikunci sebagai transmisi lisan dua tahap. Keseluruhan proyek tetap `PROVISIONAL`.
