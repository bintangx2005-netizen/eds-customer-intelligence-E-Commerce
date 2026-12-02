# Customer Intelligence E-Commerce (Olist)

Proyek akhir **Enterprise Data System (EDS)** · Adrian Bintang Saputra (24.K1.0036), Teknik Informatika

Sistem data end-to-end yang menggabungkan tiga sumber, mengukur kualitas data sebelum dan sesudah pembersihan, membangun data warehouse bintang di PostgreSQL, dan menyajikannya di dashboard Streamlit.

| Sumber | Isi |
|---|---|
| [Olist Brazilian E-Commerce](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) | 9 tabel transaksi: pesanan, item, pembayaran, ulasan, pelanggan, penjual, produk, geolokasi |
| [Olist Marketing Funnel](https://www.kaggle.com/datasets/olistbr/marketing-funnel-olist) | calon penjual (MQL) dan penjual hasil funnel |
| [Open-Meteo](https://open-meteo.com/) | cuaca harian per negara bagian Brasil |

## Pertanyaan bisnis

1. Seberapa sering pesanan terlambat, dan di wilayah mana paling sering?
2. Apakah hujan lebat selama pengiriman berkaitan dengan keterlambatan?
3. Penjual mana yang perlu perhatian, dan apakah asal funnel pemasaran berpengaruh?
4. Keluhan apa yang paling banyak muncul pada ulasan bernilai rendah?
5. Seberapa baik kualitas data sumber, dan apa yang berubah setelah pembersihan?

## Temuan utama

Dari 98.658 pesanan yang dianalisis (semuanya bersifat **asosiasi, bukan sebab-akibat**):

- **6,77%** pesanan terlambat, terkonsentrasi di Nordeste (AL 21,41%, MA 17,43%).
- Pesanan yang melewati hujan lebat terlambat **23,71%**, dibanding **2,58%** pada hari kering.
- Rating rata-rata pesanan tepat waktu **4,17**; pesanan terlambat lebih dari tujuh hari hanya **1,70**.
- Pengiriman adalah topik keluhan terbanyak (4.742 ulasan negatif).
- Skor keunikan data naik dari **79,77** ke **100,0** setelah pembersihan; 3.902 baris bermasalah tersimpan di karantina, bukan dibuang.

## Arsitektur

```
data/raw/*.csv + cuaca JSON
        │
        ▼
   raw  (semua teks, + _source_file, _loaded_at)
        │
        ▼
 staging (bertipe; baris bermasalah → quarantine)
        │
        ▼
   dw   (star schema)  ──►  dashboard Streamlit
        
   dq          hasil 16 aturan kualitas per run_id
   quarantine  baris ditolak/ditandai beserta isi aslinya (JSON)
```

- **Pipeline** `python -m etl.run` mencatat 8 langkah di `dq.etl_run` dan bersifat idempotent: dijalankan ulang menghasilkan `dw` yang sama.
- **Kualitas data:** 16 aturan pada 4 dimensi (keunikan, kelengkapan, konsistensi, validitas). Tingkat *berat* dikarantina, *ringan* ditandai tetapi tetap dipakai, *info* tidak dihitung skor.
- **Data warehouse:** `fact_order_item`, `fact_review`; dimensi pelanggan, penjual, produk, tanggal, negara bagian, cuaca.
- **Fitur teks:** leksikon bahasa Portugis (`config/lexicon.toml`) dengan 5 topik: pengiriman, kualitas, tidak_sesuai, layanan, kemasan.

## Cara menjalankan (Docker)

1. Pasang Docker Desktop.
2. Unduh dataset dari Kaggle (perlu akun gratis) dan taruh **11 file CSV** di `data/raw/`:
   - Brazilian E-Commerce: 9 file
   - Marketing Funnel: `olist_closed_deals_dataset.csv`, `olist_marketing_qualified_leads_dataset.csv`
3. Jalankan:
   ```
   docker compose up --build
   ```
4. Buka http://localhost:8501 setelah layanan `etl` selesai.

Layanan `dashboard` baru berjalan setelah `etl` selesai tanpa galat. Data cuaca (27 file di `data/external/weather/`) diunduh otomatis dari Open-Meteo bila belum ada; manual: `python -m etl.fetch_weather`.

<details>
<summary>Jumlah baris kontrol (raw)</summary>

customers 99.441 · geolocation 1.000.163 · order_items 112.650 · payments 103.886 · reviews 99.224 · orders 99.441 · products 32.951 · sellers 3.095 · category_translation 71 · closed_deals 842 · mql 8.000

Angka ini dicetak juga di akhir log ETL. Bila berbeda, berkas CSV Anda tidak sama dengan yang kami pakai.
</details>

<details>
<summary>Tanpa Docker</summary>

```
python -m venv venv && venv\Scripts\activate      # Linux/Mac: source venv/bin/activate
pip install -r requirements.txt
# siapkan PostgreSQL 16 dengan user/db/password eds, lalu:
set EDS_DATABASE_URL=postgresql+psycopg2://eds:eds@localhost:5432/eds
python -m etl.run
set DASHBOARD_DATABASE_URL=postgresql+psycopg2://analyst:analyst@localhost:5432/eds
streamlit run dashboard/app.py
```
</details>

## Tata kelola akses

| Peran | Akses | Kata sandi bawaan |
|---|---|---|
| `analyst` | baca `dw` dan 4 view `dq` (dipakai dashboard) | `analyst` |
| `steward` | baca `raw`, `quarantine`, `dq`; hanya boleh mengubah status karantina | `steward` |
| `engineer` | semua | `engineer` |

Ganti lewat env `EDS_ANALYST_PASSWORD`, `EDS_STEWARD_PASSWORD`, `EDS_ENGINEER_PASSWORD`. Kata sandi bawaan hanya untuk demo lokal.

## Struktur repositori

```
etl/         pipeline (load raw, aturan DQ, staging, dw, peran)
sql/         skema, view dq, peran database
dashboard/   aplikasi Streamlit
config/      leksikon teks
tests/       pengujian pytest
docs/        proposal, dokumen desain, kamus data
data/        raw/ (CSV, tidak ikut repo) dan external/weather/
```

## Pengujian

```
pip install -r requirements-dev.txt
python -m pytest -q
```

Hasil terakhir: **55 tes lulus**. Pengujian memakai PostgreSQL lokal dan fixture kecil; alur Docker Compose sudah dijalankan penuh pada data asli di Windows dengan Docker Desktop.

## Dokumentasi

Proposal, Dokumen Desain Sistem, dan kamus data (`data_dictionary.md`, menjelaskan tiap tabel dan kolom `dw`) ada di folder `docs/`.

## Keterbatasan

- Analisis teks memakai leksikon, bukan model ML; akurasinya 64,5% pada skor polar, jadi sentimen dan topik hanya indikasi.
- Hujan diukur per negara bagian pelanggan, bukan per titik pengiriman.
- Skor U3 dan V4 dihitung per baris pada `raw` tetapi per kode pos pada tahap bersih, sehingga perbandingan sebelum/sesudahnya tidak setara langsung.
- Data historis, diproses batch tanpa aliran waktu nyata.

## Lisensi data

Data Olist berlisensi CC BY-NC-SA 4.0; Open-Meteo gratis untuk non-komersial.
