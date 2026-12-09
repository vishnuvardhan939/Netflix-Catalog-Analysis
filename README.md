
# 🎬 Netflix Catalog Analysis | Python & Power BI

## 📊 Project Overview

This project is an end-to-end **Data Analytics project** that analyzes the Netflix Titles dataset containing **8,807 movies and TV shows**.

The project uses **Python (Pandas)** for data cleaning and preprocessing, followed by **Power BI** for interactive data visualization and insight generation.

The objective is to understand Netflix's content library by analyzing content types, release trends, monthly additions, country distribution, genres, and maturity ratings.

Through this project, raw data is transformed into a structured and analysis-ready dataset, helping uncover meaningful patterns in Netflix's content catalog.

---

## 🎯 Project Objectives

- Analyze the distribution of movies and TV shows on Netflix.
- Understand content release trends across different years.
- Identify monthly patterns in Netflix content additions.
- Explore the leading content-producing countries.
- Identify the most common genres and maturity ratings.
- Perform data cleaning and preprocessing using Python and Pandas.
- Develop an interactive Power BI dashboard to communicate insights.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python 3 | Data cleaning and preprocessing |
| Pandas | Data manipulation and transformation |
| Power BI Desktop | Interactive dashboard development |
| DAX | Dashboard calculations and measures |
| CSV | Raw and cleaned dataset storage |
| Jupyter Notebook / Python | Data exploration and analysis |

---

## 📂 Dataset Overview

- **Dataset:** Netflix Titles Dataset
- **Total Records:** 8,807
- **Total Columns:** 12
- **Content Types:** Movies and TV Shows
- **Release Period:** 1925–2021
- **Netflix Addition Period:** January 2008 – September 2021
- **Source:** Public Netflix Titles dataset

### Important Dataset Columns

| Column | Description |
|---|---|
| `show_id` | Unique catalog identifier |
| `type` | Movie or TV Show |
| `title` | Program name |
| `director` | Director name |
| `cast` | Cast members |
| `country` | Production country |
| `date_added` | Date the title was added to Netflix |
| `release_year` | Original release year |
| `rating` | Maturity classification |
| `duration` | Movie duration or TV show seasons |
| `listed_in` | Genre or category |
| `description` | Content synopsis |

---

## 🔄 Project Workflow

### 1. Data Collection

- Imported the original Netflix Titles CSV dataset.
- Examined the dataset structure and column names.
- Checked the number of records and attributes.
- Reviewed data types and missing values.

### 2. Data Cleaning Using Python & Pandas

Performed data cleaning using the Python script `datasetcleaning.py`.

The following operations were performed:

- Loaded the raw CSV dataset into a Pandas DataFrame.
- Standardized column names using snake_case.
- Identified and removed duplicate records.
- Handled missing text values by replacing them with `Unknown`.
- Handled missing numeric values using the median.
- Removed unnecessary leading and trailing whitespace.
- Validated the dataset after cleaning.
- Exported the cleaned dataset into a new CSV file.

**Final Cleaning Result:**

- Total Records: 8,807
- Total Columns: 12
- Missing Values: 0

### 3. Exploratory Data Analysis (EDA)

Analyzed the cleaned dataset to understand:

- Movie and TV show distribution.
- Content release trends by year.
- Monthly Netflix content additions.
- Country-wise content distribution.
- Genre-wise content distribution.
- Maturity rating distribution.

### 4. Dashboard Development

- Imported the cleaned CSV dataset into Power BI.
- Created KPI cards to summarize key metrics.
- Developed charts to identify content trends.
- Added interactive slicers for filtering.
- Designed a Netflix-themed dashboard using red and black colors.
- Enabled cross-filtering between dashboard visuals.

---

## 📸 Power BI Dashboard

### Netflix Catalog Analysis Dashboard

![Netflix Power BI Dashboard](https://github.com/vishnuvardhan939/Netflix-Catalog-Analysis/blob/4ce9bac8e3e6b4997f8c0999dbb12d3ddf2b0226/dashboard_screenshot.png)

**Dashboard Type:** Single-page interactive Power BI dashboard.

### Dashboard Components

| Visualization | Purpose |
|---|---|
| Total Shows | Display the total number of titles |
| Total Movies | Display the number of movies |
| Total TV Shows | Display the number of TV shows |
| Count of Shows by Month | Identify monthly content addition patterns |
| Count of Shows by Type | Compare movies and TV shows |
| Count of Shows by Year | Analyze content release trends |
| Top 5 Countries by Shows | Identify leading content-producing countries |
| Total Shows by Genre | Explore popular content categories |
| Title Detail Table | Display individual title information |
| Interactive Slicers | Filter by date, type, and country |

### Dashboard Design

- Netflix-inspired red and black theme.
- KPI cards for important metrics.
- Interactive dropdown slicers.
- Data labels for easier interpretation.
- Cross-filtering between visualizations.

---

## 🔍 Key Findings

The analysis highlighted the following insights:

### 1. Content Distribution

- Total titles: **8,807**
- Movies: **6,131 (69.62%)**
- TV Shows: **2,676 (30.38%)**

Movies represent approximately 70% of the Netflix catalog in this dataset.

### 2. Content Release Trends

- Content additions increased significantly after 2015.
- The highest release-year count was recorded in **2018, with 1,147 titles**.

### 3. Monthly Content Additions

- July recorded the highest number of additions, with **827 titles**.
- February recorded the lowest number, with **563 titles**.

### 4. Country Distribution

- The United States contributed the largest number of titles.
- India ranked among the leading countries, with **972 titles**.
- The United Kingdom was another major content-producing country.
- 831 titles had an unknown country value after cleaning.

### 5. Genre Distribution

The leading genre groups included:

- Dramas, International Movies – 362 titles.
- Documentaries – 359 titles.
- Stand-Up Comedy – 334 titles.

### 6. Maturity Ratings

TV-MA and TV-14 together represented approximately **60.9%** of the catalog.

*Note: Country and genre values can contain multiple comma-separated categories. Counts may differ depending on how these values are handled in the analysis.*

---

## 💡 Business Insights & Recommendations

- **Content Strategy:** The movie and TV show distribution can help understand the composition of the catalog.
- **Release Trends:** Historical release patterns can support content trend analysis.
- **Seasonal Analysis:** Monthly addition patterns can help identify periods with higher catalog additions.
- **Geographical Analysis:** Country-wise distribution can help understand the geographical diversity of content.
- **Genre Analysis:** Popular genre groups can provide insights into the composition of the content library.
- **Data-Driven Decisions:** Interactive dashboards make it easier to explore catalog information and identify patterns.

---

## 📁 Repository Structure

```text
Netflix-Catalog-Analysis/
│
├── images/
│   └── dashboard.png
│
├── netflix_titles.csv
├── cleaned_netflix_dataset.csv
├── datasetcleaning.py
├── Netfilx_Dashboard.pbix
├── Netflix_Dashboard_Analysis_Report.pdf
└── README.md
```

---

## 🚀 How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/vishnuvardhan939/Netflix-Catalog-Analysis.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Netflix-Catalog-Analysis
```

### Step 3: Install Required Library

```bash
pip install pandas
```

### Step 4: Run the Data Cleaning Script

Before running, update the input and output file paths in `datasetcleaning.py` to match your local project folder.

```bash
python datasetcleaning.py
```

### Step 5: Open the Power BI Dashboard

- Open `Netfilx_Dashboard.pbix` using Power BI Desktop.
- If prompted, configure the data source to the cleaned CSV file.
- Explore the dashboard using the available slicers and visualizations.

---

## ⚠️ Project Limitations

- The dataset ends on **September 25, 2021**, so it does not represent the current Netflix catalog.
- Missing values were replaced with `Unknown` rather than recovered from external sources.
- Country and genre columns contain multiple comma-separated values.
- The dataset provides catalog information but does not include viewership, subscription, or revenue data.
- The analysis describes historical patterns and does not establish causation.

---

## 🔮 Future Improvements

- Automate the dataset refresh process.
- Normalize country, genre, cast, and director columns.
- Add movie-duration and TV-season analysis.
- Develop a detailed maturity-rating dashboard.
- Add drill-through analysis for countries, genres, and individual titles.
- Explore additional datasets to analyze content trends over time.

---

## 📄 Project Report

A detailed project report covering data acquisition, data cleaning, dashboard development, and findings is available below:

[📑 View Netflix Dashboard Analysis Report](Netflix_Dashboard_Analysis_Report.pdf)

---

## 👨‍💻 Author

**Vishnu Vardhan Thumpera**

Aspiring Data Analyst | Python | Pandas | SQL | Power BI | Advanced Excel

- **GitHub:** [vishnuvardhan939](https://github.com/vishnuvardhan939)
- **LinkedIn:** [Connect with me](https://www.linkedin.com/in/vishnu-vardhan-426241433/)

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.
