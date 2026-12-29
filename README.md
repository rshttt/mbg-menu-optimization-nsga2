# Optimasi Siklus Menu 10 Hari Makan Bergizi Gratis (MBG) Menggunakan Constrained NSGA-II

**Studi Kasus:** Satuan Pelayanan Pemenuhan Gizi (SPPG BGN) Wilayah Surakarta — Siswa SD Kelas 4–6 (Usia 10–12 Tahun)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rshttt/mbg-menu-optimization-nsga2/blob/main/nsga2_mbg_menu_optimization.ipynb)
![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-2.4-013243?logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-1.16-8CAAE6?logo=scipy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.2-150458?logo=pandas&logoColor=white)

---

## Ringkasan Proyek

Repositori ini berisi implementasi *from scratch* algoritma **Constrained NSGA-II** dengan *Constrained-Domination Principle* (CDP) (Deb et al., 2002) untuk mengoptimalkan siklus menu **10 hari sekolah** (2 pekan kalender) program **Makan Bergizi Gratis (MBG)**.

Permasalahan dirumuskan sebagai optimasi kombinatorik tiga objektif berkendala pada ruang keputusan diskrit sebesar (8 × 10 × 8 × 8 × 8)<sup>10</sup> = 40.960<sup>10</sup> ≈ 1,33 × 10<sup>46</sup> kemungkinan jadwal. Berdasarkan enumerasi seluruh `40.960` kombinasi harian, hanya **1.223 kombinasi (`2,99%`)** yang memenuhi keempat kendala keras sekaligus pada evaluasi ketat *float64* (`1.224` secara aritmetika eksak). Kinerja NSGA-II dibandingkan secara adil (*budget-matched*) terhadap **Monte Carlo Random Search** melalui **30 *run* independen** dengan jatah **20.100 evaluasi per *run***.

---

## Tim Kontributor

**Afiliasi:** Program Studi Informatika, Fakultas Teknologi Informasi dan Sains Data, Universitas Sebelas Maret, Surakarta

| Nama | NIM | Email |
| :--- | :--- | :--- |
| Abdurrahman Rasyid Santosaputra | `L0123002` | rasyid782005@student.uns.ac.id |
| Avecena Hidayat | `L0123032` | avecenahidayat@student.uns.ac.id |
| Rafi Enhan | `L0123114` | rafienhan1@student.uns.ac.id |

---

## Struktur Repositori

```text
mbg-menu-optimization-nsga2/
├── README.md                                  # Dokumentasi proyek & ringkasan hasil v2
├── nsga2_mbg_menu_optimization.ipynb          # Notebook utama pipeline optimasi (#01–#14)
└── dataset/
    ├── dataset_mbg_revisi.xlsx                # Katalog 42 hidangan MBG (sheet: dataset_mbg)
    └── PANDUAN_DATASET_MBG.md                 # Panduan struktur, sumber, dan catatan estimasi
```

Saat notebook dijalankan penuh, seluruh keluaran eksperimen disimpan otomatis ke direktori `outputs_nsga2_mbg/` dan diarsipkan menjadi `nsga2_mbg_artifacts.zip`:

- `tables/`: `convergence_history_mean_std.csv`, `data_audit_report.json`, `dataset_mbg_enriched.csv`, `experiment_metrics_30runs.csv`, `jadwal_menu_10hari_compromise.csv`, `jadwal_menu_10hari_compromise.xlsx`, `table_sensitivity_analysis.csv`, `table_statistical_comparison_ieee.csv`.
- `plots/` (300 DPI, PNG & PDF): `fig1_pareto_3d_front`, `fig2_convergence_hv_feasibility`, `fig3_boxplot_nsga2_vs_mc`, `fig4_daily_nutrition_budget_heatmap`, `fig5_fiscal_sppg_breakdown`.
- `run_metadata.json`: Metadata lingkungan, konfigurasi `CONFIG`, waktu eksekusi, dan KPI ringkas.

---

## Formulasi Model & Konfigurasi Eksperimen

### Representasi Kromosom & Audit Dataset

Satu jadwal 10 hari dikodekan sebagai matriks integer <i>X</i> ∈ ℤ<sup>10×5</sup> yang memilih satu hidangan per slot setiap hari dari lima kategori katalog: **Karbohidrat** (`8`), **Lauk Hewani** (`10`), **Lauk Nabati** (`8`), **Sayur** (`8`), dan **Buah/Susu** (`8`) — total **42 hidangan**.

Hasil audit kualitas data (`data_audit_report.json`):
- Duplikasi kode & nama semantik: `0`
- Selisih maksimum konservasi protein (<i>P</i><sub>hewani</sub> + <i>P</i><sub>nabati</sub> − <i>P</i><sub>total</sub>): `0,0 g`
- Selisih energi Atwater: maksimum `9,3 kkal`, rerata `2,29 kkal` (seluruhnya dalam toleransi relatif `±10%`)
- Pencilan IQR ditandai & tetap dipertahankan: `9` item (`K05`, `K08`, `H04`, `H09`, `N08`, `S01`, `B03`, `B05`, `B08`)

### Tiga Fungsi Objektif (Minimasi Simultan)

1. **<i>f</i><sub>1</sub>(<i>X</i>) — Biaya per gram protein efektif (Rp/g <i>P</i><sub>eff</sub>):** Meminimalkan rata-rata harian rasio HPP bahan baku terhadap protein efektif terserap (<i>P</i><sub>eff,<i>d</i></sub> = <i>P</i><sub>total,<i>d</i></sub> · min(1,0, DIAAS<sub>3AA,<i>d</i></sub>)).
2. **<i>f</i><sub>2</sub>(<i>X</i>) — Negasi skor mutu gizi harian (maks. 100 poin/hari → ideal `−100`):** Menggabungkan <i>S</i><sub>prot&#95;eff,<i>d</i></sub> (`35` poin; DIAAS<sub>3AA</sub> dipotong pada `1,00` sesuai aturan *mixed meal* FAO 2013), <i>S</i><sub>mTORC1&#95;design,<i>d</i></sub> (`30` poin; parameter desain `SID_Leu` `1.350 mg` dan rasio hewani `60%`), <i>S</i><sub>cal,<i>d</i></sub> (`15` poin; koridor `550–650 kkal`), dan <i>S</i><sub>micro,<i>d</i></sub> (`20` poin; Fe `≥ 3,5 mg` dan Ca `≥ 200 mg`).
3. **<i>f</i><sub>3</sub>(<i>X</i>) — Negasi keragaman menu & penalti pengulangan siklik:** Memberi penghargaan pada jumlah resep unik per kategori (<i>w</i> = [1,5; 4,5; 2,0; 2,5; 2,0]) dan mengenakan penalti pengulangan yang meluruh eksponensial pada kalender siklik 14 hari (*wrap-around*, α = [8; 24; 8; 12; 8], β = [0,8; 0,45; 1,0; 0,6; 0,8]).

### Empat Kendala Keras Harian (CDP via <i>CV</i>(<i>X</i>) Ternormalisasi)

- Pagu HPP bahan makanan murni: ≤ Rp 10.000/porsi/hari
- Rasio protein hewani: ≥ 60%
- Zat besi (Fe): ≥ 3,5 mg/porsi/hari *(tidak mengikat pada katalog ini; nilai minimum kombinasi `4,1 mg`)*
- Kalsium (Ca): ≥ 200 mg/porsi/hari

### Parameter Utama `CONFIG`

| Parameter | Nilai | Keterangan |
| :--- | :--- | :--- |
| `pop_size` / `n_generations` | `100` / `200` | Total `20.100` evaluasi per *run* |
| `pc` (*block uniform crossover*) | `0,90` | Pertukaran blok baris hari secara utuh (`0,50`/baris) |
| `pm` (*slot random reset mutation*) | `0,20` | Peluang per baris hari (`0,04` efektif per sel) |
| `n_runs` / `base_seed` | `30` / `42` | Seed `42–71` (NSGA-II) dan `1042–1071` (Monte Carlo) |
| `sensitivity_n_runs` | `5` | Uji sensitivitas Leusin `{1.800, 2.200, 2.600} mg` & ablasi |
| `hv_ref_point_norm` | `[1.1, 1.1, 1.1]` | Margin `+0,1` pada ruang ternormalisasi [0, 1]<sup>3</sup> (vol. maks `1,331`) |
| Titik utopia pemilihan kompromi | `(0, 0, 0)` | Jarak Euclidean minimum tanpa *offset* |
| `alpha_stat` | `0,05` | Mann–Whitney U dua sisi + koreksi Holm + Vargha–Delaney Â<sub>12</sub> |
| `diaas_mode` | `"diaas_3aa"` | Pola referensi FAO usia > 3 tahun: Lys `48`, Leu `61`, SAA `23 mg/g` |

---

## Alur Pipeline Notebook (`#01`–`#14`)

| Bagian | Judul Sub-bagian | Fungsi Utama |
| :---: | :--- | :--- |
| `#01` | Import Modul & Pengaturan Lingkungan | Konfigurasi gaya plot IEEE (300 DPI) dan log versi pustaka |
| `#02` | Import & Pembacaan Dataset MBG dari GitHub | Unduh otomatis `dataset/dataset_mbg_revisi.xlsx` dari URL *raw* GitHub |
| `#03` | Konfigurasi Global Model (`CONFIG`) | Pemusatan seluruh 40 parameter regulasi, gizi, dan NSGA-II |
| `#04` | Verifikasi & Validasi Konfigurasi | Validasi skema, batas nilai, dan enumerasi ruang layak harian |
| `#05` | Preprocessing, Audit & Feature Enrichment | Audit integritas, Atwater, IQR, dan pengayaan profil asam amino |
| `#06` | Encoding Slot & Vectorized Lookup Tensor | Kompilasi tabel *lookup* NumPy dan dekoder jadwal kalender 14 hari |
| `#07` | Formulasi 3 Objektif & Constraint Violation | Evaluasi <i>f</i><sub>1</sub>, <i>f</i><sub>2</sub>, <i>f</i><sub>3</sub>, <i>CV</i>(<i>X</i>), dan *unit test* evaluasi |
| `#08` | Inti Algoritma Constrained NSGA-II | CDP, *fast non-dominated sorting*, *crowding distance*, operator genetik |
| `#09` | Metrik Multi-Objektif & Uji Statistik | HV 3D, Spacing, GD, IGD, *Set Coverage*, Mann–Whitney U, Holm, Â<sub>12</sub> |
| `#10` | Eksperimen Multi-Seed vs Monte Carlo | 30 *run* NSGA-II & 30 *run* *budget-matched* Monte Carlo |
| `#11` | Rekapitulasi Statistik & Sensitivitas | Tabel perbandingan IEEE, sensitivitas Leusin, dan ablasi `scalar_surrogate` |
| `#12` | Ekstraksi Compromise & Solusi Ekstrem | Filter `CV == 0`, *tie-breaker* `utopia_dist`, dan simulasi fiskal SPPG |
| `#13` | Visualisasi Publikasi IEEE (300 DPI) | 5 grafik PNG & PDF (`fig1`–`fig5`) |
| `#14` | Ringkasan, Manifest & Ekspor ZIP | Penyimpanan `run_metadata.json` dan arsip `nsga2_mbg_artifacts.zip` |

---

## Hasil Eksperimen Utama (`nsga2_mbg_artifacts-v2`)

Dieksekusi di **Google Colab** (`2026-12-10`, Python `3.13.18`, NumPy `2.4.6`, Pandas `2.2.3`, SciPy `1.16.3`, Matplotlib `3.10.0`, Seaborn `0.13.2`, OpenPyXL `3.1.5`) dengan total waktu eksekusi **`223,58` detik**.

### 1. Perbandingan NSGA-II vs Budget-Matched Monte Carlo (30 *run*)

| Metrik | Constrained NSGA-II (rerata ± SD) | Monte Carlo (rerata ± SD) | <i>p</i><sub>Holm</sub> | Â<sub>12</sub> |
| :--- | :---: | :---: | :---: | :---: |
| **Hypervolume (HV)** | `0,9841 ± 0,0474` | `0,0000 ± 0,0000` | `2,42 × 10⁻¹²` | `1,00` (*Large*) |
| **Spacing (SP)** | `0,0270 ± 0,0076` | t.d. | — | — |
| **IGD** | `0,0849 ± 0,0218` | t.d. | — | — |
| **GD** | `0,0057 ± 0,0022` | t.d. | — | — |
| **Set Coverage (<i>C</i>)** | `1,0000 ± 0,0000` | `0,0000 ± 0,0000` | — | — |
| **Feasibility Rate (%)** | `100,00 ± 0,00` | `0,00 ± 0,00` | — | — |
| **Min CV** | `0,0000 ± 0,0000` | `0,9050 ± 0,0936` | `2,42 × 10⁻¹²` | `0,00` (*Large*) |

> **Catatan statistik:** Uji Mann–Whitney U dua sisi dengan koreksi Holm (<i>m</i> = 2) dilaporkan khusus untuk **HV** dan **Min CV**. *Set Coverage* (<i>C</i>(NSGA2, MC) vs <i>C</i>(MC, NSGA2)) dan *Feasibility Rate* (penyebut berbeda: `100` individu populasi akhir NSGA-II vs `20.100` evaluasi penuh Monte Carlo) dilaporkan secara deskriptif. `t.d.` = tidak terdefinisi karena Monte Carlo menghasilkan `0` solusi layak.

### 2. Ringkasan Konvergensi

- **Generasi 1:** `Feasibility = 0,00%`, `Min CV = 1,3773`, `HV = 0,0000`, `best f1 = 313,12 Rp/g`
- **Generasi 18:** Solusi layak pertama muncul (`0,07%`), `Min CV = 0,0563`, `HV = 0,0077`
- **Generasi 41:** Seluruh populasi di ke-30 *run* layak penuh (**`100,00%`**), `HV = 0,5080`, `best f1 = 282,49 Rp/g`
- **Generasi 100:** `HV = 0,8615 ± 0,0588`, `best f1 = 260,92 Rp/g`
- **Generasi 200:** `HV = 0,9841 ± 0,0474`, `best f1 = 252,44 Rp/g` — membentuk *pseudo-True Pareto Front* <i>P</i><sup>*</sup> berukuran **`189` solusi layak unik**

### 3. Solusi Kompromi, Solusi Ekstrem & Dampak Fiskal SPPG

| Solusi | <i>f</i><sub>1</sub> (Rp/g <i>P</i><sub>eff</sub>) | <i>f</i><sub>2</sub> | <i>f</i><sub>3</sub> | Jarak Utopia | HPP (Rp) | <i>P</i><sub>eff</sub> (g) | DIAAS<sub>3AA</sub><sup>*</sup> | Hewani min. (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Kompromi** | `262,58` | `−100,00` | `98,53` | **`0,4025`** | `8.620` | `32,79` | `1,2203` | `60,12` |
| Ekstrem biaya (min <i>f</i><sub>1</sub>) | `242,20` | `−100,00` | `485,27` | `1,0000` | `8.090` | `33,32` | `1,2487` | `60,51` |
| Ekstrem gizi (min <i>f</i><sub>2</sub>)<sup>**</sup> | `262,58` | `−100,00` | `98,53` | `0,4025` | `8.620` | `32,79` | `1,2203` | `60,12` |
| Ekstrem keragaman (min <i>f</i><sub>3</sub>) | `306,75` | `−99,16` | `−44,66` | `1,0691` | `9.620` | `31,53` | `1,2068` | `60,06` |

<sup>*</sup><em>Nilai DIAAS<sub>3AA</sub> campuran di atas <code>1,00</code> ditampilkan sebagai indikator diagnostik tak terpotong; pada perhitungan <i>P</i><sub>eff</sub> dan bonus skor <i>f</i><sub>2</sub>, nilai tetap dipotong pada <code>1,00</code> sesuai aturan FAO (2013).</em>
<br><sup>**</sup><em>Ketika beberapa solusi berbagi nilai <i>f</i><sub>2</sub> = −100,00, pemilihan ekstrem gizi memakai jarak utopia terkecil sebagai tie-breaker deterministik.</em>

- **Simulasi Fiskal SPPG (3.000 porsi/hari):** Dengan operasional & sewa `Rp 5.000`/porsi, total biaya rata-rata solusi kompromi adalah **`Rp 13.620`/porsi** terhadap pagu total **`Rp 15.000`/porsi** (selisih `Rp 1.380`/porsi atau `13,8%` dari pagu bahan `Rp 10.000`), menyisakan ruang anggaran bahan sebesar **`Rp 41.400.000` per siklus 10 hari** dari pagu total `Rp 450.000.000` (berdasarkan harga statis per 28 November 2026).

### 4. Jadwal Menu 10 Hari Solusi Kompromi

| Hari | Kode (`K-H-N-S-B`) | Menu (Karbohidrat / Hewani / Nabati / Sayur / Buah-Susu) | HPP (Rp) | Energi (kkal) | <i>P</i><sub>eff</sub> (g) | DIAAS<sup>*</sup> | Leu (mg) | Hewani (%) | Fe (mg) | Ca (mg) |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| H1 (Sen) | `K08-H08-N04-S08-B03` | Nasi Liwet Teri Daun Jeruk / Ikan Tongkol Suwir Balado / Tahu Goreng Kunyit Gurih / Tumis Labu Siam Tempe / Pepaya Potong Manis | `8.600` | `583` | `33,0` | `1,209` | `2.433,7` | `60,61` | `6,4` | `231` |
| H2 (Sel) | `K06-H10-N06-S05-B05` | Bihun Jagung Goreng / Nuget Ayam Sayur *Homemade* / Tempe Bakar Bumbu Rujak / Sayur Asem Segar Labu Jagung / Susu UHT Putih MBG 125ml | `9.800` | `619` | `32,6` | `1,225` | `2.435,4` | `61,35` | `5,1` | `290` |
| H3 (Rab) | `K08-H09-N03-S07-B03` | Nasi Liwet Teri Daun Jeruk / Hati Ayam Ungkep Bumbu Kuning / Tempe Mendoan Daun Bawang / Tumis Kangkung Saus Tiram / Pepaya Potong Manis | `7.600` | `586` | `31,5` | `1,204` | `2.313,0` | `60,32` | `12,5` | `202` |
| H4 (Kam) | `K03-H08-N01-S08-B05` | Nasi Kuning Gurih / Ikan Tongkol Suwir Balado / Tempe Orek Manis Kering / Tumis Labu Siam Tempe / Susu UHT Putih MBG 125ml | `9.800` | `643` | `35,9` | `1,253` | `2.744,4` | `63,23` | `5,6` | `304` |
| H5 (Jum) | `K08-H09-N02-S06-B03` | Nasi Liwet Teri Daun Jeruk / Hati Ayam Ungkep Bumbu Kuning / Tahu Bacem Legit / Sayur Lodeh Labu Siam Wortel / Pepaya Potong Manis | `7.400` | `589` | `30,8` | `1,213` | `2.279,7` | `61,69` | `11,5` | `216` |
| H6 (Sen) | `K08-H09-N02-S08-B03` | Nasi Liwet Teri Daun Jeruk / Hati Ayam Ungkep Bumbu Kuning / Tahu Bacem Legit / Tumis Labu Siam Tempe / Pepaya Potong Manis | `7.100` | `571` | `31,4` | `1,229` | `2.354,1` | `60,51` | `11,7` | `211` |
| H7 (Sel) | `K01-H10-N05-S05-B05` | Nasi Putih Pulen / Nuget Ayam Sayur *Homemade* / Perkedel Tahu Telur Gurih / Sayur Asem Segar Labu Jagung / Susu UHT Putih MBG 125ml | `9.700` | `631` | `32,5` | `1,189` | `2.356,4` | `65,23` | `4,6` | `297` |
| H8 (Rab) | `K08-H05-N06-S06-B03` | Nasi Liwet Teri Daun Jeruk / Ikan Lele Bakar Manis / Tempe Bakar Bumbu Rujak / Sayur Lodeh Labu Siam Wortel / Pepaya Potong Manis | `9.000` | `633` | `32,1` | `1,149` | `2.248,9` | `60,12` | `5,4` | `218` |
| H9 (Kam) | `K03-H09-N03-S08-B05` | Nasi Kuning Gurih / Hati Ayam Ungkep Bumbu Kuning / Tempe Mendoan Daun Bawang / Tumis Labu Siam Tempe / Susu UHT Putih MBG 125ml | `8.300` | `637` | `34,1` | `1,275` | `2.651,4` | `63,64` | `10,9` | `286` |
| H10 (Jum) | `K04-H09-N01-S03-B05` | Nasi Uduk Betawi / Hati Ayam Ungkep Bumbu Kuning / Tempe Orek Manis Kering / Tumis Buncis Wortel Jagung / Susu UHT Putih MBG 125ml | `8.900` | `631` | `34,0` | `1,258` | `2.610,0` | `63,82` | `10,7` | `282` |
| **Rata-rata** | — | *Seluruh 10 hari berstatus **LAYAK** (`CV = 0,0`)* | **`8.620`** | **`612,3`** | **`32,79`** | **`1,220`** | **`2.442,7`** | **`62,05`** | **`8,44`** | **`253,7`** |

### 5. Uji Sensitivitas Ambang Leusin & Ablasi DIAAS (5 *run*/skenario)

| Skenario | Mode DIAAS | Ambang Leu (mg) | HV | HPP (Rp) | <i>P</i><sub>eff</sub> (g) | DIAAS | Leu (mg) | <i>f</i><sub>1</sub> (Rp/g) | <i>f</i><sub>3</sub> |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `Leu=1800mg (diaas_3aa)` | `diaas_3aa` | `1.800` | `0,9521` | `8.922,8` | `32,35` | `1,2183` | `2.408,8` | `277,09` | `88,40` |
| `Leu=2200mg (diaas_3aa)` | `diaas_3aa` | `2.200` | `0,9411` | `8.993,2` | `32,50` | `1,2180` | `2.418,7` | `277,72` | `78,66` |
| `Leu=2600mg (diaas_3aa)` | `diaas_3aa` | `2.600` | `0,8012` | `9.104,1` | `33,31` | `1,2276` | `2.498,1` | `274,20` | `146,75` |
| `Ablation (scalar_surrogate)` | `scalar_surrogate` | `1.350` | `0,8464` | `8.994,4` | `31,99` | `0,9990` | `2.434,9` | `283,11` | `135,29` |

---

## Cara Menjalankan

### Opsi A — Google Colab (Direkomendasikan)
1. Klik badge **Open in Colab** di bagian atas halaman ini.
2. Pilih **Runtime → Run all**. Dataset otomatis diunduh dari tautan *raw* GitHub:
   ```text
   https://raw.githubusercontent.com/rshttt/mbg-menu-optimization-nsga2/main/dataset/dataset_mbg_revisi.xlsx
   ```
3. Seluruh tabel, grafik, metadata, dan `nsga2_mbg_artifacts.zip` dihasilkan otomatis dan diunduh di akhir Cell `#14`.

### Opsi B — Lokal (Jupyter)
```bash
git clone https://github.com/rshttt/mbg-menu-optimization-nsga2.git
cd mbg-menu-optimization-nsga2
pip install numpy pandas scipy matplotlib seaborn openpyxl jupyter
jupyter notebook nsga2_mbg_menu_optimization.ipynb
```

> Untuk detail kolom, sumber TKPI/Bapanas/SISKAPERBAPO, dan asumsi estimasi profil asam amino setiap hidangan, lihat [`dataset/PANDUAN_DATASET_MBG.md`](dataset/PANDUAN_DATASET_MBG.md).

---

## Keterbatasan Utama

- **Ruang layak sempit (`2,99%`):** Konsentrasi kelayakan pada sedikit hidangan memicu pengulangan dalam siklus solusi kompromi (`K08`, `H09`, `B03`, dan `B05` masing-masing muncul 5 kali; `B08` tidak pernah layak).
- **Saturasi objektif gizi (<i>f</i><sub>2</sub>):** Batas atas `100` poin membuat <i>f</i><sub>2</sub> jenuh di `−100,00` pada mayoritas *Pareto front* sehingga lebih berperan sebagai penyaring mutu dibandingkan pembeda antarsolusi.
- **Cakupan asam amino parsial:** DIAAS<sub>3AA</sub> hanya mengevaluasi lisin, leusin, dan SAA (belum mencakup histidin, valin, treonin, dan triptofan); profil `H09` (hati ayam) didekati dengan daging otot.
- **Data harga statis & validasi lapangan:** Harga bahan merupakan potret statis per 28 November 2026 tanpa fluktuasi musiman/susut distribusi, dan jadwal belum diuji daya terima siswa maupun ahli gizi.
- **Pembanding tunggal:** Evaluasi eksperimen saat ini baru dibandingkan terhadap *random search*; perbandingan dengan MOEA lain (mis. NSGA-III, SPEA2) dan menu aktual SPPG menjadi pekerjaan lanjutan.
