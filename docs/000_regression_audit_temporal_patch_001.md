# REGRESSION AUDIT — TEMPORAL-PATCH-001

**Tanggal:** 1 Januari 2027  
**Status:** `PASS WITH OPEN LIMITATIONS — NOT CERTIFIED`  
**Cakupan:** jangkar waktu, urutan peristiwa, waktu pesan, akses tokoh, rute B53, dan propagasi lintas dokumen.

## 1. Pemeriksaan regression

| ID | Pemeriksaan | Hasil | Catatan |
|---|---|---|---|
| T001 | B01 surat mendahului kabar lisan | PASS | 2 Mei 1833 08.30 → 10.15; selisih 1 jam 45 menit. Hanya waktu penerimaan Jatmika. |
| T002 | Waktu penerimaan tidak dipakai untuk menghitung upstream dispatch | PASS | MSG-001/002 upstream tetap bounded unknown. |
| T003 | B04 dan B42 memakai satu surat fisik | PASS | B04 3 Mei 16.00–17.00; B42 14 Mei 19.00–19.45; bukan objek baru. |
| T004 | MSG-016 memisahkan sumber dan relay | PASS | Ayah→Ki 12 Mei 16.00–17.00; Ki→Jatmika 20 Mei 16.00–17.00. |
| T005 | Pengetahuan Ki tidak bocor ke Jatmika sebelum relay | PASS | Jatmika baru menerima petunjuk PT-008 pada B52. |
| T006 | B47 mendahului B48 pada hari yang sama | PASS | 09.00–10.30 → 16.00–17.00, 16 Mei. |
| T007 | B48 tetap inferensi, bukan konfirmasi | PASS | Status `T`; lokasi Ayah belum diketahui. |
| T008 | B52 tidak mengidentifikasi orang yang menunggu | PASS | Jatmika hanya tahu lokasi PT-008 dan ada seseorang menunggu. |
| T009 | B53 route/time dan B54 berurutan | PASS | RT-007 berangkat 07.00, tiba 09.30–10.00; pertemuan 10.00–11.00; B54 11.15–13.00. |
| T010 | B53 tetap konfirmasi langsung pertama Jatmika | PASS | Identifikasi timbal balik; bukan MSG-016 atau EV-05. |
| T011 | B54 tidak diperlakukan sebagai bukti independen otomatis | PASS | MSG-014 tetap kesaksian Ayah. |
| T012 | EV-05 maker/custody pra-penemuan tidak terisi | PASS | Semua tetap UNKNOWN/BOUNDED. |
| T013 | Rumor tidak dinaikkan menjadi fakta kematian | PASS | Nyai relay, bukan saksi. |
| T014 | Label sejarah vs fiksi | PASS | Seluruh jangkar waktu berlabel FIC-R; RT-007/PT-008 fiktif. |
| T015 | Propagasi ke seluruh dokumen pemilik | PASS | 11 dokumen operasional diberi addendum temporal. |

## 2. Temuan yang tetap terbuka

1. Kalender lengkap Bab 1–60 belum dapat difinalisasi; hanya jangkar yang telah diputuskan dikonsolidasikan.
2. Waktu pembuatan, penitipan, pemberangkatan, upstream handoff, moda, rute, dan durasi kurir MSG-002 belum diketahui.
3. Waktu/lokasi upstream dan identitas perantara MSG-001 belum diketahui.
4. Akses rinci terhadap bagian surat pada B01/B04/B42 belum sepenuhnya dirinci.
5. Waktu pemeriksaan rumah Ayah sebelum B03 belum ditetapkan.
6. Maker, waktu pembuatan, custody pra-penemuan, dan akses terdahulu EV-05 tetap unknown.
7. Pengetahuan Ki sebelum 12 Mei belum lengkap.
8. Bab 5–41, 43–46, dan 55–60 belum memiliki kalender lengkap; B41 kematian kedua dan B44 pengejaran tetap gap P0.
9. Rute kurir/perantara tidak dapat diuji kelayakannya tanpa titik asal, titik tujuan upstream, moda, dan waktu berangkat.
10. Audit jam-per-jam global dan sertifikasi Scene Card belum dapat dilakukan.

## 3. Regression guardrails

- Dilarang menambahkan tanggal/jam upstream MSG-001/002.
- Dilarang menyimpulkan waktu kematian dari waktu rumor diterima.
- Dilarang membuat Jatmika mengetahui hasil pertemuan Ayah–Ki sebelum B52.
- Dilarang mengubah B48 menjadi konfirmasi atau B52 menjadi identifikasi Ayah.
- Dilarang mengatribusikan EV-05 kepada Ayah.
- Dilarang menyebut RT-007 sebagai rute sejarah terverifikasi.
- Dilarang menaikkan status Scene Card menjadi CERTIFIED hanya karena jangkar waktu sudah sinkron.

## 4. Kesimpulan

Tidak ditemukan kontradiksi internal pada jangkar temporal yang diuji. Patch berhasil menyatukan waktu peristiwa, waktu pesan, waktu akses, dan waktu pengetahuan tokoh tanpa mengisi metadata yang belum diketahui.

**Keputusan:** `TEMPORAL-PATCH-001 = APPLIED`; regression `PASS WITH OPEN LIMITATIONS`; keseluruhan kalender dan adegan tetap `NOT CERTIFIED`.

**Akhir dokumen — REGRESSION AUDIT TEMPORAL-PATCH-001**
