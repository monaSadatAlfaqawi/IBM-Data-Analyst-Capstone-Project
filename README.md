
# 📊 IBM Data Analyst Capstone Project — Stack Overflow Developer Survey Analysis

**Author:** Mona Sadat Alfaqawi  
**Tools & Technologies:** Python (`Pandas`, `NumPy`, `Requests`, `BeautifulSoup`, `Matplotlib`, `Seaborn`, `python-pptx`), SQL (`SQLite`), Google Looker Studio, Google Colab, GitHub  



## 📌 Project Overview
This end-to-end data analysis capstone project investigates global software developer technology adoption, emerging skill demands, compensation benchmarks, and workforce demographics using **65,437+** responses from the **Stack Overflow Developer Survey**, enriched with REST API job postings and web-scraped salary records.

---

## 🗂️ Repository Structure (All 6 Modules Completed)

### 🔹 Module 1: Data Collection & Exploration
* `01_Data_Collection_API.ipynb` — Queried REST APIs (`Jobs API`) to extract job posting counts across key technologies and cities.
* `02_Data_Collection_WebScraping.ipynb` — Scraped HTML salary tables using `requests` and `BeautifulSoup` into `popular-languages.csv`.
* `03_Exploring_Data.ipynb` — Explored dataset dimensions (`65,437 × 114`), data types, respondent age distributions, and global geography.

### 🔹 Module 2: Data Wrangling & Preparation
* `04_Finding_Duplicates.ipynb` & `05_Removing_Duplicates.ipynb` — Detected and removed **20** exact duplicates; imputed missing `EdLevel` (*Bachelor's degree*) and median compensation (**$65,000**).
* `06_Finding_Missing_Values.ipynb` & `07_Imputing_Missing_Values.ipynb` — Mapped missing values via heatmaps and imputed **10,631** missing `RemoteWork` records (*Hybrid* majority).
* `08_Normalizing_Data.ipynb` & `09_Data_Wrangling_Lab.ipynb` — Applied Min-Max & Z-Score normalization, One-Hot Encoding, Log Transformation (`np.log1p`), and engineered `ExperienceLevel`.

### 🔹 Module 3: Exploratory Data Analysis (EDA)
* `10_Exploratory_Data_Analysis.ipynb` & `11_Finding_Data_Distribution.ipynb` — Analyzed job satisfaction, remote work trends across top countries, and current vs. future language demand.
* `12_Finding_Outliers.ipynb` & `13_Finding_Correlation.ipynb` — Detected and removed **978** extreme compensation outliers using the **IQR method** (Upper Bound: `$220,860.75`) and validated correlations (`r = 0.41` between experience and compensation; `r = -0.06` between compensation and job satisfaction).

### 🔹 Module 4: Data Visualization & SQL (`SQLite`)
* `14_Data_Visualization_SQL.ipynb` through `22_Bar_Charts.ipynb` — Built a relational `SQLite` database (`survey-results-public.sqlite`) and executed SQL queries (`SELECT`, `WHERE`, `GROUP BY`) to generate Histograms, Box Plots, Scatter/Bubble Plots, Pie Charts, Stacked Bar Charts, and Line Charts.

### 🔹 Module 5 & 6: Interactive Dashboard & Final Presentation
* `23_Dashboard_Data_Prep.ipynb` — Aggregated 11 clean analytical datasets powering the 3-tab **Google Looker Studio** dashboard.
* `24_Generate_Final_Presentation.ipynb` — Automated slide deck generation (`Data Analyst Capstone Project Report.pptx` / `.pdf`).

---

## 💡 Key Analytical Takeaways
* **Top Programming Languages:** **JavaScript** (37.5k), **HTML/CSS** (31.8k), **Python** (30.7k), and **SQL** (30.7k) lead current adoption, while **Python** rises to **#1 (25.0k)** in next-year learning demand.
* **Database Leadership:** **PostgreSQL** leads both current usage (**25.5k**) and future demand (**24.0k**), ahead of SQLite, MySQL, MongoDB, and Redis.
* **Workforce Flexibility & Compensation:** **80%** of developers work **Hybrid (42%)** or **Remote (38%)**, with a clean global median salary of **$65,000/year** (IQR: `$32.7k – $108.0k`).

