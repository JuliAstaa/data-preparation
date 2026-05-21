# Data Preparation — Vehicle Rental Dataset (Bali)

Semester 4 · Data Analysis Assignment  
Dataset: rental kendaraan berbasis Bali — 4 tabel relasional

---

## Struktur Dataset

| File | Baris (raw) | Kolom | Deskripsi |
|---|---|---|---|
| `datasets/cabang.csv` | 13 | 10 | Cabang operasional |
| `datasets/kendaraan.csv` | 255 | 15 | Armada kendaraan |
| `datasets/pelanggan.csv` | 805 | 10 | Data pelanggan |
| `datasets/transaksi_sewa.csv` | 8.006 | 18 | Transaksi sewa |

Relasi antar tabel:

```
transaksi_sewa
  ├── customer_id  →  pelanggan.customer_id
  ├── vehicle_id   →  kendaraan.vehicle_id
  ├── branch_ambil_id  →  cabang.branch_id
  └── branch_kembali_id  →  cabang.branch_id

kendaraan
  └── branch_id  →  cabang.branch_id
```

---

## Setup

```powershell
# Buat dan aktifkan virtual environment
python -m venv venv
.\venv\Scripts\Activate.ps1

# Install dependencies
pip install -r requirements.txt

# Jalankan JupyterLab
jupyter lab
```

Buka `data-preparation.ipynb` dan jalankan semua sel secara berurutan.

---

## Alur Notebook

```
1. Data Overview        →  load CSV, shape, info, describe
2. Isu Kualitas Data    →  deteksi semua masalah data
3. Visualisasi EDA      →  chart distribusi, missing, outlier
4. Data Preparation     →  cleaning step-by-step
5. Rekonstruksi Data    →  join 4 tabel → master_table.csv
```

---

## Isu Kualitas Data yang Ditemukan

| Isu | Temuan |
|---|---|
| Missing value | Tersebar di semua tabel; terbanyak di transaksi (`catatan` 1.167, `metode_booking` 1.034) |
| Duplikasi baris penuh | Kendaraan 1, Pelanggan 1, Transaksi 4 |
| Duplikasi ID (PK) | `branch_id` 1, `vehicle_id` 1, `customer_id` 1, `transaction_id` 6 |
| Format tanggal tidak konsisten | 5 format berbeda: `YYYY-MM-DD`, `DD-MM-YYYY`, `DD/MM/YYYY`, `YYYY/MM/DD`, `DD-Mon-YYYY` |
| Tanggal tidak valid | `tanggal_lahir` 2029, transaksi tahun 2027 |
| Nilai numerik tidak wajar | `tarif_harian` −100.000, `rating_google` 6.1, `longitude` 999 |
| Nilai transaksi negatif/nol | 75 baris `harga_harian ≤ 0`, 72 baris `total_bayar ≤ 0` |
| `km_akhir < km_awal` | 85 transaksi |
| `tanggal_selesai < tanggal_mulai` | 172 transaksi |
| Penulisan kategori tidak konsisten | Hampir semua kolom kategorikal punya 3–12 variasi penulisan |
| Orphan foreign key | `branch_ambil_id` 768, `branch_kembali_id` 674, `customer_id` 87, `vehicle_id` 69 |

---

## Hasil Setelah Cleaning

| File | Baris | Kolom | Keterangan |
|---|---|---|---|
| `cabang_clean.csv` | 12 | 10 | −1 duplikat |
| `kendaraan_clean.csv` | 249 | 15 | −6 duplikat/invalid |
| `pelanggan_clean.csv` | 804 | 10 | −1 duplikat |
| `transaksi_clean.csv` | 7.475 | 18 | −531 baris bermasalah |
| `master_table.csv` | 7.475 | 58 | Left join semua tabel |

---

## Stack

`pandas` · `numpy` · `matplotlib` · `seaborn` · `plotly` · `scikit-learn`
