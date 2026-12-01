# Diorama 3D Audit Terpadu PT Utama Jaya Distribusi (PT UJD) — Design Sheet

## 1. Profile & Hard Acceptance
- `sceneProfile`: `educational` (Visualisasi 4 Zona Siklus Audit Pertemuan 1–5)
- `uiMode`: `educational` (Canonical V8 right card 360px / bottom dock ≤880px)
- `representationMode`: `explanatory` (Diorama alur kerja audit 4 zona terintegrasi)
- `renderPreset`: `stroked-toon` (Four-step `MeshToonMaterial`, studio lighting, free `OrbitControls`, deterministic `freeze(t)` API)

## 2. Premise & Audit Continuity (Single Source of Truth: P1–P4)
- **Klien:** PT Utama Jaya Distribusi (PT UJD) — Distributor FMCG
- **Periode Audit:** Tahun Buku yang Berakhir 31 Desember 2024
- **Auditor:** Kantor Akuntan Publik (KAP) Widjaja & Rekan
- **Indeks KKP:** `E.100` (Integrasi dari `A.100`, `B.100–B.210`, `C.100–C.300`, `D.100`, dan `MEMO-01`)

## 3. Component & Zone Manifest
| Zone ID | Nama Zona | Referensi KKP | Unsur Visual 3D & Mekanisme Kausal | Angka Kunci |
| --- | --- | --- | --- | --- |
| `zone1` | Zona Perencanaan & Materialitas (SA 320) | `A.100` | Meja komando audit, 4 pilar materialitas (EBT, PM, TE, SUM), & suar risiko analitis | EBT Rp3,2M; PM Rp160M; TE Rp112M; SUM Rp5,6M |
| `zone2` | Zona TOC & Sampling Transaksi (SA 315/330/530) | `B.100`, P2 | Rak server ERP, palang limit kredit terbuka (bypass), & meja kasir (risiko lapping) | N=5.000; n=100; SER=2,0%; CR=TINGGI |
| `zone3` | Zona Gudang, Cutoff & Schedule AJE | `B.200`, `B.210`, `C.100–C.300` | Gudang dengan atap/dinding cutaway (`Inside`), barang belum dikirim (AJE 1), & truk FOB Shipping Point (AJE 3) | AJE 1 (-Rp987,9M); AJE 2 (-Rp30M); AJE 3 (+Rp630M) |
| `zone4` | Zona Pengujian Rinci Saldo (MUS) & Opini | `D.100`, `MEMO-01` | Brankas konfirmasi piutang (SA 505) & timbangan opini audit (SA 700/705) | MUS n=80; I=Rp48,125M; BP=Rp111,17M ≤ TM Rp112M |

## 4. Controls & QA Contract
- Free `OrbitControls` dengan tombol `Reset (↺)`, `Play/Pause`, `Prev/Next`, serta `Inside` cutaway untuk menginspeksi barang PT Borneo Grosir di dalam gudang.
- Eksposur `window.__diorama = { THREE, scene, camera, renderer, freeze(t), view(pos, tgt) }` dan `window.__dioramaReady = true`.
