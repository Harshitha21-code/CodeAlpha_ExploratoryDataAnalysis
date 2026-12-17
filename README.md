# 🎬 Netflix Movies and TV Shows – Exploratory Data Analysis (EDA)

An Exploratory Data Analysis project on the Netflix Movies and TV Shows dataset using Python, Pandas, NumPy, Matplotlib, and Seaborn. This project explores content distribution, release trends, countries, genres, ratings, durations, directors, and actors to discover meaningful patterns and insights.

![Python](https://img.shields.io/badge/Python-3.13-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4c72b0)
![CodeAlpha](https://img.shields.io/badge/Internship-CodeAlpha-orange)

🌟 **Intern:** Banka Harshitha  
**Internship:** CodeAlpha Data Analytics Internship  
**Project:** Task 1 – Exploratory Data Analysis (EDA)

---

## 🎯 Project Objective

The main objective of this project is to perform Exploratory Data Analysis on the Netflix Movies and TV Shows dataset to understand its structure, identify patterns, discover trends, and generate meaningful insights.

This project focuses on analyzing:

- Movies and TV Shows distribution.
- Content release year trends.
- Country-wise content distribution.
- Popular genres and ratings.
- Movie and TV Show durations.
- Netflix content addition trends.
- Top directors and actors.

## 🛠️ Tools & Technologies

- **Python 3.13:** Programming language used for analysis.
- **Pandas:** Data manipulation, cleaning, and analysis.
- **NumPy:** Numerical operations.
- **Matplotlib:** Data visualization and chart creation.
- **Seaborn:** Statistical data visualization.
- **Jupyter Notebook:** Interactive analysis environment.
- **VS Code:** Development environment.

## 📊 Dataset Information

**Dataset:** Netflix Movies and TV Shows

**Source:** Kaggle – Shivam Bansal

**Dataset Link:** https://www.kaggle.com/datasets/shivamb/netflix-shows

**Dataset Details:**
- Total Records: 8,807
- Total Columns: 12
- Content Types: Movies and TV Shows.

**Important Features:**
- show_id
- type
- title
- director
- cast
- country
- date_added
- release_year
- rating
- duration
- listed_in
- description

## ⚙️ Methodology & Implementation

### 1. Data Loading and Initial Inspection

Loaded the Netflix dataset using Pandas and performed an initial health check using:

- `head()`
- `shape`
- `info()`
- `describe()`
- `isnull().sum()`
- `duplicated().sum()`

The dataset initially contained 8,807 rows and 12 columns.

### 2. Data Cleaning

Performed the following data-cleaning operations:

- Identified missing values in the dataset.
- Checked for duplicate records.
- Found three duration values incorrectly stored in the rating column.
- Corrected the misplaced duration values.
- Replaced missing director, cast, country, and rating values with "Unknown".
- Retained missing date-added values instead of creating inaccurate dates.
- Saved the cleaned dataset as `netflix_cleaned.csv`.

### 3. Univariate Analysis

Analyzed individual variables to understand their distributions:

- Movies vs TV Shows.
- Content release years.
- Country-wise content distribution.
- Top Netflix genres.
- Content ratings.
- Content durations.

### 4. Bivariate Analysis

Compared different variables to identify relationships and patterns:

- Movies vs TV Shows by release year.
- Movies vs TV Shows by content rating.
- Movies vs TV Shows added by year.

### 5. Trend Analysis

Explored the yearly patterns of Netflix content:

- Content distribution by release year.
- Number of titles added to Netflix each year.
- Movie and TV Show additions over time.

### 6. Director and Actor Analysis

Identified the directors and actors appearing most frequently in the dataset.

## 📸 Visualizations & Analysis

The following visualizations were created during the project:

1. Movies vs TV Shows Distribution – Bar Chart
2. Netflix Content by Release Year – Line Chart
3. Movies vs TV Shows by Release Year – Grouped Bar Chart
4. Top 10 Countries by Netflix Titles – Bar Chart
5. Top 10 Netflix Genres – Bar Chart
6. Content Ratings: Movies vs TV Shows – Bar Chart
7. Top 10 Most Common Netflix Durations – Bar Chart
8. Netflix Content Added by Year – Line Chart
9. Movies vs TV Shows Added by Year – Bar Chart
10. Top 10 Directors on Netflix – Bar Chart
11. Top 10 Actors on Netflix – Bar Chart

## 💡 Key Findings & Insights

### 1. Movies vs TV Shows

- Movies: 6,131
- TV Shows: 2,676
- Movies account for approximately 69.6% of the dataset.

**Insight:** Movies represent the majority of titles in the Netflix dataset.

### 2. Release Year Analysis

- 2018 has the highest number of titles, with 1,147.
- A large number of titles were released between 2016 and 2020.

**Insight:** The dataset contains a strong concentration of relatively recent releases.

### 3. Country-wise Analysis

Top country associations:

| Country | Number of Titles |
|---|---:|
| United States | 3,690 |
| India | 1,046 |
| United Kingdom | 806 |
| Canada | 445 |
| France | 393 |

**Insight:** The United States has the highest number of title associations, followed by India and the United Kingdom.

### 4. Genre Analysis

Top genres:

- International Movies – 2,752
- Dramas – 2,427
- Comedies – 1,674
- International TV Shows – 1,351
- Documentaries – 869

**Insight:** International Movies, Dramas, and Comedies are the most frequent genres.

### 5. Content Rating Analysis

- TV-MA is the most common content rating.
- TV-14 is another frequently occurring rating.
- Both Movies and TV Shows have a high number of TV-MA titles.

**Insight:** Mature-rated content represents a significant portion of the dataset.

### 6. Duration Analysis

- 1 Season is the most common TV Show duration, with 1,793 titles.
- 2 Seasons is the next most common, with 425 titles.

**Insight:** Single-season TV Shows are more common than multi-season shows in this dataset.

### 7. Content Addition Trends

- 2019 recorded the highest number of content additions, with 2,016 titles.
- Movie additions peaked in 2019.
- TV Show additions peaked in 2020, with 595 titles.

**Insight:** Netflix content additions increased significantly in earlier years and declined in 2021 in this dataset.

### 8. Director Analysis

- Rajiv Chilaka – 22 titles.
- Jan Suter – 21 titles.
- Raúl Campos – 19 titles.

**Insight:** Rajiv Chilaka appears most frequently among the directors listed.

### 9. Actor Analysis

- Anupam Kher – 43 titles.
- Shah Rukh Khan – 35 titles.
- Julie Tejwani – 33 titles.

**Insight:** Anupam Kher appears most frequently among the actors listed.

**Note:** Country and genre counts represent title associations. A title associated with multiple countries or genres is counted in each relevant category. Actor and director counts represent appearances in the dataset, not lead roles.

## 🧹 Cleaned Dataset

The cleaned dataset is saved at:

`data/processed/netflix_cleaned.csv`

Cleaning summary:

- Original dataset: 8,807 rows × 12 columns.
- Cleaned dataset: 8,807 rows × 12 columns.
- Duplicate records: 0.
- Missing director, cast, country, and rating values handled.
- 10 missing date-added values retained.

## 🚀 How to Run the Project Locally

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Folder

```bash
cd CodeAlpha_Exploratory_Data_Analysis
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment (Windows)

```powershell
.\venv\Scripts\Activate.ps1
```

### 5. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 6. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook:

`notebooks/01_Netflix_Data_Exploration.ipynb`

Run the cells to reproduce the analysis.

## 📁 Project Structure

```text
CodeAlpha_Exploratory_Data_Analysis/
│
├── data/
│   ├── raw/
│   │   └── netflix_titles.csv
│   │
│   └── processed/
│       └── netflix_cleaned.csv
│
├── notebooks/
│   └── 01_Netflix_Data_Exploration.ipynb
│
├── screenshots/
│   ├── movies_vs_tvshows.png
│   ├── release_year.png
│   ├── top_countries.png
│   ├── top_genres.png
│   ├── content_ratings.png
│   ├── duration.png
│   ├── content_added_by_year.png
│   ├── top_directors.png
│   └── top_actors.png
│
├── venv/                         # Local virtual environment (not uploaded)
│
├── .gitignore
├── README.md
└── requirements.txt
```

## 📚 Skills Gained

Through this project, I gained practical experience in:

- Exploratory Data Analysis (EDA).
- Data Cleaning and Preprocessing.
- Handling Missing Values.
- Duplicate Detection.
- Data Manipulation using Pandas.
- Numerical Operations using NumPy.
- Data Visualization using Matplotlib and Seaborn.
- Univariate and Bivariate Analysis.
- Trend Analysis.
- Extracting Meaningful Business Insights.
- Python Programming.
- Jupyter Notebook and VS Code.
- GitHub Project Documentation.

## 🔮 Future Improvements

Possible future enhancements include:

- Creating an interactive Netflix dashboard using Power BI.
- Performing deeper statistical analysis.
- Exploring relationships between content types and genres.
- Analyzing content duration distributions separately for Movies and TV Shows.
- Building recommendation systems using machine learning techniques.

## 🙏 Acknowledgements

This project was completed as part of the **CodeAlpha Data Analytics Internship**.

Special thanks to CodeAlpha for providing the opportunity to gain practical experience in data analytics.

Dataset Source: Kaggle – Shivam Bansal.

## 👩‍💻 Author

**Banka Harshitha**

Data Analytics Intern | Python | Data Analysis

GitHub: https://github.com/Harshitha21-code

LinkedIn: https://www.linkedin.com/in/harshitha-banka-415325336/

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.

**Thank you for visiting my project!**