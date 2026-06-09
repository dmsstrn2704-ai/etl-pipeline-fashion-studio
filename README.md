# 🛒 ETL Pipeline — Fashion Studio

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-316192?logo=postgresql&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-13%2F13%20passed-brightgreen?logo=pytest)
![Coverage](https://img.shields.io/badge/Coverage-96%25-brightgreen)
![Status](https://img.shields.io/badge/Status-Complete-success)

ETL Pipeline yang mengekstrak data produk fashion dari website [Fashion Studio Dicoding](https://fashion-studio.dicoding.dev), melakukan pembersihan & transformasi data, lalu memuatnya ke CSV, PostgreSQL, dan Google Sheets secara otomatis.

---

## 📌 Highlights

| Metric | Hasil |
|---|---|
| Total data di-scrape | 1.000 produk (50 halaman) |
| Data bersih setelah transformasi | 867 produk |
| Unit test | ✅ 13/13 passed |
| Test coverage | 🟢 96% |

---

## 🔄 Alur ETL

```
Website Fashion Studio
        │
        ▼
  [ EXTRACT ]  ── BeautifulSoup4 + Requests
        │           scraping 50 halaman
        ▼
  [ TRANSFORM ] ── Pandas
        │           cleaning, normalisasi harga (USD→IDR),
        │           hapus duplikat & data tidak valid
        ▼
  [ LOAD ] ────── CSV / PostgreSQL / Google Sheets
```

---

## 🛠️ Teknologi

- **Python 3.x** — bahasa utama
- **BeautifulSoup4 + Requests** — web scraping
- **Pandas** — transformasi & pembersihan data
- **SQLAlchemy + PostgreSQL** — penyimpanan database relasional
- **Google Sheets API** — penyimpanan spreadsheet online
- **Pytest + Coverage** — unit testing & code coverage

---

## 📁 Struktur Project

```
etl-pipeline/
├── utils/
│   ├── extract.py        # Scraping data dari website
│   ├── transform.py      # Pembersihan & transformasi data
│   └── load.py           # Simpan ke CSV, PostgreSQL, Google Sheets
├── tests/
│   ├── test_extract.py
│   ├── test_transform.py
│   └── test_load.py
├── main.py               # Entry point utama
├── requirements.txt
└── products.csv          # Output hasil ETL
```

---

## ⚙️ Instalasi

```bash
# 1. Clone repository
git clone https://github.com/dmsstrn2704-ai/etl-pipeline-fashion-studio.git
cd etl-pipeline-fashion-studio/etl-pipeline

# 2. Install dependencies
pip install -r requirements.txt
```

**Setup PostgreSQL:**
- Buat database bernama `products`
- Update `DB_URL` di `main.py` sesuai kredensial kamu

**Setup Google Sheets API:**
- Buat project di [Google Cloud Console](https://console.cloud.google.com/)
- Aktifkan Google Sheets API
- Download credentials JSON → rename ke `google-sheets-api.json`
- Update `SPREADSHEET_ID` di `main.py`

---

## 🚀 Cara Menjalankan

```bash
# Jalankan pipeline
python main.py

# Jalankan unit test
python -m pytest tests -v

# Cek test coverage
coverage run -m pytest tests
coverage report
```

---

## 📊 Output

Data hasil ETL tersedia di:
- 📄 `products.csv` — file lokal
- 🗄️ PostgreSQL database `products`
- 📋 [Google Sheets](https://docs.google.com/spreadsheets/d/17QfZUcQw3peDny1z9W0k8FI85l24Fi16oCvMd9MGYLU)

---

## 👨‍💻 Author

**Dimas Satria**
- GitHub: [@dmsstrn2704-ai](https://github.com/dmsstrn2704-ai)
