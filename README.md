# 📊 Netflix Top 10 Content Analysis – Global & Country-Level Insights

_Analyzing weekly global and country-level Netflix Top 10 data to uncover trends in audience preferences, content success patterns, and cross-border storytelling strategies._

---

## 📌 Table of Contents
- <a href="#overview">Overview</a>
- <a href="#business-problem">Business Problem</a>
- <a href="#dataset">Dataset</a>
- <a href="#tools--technologies">Tools & Technologies</a>
- <a href="#project-structure">Project Structure</a>
- <a href="#data-cleaning--preparation">Data Cleaning & Preparation</a>
- <a href="#exploratory-data-analysis-eda">Exploratory Data Analysis (EDA)</a>
- <a href="#research-questions--key-findings">Research Questions & Key Findings</a>
- <a href="#dashboard">Dashboards</a>
- <a href="#how-to-run-this-project">How to Run This Project</a>
- <a href="#final-recommendations">Final Recommendations</a>
- <a href="#author--contact">Author & Contact</a>

---

<h2><a class="anchor" id="overview"></a>Overview</h2>

This project explores Netflix’s **Top 10 weekly shows and films** dataset, evaluating global and country-level performance.  
The project highlights trends in **genres, languages, and regional preferences**, using SQL and Python for analysis, and Power BI for visualization.

---

<h2><a class="anchor" id="business-problem"></a>Business Problem</h2>

Streaming platforms face challenges in balancing **global hits** with **regional relevance**. This project aims to:
- Assess how content duration impacts ranking success
- Identify globally dominant vs. regionally dominant genres
- Compare English vs. Non-English content performance
- Highlight country-level cultural preferences
- Understand sustainability of viral vs. multi-season shows

---

<h2><a class="anchor" id="dataset"></a>Dataset</h2>

- **`netflix_top10.csv`** – Global weekly Top 10 shows and films (rank, hours viewed, views, category)  
- **`netflix_top10_country.csv`** – Country-level Top 10 performance (weeks in Top 10, rank)  
- **Source**: [Netflix Top 10](https://www.netflix.com/tudum/top10)  

---

<h2><a class="anchor" id="tools--technologies"></a>Tools & Technologies</h2>

- SQL (Joins, Filtering, Aggregation)  
- Python (Pandas, Matplotlib, Seaborn)  
- GitHub  

---

<h2><a class="anchor" id="project-structure"></a>Project Structure</h2>

netflix-top10-analysis/
│
├── README.md
├── data/
│ ├── netflix_top10.csv
│ └── netflix_top10_country.csv
│
├── notebooks/
│ ├── netflix_eda.ipynb
│ └── netflix_country_analysis.ipynb
│
├── images/
│ ├── global_distribution.png
│ ├── top10_shows.png
│ ├── monkeyking_trend.png
│ └── argentina_top10.png


---

<h2><a class="anchor" id="data-cleaning--preparation"></a>Data Cleaning & Preparation</h2>

- Converted week column → datetime  
- Removed missing values (season/episode details)  
- Ensured numeric type consistency (views, hours viewed)  
- Created summary tables for country-level analysis  

---

<h2><a class="anchor" id="exploratory-data-analysis-eda"></a>Exploratory Data Analysis (EDA)</h2>

**Findings:**
- Balanced distribution: Films vs. TV, English vs. Non-English  
- Global favorites: *Stranger Things, Squid Game, Wednesday*  
- Viral hits (e.g., *Squid Game*) show fast spikes, short shelf-life  
- Regional loyalty: Argentina favors telenovelas, showing strong cultural ties  

---

<h2><a class="anchor" id="research-questions--key-findings"></a>Research Questions & Key Findings</h2>

1. **Does content duration influence ranking?**  
   - Multi-season shows sustain engagement longer.  
2. **Which genres dominate globally?**  
   - Thrillers, supernatural, and crime series.  
3. **What drives cross-border success?**  
   - Cultural authenticity and family-friendly appeal.  
4. **Country-level preferences?**  
   - Argentina, Brazil, and Australia show high Top 10 activity.  

---
<h2><a class="anchor" id="dashboard"></a>Dashboard</h2>

### 🌍 Global Category Distribution  
![Global Distribution](images/global_distribution.png)  

### 📺 Top 10 Most Viewed Shows  
![Top 10 Shows](images/top10_shows.png)  

### 🇦🇷 Country-Level Insights – Argentina  
![Argentina Top 10](images/argentina_top10.png)  

<h2><a class="anchor" id="how-to-run-this-project"></a>How to Run This Project</h2>

1. Clone the repository:
```bash
git clone https://github.com/yourusername/netflix-top10-analysis.git

2.Load CSVs into /data/

3.Run analysis notebooks:

notebooks/netflix_eda.ipynb`

notebooks/netflix_country_analysis.ipynb`
---
<h2><a class="anchor" id="final-recommendations"></a>Final Recommendations</h2>

- Balance short-term viral hits with long-term multi-season content.

- Invest in regional storytelling for cross-border adaptability.

- Promote non-English content to grow global reach.

- Expand family-friendly and animated titles.
---

<h2><a class="anchor" id="author--contact"></a>Author & Contact</h2>

**Farhat-Ul-Ain**   
📧 Email: farhatulainakmal@gmail.com  
🔗 [LinkedIn](www.linkedin.com/in/farhat-ul-ain-akmall-6a1b89374/)  