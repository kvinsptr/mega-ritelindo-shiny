    # Mega Ritelindo – R Shiny Dashboard

Aplikasi **R Shiny** sederhana untuk menganalisis performa penjualan **Q4 2025** pada perusahaan ritel multinasional **Mega Ritelindo** menggunakan data dummy.

Aplikasi ini memungkinkan pengguna membandingkan **Total Penjualan** dan **Margin Keuntungan** antar **Kategori Produk** dan **Lokasi** secara interaktif.

---

## 📊 Fitur Aplikasi
- Filter lokasi menggunakan **Checkbox Group** (Jakarta, Surabaya, Bandung)
- Pemilihan metrik menggunakan **Radio Button**
  - Total Penjualan (Rp Juta)
  - Margin Keuntungan (%)
- Visualisasi **Grouped Bar Chart**
- Grafik bersifat **responsif** terhadap input pengguna

---

## 🗂️ Data yang Digunakan
Data dummy penjualan Q4 2025 dengan variabel:
- Tanggal
- Lokasi
- Kategori Produk
- Total Penjualan
- Margin Keuntungan

---

## ⚙️ Package yang Digunakan
Pastikan package berikut sudah ter-install:

```r
install.packages(c("shiny", "ggplot2", "dplyr", "tibble"))
