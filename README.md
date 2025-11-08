# 🌀 Anime Realm - Exploring the World of Anime through Data

A data-driven exploration of **audience ratings, genre trends, and release patterns** in the anime industry.  
This project dives deep into thousands of anime titles to uncover what makes certain genres, formats, and time periods standout.  

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Jupyter](https://img.shields.io/badge/Notebook-EDA-orange)
![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-green)

---

## 🎯 Project Overview

**Anime Realm** focuses on ** Exploratory Data Analysis (EDA)** using the *User Animelist Dataset* from MyAnimeList.
The goal is to uncover insights into the anime landscape — from what audiences love to how industry trends evolve over time.  
Objectives:   
- Understand how **ratings** are distributed across anime titles  
- Identify **top performing genres and formats**  
- Analyze **release and popularity trends** over the years  
- Explore **correlations** among key features  

---

## ✨ Highlights 
- Performed end-to-end data analysis — from cleaning to visualization and insight generation.  
- Analyzed **20,000+ anime titles** across multiple formats and genres.
- Designed **12 major visualizations** to explore trends, audience behavior, and correlations.  
- Delivered **data-driven storytelling** through visual summaries and observations.  

---

## 🔍 Exploratory Data Analysis (EDA)
The analysis wasstructured across five key phases:    
1. **Data Cleaning & Preparation**  
    - Handled missing or invalid ratings.  
    - Standardized categorical fields (e.g., type, genre lists).   
    - Converted date fields for temporal analysis.  
2. **Univariate Analysis**  
    - Explored individual features like `score`, `popularity`, and `episodes`.  
    - Visualized the **distribution of audience ratings** to identify trends and outliers.  
    - Analyzed central tendencies (mean, median, mode).  
3. **Bivariate Analysis**  
    - Compared **average ratings by format** (TV, Movie, OVA, ONA, etc.).  
    - Evaluated sequel vs. original titles to study audience reception.  
    - Investigated relationships between **popularity and score**.  
4. **Multivariate Analysis**  
    - Built a **correlation heatmap** to explore varaible relationships (e.g., score, episodes, popularity).  
    - Found weak correlation between episode count and rating, showing that content length doesn't guarantee quality.  
5. **Audience & Genre Trends**  
    - Identified top 10 genres by average audience rating.  
    - Highlighted consistently high performance in genres like *Mystery*, *Adventure*.  
    - Tracked **anime release trends over decades**, observing production peaks between 2015-2018.  

---

## 📊 Key Insights & Visuals

A consolidated visual summary of all key insights from the analysis:  
<p align="center">
    <img src="outputs/plots/anime_visual_summary.png" alt="Anime Ratings Analysis Summary" width="800"/>
</p>  

*(Representative visualization — other plots were explored interactively in the notebook.)*

- **Ratings Distribution** — most anime cluster between 6-8  
- **Releases Over Time** — peak production around 2015-2018  
- **Average Score by Format** — TV series outperform movies and specials  
- **Sequel vs Original Ratings** — Sequels retain popularity but rarely surpass originals  
- **Top Genres by Score** — mystery and adventure titles dominate high-score lists  
- **Feature Correlation Heatmap** — weak correlation between score and episode count  

---

## ⚙️ Tech Stack 
- **Languages:** Python  
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn  
- **Environment:** Jupyter Notebook  
- **Data Source:** MyAnimeList (via Kaggle)  

---

### 🧠 Dataset Information
**Dataset:** [User Animelist Dataset](https://www.kaggle.com/datasets/ramazanturann/user-animelist-dataset)  
**Source:** MyAnimeList (via Kaggle)  
**License:** [Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)  
**Update Frequency:** Annually

---

## 📁 Project Structure
├── data/  
├── notebooks/  
├── outputs/  
│ └── plots/  
├── requirements.txt  
└── README.md  

---

## 🚀 How to Run
Clone the repository
```bash
git clone https://github.com/Paila-Sahitya/anime-realm.git
cd anime-realm
```
Install dependencies
```bash
pip install -r requirements.txt
```
Open Jupyter Notebook
```bash
jupyter notebook notebooks/anime_analysis.ipynb
```

---

## 💡 Results Summary
- Extracted actionable insights about audience behavior and genre trends.  
- Strengthened understanding of data cleaning, visualization, and insight storytelling using Python.  
- Built a **reproducible EDA workflow** setting a strong foundation for future extensions like recommendation or trend prediction models. 

---

## 👩‍💻 Author
**Sahitya**  
*MERN Stack Developer | Data Science Enthusiast*  
[GitHub](https://github.com/paila-sahitya)