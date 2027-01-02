# EV15-REFERENCE-RECONCILIATION-001
## Rekonsiliasi rujukan EV-15 pada CL-23

**Tanggal:** 2 Januari 2027  
**Status:** `COMPLETED — EV-15 UNREGISTERED / DO NOT USE; CL-23 RETAINED; COMPARATOR OPEN`  
**Klasifikasi:** keputusan kontinuitas dan tata kelola bukti untuk materi fiksi (`FIC-R`); bukan klaim sejarah.

## 1. Tujuan

Menentukan apakah rujukan `EV-15` pada CL-23 (Bab 27, variasi penulisan nama dalam aksara Jawa) menunjuk pada unit bukti yang terdaftar, merupakan rujukan legacy yang salah, atau dapat dipetakan secara sah ke unit lain. Rekonsiliasi dilakukan sebelum keputusan isi kunci S-03 dan pasangan alias–identitas.

## 2. Sumber yang diperiksa

- `000_evidance_register.md` — daftar EV aktif, kelompok S-01/S-02/S-03, dan patch P0 yang sudah tercatat.
- `000_mystery_ledger.md` — CL-05, CL-15, CL-21, CL-22, CL-23, CL-26, CL-28, CL-44.
- `000_scene_card_matrix.md` — B27 dan konteks B17/B30/B32/B50/B51.
- `000_custody_ledger.md` — CU-006 (S-02) dan CU-007 (S-03), status custody dan akses.
- `000_message_evidence_id_consolidation.md` — aturan alokasi EV dan unresolved legacy reference.
- `000_project_document_control.md` — keputusan terdahulu tentang EV-06/09/10/11 dan EV-12.
- `000_b51_seed_trace_audit_001.md` — temuan awal bahwa EV-15 tidak ditemukan.

## 3. Temuan audit

### 3.1 Hasil pencarian EV-15

- `EV-15` tidak memiliki entri dalam Evidence Register: tidak ada identitas unit, klasifikasi, relasi clue, proposisi, autentikasi, status, atau provenance.
- Rujukan aktif yang ditemukan adalah satu pemakaian pada baris CL-23 di Mystery Ledger.
- Tidak ditemukan definisi EV-15 di Scene Card Matrix, Custody Ledger, Message–Evidence ID Consolidation, atau Project Document Control.
- Karena tidak ada definisi unit maupun jejak keputusan alokasi, EV-15 tidak dapat diperlakukan sebagai ID sah yang sekadar belum disalin ke register.

### 3.2 Konteks nomor berdekatan

- Evidence Register memiliki entri EV-01 sampai EV-06, EV-09, EV-10, dan EV-11.
- EV-12 sudah ditandai `NOT REGISTERED / DO NOT USE` untuk CL-18.
- EV-13 dan EV-14 yang dirujuk clue lain juga tidak ditemukan sebagai entri aktif dalam Evidence Register yang diperiksa. Keduanya tetap unresolved dan berada di luar keputusan substantif patch ini.
- Dengan demikian, EV-15 tidak boleh diperbaiki dengan menggantinya menjadi EV-13 atau EV-14; kedua nomor itu juga tidak memiliki entri yang dapat mengesahkan penggantian.

### 3.3 Unit yang benar-benar relevan untuk CL-23

- `S-02/CU-006`: Bagian II — Daftar Kesaksian; memuat fungsi nama samaran, variasi ejaan, dan koreksi, tetapi bentuk grafis/alias spesifik belum ditanam secara auditable.
- `S-03/CU-007`: Bagian III — Catatan Perubahan; dirancang memuat riwayat salin/perubahan dan kunci nama samaran, tetapi bunyi kunci dan contoh penerapan belum diputuskan.
- Evidence Register dan Custody Ledger mempertahankan EV ID fisik untuk S-02 dan S-03 sebagai `PENDING`/belum dialokasikan. CU-006 dan CU-007 adalah ID custody, bukan pengganti EV ID.
- `EV-09` adalah petikan/salinan kerja S-02 yang berisi enam entri alias dan satu koreksi margin, tetapi hilang setelah B19. Ia bukan keseluruhan S-02 dan tidak menyediakan alias literal yang dapat dipakai ulang pada B27 dari dokumen yang tersedia.
- `CL-15` adalah clue penanaman daftar alias, bukan bukti fisik mandiri. `CL-05` berkaitan dengan tanda keris dan cerita keluarga; untuk CL-23 ia hanya konteks tematik, bukan pembanding independen atas identitas saksi.

## 4. Keputusan kanonis

### 4.1 Disposisi EV-15

`EV-15 = UNREGISTERED LEGACY REFERENCE / DO NOT USE`.

- Rujukan historis pada CL-23 tetap dicatat untuk audit trail, tetapi tidak boleh digunakan sebagai citation, bukti, atau dasar inferensi.
- EV-15 tidak dialokasikan ulang ke S-02, S-03, EV-09, atau unit lain.
- EV-15 tidak dinyatakan sebagai typo dari EV-13/EV-14; bukti untuk pemetaan itu tidak ada.
- Tidak dibuat entri EV-15 baru hanya untuk mengisi lubang nomor.

### 4.2 Crosswalk CL-23 setelah rekonsiliasi

Crosswalk operasional CL-23:

| Referensi | Fungsi | Batas |
|---|---|---|
| S-02 / CU-006 / EV-ID PENDING | Sumber utama daftar nama/varian yang harus diperiksa | Isi alias dan grafem belum tersedia; akses harus ditetapkan |
| S-03 / CU-007 / EV-ID PENDING | Sumber kunci/riwayat perubahan untuk menguji pembacaan alias | Kunci belum ditulis; tidak self-authenticating |
| CL-15 / EV-09 | Jejak clue bahwa daftar enam alias pernah ditampilkan | EV-09 hilang pasca-B19; bukan pengganti teks alias atau S-02 |
| CL-05 | Konteks tematik tanda Watu Lembu | Bukan bukti identitas atau varian nama |
| EV-15 | Rujukan legacy yang tidak terdaftar | `NOT REGISTERED / DO NOT USE` |

### 4.3 Dampak terhadap B27 dan B51

- B27 tetap boleh menampilkan Jatmika menginventarisasi dan membandingkan bentuk yang benar-benar terlihat dalam unit yang aksesnya sah.
- B27 tidak boleh menciptakan grafem, bentuk alias, urutan salin, atau pasangan nama seolah-olah telah tercatat sebelumnya.
- Tanpa bentuk grafis dan pembanding yang eksplisit, hasil B27 hanya boleh berupa hipotesis kesalahan salin/ketidakcocokan, bukan identifikasi.
- CL-23 tetap `PLANTED / COMPARATOR OPEN`; CL-44 tetap `SPECIFIC IDENTITY OPEN`.
- B51 tidak boleh memakai EV-15 sebagai salah satu jalur triangulasi. Kunci S-03 tetap harus diuji dengan S-02 dan jalur independen yang memenuhi syarat; CL-28 belum independen.

## 5. Propagasi yang diterapkan

1. **Mystery Ledger:** baris CL-23 diperbarui untuk mengganti EV-15 sebagai dependensi operasional dengan S-02/CU-006 dan S-03/CU-007 berstatus EV-ID PENDING. EV-15 dipertahankan sebagai catatan legacy `NOT REGISTERED / DO NOT USE`; CL-05 diberi batas konteks tematik.
2. **Evidence Register:** ditambahkan catatan rekonsiliasi EV-15 tanpa membuat entri bukti baru. Aturan bahwa S-02/S-03 belum memiliki EV ID final tetap berlaku.
3. **Project Document Control:** ditambahkan rekam patch dan dampak lintas dokumen. EV-13/EV-14 ditandai sebagai unresolved terpisah, bukan diselesaikan secara implisit.
4. **Scene Card Matrix:** tidak diubah karena B27 sudah mengarahkan inventarisasi bentuk yang benar-benar tampak dan menahan identifikasi; batas bukti ini dijelaskan dalam dokumen kontrol dan keputusan CL-23.
5. **Custody Ledger, POV Knowledge Ledger, Message Ledger, Timeline, dan Route Ledger:** tidak diubah karena rekonsiliasi ini tidak menetapkan objek baru, custody event, akses tokoh, pesan, atau waktu.

## 6. Regression audit

| Pemeriksaan | Hasil | Catatan |
|---|---|---|
| Tidak membuat EV/EVV baru | PASS | EV-15 tidak diaktifkan |
| Tidak membuat MSG/CU baru | PASS | Tidak ada objek/peristiwa baru |
| Tidak mengubah S-02/S-03 menjadi bukti terautentikasi | PASS | Keduanya tetap pending pada EV ID fisik dan provenance |
| EV-09 tidak dipulihkan secara fiktif | PASS | Tetap MISSING setelah B19 |
| CL-05 tidak dihitung sebagai corroboration identitas | PASS | Hanya konteks tematik |
| CL-15 tidak dianggap menyajikan enam alias literal | PASS | Alias literal tetap tidak tersedia untuk audit |
| B27 tidak memperoleh grafem atau pasangan nama baru | PASS | Hanya membandingkan materi yang benar-benar terlihat |
| EV-13/EV-14 tidak diselesaikan tanpa dasar | PASS | Ditahan sebagai unresolved terpisah |
| CL-28 independence tidak berubah | PASS | Tetap belum terbukti independen |
| CL-44 / identitas spesifik B51 | BLOCKED | Tidak ada konvergensi bukti yang dapat diaudit |

## 7. Hal yang masih terbuka

- Bentuk literal enam alias pada S-02/EV-09 dan mana yang masih dapat diketahui tokoh setelah EV-09 hilang.
- Grafem/varian nama yang benar-benar muncul di B27, serta sumber dan urutan penyalinannya.
- Isi kunci S-03, aturan pemetaan, contoh penerapan, pembuat, akses, dan provenance.
- Status referensi EV-13 dan EV-14.
- Provenance dan independensi CL-28.

## 8. Kesimpulan operasional

`EV15-REFERENCE-RECONCILIATION-001 = COMPLETED`  
`EV-15 = UNREGISTERED LEGACY REFERENCE / DO NOT USE`  
`CL-23 = PLANTED / COMPARATOR OPEN`  
`S-02/CU-006 = EV-ID PENDING`  
`S-03/CU-007 = EV-ID PENDING; KEY CONTENT OPEN`  
`EV-13 / EV-14 = SEPARATE UNRESOLVED REFERENCES`  
`CL-28 = NOT ESTABLISHED AS INDEPENDENT`  
`CL-44 / B51 SPECIFIC IDENTITY REVEAL = BLOCKED`  
`NO NEW EV / EVV / MSG / CU / NAME / ALIAS = PASS`
