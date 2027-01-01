# Regression Audit — PROVENANCE-PATCH-004

**Tanggal audit:** 1 Januari 2027  
**Cakupan:** `MSG-001`/`EV-02`/`CU-002`, `MSG-002`/`EV-01`/`CU-001`, B01/B04/B42, serta sinkronisasi Message/Evidence/Custody/POV/Timeline/Route/Mystery/Scene Card/Project Control.  
**Status keseluruhan:** `PASS WITH OPEN LIMITATIONS — NOT CERTIFIED`.

## 1. Hasil uji

| Uji | Hasil | Catatan |
|---|---|---|
| Identitas MSG-002/EV-01/CU-001 | PASS | Satu surat fisik; alias OBJ-LETTER-01; MSG-011 tetap retired/merged. |
| Rantai peran surat | PASS | Ayah→kurir titipan tepercaya→Jatmika; kurir tidak diberi identitas rekaan. |
| Metadata surat | PASS WITH LIMITATION | Penerimaan 2 Mei 1833, 08.30 FIC-R; penulisan, penitipan, titik serah, rute, moda, dan durasi tetap bounded unknown. |
| Autentikasi EV-01 | PASS WITH LIMITATION | Ayah pembuat menurut keputusan plot; autentikasi tulisan/material tetap pending. |
| Identitas MSG-001/EV-02/CU-002 | PASS | Rumor lisan; EV-02 representasi klaim; CU-002 NOT-APPLICABLE. |
| Rantai rumor | PASS | Ayah→perantara→Nyai→Jatmika; Nyai bukan saksi kematian. |
| Metadata rumor | PASS WITH LIMITATION | Penerimaan Jatmika 2 Mei 1833, 10.15 FIC-R; identitas perantara, waktu/tempat upstream, kata-kata lengkap, dan dasar kepercayaan bounded unknown. |
| Pemisahan dua jalur | PASS | Kurir surat tidak disamakan dengan perantara rumor. |
| POV | PASS | Jatmika mengetahui surat dan rumor hanya pada saat akses; tidak mengetahui sumber kendali atau identitas upstream. Pengetahuan Nyai dibatasi pada menerima/meneruskan kabar. |
| Timeline | PASS | Dua jangkar penerimaan B01 berjarak 1 jam 45 menit; tidak mengklaim waktu upstream. |
| Route | PASS WITH LIMITATION | Tidak ada rute fisik yang dikarang; route claim tetap open sampai titik dan moda ditanam. |
| Mystery | PASS | Surat dan rumor menjadi ketidakselarasan untuk diuji; keduanya tidak menjadi bukti mandiri bahwa Ayah hidup/mati. |
| Scene Card | PASS WITH LIMITATION | B01/B04/B42 sinkron; seluruhnya tetap provisional. |
| Historical boundary | PASS | Semua waktu FIC-R; tidak ada klaim sejarah Banjar yang dibuat. |

## 2. Regression checks terhadap kanon lama

1. `MSG-003` tetap surat tujuh baris terpisah dan tidak sampai; tidak disamakan dengan MSG-002.
2. `MSG-011` tetap retired/merged ke MSG-002; tidak ada objek kedua.
3. `MSG-016` tetap pesan lisan Ayah→Ki→Jatmika dan tidak dicampur dengan rumor MSG-001.
4. `MSG-014` tetap penjelasan Ayah pada B54; tidak digunakan untuk mengisi metadata upstream surat/rumor secara retrospektif.
5. `EV-01` tetap satu surat; `EV-02` tetap representasi rumor, bukan dokumen fisik.
6. `CU-001` tetap rantai surat parsial; `CU-002` tetap NOT-APPLICABLE.
7. `RT-007` tidak berubah; tidak ada rute baru atau klaim jarak/durasi untuk surat/rumor.
8. Tidak ada identitas kurir/perantara baru dan tidak ada pengetahuan yang diberikan ke tokoh tanpa jalur.

## 3. Blocker yang tetap terbuka

- `MSG-002`: identitas kurir; waktu/titik serah Ayah→kurir; lokasi penerimaan rinci; moda/rute/durasi; kondisi objek; lokasi penyimpanan setelah Jatmika menerima; autentikasi tulisan tangan.
- `MSG-001`: identitas perantara; waktu/tempat arahan Ayah dan penyampaian kepada Nyai; kata-kata persis; dasar kepercayaan; pengetahuan Nyai tentang identitas perantara/motif.
- B01: detail adegan penyerahan surat dan penyampaian kabar harus ditanam tanpa menambah fakta upstream.
- Route: belum ada dasar untuk memberi route ID, jarak, atau durasi pada kurir/perantara.

## 4. Keputusan sertifikasi

`PROVENANCE-PATCH-004` dinyatakan `APPLIED`. Penutupan dilakukan pada tingkat rantai peran dan batas metadata, bukan identifikasi pribadi atau verifikasi perjalanan. B01, B04, dan B42 tetap `PROVISIONAL`; tidak ada Scene Card dinaikkan menjadi `CERTIFIED`. Status keseluruhan proyek tetap `PROVISIONAL`.
