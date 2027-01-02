# Misteri Banjarwatulembu: Rahasia yang Dikubur Sungai Serayu

Repositori dokumentasi pengembangan, riset sejarah, kendali kontinuitas, patch kanonis, dan audit integrasi untuk proyek novel sejarah-misteri **Misteri Banjarwatulembu: Rahasia yang Dikubur Sungai Serayu**.

> **Status Proyek:** `PROVISIONAL` — Struktur makro, ledger teknis, riset sejarah, serta serangkaian patch dan ekspansi Scene Card telah disusun. Sebagian dokumen dan adegan masih dalam tahap penyelarasan dan sertifikasi lintas dokumen.

---

## Ringkasan Proyek

| Atribut | Detail |
|---|---|
| **Judul Kerja** | *Misteri Banjarwatulembu* |
| **Subjudul** | *Rahasia yang Dikubur Sungai Serayu* |
| **Genre** | Historical mystery thriller, petualangan, investigasi |
| **Latar Waktu** | 1830–1835 (fokus dramatik utama: 1833) |
| **Latar Wilayah** | Banjarmangu, Banjarwatulembu, kawasan Banjar, Sungai Merawu, Sungai Serayu, dan wilayah Banyumas |
| **Struktur Makro** | 5 bagian, 60 bab |
| **Target Panjang** | 500–700 halaman (~150.000–175.000 kata) |
| **Acuan Prinsip Tertinggi** | [000_panduan_utama.md](panduan/000_panduan_utama.md) |
| **Kendali Integrasi** | [000_project_document_control.md](panduan/000_project_document_control.md) |

### Premis & Pertanyaan Dramatik

Pada 1833, **Raden Jatmika** kembali ke kawasan Banjarmangu setelah menerima kabar kematian ayahnya, seorang juru tulis yang pernah bekerja di lingkungan pemerintahan setempat. Peninggalan ayahnya tidak selaras dengan kabar kematian tersebut dan mengarahkan Jatmika—bersama **Sekar Ayuningrum** dan **Ki Wirasentika**—pada manuskrip fiktif **`Serat Watu Lembu`**, yang memuat catatan tanah, daftar kesaksian yang disamarkan, serta riwayat perubahan salinan.

**Pertanyaan dramatik utama:**  
*Apakah Jatmika akan mengungkap seluruh isi dokumen, meskipun pengungkapan itu dapat membahayakan orang-orang yang dahulu dilindungi melalui penyamaran atau penghapusan nama?*

---

## Struktur Repositori

Repositori terdiri dari dua direktori utama:

- **`panduan/`** — Dokumen induk, riset sejarah, register/ledger kanonis, matriks karakter, matriks kartu adegan, dan dokumen audit utama (17 file).
- **`docs/`** — Patch kanonis, resolusi temuan kritis (P0), uji kelayakan rute/waktu, ekspansi Scene Card, dan laporan *regression/certification audit* (50 file).

### 1. Dokumen Induk & Kendali (`panduan/`)

| File | Peran / Domain Data |
|---|---|
| [000_panduan_utama.md](panduan/000_panduan_utama.md) | *Master writing bible* — prinsip tertinggi, visi, tema, batas sejarah, hierarki kanon, dan standar produksi. |
| [000_riset_sejarah.md](panduan/000_riset_sejarah.md) | Temuan, historiografi, bibliografi, jalur arsip (ANRI/peta), dan agenda verifikasi sejarah. |
| [000_project_document_control.md](panduan/000_project_document_control.md) | *Control plane* proyek — inventaris dokumen, dependensi, aturan ID, perubahan, dan gerbang sertifikasi. |
| [000_cross_document_consistency_audit.md](panduan/000_cross_document_consistency_audit.md) | Audit integrasi lintas dokumen untuk melacak konflik, celah sebab-akibat, dan prioritas tindak lanjut. |

### 2. Register, Ledger & Matriks Teknis (`panduan/`)

| File | Pemilik Data (System of Record) |
|---|---|
| [000_claim_register.md](panduan/000_claim_register.md) | ID klaim sejarah, sumber, tingkat kepastian (A–D), konflik, dan dampak naratif. |
| [000_master_plot.md](panduan/000_master_plot.md) | Struktur sebab-akibat lima bagian, *turning points*, konflik, dan *payoff*. |
| [000_timeline.md](panduan/000_timeline.md) | Kronologi cerita, tanggal, waktu, dan urutan peristiwa Bab 1–60. |
| [000_karakter.md](panduan/000_karakter.md) | Profil personal tokoh, latar, sifat, kemampuan, dan tujuan. |
| [000_karakter_matrix.md](panduan/000_karakter_matrix.md) | Relasi, tujuan, akses, kompetensi, *leverage*, dan perubahan karakter. |
| [000_pov_knowledge_ledger.md](panduan/000_pov_knowledge_ledger.md) | Pengetahuan dan keyakinan tokoh per waktu beserta sumber dan batasannya. |
| [000_mystery_ledger.md](panduan/000_mystery_ledger.md) | Mystery ID, *clue*, teori, *red herring*, dan *payoff*. |
| [000_evidance_register.md](panduan/000_evidance_register.md) | Identitas unit bukti, *provenance*, kondisi, autentikasi, dan proposisi *(ejaan file dipertahankan sesuai kanon)*. |
| [000_custody_ledger.md](panduan/000_custody_ledger.md) | Pemilik, kustodian, akses fisik, perpindahan, dan serah-terima objek. |
| [000_message_ledger.md](panduan/000_message_ledger.md) | Pembuat, pengirim, pembawa, penerima, isi, waktu, dan jalur pesan. |
| [000_route_ledger.md](panduan/000_route_ledger.md) | Titik rute, moda, jarak, durasi, medan, risiko, dan kelayakan perjalanan. |
| [000_audit_jam_per_jam_route_feasibility_bab_1-60.md](panduan/000_audit_jam_per_jam_route_feasibility_bab_1-60.md) | Audit jadwal jam per jam, simultanitas, alibi, dan kelayakan pergerakan Bab 1–60. |
| [000_scene_card_matrix.md](panduan/000_scene_card_matrix.md) | Rancangan adegan (Scene ID, POV, waktu, tujuan, bukti, pengetahuan, konsekuensi, status). |

### 3. Patch & Laporan Regression Audit (`docs/`)

**Patch Kanonis, Provenance, Temporal, Rute & Resolusi P0:**
- [000_fic_patch_001_keputusan_kanonis_bab_47-54.md](docs/000_fic_patch_001_keputusan_kanonis_bab_47-54.md)
- [000_fic_patch_002_jalur_informasi_dan_metadata_waktu.md](docs/000_fic_patch_002_jalur_informasi_dan_metadata_waktu.md)
- [000_provenance_patch_002_cross_audit.md](docs/000_provenance_patch_002_cross_audit.md)
- [000_provenance_patch_003_penutupan_ev05_msg016.md](docs/000_provenance_patch_003_penutupan_ev05_msg016.md)
- [000_provenance_patch_004_surat_dan_kabar_kematian_ayah.md](docs/000_provenance_patch_004_surat_dan_kabar_kematian_ayah.md)
- [000_provenance_patch_surat_dan_kabar_kematian_ayah.md](docs/000_provenance_patch_surat_dan_kabar_kematian_ayah.md)
- [000_temporal_patch_001_finalisasi_metadata_waktu.md](docs/000_temporal_patch_001_finalisasi_metadata_waktu.md)
- [000_route_patch_001_uji_kelayakan_perjalanan.md](docs/000_route_patch_001_uji_kelayakan_perjalanan.md)
- [000_p0_resolution_patch_001.md](docs/000_p0_resolution_patch_001.md)
- [000_p0_resolution_patch_002.md](docs/000_p0_resolution_patch_002.md)
- [000_p0_resolution_patch_003.md](docs/000_p0_resolution_patch_003.md)
- [000_b20_p0_resolution_001.md](docs/000_b20_p0_resolution_001.md)
- [000_b20_lead_resolution_002_content_resolution_001.md](docs/000_b20_lead_resolution_002_content_resolution_001.md)
- [000_b20_lead_source_decision_003.md](docs/000_b20_lead_source_decision_003.md)
- [000_b21_route_resolution_001.md](docs/000_b21_route_resolution_001.md)
- [000_b21_location_resolution_001.md](docs/000_b21_location_resolution_001.md)
- [000_b21_location_seed_decision_002.md](docs/000_b21_location_seed_decision_002.md)
- [000_b21_route_resolution_002.md](docs/000_b21_route_resolution_002.md)
- [000_b22_witness_source_resolution_001.md](docs/000_b22_witness_source_resolution_001.md)
- [000_b22_access_chain_resolution_001.md](docs/000_b22_access_chain_resolution_001.md)
- [000_b22_access_decision_002.md](docs/000_b22_access_decision_002.md)

**Laporan Regression Audit:**
- [000_regression_audit_final_enam_bab_fic_patch_001.md](docs/000_regression_audit_final_enam_bab_fic_patch_001.md)
- [000_regression_audit_fic_patch_002_enam_bab.md](docs/000_regression_audit_fic_patch_002_enam_bab.md)
- [000_regression_audit_msg003_six_chapters.md](docs/000_regression_audit_msg003_six_chapters.md)
- [000_regression_audit_provenance_patch_003.md](docs/000_regression_audit_provenance_patch_003.md)
- [000_regression_audit_provenance_patch_004.md](docs/000_regression_audit_provenance_patch_004.md)
- [000_regression_audit_temporal_patch_001.md](docs/000_regression_audit_temporal_patch_001.md)
- [000_regression_audit_route_patch_001.md](docs/000_regression_audit_route_patch_001.md)
- [000_regression_audit_scene_card_expansion_001.md](docs/000_regression_audit_scene_card_expansion_001.md)
- [000_regression_audit_scene_card_integration_002.md](docs/000_regression_audit_scene_card_integration_002.md)
- [000_regression_audit_p0_resolution_patch_003.md](docs/000_regression_audit_p0_resolution_patch_003.md)
- [000_regression_audit_b20_lead_content_resolution_001.md](docs/000_regression_audit_b20_lead_content_resolution_001.md)
- [000_regression_audit_b20_b21_decision_route.md](docs/000_regression_audit_b20_b21_decision_route.md)
- [000_regression_audit_scene_certification_005_b21_location_001.md](docs/000_regression_audit_scene_certification_005_b21_location_001.md)
- [000_regression_audit_b21_location_seed_route_002.md](docs/000_regression_audit_b21_location_seed_route_002.md)
- [000_regression_audit_scene_card_expansion_004_certification_006.md](docs/000_regression_audit_scene_card_expansion_004_certification_006.md)
- [000_regression_audit_scene_card_expansion_005_certification_007.md](docs/000_regression_audit_scene_card_expansion_005_certification_007.md)
- [000_regression_audit_b22_witness_proposition_resolution_002.md](docs/000_regression_audit_b22_witness_proposition_resolution_002.md)
- [000_regression_audit_b22_scene_integration_003.md](docs/000_regression_audit_b22_scene_integration_003.md)
- [000_regression_audit_b22_access_chain_resolution_001.md](docs/000_regression_audit_b22_access_chain_resolution_001.md)
- [000_regression_audit_b22_access_decision_002.md](docs/000_regression_audit_b22_access_decision_002.md)
- [000_scene_certification_audit_001.md](docs/000_scene_certification_audit_001.md)
- [000_scene_certification_audit_002.md](docs/000_scene_certification_audit_002.md)
- [000_scene_certification_audit_003.md](docs/000_scene_certification_audit_003.md)
- [000_scene_certification_audit_004.md](docs/000_scene_certification_audit_004.md)
- [000_scene_certification_audit_005.md](docs/000_scene_certification_audit_005.md)
- [000_scene_certification_audit_006.md](docs/000_scene_certification_audit_006.md)
- [000_scene_certification_audit_007.md](docs/000_scene_certification_audit_007.md)

**Ekspansi Scene Card Individual:**
- [000_scene_card_expansion_001.md](docs/000_scene_card_expansion_001.md)
- [000_scene_card_expansion_002.md](docs/000_scene_card_expansion_002.md)

---

## Arsitektur Integrasi & Hierarki Kanon

### Urutan Kewenangan

Jika terdapat perbedaan antardokumen, penyelesaian mengikuti hierarki kanon berikut:

1. **Keputusan kanonis eksplisit** yang telah disahkan dan memiliki jejak keputusan.
2. **Register/ledger kanonis** yang relevan (Timeline, Master Plot, Character Matrix, Mystery Ledger, Evidence Register, Custody Ledger, Message Ledger, POV Knowledge Ledger, Route Ledger, Claim Register, dan dokumen audit terkait).
3. **Scene Card yang telah disertifikasi**.
4. **Naskah bab yang telah dikunci** (sepanjang tidak bertentangan dengan tingkat yang lebih tinggi).
5. **[000_panduan_utama.md](panduan/000_panduan_utama.md)** sebagai acuan prinsip tertinggi.
6. **[000_riset_sejarah.md](panduan/000_riset_sejarah.md)** sebagai pedoman dan catatan status riset.
7. Catatan kerja, hipotesis, dan draf yang belum disahkan.

### Peta Dependensi

```mermaid
flowchart TD
    A["000_panduan_utama.md"] --> B["Project Document Control"]
    R["000_riset_sejarah.md"] --> C["000_claim_register.md"]
    C --> T["000_timeline.md"]
    M["000_master_plot.md"] <--> T
    K["000_karakter.md"] --> KM["000_karakter_matrix.md"]
    KM <--> P["000_pov_knowledge_ledger.md"]
    M --> MY["000_mystery_ledger.md"]
    C --> MY
    MY <--> E["000_evidance_register.md"]
    E <--> CU["000_custody_ledger.md"]
    E <--> MSG["000_message_ledger.md"]
    MSG <--> P
    CU <--> P
    T <--> RT["000_route_ledger.md"]
    RT <--> AU["Audit jam per jam"]
    M --> SC["000_scene_card_matrix.md"]
    T --> SC
    KM --> SC
    P --> SC
    MY --> SC
    E --> SC
    CU --> SC
    MSG --> SC
    RT --> SC
    SC --> Q["Audit lintas bab / regression"]
    Q --> B
```

---

## Konvensi Status & Prioritas

### Status Keputusan / Dokumen

| Status | Arti |
|---|---|
| `LOCKED / KANON` | Keputusan telah disahkan; perubahan wajib melalui patch formal. |
| `CERTIFIED` | Telah lolos audit yang ditetapkan dan dapat menjadi dasar tahap berikutnya. |
| `PROVISIONAL` | Keputusan kerja sementara yang masih dapat berubah. |
| `OPEN` | Belum diputuskan atau belum cukup bukti. |
| `HELD` | Ditahan karena dependensi substantif atau sumber belum tersedia. |
| `REJECTED / DEACTIVATED` | Tidak berlaku lagi; riwayat tetap dipertahankan. |

### Prioritas Temuan Audit

| Prioritas | Definisi |
|---|---|
| **P0 — Kritis** | Mengganggu logika inti misteri, validitas bukti, alibi, pengetahuan, atau kemungkinan peristiwa. |
| **P1 — Tinggi** | Berpotensi menimbulkan konflik kontinuitas, klaim sejarah keliru, atau ambiguitas rujukan. |
| **P2 — Menengah** | Masalah metadata, format, atau dokumentasi yang tidak langsung merusak logika cerita. |
| **OBS — Observasi** | Catatan untuk verifikasi lanjutan; belum terbukti sebagai konflik. |

---

## Prinsip Kerja & Pengendalian Perubahan

1. **Satu sumber kebenaran (*single source of truth*):** Setiap domain data dimiliki oleh satu dokumen resmi; dokumen lain hanya merujuk ID dan statusnya.
2. **Anti-retroaktif:** Fakta, waktu, lokasi, *custody*, dan pengetahuan tokoh pada bab terdahulu tidak diubah diam-diam demi mempermudah bab berikutnya.
3. **Pemisahan fakta dan fiksi:** Setiap klaim sejarah diberi label kepastian (`A`–`D`) dan dibedakan jelas antara *fakta terverifikasi*, *konteks/interpretasi*, *fiksi novel*, dan *belum diketahui*.
4. **Alur patch formal:** Perubahan lintas-domain, kanonis, historis, atau struktural wajib melalui dokumen patch di `docs/`, propagasi ke seluruh dokumen pemilik yang terdampak, dan *regression audit* sebelum status dinaikkan.

---

## Change Log

Menampilkan **5 change log terakhir**. Untuk riwayat perubahan lengkap dari awal repositori, lihat [change_log.md](change_log.md).

### 2027-01-02 — `e83b314` — B22-ACCESS-DECISION-002
**Perubahan:** `+171 / -12` baris pada 6 file.
- **Ditambahkan (`docs/`):**
  - `docs/000_b22_access_decision_002.md` (`+67` baris) — Keputusan akses lanjutan untuk Bab 22 (B22).
  - `docs/000_regression_audit_b22_access_decision_002.md` (`+42` baris) — Laporan *regression audit* untuk keputusan akses Bab 22 (B22).
- **Diperbarui (`panduan/`):**
  - `panduan/000_scene_card_matrix.md` (`+42 / -12` baris)
  - `panduan/000_project_document_control.md` (`+12` baris)
  - `panduan/000_pov_knowledge_ledger.md` (`+10` baris)
  - `panduan/000_timeline.md` (`+10` baris)

### 2027-01-02 — `5163949` — Pisahkan change_log.md & batasi Change Log README.md (5 terbaru)
- Memisahkan riwayat perubahan lengkap ke `change_log.md` dan membatasi tampilan Change Log di `README.md` menjadi 5 entri terakhir.

### 2027-01-02 — `d540126` — Update README.md (B22-ACCESS-CHAIN-RESOLUTION-001)
- Memperbarui dokumentasi repositori dan Change Log hingga `B22-ACCESS-CHAIN-RESOLUTION-001`.

### 2027-01-02 — `b49ca60` — B22-ACCESS-CHAIN-RESOLUTION-001
**Perubahan:** `+165` baris pada 7 file.
- **Ditambahkan (`docs/`):**
  - `docs/000_b22_access_chain_resolution_001.md` (`+93` baris) — Resolusi rantai akses untuk Bab 22 (B22).
  - `docs/000_regression_audit_b22_access_chain_resolution_001.md` (`+27` baris) — Laporan *regression audit* untuk rantai akses Bab 22 (B22).
- **Diperbarui (`panduan/`):**
  - `panduan/000_karakter_matrix.md` (`+9` baris)
  - `panduan/000_pov_knowledge_ledger.md` (`+9` baris)
  - `panduan/000_project_document_control.md` (`+9` baris)
  - `panduan/000_scene_card_matrix.md` (`+9` baris)
  - `panduan/000_timeline.md` (`+9` baris)

### 2027-01-02 — `bb6031c` — Update README.md (B22-SCENE-INTEGRATION-003)
- Memperbarui dokumentasi repositori dan Change Log hingga `B22-SCENE-INTEGRATION-003`.

> Lihat selengkapnya di [change_log.md](change_log.md).

---

## Catatan Pemeliharaan

- **Nama file kanonis `000_evidance_register.md`:** Ejaan `evidance` dipertahankan sesuai keputusan di [000_project_document_control.md](panduan/000_project_document_control.md). Jangan mengganti nama file atau membuat duplikat tanpa keputusan rename formal dan pembaruan seluruh rujukan.
- **Pembersihan duplikat `docs/`:** File duplikat `000_regression_audit_provenance_patch_004 (1).md` telah dihapus dari *working tree*; acuan yang tersisa adalah [000_regression_audit_provenance_patch_004.md](docs/000_regression_audit_provenance_patch_004.md).
