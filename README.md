# 🎬 Netflix Data Analysis — Exploratory Data Analysis (EDA)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-EDA-green?logo=pandas)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📌 Project Overview

This project performs an in-depth **Exploratory Data Analysis (EDA)** on the Netflix Movies and TV Shows dataset. The goal is to uncover trends, patterns, and insights about Netflix's content library — including content type distribution, top contributing countries, popular genres, and release trends over time.

---

## 🎯 Objectives

- Analyze the distribution of Movies vs TV Shows on Netflix
- Identify top countries producing Netflix content
- Explore content ratings and their frequency
- Discover trends in content added over the years
- Investigate popular genres and directors
- Handle and visualize missing data

---

## 📁 Project Structure

```
netflix-eda/
│
├── netflix_eda.ipynb        # Main Jupyter Notebook with full analysis
├── netflix_titles.csv       # Dataset (source: Kaggle)
├── requirements.txt         # Python dependencies
└── README.md                # Project documentation
```

---

## 📊 Dataset

- **Source:** [Kaggle — Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- **Records:** ~8,800 titles
- **Features:** `show_id`, `type`, `title`, `director`, `cast`, `country`, `date_added`, `release_year`, `rating`, `duration`, `listed_in`, `description`

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.8+ | Core programming language |
| Pandas | Data loading, cleaning & manipulation |
| NumPy | Numerical operations |
| Matplotlib | Static visualizations |
| Seaborn | Statistical & styled visualizations |
| Jupyter Notebook | Interactive analysis environment |

---

## 🔍 Key Analysis Performed

- ✅ **Data Cleaning** — Handled missing values in `director`, `cast`, `country`, `rating`, `date_added`, `duration`
- ✅ **Univariate Analysis** — Distribution of content types, ratings, release years
- ✅ **Bivariate Analysis** — Movies vs TV Shows by country, rating by type
- ✅ **Time Series** — Trend of content added to Netflix year-over-year
- ✅ **Top N Analysis** — Top 10 countries, directors, and genres
- ✅ **Duration Analysis** — Movie lengths and TV show seasons

---

## 📈 Sample Insights

- 🎬 **~70% of Netflix content** is Movies; ~30% is TV Shows
- 🌍 **USA, India, and UK** are the top content-producing countries
- 📅 **Content additions peaked** around 2019–2020
- 🔞 **TV-MA** is the most common rating on Netflix
- 🎭 **Dramas and International Movies** dominate genre listings

---

## 🚀 How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/netflix-eda.git
   cd netflix-eda
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook netflix_eda.ipynb
   ```

---

## 🧹 Data Cleaning Approach

| Column | Missing Value Treatment |
|--------|------------------------|
| `director` | Filled with `'Unknown'` |
| `cast` | Filled with `'Unknown'` |
| `country` | Filled with `'Unknown'` |
| `rating` | Filled with **mode** value |
| `date_added` | Filled with `'Unknown'` |
| `duration` | Filled with `'Unknown'` |

---

## 👩‍💻 Author

**Alkendra**
- 🔗 [LinkedIn](https://www.linkedin.com/in/your-profile)
- 💻 [GitHub](https://github.com/your-username)

---

## 📜 License

This project is for educational and portfolio purposes only. Dataset credit goes to [Kaggle](https://www.kaggle.com/).
