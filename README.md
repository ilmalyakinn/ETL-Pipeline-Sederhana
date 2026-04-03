# ETL Pipeline Sederhana - Fashion Studio

## 📌 Deskripsi Proyek
Proyek ini merupakan ETL pipeline sederhana untuk mengambil data produk fashion dari website [Fashion Studio](https://fashion-studio.dicoding.dev), membersihkan data hasil scraping, lalu menyimpannya ke tiga repositori data: CSV, Google Sheets, dan PostgreSQL.

Pipeline ini terdiri dari tiga tahap utama:
- Extract: mengambil data produk dari 50 halaman website
- Transform: membersihkan data, menghapus nilai invalid, null, dan duplikat, serta mengonversi harga ke Rupiah
- Load: menyimpan data bersih ke file CSV, Google Sheets, dan PostgreSQL

## 📁 Struktur Proyek
```text
ETL-Pipeline-Sederhana/
├── tests/
│   ├── test_extract.py
│   ├── test_load.py
│   ├── test_main.py
│   └── test_transform.py
├── utils/
│   ├── extract.py
│   ├── load.py
│   └── transform.py
├── .env.example
├── .gitignore
├── main.py
├── products.csv
└── requirements.txt
```

## ⚙️ Persyaratan Sistem
- Python 3.8+
- PostgreSQL
- Akses internet untuk scraping dan Google Sheets API
- Service account Google Sheets API (file JSON)

## 🚀 Cara Instalasi & Menjalankan Proyek

### 1. Clone Repository
```bash
git clone https://github.com/ilmalyakinn/ETL-Pipeline-Sederhana.git
cd ETL-Pipeline-Sederhana
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Konfigurasi Environment
- Salin `.env.example` menjadi `.env`
  ```bash
  cp .env.example .env
  ```
- Buka file `.env` dan isi semua variabel:
  ```env
  DB_HOST=localhost
  DB_PORT=5432
  DB_NAME=fashion_db
  DB_USER=postgres
  DB_PASSWORD=your_password
  SPREADSHEET_NAME=Fashion Studio Data
  GOOGLE_SHEETS_CREDENTIALS_FILE=google-sheets-api.json
  ```

### 4. Tambahkan File Kredensial Google Sheets
- Letakkan file `google-sheets-api.json` di root folder proyek
- File ini tidak disertakan di repository demi keamanan
- Cara mendapatkannya: buat service account di Google Cloud Console, aktifkan Google Sheets API dan Google Drive API, lalu download credentials JSON dan rename menjadi `google-sheets-api.json`

### 5. Setup Database PostgreSQL
- Buat database baru bernama `fashion_db`
- Pastikan kredensial di `.env` sudah sesuai

### 6. Jalankan Pipeline
```bash
python main.py
```

Output yang diharapkan:
- Google Sheets: [Spreadsheet Fashion Studio](https://docs.google.com/spreadsheets/d/1clWmrqBuj4otFj4IQz0WpufTiuZkbVlaSu9vOxEly0E/edit?gid=0#gid=0)
- Tahap extract: mengambil ~1000 data dari 50 halaman
- Tahap transform: membersihkan data menjadi ~867 baris bersih
- Tahap load: menyimpan ke CSV, Google Sheets, dan PostgreSQL
- Status akhir: `{'csv': True, 'google_sheets': True, 'postgresql': True}`

## 🧪 Menjalankan Unit Test
```bash
pytest tests/ --cov=utils --cov-report=term-missing
```

Output yang diharapkan:
- `30 passed`
- Coverage: `80%+`

## 📊 Hasil Output
- Jumlah data mentah: ~1000 baris
- Jumlah data bersih setelah transformasi: 867 baris
- File CSV: `products.csv`
- Google Sheets: [Spreadsheet Fashion Studio](https://docs.google.com/spreadsheets/d/1clWmrqBuj4otFj4IQz0WpufTiuZkbVlaSu9vOxEly0E/edit?gid=0#gid=0)
- Tabel PostgreSQL: `fashion_products`

## 🔐 Catatan Keamanan
- File `.env` tidak disertakan di repository
- File `google-sheets-api.json` tidak disertakan di repository
- Gunakan `.env.example` sebagai template konfigurasi
