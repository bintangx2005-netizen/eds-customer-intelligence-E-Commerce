# Kamus Data (skema `dw`)

Pemilik domain: lihat bagian 10 Dokumen Desain Sistem. Kunci pengganti (`*_key`) dibuat ulang setiap eksekusi.

## fact_order_item (grain: satu item pesanan; PK order_id, order_item_id)
| Kolom | Arti | Sumber |
|---|---|---|
| order_id, order_item_id | Kunci bisnis item | Olist order_items |
| customer_key, seller_key, product_key | Kunci ke dimensi | dim_* |
| purchase_date_key, delivered_date_key | Tanggal beli / tiba (YYYYMMDD) | Olist orders |
| state_key | Negara bagian pelanggan | dim_state |
| price, freight_value | Harga barang, ongkos kirim | Olist order_items |
| delay_days | Tanggal tiba - tanggal estimasi (hari); positif = terlambat | Turunan |
| is_late | delay_days > 0 | Turunan |
| max_rain_in_transit_mm | Hujan harian maksimum di negara bagian pelanggan antara serah ke kurir dan tiba | Open-Meteo, turunan |
| order_status | Status pesanan | Olist orders |

## fact_review (grain: satu ulasan; PK review_id)
| Kolom | Arti | Sumber |
|---|---|---|
| review_id, order_id | Kunci ulasan dan pesanan | Olist order_reviews |
| review_date, score | Tanggal dan skor 1-5 | Olist order_reviews |
| sentiment | Label sentimen dari kamus; `tanpa_komentar` bila kosong | Turunan (config/lexicon.toml) |
| topik_pengiriman, topik_kualitas, topik_tidak_sesuai, topik_layanan, topik_kemasan | Bendera topik keluhan | Turunan |
| ada_komentar, comment | Penanda dan teks komentar (dapat berisi data pribadi) | Olist order_reviews |

## Dimensi
| Tabel | Kolom | Catatan |
|---|---|---|
| dim_state (PK state_key) | uf, state_name, region | 27 negara bagian |
| dim_date (PK date_key) | date, year, month, day_of_week | 2016-01-01 s.d. 2018-12-31 |
| dim_customer (PK customer_key) | customer_id, customer_unique_id, zip_prefix, state_key | |
| dim_seller (PK seller_key) | seller_id, zip_prefix, state_key, via_funnel, business_segment, lead_type, lead_origin | Atribut funnel dari Marketing Funnel |
| dim_product (PK product_key) | product_id, category_pt, category_en, weight_g | |
| dim_weather (PK state_key, date_key) | precipitation_mm, temp_max_c, is_heavy_rain | Ambang di config/settings.toml |

## View
v_order (per pesanan), v_order_review (v_order + rata-rata skor), v_seller_perf (per penjual), v_review_topic (ulasan per topik).
