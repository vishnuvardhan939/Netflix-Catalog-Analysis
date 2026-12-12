# 🎬 Netflix Catalog Analysis | Python & Power BI

An end-to-end analytics project on the Netflix Titles dataset (**8,807 movies and TV shows**). Python (Pandas) cleans the data, and Power BI turns it into an interactive dashboard that shows what is in Netflix's catalog and how it grew.

![Netflix Power BI Dashboard](https://github.com/vishnuvardhan939/Netflix-Catalog-Analysis/blob/dbd92ebe17f1f98b9b31f0809315e55cdd9c2a60/images/dashboard_screenshot.png)

---

## 📌 Business Problem

A content or strategy team wants to understand the make-up of Netflix's library: **what types of titles it holds, where they come from, which genres dominate, and when titles were added**, so it can spot patterns in how the catalog was built.

---

## 🔍 Key Findings

- **Catalog mix:** Movies make up **6,131 titles (69.62%)** and TV shows **2,676 (30.38%)**, so about 7 in 10 titles are movies.
- **Release years:** Release counts rose sharply after 2015 and peaked in **2018 with 1,147 titles**.
- **Monthly additions:** **July** had the most additions (**827 titles**) and **February** the fewest (**563**), so July saw about **47% more** additions than February.
- **Countries:** The **United States** contributed the most titles, followed by **India (972 titles)** and the **United Kingdom**. **831 titles** had no country listed.
- **Genres:** The top genre groups were *Dramas, International Movies* (362), *Documentaries* (359) and *Stand-Up Comedy* (334).
- **Maturity ratings:** **TV-MA and TV-14 together make up about 60.9%** of the catalog, so most content targets teens and adults.

*Country and genre fields hold several comma-separated values, so counts depend on how they are grouped. Findings describe this dataset only and do not prove cause.*

---

## 💡 Business Insights

- **Movie-heavy library:** With about 70% movies, the catalog leans toward films over series.
- **Growth in recent releases:** The jump after 2015 shows the library is weighted toward recent content.
- **Seasonal pattern:** Additions peak in the summer (July) and dip in February, which could guide release planning.
- **Geographic spread:** India's strong presence shows content is not limited to the US.
- **Audience focus:** The TV-MA and TV-14 share shows a focus on mature and teen audiences.

---

## 🎯 Project Objectives

- Analyze the split between movies and TV shows.
- Study release trends across years and monthly additions.
- Find the leading countries, genres and maturity ratings.
- Clean and prepare the data using Python and Pandas.
- Build an interactive Power BI dashboard.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python 3 | Data cleaning and preprocessing |
| Pandas | Data manipulation and transformation |
| Power BI Desktop | Interactive dashboard |
| DAX | Dashboard measures and calculations |
| CSV | Raw and cleaned data storage |

---

## 📂 Dataset

- **Dataset:** Netflix Titles (public dataset)
- **Records:** 8,807
- **Columns:** 12
- **Content types:** Movies and TV Shows
- **Release years:** 1925–2021
- **Added to Netflix:** January 2008 – September 2021
- **Raw file:** `data/netflix_titles.csv`
- **Cleaned file:** `data/cleaned_netflix_dataset.csv`

### Key Columns

| Column | Description |
|---|---|
| `show_id` | Unique catalog ID |
| `type` | Movie or TV Show |
| `title` | Title name |
| `director` | Director |
| `cast` | Cast members |
| `country` | Production country |
| `date_added` | Date added to Netflix |
| `release_year` | Original release year |
| `rating` | Maturity rating |
| `duration` | Movie length or number of seasons |
| `listed_in` | Genre or category |
| `description` | Short synopsis |

---

## 🔄 Project Workflow

### 1. Data Cleaning (`scripts/datasetcleaning.py`)

- Loaded the raw CSV into a Pandas DataFrame.
- Renamed columns to snake_case.
- Checked for and removed duplicate rows (found: [X]).
- Replaced missing text values with `Unknown`.
- Filled missing numeric values with the median.
- Trimmed extra spaces in text columns.
- Validated the result and saved the cleaned CSV.

**Result:** 8,807 records, 12 columns, 0 missing values.

### 2. Exploratory Data Analysis

- Compared movies and TV shows.
- Looked at release years, monthly additions, countries, genres and ratings.

### 3. Dashboard Development (`dashboard/Netflix_Dashboard.pbix`)

- Loaded the cleaned CSV into Power BI.
- Built KPI cards, charts and a title detail table.
- Added slicers and cross-filtering.
- Used a red and black Netflix-style theme.

---

## 📊 Dashboard Components

| Visualization | Purpose |
|---|---|
| Total Shows / Movies / TV Shows | KPI cards with total counts |
| Shows by Month | Monthly addition pattern |
| Shows by Type | Movies vs TV shows |
| Shows by Year | Release trends |
| Top 5 Countries | Leading content-producing countries |
| Shows by Genre | Popular categories |
| Title Detail Table | Individual title information |
| Slicers | Filter by date, type and country |

---

## 📁 Repository Structure

```text
Netflix-Catalog-Analysis/
├── data/
│   ├── netflix_titles.csv
│   └── cleaned_netflix_dataset.csv
├── scripts/
│   └── datasetcleaning.py
├── dashboard/
│   ├── Netflix_Dashboard.pbix
│   └── Netflix_Dashboard_Analysis_Report.pdf
├── images/
│   └── dashboard-preview.png
└── README.md
```

---

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/vishnuvardhan939/Netflix-Catalog-Analysis.git
   cd Netflix-Catalog-Analysis
   ```
2. Install Pandas:
   ```bash
   pip install pandas
   ```
3. Run the cleaning script from the project folder:
   ```bash
   python scripts/datasetcleaning.py
   ```
   If the script has file paths from your own computer, change them to `data/netflix_titles.csv` (input) and `data/cleaned_netflix_dataset.csv` (output).
4. Open `dashboard/Netflix_Dashboard.pbix` in Power BI Desktop.
5. If Power BI asks for the data source, point it to `data/cleaned_netflix_dataset.csv`.

---

## ⚠️ Limitations

- The data ends on September 25, 2021, so it doesn't show today's catalog.
- Missing values were set to `Unknown` and not filled from other sources.
- Country and genre columns hold several values per row.
- There is no viewership, subscriber or revenue data.
- The analysis describes historical patterns and does not show causes.

---

## 🔮 Future Improvements

- Split the country, genre, cast and director columns into separate rows.
- Add movie-duration and TV-season analysis.
- Add a maturity-rating page to the dashboard.
- Add drill-through pages for countries, genres and titles.
- Publish the dashboard online so it can be viewed without Power BI Desktop.

---

## 📄 Project Report

[📑 View Netflix Dashboard Analysis Report](dashboard/Netflix_Dashboard_Analysis_Report.pdf)

---

## 👨‍💻 Author

**Vishnu Vardhan Thumpera**
Aspiring Data Analyst | Python | Pandas | SQL | Power BI | Advanced Excel

- GitHub: [vishnuvardhan939](https://github.com/vishnuvardhan939)
- LinkedIn: [Connect with me](https://www.linkedin.com/in/vishnu-vardhan-426241433/)
