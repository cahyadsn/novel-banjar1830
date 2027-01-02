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
- **`docs/`** — Patch kanonis, resolusi temuan kritis (P0), uji kelayakan rute/waktu, ekspansi Scene Card, dan laporan *regression/certification audit* (48 file).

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

Riwayat perubahan di bawah ini disusun berdasarkan catatan commit Git repositori (urut dari terbaru ke terawal).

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

### 2027-01-02 — `70a918f` — B22-SCENE-INTEGRATION-003
**Perubahan:** `+100 / -25` baris pada 4 file.
- **Ditambahkan (`docs/`):**
  - `docs/000_regression_audit_b22_scene_integration_003.md` (`+52` baris) — Laporan *regression audit* integrasi adegan Bab 22 (B22).
- **Diperbarui (`panduan/`):**
  - `panduan/000_scene_card_matrix.md` (`+53 / -25` baris)
  - `panduan/000_project_document_control.md` (`+11` baris)
  - `panduan/000_master_plot.md` (`+9` baris)

### 2027-01-02 — `5bc3a88` — Update README.md (B22-WITNESS-SOURCE & PROPOSITION RESOLUTION)
- Memperbarui dokumentasi repositori dan Change Log hingga `B22-WITNESS-PROPOSITION-RESOLUTION-002`.

### 2027-01-02 — `787131f` — B22-WITNESS-PROPOSITION-RESOLUTION-002
**Perubahan:** `+106` baris pada 9 file.
- **Ditambahkan (`docs/`):**
  - `docs/000_regression_audit_b22_witness_proposition_resolution_002.md` (`+35` baris) — Laporan *regression audit* untuk proposisi saksi Bab 22 (B22).
- **Diperbarui (`panduan/`):**
  - `panduan/000_master_plot.md` (`+12` baris)
  - `panduan/000_mystery_ledger.md` (`+12` baris)
  - `panduan/000_pov_knowledge_ledger.md` (`+12` baris)
  - `panduan/000_project_document_control.md` (`+12` baris)
  - `panduan/000_scene_card_matrix.md` (`+11` baris)
  - `panduan/000_karakter_matrix.md` (`+4` baris)
  - `panduan/000_message_ledger.md` (`+4` baris)
  - `panduan/000_timeline.md` (`+4` baris)

### 2027-01-02 — `c16c036` — B22-WITNESS-SOURCE-RESOLUTION-001
**Perubahan:** `+117` baris pada 1 file.
- **Ditambahkan (`docs/`):**
  - `docs/000_b22_witness_source_resolution_001.md` (`+117` baris) — Resolusi sumber kesaksian untuk Bab 22 (B22).

### 2027-01-02 — `f81d7ce` — Update README.md (SCENE-CARD-EXPANSION-005 — B22)
- Memperbarui dokumentasi repositori dan Change Log hingga `SCENE-CARD-EXPANSION-005 — B22`.

### 2027-01-02 — `cbc1e66` — SCENE-CARD-EXPANSION-005 — B22
**Perubahan:** `+313 / -2` baris pada 10 file.
- **Ditambahkan (`docs/`):**
  - `docs/000_scene_certification_audit_007.md` (`+76` baris) — Laporan audit sertifikasi adegan tahap 007 (B22).
  - `docs/000_regression_audit_scene_card_expansion_005_certification_007.md` (`+17` baris) — Laporan *regression audit* untuk ekspansi Scene Card 005 dan sertifikasi 007.
- **Diperbarui (`panduan/`):**
  - `panduan/000_scene_card_matrix.md` (`+118` baris)
  - `panduan/000_karakter_matrix.md` (`+28` baris)
  - `panduan/000_message_ledger.md` (`+22` baris)
  - `panduan/000_project_document_control.md` (`+14` baris)
  - `panduan/000_pov_knowledge_ledger.md` (`+12` baris)
  - `panduan/000_mystery_ledger.md` (`+10` baris)
  - `panduan/000_master_plot.md` (`+9` baris)
  - `panduan/000_timeline.md` (`+9` baris)

### 2027-01-02 — `6a96cd1` — Update README.md (SCENE-CARD-EXPANSION-004 & SCENE-CERTIFICATION-AUDIT-006)
- Memperbarui dokumentasi repositori dan Change Log hingga `SCENE-CARD-EXPANSION-004 & SCENE-CERTIFICATION-AUDIT-006`.

### 2027-01-02 — `4b7f6f4` — SCENE-CARD-EXPANSION-004 & SCENE-CERTIFICATION-AUDIT-006
**Perubahan:** `+325 / -15` baris pada 9 file.
- **Ditambahkan (`docs/`):**
  - `docs/000_scene_certification_audit_006.md` (`+51` baris) — Laporan audit sertifikasi adegan tahap 006.
  - `docs/000_regression_audit_scene_card_expansion_004_certification_006.md` (`+17` baris) — Laporan *regression audit* untuk ekspansi Scene Card 004 dan sertifikasi 006.
- **Diperbarui (`panduan/`):**
  - `panduan/000_scene_card_matrix.md` (`+164` baris)
  - `panduan/000_project_document_control.md` (`+27` baris)
  - `panduan/000_master_plot.md` (`+25` baris)
  - `panduan/000_timeline.md` (`+17` baris)
  - `panduan/000_karakter_matrix.md` (`+11` baris)
  - `panduan/000_route_ledger.md` (`+9` baris)
- **Diperbarui (root):**
  - `README.md` (`+19` baris) — menyertakan pembaruan `d12211e`.

### 2027-01-02 — `d12211e` — B21-LOCATION-SEED-DECISION-002 & B21-ROUTE-RESOLUTION-002
**Perubahan:** `+365 / -5` baris pada 6 file.
- **Ditambahkan (`docs/`):**
  - `docs/000_b21_location_seed_decision_002.md` (`+50` baris) — Keputusan penanaman (*seed*) lokasi untuk Bab 21 (B21).
  - `docs/000_b21_route_resolution_002.md` (`+47` baris) — Resolusi lanjutan kelayakan rute untuk Bab 21 (B21).
  - `docs/000_regression_audit_b21_location_seed_route_002.md` (`+29` baris) — Laporan *regression audit* untuk *location seed* dan rute B21 tahap 002.
- **Diperbarui (`panduan/`):**
  - `panduan/000_scene_card_matrix.md` (`+119` baris)
  - `panduan/000_route_ledger.md` (`+105` baris)
  - `panduan/000_karakter_matrix.md` (`+20` baris)

### 2027-01-02 — `bcd5c4b` — Update README.md (SCENE-CERTIFICATION-AUDIT-005 & B21-LOCATION-RESOLUTION-001)
- Memperbarui dokumentasi repositori dan Change Log hingga `SCENE-CERTIFICATION-AUDIT-005 & B21-LOCATION-RESOLUTION-001`.

### 2027-01-02 — `5836a54` — SCENE-CERTIFICATION-AUDIT-005 & B21-LOCATION-RESOLUTION-001
**Perubahan:** `+191 / -42` baris pada 6 file.
- **Ditambahkan (`docs/`):**
  - `docs/000_b21_location_resolution_001.md` (`+52` baris) — Resolusi lokasi untuk Bab 21 (B21).
  - `docs/000_scene_certification_audit_005.md` (`+43` baris) — Laporan audit sertifikasi adegan tahap 005.
  - `docs/000_regression_audit_scene_certification_005_b21_location_001.md` (`+19` baris) — Laporan *regression audit* untuk `SCENE-CERTIFICATION-AUDIT-005` dan `B21-LOCATION-RESOLUTION-001`.
- **Diperbarui (`panduan/`):**
  - `panduan/000_scene_card_matrix.md` (`+88 / -42` baris)
  - `panduan/000_project_document_control.md` (`+21` baris)
  - `panduan/000_route_ledger.md` (`+10` baris)

### 2027-01-02 — `716d02d` — Update README.md (B20-LEAD-SOURCE-DECISION-003 & B21-ROUTE-RESOLUTION-001)
- Memperbarui dokumentasi repositori dan Change Log hingga `B20-LEAD-SOURCE-DECISION-003 & B21-ROUTE-RESOLUTION-001`.

### 2027-01-02 — `71ea905` — B20-LEAD-SOURCE-DECISION-003 & B21-ROUTE-RESOLUTION-001
**Perubahan:** `+218 / -2` baris pada 10 file.
- **Ditambahkan (`docs/`):**
  - `docs/000_b20_lead_source_decision_003.md` (`+40` baris) — Keputusan sumber petunjuk/lead untuk Bab 20 (B20).
  - `docs/000_b21_route_resolution_001.md` (`+39` baris) — Resolusi kelayakan rute untuk Bab 21 (B21).
  - `docs/000_regression_audit_b20_b21_decision_route.md` (`+22` baris) — Laporan *regression audit* keputusan sumber dan rute B20–B21.
- **Diperbarui (`panduan/`):**
  - `panduan/000_route_ledger.md` (`+43` baris)
  - `panduan/000_scene_card_matrix.md` (`+27` baris)
  - `panduan/000_project_document_control.md` (`+13` baris)
  - `panduan/000_mystery_ledger.md` (`+11` baris)
  - `panduan/000_master_plot.md` (`+9` baris)
  - `panduan/000_pov_knowledge_ledger.md` (`+8` baris)
  - `panduan/000_timeline.md` (`+8` baris)

### 2027-01-02 — `4f33481` — Update README.md (B20-LEAD-RESOLUTION-002)
- Memperbarui dokumentasi repositori dan Change Log hingga `B20-LEAD-RESOLUTION-002`.

### 2027-01-02 — `6d87088` — B20-LEAD-RESOLUTION-002
**Perubahan:** `+232 / -1` baris pada 9 file.
- **Ditambahkan (`docs/`):**
  - `docs/000_b20_lead_resolution_002_content_resolution_001.md` (`+105` baris) — Resolusi isi petunjuk/lead untuk Bab 20 (B20).
  - `docs/000_regression_audit_b20_lead_content_resolution_001.md` (`+38` baris) — Laporan *regression audit* untuk `B20-LEAD-RESOLUTION-002`.
- **Diperbarui (`panduan/`):**
  - `panduan/000_evidance_register.md` (`+20` baris)
  - `panduan/000_scene_card_matrix.md` (`+20` baris)
  - `panduan/000_project_document_control.md` (`+14` baris)
  - `panduan/000_mystery_ledger.md` (`+11` baris)
  - `panduan/000_pov_knowledge_ledger.md` (`+9` baris)
  - `panduan/000_route_ledger.md` (`+9` baris)
  - `panduan/000_master_plot.md` (`+7` baris)

### 2027-01-02 — `918afa5` — Update README.md
- Memperbarui dokumentasi repositori dan Change Log hingga `B20-P0-RESOLUTION-001`.

### 2027-01-02 — `8cc0882` — B20-P0-RESOLUTION-001
**Perubahan:** `+384 / -8` baris pada 9 file.
- **Ditambahkan (`docs/`):**
  - `docs/000_b20_p0_resolution_001.md` (`+92` baris) — Resolusi temuan kritis P0 untuk Bab 20 (B20).
  - `docs/000_scene_certification_audit_004.md` (`+120` baris) — Laporan audit sertifikasi adegan tahap 004.
- **Diperbarui (`panduan/`):**
  - `panduan/000_scene_card_matrix.md` (`+86` baris)
  - `panduan/000_custody_ledger.md` (`+31` baris)
  - `panduan/000_evidance_register.md` (`+15` baris)
  - `panduan/000_project_document_control.md` (`+15` baris)
  - `panduan/000_route_ledger.md` (`+12` baris)
  - `panduan/000_mystery_ledger.md` (`+11` baris)
  - `panduan/000_pov_knowledge_ledger.md` (`+10` baris)

### 2027-01-01 — `5945bc9` — Update README.md
- Memperbarui dokumentasi repositori dan Change Log (di-*rebase* di atas `8ef9190`).

### 2027-01-01 — `54c6ab3` — SCENE-CERTIFICATION-AUDIT-003
**Perubahan:** `+248 / -1` baris pada 6 file (termasuk pemindahan 3 file dari `panduan/` ke `docs/`).
- **Ditambahkan (`docs/`):**
  - `docs/000_scene_certification_audit_003.md` (`+111` baris) — Sertifikasi drafting B11 (`CERTIFIED FOR DRAFTING`) dan B19 (`CERTIFIED FOR DRAFTING — HANDOFF LIMITATION`).
- **Dipindahkan (`panduan/` → `docs/`):**
  - `000_scene_card_expansion_001.md`
  - `000_scene_card_expansion_002.md`
  - `000_scene_certification_audit_001.md`
- **Diperbarui:**
  - `panduan/000_scene_card_matrix.md` (`+127` baris) — Finalisasi *staging* `B11-S01`–`S03` dan `B19-S01`–`S03` serta catatan *regression audit* staging.
  - `README.md` (`+11 / -1` baris)

### 2027-01-01 — `c77d58c` — SCENE-CARD-STAGING-PATCH-001
**Perubahan:** `+12 / -3` baris pada `README.md`.
- Memperbarui dokumentasi repositori dan Change Log hingga `SCENE-CERTIFICATION-AUDIT-002`.

### 2027-01-01 — `4a80727` — SCENE-CERTIFICATION-AUDIT-002
**Perubahan:** `+151` baris pada 3 file.
- **Ditambahkan (`docs/`):**
  - `docs/000_scene_certification_audit_002.md` — Audit sertifikasi adegan B11, B19, dan B23 terhadap `P0-RESOLUTION-PATCH-003` (`CANONICAL CONSISTENCY PASS; SCENE CERTIFICATION WITHHELD`, hasil `0/3 CERTIFIED`).
- **Diperbarui (`panduan/`):**
  - `panduan/000_project_document_control.md` (`+16` baris)
  - `panduan/000_scene_card_matrix.md` (`+12` baris)

### 2027-01-01 — `090dfec` — P0-RESOLUTION-PATCH-003
**Perubahan:** 2 file baru di `docs/`, 1 file duplikat dihapus dari `docs/`, dan `+131` baris propagasi pada 11 file di `panduan/`.
- **Ditambahkan (`docs/`):**
  - `docs/000_p0_resolution_patch_003.md` — Keputusan kanonis B11 (*Malam Berdarah*, `EV-06` / `CU-012`), B19 (*Malam di Penginapan*, `EV-09` / `CU-013` dan tiruan `EV-10` / `CU-014`), serta B23 (*Pengkhianatan Pertama*, kebocoran lisan `MSG-005`).
  - `docs/000_regression_audit_p0_resolution_patch_003.md` — Laporan *regression audit* (`PASS WITH OPEN LIMITATIONS`) dan *guardrails* lintas ledger untuk B11, B19, dan B23.
- **Dihapus (`docs/`):**
  - `docs/000_regression_audit_provenance_patch_004 (1).md` — Duplikat laporan *regression audit* `PROVENANCE-PATCH-004` telah dihapus.
- **Diperbarui (`panduan/`):**
  - `panduan/000_custody_ledger.md` (`+24` baris)
  - `panduan/000_scene_card_matrix.md` (`+20` baris)
  - `panduan/000_project_document_control.md` (`+15` baris)
  - `panduan/000_evidance_register.md` (`+11` baris)
  - `panduan/000_master_plot.md` (`+11` baris)
  - `panduan/000_pov_knowledge_ledger.md` (`+11` baris)
  - `panduan/000_mystery_ledger.md` (`+10` baris)
  - `panduan/000_karakter_matrix.md` (`+9` baris)
  - `panduan/000_timeline.md` (`+8` baris)
  - `panduan/000_route_ledger.md` (`+7` baris)
  - `panduan/000_karakter.md` (`+5` baris)

### 2027-01-01 — `7cd202f` — SCENE-CARD-EXPANSION & P0-RESOLUTION-PATCH
**Perubahan besar:** `+2.356 / -3` baris pada 10 file.
- **Ditambahkan:**
  - `docs/000_p0_resolution_patch_001.md` — Resolusi temuan kritis P0 tahap 001.
  - `docs/000_p0_resolution_patch_002.md` — Resolusi temuan kritis P0 tahap 002.
  - `docs/000_regression_audit_scene_card_expansion_001.md` — Regression audit ekspansi Scene Card 001.
  - `docs/000_regression_audit_scene_card_integration_002.md` — Regression audit integrasi Scene Card 002.
  - `panduan/000_scene_card_expansion_001.md` — Ekspansi Scene Card individual tahap 001.
  - `panduan/000_scene_card_expansion_002.md` — Ekspansi Scene Card individual tahap 002.
- **Diperbarui:**
  - `panduan/000_scene_card_matrix.md` (`+1.039` baris)
  - `panduan/000_custody_ledger.md` (`+99` baris)
  - `panduan/000_project_document_control.md` (`+59 / -3` baris)
  - `panduan/000_message_ledger.md` (`+39` baris)

### 2027-01-01 — `c0bcb5c` — SCENE-CERTIFICATION-AUDIT-001
**Perubahan:** `+243` baris pada 3 file.
- **Ditambahkan:**
  - `panduan/000_scene_certification_audit_001.md` — Laporan audit sertifikasi adegan tahap 001.
- **Diperbarui:**
  - `panduan/000_scene_card_matrix.md` (`+20` baris)
  - `panduan/000_project_document_control.md` (`+15` baris)

### 2027-01-01 — `823161d` — ROUTE-PATCH-001
**Perubahan:** `+228` baris pada 6 file.
- **Ditambahkan:**
  - `docs/000_route_patch_001_uji_kelayakan_perjalanan.md` — Patch uji kelayakan perjalanan.
  - `docs/000_regression_audit_route_patch_001.md` — Regression audit `ROUTE-PATCH-001`.
- **Diperbarui:**
  - `panduan/000_route_ledger.md` (`+33` baris)
  - `panduan/000_project_document_control.md` (`+14` baris)
  - `panduan/000_audit_jam_per_jam_route_feasibility_bab_1-60.md` (`+13` baris)
  - `panduan/000_timeline.md` (`+6` baris)

### 2027-01-01 — `04e4535` — TEMPORAL-PATCH-001
**Perubahan:** `+187` baris pada 4 file.
- **Ditambahkan:**
  - `docs/000_temporal_patch_001_finalisasi_metadata_waktu.md` — Patch finalisasi metadata waktu.
  - `docs/000_regression_audit_temporal_patch_001.md` — Regression audit `TEMPORAL-PATCH-001`.
- **Diperbarui:**
  - `panduan/000_audit_jam_per_jam_route_feasibility_bab_1-60.md` (`+8` baris)
  - `panduan/000_master_plot.md` (`+4` baris)

### 2027-01-01 — `3033d06` — PROVENANCE-PATCH-004
**Perubahan:** `+118` baris pada 10 file.
- **Ditambahkan:**
  - `docs/000_regression_audit_provenance_patch_004.md` — Regression audit lanjutan `PROVENANCE-PATCH-004`.
- **Diperbarui (propagasi lintas dokumen):**
  - `panduan/000_scene_card_matrix.md` (`+13` baris)
  - `panduan/000_pov_knowledge_ledger.md` (`+10` baris)
  - `panduan/000_message_ledger.md` (`+9` baris)
  - `panduan/000_custody_ledger.md` (`+8` baris)
  - `panduan/000_evidance_register.md` (`+8` baris)
  - `panduan/000_project_document_control.md` (`+8` baris)
  - `panduan/000_timeline.md` (`+8` baris)
  - `panduan/000_mystery_ledger.md` (`+4` baris)
  - `panduan/000_route_ledger.md` (`+4` baris)

### 2027-01-01 — `68f041e` — Initial release
**Perubahan:** `+12.568` baris pada 28 file.
- Memasukkan seluruh kerangka dokumen inti di `panduan/` (16 file: Panduan Utama, Riset Sejarah, PDC, Cross-Document Consistency Audit, Claim Register, Master Plot, Timeline, Karakter, Karakter Matrix, POV Knowledge Ledger, Mystery Ledger, Evidence Register, Custody Ledger, Message Ledger, Route Ledger, Audit Jam per Jam, dan Scene Card Matrix).
- Memasukkan dokumen patch dan *regression audit* awal di `docs/` (11 file: `fic_patch_001`, `fic_patch_002`, `provenance_patch_002`–`004`, `provenance_patch_surat_dan_kabar_kematian_ayah`, serta laporan regression audit terkait).

---

## Catatan Pemeliharaan

- **Nama file kanonis `000_evidance_register.md`:** Ejaan `evidance` dipertahankan sesuai keputusan di [000_project_document_control.md](panduan/000_project_document_control.md). Jangan mengganti nama file atau membuat duplikat tanpa keputusan rename formal dan pembaruan seluruh rujukan.
- **Pembersihan duplikat `docs/`:** File duplikat `000_regression_audit_provenance_patch_004 (1).md` telah dihapus dari *working tree*; acuan yang tersisa adalah [000_regression_audit_provenance_patch_004.md](docs/000_regression_audit_provenance_patch_004.md).
