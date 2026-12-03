# Analisis-Pengiriman-Pesawat-Aribus-pada-Tahun-2025

Proyek analisis data dan pembuatan *dashboard* dengan menggunakan **Power Query**, **DAX**, dan **Power BI** dari data pengiriman pesawat Airbus pada tahun 2025.

## Dashboard Preview
![Dashboard Preview](.png)

## Key Insights
- **Ketimpangan Wilayah:** Terdapat ketimpangan jumlah perpustakaan terakreditasi antara Kabupaten Pangandaran dan Kota Bandung, yaitu 300 perpustakaan dengan rasio ketimpangan sebesar 17,67.
- **Dominasi Jenis Perpustakaan:** Perpustakaan sekolah mendominasi sebaran perpustakaan terakreditasi di Jawa Barat.
- **Status Akreditasi:** Perpustakaan terakreditasi dengan predikat A hanya sebesar 11,3% dari total keseluruhan, sedangkan predikat C mendominasi sebaran.

## Tools & Features Used
- **Power Query:** Menggabungkan dan membersihkan data tahunan (`2023`–`2025`) secara otomatis.
- **Pivot Table & Slicer:** Agregasi berdasarkan kabupaten/kota dan predikat akreditasi.
- **Data Visualization:** Bar chart perbandingan peringkat daerah dan donut chart komposisi jenis perpustakaan.

## Repository Structure
- `Analysis3.xlsx` — File utama berisi query Power Query, Pivot Table, dan Dashboard.
- `Analysis3.png` — Tampilan statis dashboard.
- `dataset/` — Data mentah tahunan Perpustakaan Jawa Barat (2023–2025).
