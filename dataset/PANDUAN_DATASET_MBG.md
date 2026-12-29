# Panduan Dataset MBG untuk Optimasi NSGA-II

Dokumen ringkas ini menjelaskan struktur file, arti kolom, sumber data, dan cara kerja dataset pada algoritma optimasi menu **Makan Bergizi Gratis (MBG)** selama 10 hari sekolah.

---

## 1. File Dataset yang Dipakai

- **Sumber utama (Excel):** `dataset_mbg_revisi.xlsx`
  - **Sheet 1 (`dataset_mbg`)**: Tabel utama berisi **42 baris menu × 15 kolom**, header langsung di **Baris 1** (tanpa judul/merge cell), siap langsung dibaca Python.
  - **Sheet 2 (`Catatan_Estimasi`)**: Daftar 24 item yang skor DIAAS-nya berupa estimasi + dasar literatur.
  - **Sheet 3 (`Ringkasan_Revisi`)**: Perbandingan sebelum vs sesudah koreksi BDD, bahan sekunder, & simulasi 40.960 kombinasi.
- **Versi CSV sinkron:** `dataset_menu_tkpi.csv` & `case1_menu_nutrition/dataset_menu_tkpi.csv` (**42 baris × 14 kolom**, identik dengan Sheet 1 tanpa kolom `sumber`).

Cara baca paling aman di Python:
```python
import pandas as pd

# Baca langsung dari Excel (Sheet 1)
df = pd.read_excel("dataset_mbg_revisi.xlsx", sheet_name="dataset_mbg")

# Atau jika pakai CSV
# df = pd.read_csv("dataset_menu_tkpi.csv")
```

### Arti Warna Sel di Excel (`dataset_mbg_revisi.xlsx`)
- **Hijau muda (`#E2EFDA`) — Penanda Revisi & Selisih**:
  - Di Sheet 1 (`dataset_mbg`, kolom `B, D, E, F, G, M`): menandai **26 baris menu yang direvisi** dari versi awal `dataset_mbg.xlsx` (penyesuaian BDD, porsi matang, protein, & bahan sekunder).
  - Di Sheet 3 (`Ringkasan_Revisi`): menandai kolom **Selisih** hasil perbandingan Sebelum vs Sesudah Revisi.
- **Kuning muda (`#FFF2CC`) — Penanda Estimasi DIAAS**:
  - Di Sheet 1 (`dataset_mbg`, kolom `N`) dan Sheet 2 (`Catatan_Estimasi`, kolom `F`): menandai **24 nilai `diaas_score` yang merupakan estimasi terstruktur** (sayur, buah, ikan/jeroan, & hidangan campuran). Sel putih pada kolom `N` berarti nilai sesuai literatur primer bioassay ileal.
- **Biru tua (`#1F4E78`), Biru muda (`#D9E1F2`), & Abu-abu muda (`#F2F5F9`)**: sekadar formatting visual (header tabel, baris total/rata-rata, dan zebra striping baris agar mudah dibaca).

---

## 2. Daftar & Fungsi 15 Kolom (`dataset_mbg`)

| No | Nama Kolom | Tipe / Satuan | Rentang Nilai | Fungsi di Kode NSGA-II |
|---|---|---|---|---|
| 1 | `kode_hidangan` | Teks (`K01`–`B08`) | 42 ID unik | Identitas unik menu |
| 2 | `nama_hidangan` | Teks | Nama masakan | Label output jadwal 10 hari |
| 3 | `kategori` | Teks (wajib persis) | 5 kategori | Pengelompokan 5 slot kromosom |
| 4 | `berat_gram` | Angka (gram / ml) | `40` – `180` | Label porsi saji pada output |
| 5 | `energi_kkal` | Angka (kkal) | `43` – `245` | Target kalori harian **550–650 kkal** ($f_2$) |
| 6 | `protein_total_g` | Angka (gram) | `0.3` – `21.0` | Target protein **≥ 20 g** & hitung DIAAS ($f_2$) |
| 7 | `protein_hewani_g` | Angka (gram) | `0.0` – `21.0` | Cek rasio protein hewani **≥ 60%** ($f_2$) |
| 8 | `protein_nabati_g` | Angka (gram) | `0.0` – `7.6` | Rekap gizi harian (`hewani + nabati = total`) |
| 9 | `lemak_g` | Angka (gram) | `0.1` – `12.5` | Rekap makro & cek konsistensi Atwater |
| 10 | `karbohidrat_g` | Angka (gram) | `0.5` – `46.2` | Rekap makro & cek konsistensi Atwater |
| 11 | `zat_besi_mg` | Angka (mg) | `0.2` – `7.5` | Target zat besi Fe **≥ 3,5 mg** ($f_2$) |
| 12 | `kalsium_mg` | Angka (mg) | `6` – `216` | Target kalsium Ca **≥ 200 mg** ($f_2$) |
| 13 | `harga_rp` | Angka bulat (Rp) | `600` – `7.100` | Minimasi biaya & cek pagu **≤ Rp 10.000** ($f_1$) |
| 14 | `diaas_score` | Desimal | `0.45` – `1.18` | Hitung protein terserap $P_{\text{diaas}}$ **≥ 18 g** ($f_2$) |
| 15 | `sumber` | Teks | Hanya di Excel | Dokumentasi asal gizi, harga, & DIAAS per baris |

> **Penting untuk kode:** Nilai pada kolom `kategori` sensitif huruf besar/kecil dan harus persis salah satu dari 5 string ini:
> - `Karbohidrat` (8 menu: `K01`–`K08`)
> - `Lauk Hewani` (10 menu: `H01`–`H10`)
> - `Lauk Nabati` (8 menu: `N01`–`N08`)
> - `Sayur` (8 menu: `S01`–`S08`)
> - `Buah/Susu` (8 menu: `B01`–`B08`)

---

## 3. Sumber Data Lengkap (Gizi, Harga, & DIAAS)

Seluruh angka di dataset bukan asal tebak; tiap baris menggabungkan 3 pilar sumber yang terdokumentasi eksplisit di kolom `sumber` (`dataset_mbg_revisi.xlsx`):

### A. Sumber Data Nilai Gizi & Regulasi Porsi (Kolom 5–12)
1. **TKPI Kemenkes RI (`panganku.org`)**: Basis data komposisi pangan Indonesia (`kemenkes_tkpi_lengkap_5288.csv`, 5.288 entri pangan mentah & olahan) sebagai acuan dasar energi, protein, lemak, karbohidrat, zat besi (Fe), dan kalsium (Ca), disesuaikan ke porsi saji masakan jadi anak sekolah.
2. **Standar AKG & Porsi Sekolah**:
   - **Perpres No. 83 Tahun 2024** tentang Badan Gizi Nasional (tata kelola SPPG & MBG).
   - **Permenkes No. 28 Tahun 2019** tentang Angka Kecukupan Gizi (AKG anak usia 7–12 tahun): target makan siang 30–35% AKG harian (`550–650 kkal`, protein `≥ 20 g`, Fe `≥ 3,5 mg`, Ca `≥ 200 mg`).
3. **Sumber Penyesuaian Khusus**:
   - **`B01` Pisang Cavendish Segar (100 g)**: mengacu data **USDA FoodData Central** (*Banana, raw*: `89 kkal`, `1,1 g` protein, `22,8 g` karbohidrat).
   - **`B08` Susu Kedelai Nobo 180 ml**: mengacu label nutrisi resmi produk **NOBO Soy Milk 180 ml** (OpenFoodFacts / MyNetDiary: `108 kkal`, `7,6 g` protein, `4,3 g` lemak, `9,8 g` karbohidrat, fortifikasi kalsium `216 mg`).
4. **Validasi Matematis**: Pada seluruh 42 baris, `protein_hewani_g + protein_nabati_g == protein_total_g` (selisih `0`), dan kalori Atwater (`4P + 9F + 4K`) berselisih rata-rata `2,49 kkal` (maks `9,3 kkal`).

### B. Sumber Data Harga Pangan (`harga_rp`, Kolom 13)
`harga_rp` memakai **HPP Bahan Makanan Murni** untuk pagu bahan maksimal **Rp 10.000/porsi/hari** (di juknis BGN, biaya operasional Rp 3.000 & sewa alat/dapur Rp 2.000 berada di pos anggaran terpisah). Harga bahan mentah diambil dari skrip `export_bapanas_to_excel.py` & `harga_pangan_bapanas.xlsx` per **28 Nov 2026**:
1. **API Resmi Panel Harga Bapanas** (`https://api-panelhargav2.badanpangan.go.id/api/front/harga-pangan-informasi`, Kota Surakarta `city_id=216` & Solo Raya/Jateng `province_id=13`):
   - Beras Medium Solo: `Rp 13.417/kg`
   - Daging Ayam Ras (karkas) Solo: `Rp 34.667/kg` *(untuk `H06` fillet dada disesuaikan ke acuan ritel fillet `Rp 45.000/kg`)*
   - Telur Ayam Ras Solo: `Rp 24.125/kg`
   - Daging Sapi Murni Solo: `Rp 145.000/kg`
   - Ikan Kembung Solo Raya: `Rp 48.133/kg`
   - Ikan Tongkol Solo Raya: `Rp 41.400/kg`
2. **SISKAPERBAPO Pemprov Jawa Timur** (`https://siskaperbapo.jatimprov.go.id/`):
   - Kentang: `Rp 15.232/kg`, Wortel: `Rp 14.485/kg`, Buncis: `Rp 16.867/kg`.
3. **Publikasi Pemda `.go.id`, Katalog `inaproc.id`, & Ritel Pasar Solo**:
   - Beras Merah (`Rp 25.000/kg`, Pemda `malangkota/jogjaprov`), Jagung Manis Pipil (`Rp 11.500/kg`, `cimahikota.go.id`), Ikan Lele Segar (`Rp 26.000/kg`, `inaproc.id/pemda`), Hati Ayam (`Rp 27.500/kg`, `jemberkab/bpk.go.id`), Tempe (`Rp 13.000/kg`, `cimahikota/semarangkab`), Tahu (`Rp 12.000/kg`, `wonosobokab/slemankab`).
   - Sayur & Buah: Bayam+Jagung (`Rp 16.000/kg`), Labu/Wortel/Tempe (`Rp 10.000–11.000/kg`, `jatengprov.go.id`), Kangkung (`Rp 15.000/kg`, `ulasan.co`), Jeruk Medan (`Rp 23.000/kg`, `slemankab.go.id`), Pepaya (`Rp 11.000/kg`, `pasarpakuanjaya`), Semangka (`Rp 10.000/kg`, `acehbaratdayakab.go.id`), Melon (`Rp 15.000/kg`, Pasar Tradisional Solo/Boyolali), Apel Malang (`Rp 30.000/kg`, Tokopedia), Pisang Cavendish (`Rp 25.000/kg`, Survei Pasar Solo).
   - Susu Kemasan: Susu UHT 125ml (`Rp 3.500/kotak`, Indomaret/Alfamart), Susu Kedelai Nobo 180ml (`Rp 3.500/kotak`, ritel/grosir Shopee/Blibli).
4. **Koreksi Realisme yang Sudah Diterapkan pada Harga**:
   - **Faktor BDD (Berat Dapat Dimakan)**: ayam karkas bertulang (~58%), ikan lele utuh (~57%), serta susut kulit/biji pada buah & sayur (`B01`–`B07`, `S01`–`S08`).
   - **Bahan Sekunder Resep**: ikan teri pada `K08`, kentang pada `H06`, telur/tepung pengikat pada `H07`/`N05`/`N08`, ayam suwir & bakso pada `S02`/`S04`.

### C. Sumber Data Ilmiah Skor DIAAS (Kolom 14)
1. **18 Item Sesuai Literatur Primer (Sel Putih di Excel)**:
   - **FAO/WHO (2013)**, *"Dietary protein quality evaluation in human nutrition"*, FAO Food and Nutrition Paper No. 92 (metode baku DIAAS & susu).
   - **Mathai, Liu, & Stein (2017)**, *British Journal of Nutrition* 117(4):490–499, DOI `10.1017/S0007114517000125` (Susu `1,18`; Protein kedelai/tahu/tempe `0,84–0,91`).
   - **Marinangeli & House (2017)**, *Nutrition Reviews* 75(8):658–667, DOI `10.1093/nutrit/nux025` & **Alotaibi dkk. (2026)**, *Food Chemistry* 520, DOI `10.1016/j.foodchem.2026.149734` (Daging ayam `1,08–1,10`).
   - **Bailey, Mathai, Berg, & Stein (2020)**, *British Journal of Nutrition* 124(1):14–22, DOI `10.1017/S0007114520000641` (Daging sapi `1,11–1,21` -> `H07 = 1,15`).
   - **Herreman dkk. (2020)**, *Food Science & Nutrition* 8(10):5379–5391, DOI `10.1002/fsn3.1809` (Beras/jagung `0,47–0,64`; Kedelai `0,91`).
   - **Fanelli, Martins, & Stein (2024)**, *Journal of Nutritional Science* 13:e68, DOI `10.1017/jns.2024.71` (Telur ayam `1,14–1,18`).
2. **24 Item Estimasi Terstruktur (Sel Kuning `#FFF2CC` & Sheet `Catatan_Estimasi`)**:
   - **Ikan & Jeroan (`1,08–1,18`)**: Estimasi berdasar **Shaheen dkk. (2016)**, *Food Chemistry* 213:83–89, DOI `10.1016/j.foodchem.2016.06.057` (ikan air tawar `1,00–1,06`) & **Hodgkinson dkk. (2025)**, *The Journal of Nutrition* 155(10):3384–3400, DOI `10.1016/j.tjnut.2025.08.004` (daya cerna ileal sejati ikan 95,9–98,0%).
   - **Sayur & Buah (`0,45–0,68`)**: FAO mengecualikan sayur/buah berprotein rendah (`0,3–2,4 g`) dari uji bioassay ileal resmi, sehingga diberi estimasi proporsional nabati kelas rendah–sedang (dampak ke $P_{\text{diaas}}$ harian `< 0,35 g`).
   - **Hidangan Campuran (`K08`, `H10`, `N05`, `N08`, `S02`, `S04`, `S08`)**: Rata-rata tertimbang antara komponen protein hewani dan nabati penyusunnya.

### D. Rincian Sumber per Baris (42 Menu di `dataset_mbg_revisi.xlsx`)

| Kode | Nama Hidangan | Berat (g) | Harga (Rp) | DIAAS | Rincian Sumber (Gizi, Harga, DIAAS) |
|---|---|---:|---:|---:|---|
| `K01` | Nasi Putih Pulen | 150 | 900 | 0.60 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Bapanas Live (Solo); DIAAS: FAO (2013); Herreman dkk. (2020); Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `K02` | Nasi Merah Pulen | 150 | 1,600 | 0.64 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Pemda .go.id (malangkota/jogjaprov); DIAAS: FAO (2013); Herreman dkk. (2020); Revisi: label non-organik sesuai acuan harga Rp25.000/kg; Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `K03` | Nasi Kuning Gurih | 150 | 900 | 0.60 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Bapanas Live (Solo); DIAAS: FAO (2013); Herreman dkk. (2020); Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `K04` | Nasi Uduk Betawi | 150 | 900 | 0.60 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Bapanas Live (Solo); DIAAS: FAO (2013); Herreman dkk. (2020); Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `K05` | Kentang Panggang Wedges | 150 | 2,500 | 0.72 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: SISKAPERBAPO Live (Jatim); DIAAS: Estimasi umbi kentang (berdasar DIAAS kentang); Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `K06` | Bihun Jagung Goreng | 120 | 1,200 | 0.58 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Ritel Online (Tokopedia/Blibli); DIAAS: Estimasi olahan jagung/serealia (Herreman 2020); Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `K07` | Jagung Manis Pipil Rebus | 120 | 1,500 | 0.55 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Pemda .go.id (cimahikota.go.id); DIAAS: FAO (2013); Herreman dkk. (2020); Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `K08` | Nasi Liwet Teri Daun Jeruk | 150 | 1,400 | 0.75 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Bapanas Live (Solo); DIAAS: Estimasi komposit beras + ikan teri; Revisi HPP: +Rp500 ikan teri (komponen sekunder BOM); Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `H01` | Ayam Goreng Ungkep Kuning | 85 | 5,000 | 1.10 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Bapanas Live (Solo); DIAAS: Marinangeli & House (2017); Alotaibi dkk. (2026); Revisi BDD: 145g karkas ayam mentah (BDD ~58%) -> 85g matang; Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `H02` | Telur Dadar Sayur Tebal | 85 | 2,400 | 1.15 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Bapanas Live (Solo); DIAAS: Fanelli, Martins & Stein (2024); Revisi porsi: ~1.6 butir telur (100g kotor -> 85g matang); Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `H03` | Telur Balado Butir | 85 | 2,400 | 1.14 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Bapanas Live (Solo); DIAAS: Fanelli, Martins & Stein (2024); Revisi porsi: ~1.6 butir telur (100g kotor -> 85g matang); Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `H04` | Ikan Kembung Goreng Kunyit | 80 | 4,600 | 1.15 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Bapanas Live (Solo Raya); DIAAS: Estimasi optimis berdasar Shaheen (2016) & Hodgkinson (2025); Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `H05` | Ikan Lele Bakar Manis | 85 | 3,900 | 1.08 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Pemda & Katalog (inaproc.id/pemda); DIAAS: Estimasi berdasar Shaheen (2016) & Hodgkinson (2025); Revisi BDD: 150g lele utuh mentah (BDD ~57%) -> 85g daging matang; Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `H06` | Semur Ayam Fillet Kentang | 120 | 5,200 | 1.08 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Bapanas Live (Solo); DIAAS: Marinangeli & House (2017); Revisi BOM: basis fillet dada Rp45.000/kg (~105g mentah -> 75g matang) + 45g kentang; Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `H07` | Rolade Daging Sapi Kukus | 80 | 7,100 | 1.15 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Bapanas Live (Solo); DIAAS: Bailey dkk. (2020); Revisi gizi/BOM: 45g sapi + pengikat telur/tepung (~35g) -> 80g matang, protein disesuaikan; Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `H08` | Ikan Tongkol Suwir Balado | 75 | 3,700 | 1.12 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Bapanas Live (Solo Raya); DIAAS: Estimasi optimis berdasar Shaheen (2016) & Hodgkinson (2025); Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `H09` | Hati Ayam Ungkep Bumbu Kuning | 70 | 2,200 | 1.18 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Pemda .go.id (jemberkab/bpk.go.id); DIAAS: Ekstrapolasi jeroan unggas (Hodgkinson 2025); Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `H10` | Nuget Ayam Sayur Homemade | 90 | 3,100 | 1.05 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Bapanas Live (Solo); DIAAS: Estimasi komposit ayam + tepung/sayur; Revisi porsi: naik ke 90g matang (padat daging ayam); Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `N01` | Tempe Orek Manis Kering | 40 | 600 | 0.88 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Pemda .go.id (cimahikota/semarangkab); DIAAS: Mathai dkk. (2017); Herreman dkk. (2020); Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `N02` | Tahu Bacem Legit | 50 | 700 | 0.90 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Pemda .go.id (wonosobokab/slemankab); DIAAS: Mathai dkk. (2017); Herreman dkk. (2020); Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `N03` | Tempe Mendoan Daun Bawang | 45 | 600 | 0.86 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Pemda .go.id (cimahikota/semarangkab); DIAAS: Mathai dkk. (2017); Herreman dkk. (2020); Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `N04` | Tahu Goreng Kunyit Gurih | 50 | 700 | 0.91 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Pemda .go.id (wonosobokab/slemankab); DIAAS: Mathai dkk. (2017); Herreman dkk. (2020); Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `N05` | Perkedel Tahu Telur Gurih | 45 | 800 | 0.94 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Pemda .go.id (wonosobokab/slemankab); DIAAS: Estimasi komposit tahu + telur; Revisi HPP: +Rp200 komponen telur pengikat; Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `N06` | Tempe Bakar Bumbu Rujak | 40 | 600 | 0.89 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Pemda .go.id (cimahikota/semarangkab); DIAAS: Mathai dkk. (2017); Herreman dkk. (2020); Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `N07` | Tahu Isi Sayur Kukus | 50 | 700 | 0.87 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Pemda .go.id (wonosobokab/slemankab); DIAAS: Mathai dkk. (2017); Herreman dkk. (2020); Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `N08` | Bakwan Jagung Renyah | 50 | 900 | 0.65 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Survei Pasar Lokal (Solo); DIAAS: Estimasi komposit jagung/terigu + telur; Revisi HPP: +Rp200 komponen telur/tepung; Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `S01` | Sayur Bening Bayam Jagung | 100 | 1,900 | 0.65 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Ritel & Pemda (ulasan.co/cimahikota); DIAAS: Estimasi proporsional sayur (non-bioassay); Revisi BDD: +Rp300 susut siangan bayam (BDD ~71%); Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `S02` | Sop Wortel Buncis Ayam | 120 | 2,800 | 0.78 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: SISKAPERBAPO Live (Jatim); DIAAS: Estimasi komposit ayam + sayur; Revisi HPP: +Rp1.100 ayam suwir, buncis & BDD sayur; Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `S03` | Tumis Buncis Wortel Jagung | 80 | 1,700 | 0.68 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: SISKAPERBAPO Live (Jatim); DIAAS: Estimasi proporsional sayur (non-bioassay); Revisi BDD: +Rp200 susut siangan buncis/wortel; Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `S04` | Capcay Sayur Bakso Ayam | 100 | 2,200 | 0.82 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Survei Pasar Lokal (Solo); DIAAS: Estimasi komposit bakso ayam + sayur; Revisi HPP/BDD: +Rp300 BDD sayur & bakso ayam; Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `S05` | Sayur Asem Segar Labu Jagung | 120 | 1,400 | 0.62 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Survei Pasar Lokal (Solo); DIAAS: Estimasi proporsional sayur (non-bioassay); Revisi BDD: +Rp200 susut kupas sayuran sayur asem; Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `S06` | Sayur Lodeh Labu Siam Wortel | 110 | 1,400 | 0.65 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Pemda .go.id (jatengprov.go.id); DIAAS: Estimasi proporsional sayur (non-bioassay); Revisi BDD: +Rp200 susut kupas labu siam/wortel; Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `S07` | Tumis Kangkung Saus Tiram | 80 | 1,700 | 0.64 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Ritel Online (ulasan.co); DIAAS: Estimasi proporsional sayur (non-bioassay); Revisi BDD: +Rp300 susut siangan kangkung (BDD ~65-70%); Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `S08` | Tumis Labu Siam Tempe | 85 | 1,100 | 0.70 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Pemda .go.id (jatengprov/cimahikota); DIAAS: Estimasi komposit labu siam + tempe; Revisi BDD: +Rp200 susut kupas labu siam; Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `B01` | Pisang Cavendish Segar | 100 | 3,500 | 0.52 | Gizi: USDA Banana raw / estimasi porsi; Harga: Survei Pasar & Ritel (Solo); DIAAS: Estimasi proporsional buah (non-bioassay); Revisi BDD: pisang utuh ~140g (BDD ~72%) -> 100g bersih; Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `B02` | Jeruk Manis Medan | 100 | 3,200 | 0.50 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Pemda .go.id (slemankab.go.id); DIAAS: Estimasi proporsional buah (non-bioassay); Revisi BDD: jeruk utuh ~140g (BDD ~72%) -> 100g bersih; Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `B03` | Pepaya Potong Manis | 120 | 1,700 | 0.50 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Ritel & Pasar (pasarpakuanjaya); DIAAS: Estimasi proporsional buah (non-bioassay); Revisi BDD: pepaya utuh ~160g (BDD ~75%) -> 120g bersih; Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `B04` | Semangka Merah Segar | 150 | 3,000 | 0.48 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Pemda .go.id (acehbaratdayakab.go.id); DIAAS: Estimasi proporsional buah (non-bioassay); Revisi BDD: semangka utuh ~285g (BDD ~53%) -> 150g bersih; Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `B05` | Susu UHT Putih MBG 125ml | 125 | 3,500 | 1.18 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Ritel Nasional (Indomaret/Alfamart); DIAAS: Mathai dkk. (2017); FAO (2013); Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `B06` | Apel Malang Segar | 90 | 3,100 | 0.45 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Ritel Online (tokopedia.com); DIAAS: Estimasi proporsional buah (non-bioassay); Revisi BDD: apel utuh ~105g (BDD ~85%) -> 90g bersih; Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `B07` | Melon Manis Segar | 120 | 3,100 | 0.48 | Gizi: TKPI Kemenkes RI (panganku.org) & estimasi porsi masakan; Harga: Pasar Lokal Solo/Jateng (Rp15.000/kg); DIAAS: Estimasi proporsional buah (non-bioassay); Revisi BDD: melon utuh ~205g (BDD ~58%) -> 120g bersih; Basis HPP: Bahan murni (BDD+sekunder, tanpa pos olah operasional BGN) |
| `B08` | Susu Kedelai Nobo 180ml | 180 | 3,500 | 0.89 | Gizi: Label Nobo Soy Milk 180ml (OpenFoodFacts/MyNetDiary); Harga: Ritel/Grosir Nobo 180ml (Rp3.500); DIAAS: Mathai dkk. (2017); Herreman dkk. (2020) |
---

## 4. Cara Kerja Dataset di Algoritma NSGA-II

### A. Representasi Kromosom
Siklus menu 10 hari sekolah (Senin–Jumat × 2 pekan) direpresentasikan sebagai matriks integer $X \in \mathbb{Z}^{10 \times 5}$:
- Baris $d \in [0..9]$ = hari ke-1 sampai hari ke-10.
- Kolom $c \in [0..4]$ = indeks hidangan dalam kategori `[Karbohidrat, Lauk Hewani, Lauk Nabati, Sayur, Buah/Susu]`.
- Ruang pencarian per hari = $8 \times 10 \times 8 \times 8 \times 8 = 40.960$ kombinasi menu.
- Ruang pencarian jadwal 10 hari = $40.960^{10} \approx 1{,}28 \times 10^{46}$ kemungkinan jadwal.

### B. 3 Fungsi Objektif yang Dioptimasi Bersamaan
1. **$f_1$ — Minimasi Biaya Bahan Harian**:
   $$\text{Biaya}_d = \sum_{c=0}^{4} \text{harga\_rp}(X[d, c]), \quad f_1 = \overline{\text{Biaya}} + 3 \sum_{d=0}^{9} \max(0, \text{Biaya}_d - 10.000)$$
2. **$f_2$ — Maksimasi Kualitas Nutrisi & Bioavailabilitas DIAAS** (dinegasikan untuk minimasi):
   - Kalori: target `550–650 kkal`
   - Protein total: `≥ 20 g` dan Protein DIAAS efektif $P_{\text{diaas}} = \sum (P_{\text{total}} \times \text{diaas\_score}) \ge 18\text{ g}$
   - Rasio protein hewani: $\frac{\sum P_{\text{hewani}}}{\sum P_{\text{total}}} \ge 60\%$
   - Zat Besi (Fe): `≥ 3,5 mg` dan Kalsium (Ca): `≥ 200 mg`
3. **$f_3$ — Maksimasi Variasi PPH & Anti-Kebosanan** (dinegasikan untuk minimasi):
   - Menambah skor dari jumlah item unik per kategori selama 10 hari.
   - Memberi penalti pengulangan (*sliding window*): Lauk Hewani (`-18`) & Sayur (`-12`) jika berulang dalam 3 hari (`d-1` atau `d-2`); Nabati (`-6`), Karbohidrat (`-4`), Buah/Susu (`-4`) jika berulang di hari berurutan (`d-1`).
