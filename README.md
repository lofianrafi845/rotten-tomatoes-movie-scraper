# Rotten Tomatoes Web Scraper — Movies in Theaters

A lightweight Python web scraping pipeline using **`requests`**, **`BeautifulSoup4`**, and **`pandas`** to extract structured movie metadata from Rotten Tomatoes (*Movies in Theaters*).

---

## Overview

This notebook demonstrates automated multi-page HTML retrieval, DOM parsing, whitespace normalization, and tabular structuring of theatrical release data into a clean Pandas DataFrame.

### Extracted Fields

| Column | Description |
| :--- | :--- |
| `Titles` | Cleaned movie title |
| `Release Date` | Theatrical release date string |
| `Critics Score` | Rotten Tomatoes critics sentiment / score |

---

## Tech Stack

- **Language:** Python 3.10+
- **Scraping & Parsing:** `requests`, `beautifulsoup4`
- **Data Processing:** `pandas`
- **Environment:** Jupyter Notebook

---

## Project Structure

```text
rotten-tomatoes-movie-scraper/
├── scraping.ipynb   # Multi-page scraping & DataFrame cleaning notebook
├── .gitignore
└── README.md
```

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/lofianrafi845/rotten-tomatoes-movie-scraper.git
   cd rotten-tomatoes-movie-scraper
   ```

2. **Install dependencies**
   ```bash
   pip install requests beautifulsoup4 pandas jupyter
   ```

3. **Run the notebook**
   ```bash
   jupyter notebook scraping.ipynb
   ```

---

## Author & Note

- **Lofian Rafi Qurrotul Ain** (23031554221) — Data Science, Universitas Negeri Surabaya
- *Note: Built for academic learning purposes. Always review a website's `robots.txt` and Terms of Service before scraping.*
