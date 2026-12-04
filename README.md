# Analisis-Pengiriman-Pesawat-Airbus-pada-Tahun-2025

Proyek analisis data dan pembuatan *dashboard* dengan menggunakan **Power Query**, **DAX**, dan **Power BI** dari data pengiriman pesawat Airbus pada tahun 2025.

## Dashboard Preview
![Dashboard Preview](BI1_Airbus.png)

## Key Insights
- **Perbandingan Single Aisle dan Widebody yang dikirim:** Pesawat berlorong tunggal (single aisle) mendominasi pengiriman tahun 2025, yaitu sebanyak 700 unit dari 793 unit pesawat yang dikirim.
- **Kawasan pasar yang menerima pengiriman pesawat dengan jumlah tertinggi:** Kawasan Asia Pacific menerima 287 unit atau sekitar 36% dari 793 unit pesawat yang dikirim.
- **Trend pengiriman pesawat tahun 2025:** Trend pengiriman pesawat pada tahun 2025 cenderung meningkat setiap bulannya dengan lonjakan tertinggi terjadi pada Bulan Desember.
- **Model pesawat yang mendominasi pada periode pengiriman tahun 2025:** Model pesawat A321neo mendominasi pengiriman pesawat tahun 2025 yang mencapai 387 unit.
- **10 pelanggan teratas yang menerima kiriman pesawat pada tahun 2025:** Maskapai IndiGo yang berasal dari kawasan Asia Pacific, tepatnya India, menerima 55 unit pesawat.

## Tools & Features Used
- **Power Query:** Menggabungkan dan membersihkan data tahunan (`2023`–`2025`) secara otomatis.
- **Pivot Table & Slicer:** Agregasi berdasarkan kabupaten/kota dan predikat akreditasi.
- **Data Visualization:** Bar chart perbandingan peringkat daerah dan donut chart komposisi jenis perpustakaan.

## Repository Structure
- `airbus-commercial-2025.xlsx` — Data mentah orders and deliveries pesawat Airbus pada tahun 2025.
- `BI1_Airbus.png` — Tampilan statis dashboard.
- `Airbus Commercial 2025.pbix` — File utama berisi query Power Query, DAX, dan Dashboard..
