# Regression Audit — PROVENANCE-PATCH-003

**Tanggal audit:** 1 Januari 2027  
**Cakupan:** EV-05/CU-011, MSG-016, CL-41, B47–B48, B52–B53, dan sinkronisasi Evidence/Custody/Message/POV/Mystery/Timeline/Scene Card/Project Control.  
**Status keseluruhan:** `PASS WITH OPEN LIMITATIONS — NOT CERTIFIED`.

## 1. Hasil uji

| Uji | Hasil | Catatan |
|---|---|---|
| Identitas EV-05 | PASS | Tetap satu ikat serat pada bundel; tidak ada EV turunan/duplikat. |
| Provenance EV-05 | PASS WITH LIMITATION | Titik penemuan B47 dikunci; pembuat, waktu pembuatan, custodian, jalur masuk, dan akses sebelumnya tetap `UNKNOWN / SOURCE GAP — BOUNDED`. |
| Custody EV-05 | PASS WITH LIMITATION | CU-011 tetap satu ID. Jatmika hanya observasi kecuali naskah menunjukkan handling fisik. |
| Inferensi CL-41/B48 | PASS | EV-05 mendukung kemiripan pola; tidak membuktikan Ayah sebagai pembuat atau bahwa Ayah hidup. B48 tetap `T`. |
| Provenance MSG-016 | PASS | Sumber pertama Ayah → penerima awal Ki → relay Ki → penerima Jatmika. Dua peristiwa lisan; isi minimum konsisten. |
| Custody MSG-016 | PASS | Tidak ada benda pembawa; `NOT-APPLICABLE`; tidak ada EV/CU/CE baru. |
| POV | PASS | Ki mengetahui Ayah hidup sejak 12 Mei melalui pertemuan langsung; Jatmika pada B52 hanya mengetahui lokasi dan bahwa seseorang akan menunggu. Peta penerima tidak memberi Sekar/Bagus pengetahuan tanpa jalur. |
| Timeline | PASS | 12 Mei → 16 Mei → 19 Mei → 20 Mei → 21 Mei urut dan seluruh slot FIC-R. Waktu pembuatan EV-05 tetap UNKNOWN. |
| Mystery | PASS | CL-41 tetap inferensi kuat; B53 tetap konfirmasi langsung pertama bagi Jatmika; B54 tetap kesaksian. |
| Scene Card | PASS WITH LIMITATION | B47/B48/B52/B53 disinkronkan; semua tetap `PROVISIONAL`. |
| Historical boundary | PASS | Tidak ada tanggal, praktik, objek, atau rute fiktif yang dipresentasikan sebagai fakta sejarah. |

## 2. Regression checks terhadap kanon lama

1. `MSG-001` tetap rumor lisan Ayah → perantara → Nyai Sembadra → Jatmika; tidak disamakan dengan MSG-016.
2. `MSG-002` tetap satu surat fisik Ayah → kurir titipan → Jatmika; tidak diubah oleh patch ini.
3. `MSG-003` tetap surat tujuh baris yang tidak sampai; tidak dipakai sebagai sumber MSG-016 atau bukti EV-05.
4. `MSG-014` tetap penjelasan lisan Ayah pada B54; bukan corroboration independen otomatis.
5. `EV-01`, `EV-02`, `CU-001`, dan `CU-002` tidak berubah identitas atau status.
6. `RT-007` dan `PT-008` tetap rekonstruksi fiktif; patch ini tidak memverifikasi rute atau lokasi historis.

## 3. Blocker yang tetap terbuka

- EV-05: pembuat, waktu pembuatan, kustodian pra-penemuan, jalur masuk, akses terdahulu, serta apakah Jatmika mengangkat/membawa objek dalam naskah final.
- MSG-016: kata-kata persis, selain isi minimum, tidak ditetapkan; tidak ada corroboration independen sebelum B53.
- MSG-002: identitas kurir, waktu penulisan/pemberangkatan, titik serah, dan rute tetap OPEN.
- MSG-001: identitas perantara rumor dan metadata upstream tetap OPEN.
- B53/54: detail ancaman dan pihak pembantu Ayah belum diuji silang.
- RT-007: tetap rekonstruksi fiktif, bukan rute sejarah terverifikasi.

## 4. Keputusan sertifikasi

`PROVENANCE-PATCH-003` dinyatakan `APPLIED`. Namun, B47, B48, B52, B53, dan B54 tetap `PROVISIONAL`; tidak ada Scene Card dinaikkan menjadi `CERTIFIED`. Status keseluruhan project document control tetap `PROVISIONAL`.
