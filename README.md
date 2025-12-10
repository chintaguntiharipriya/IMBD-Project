# 🎬 IMDb Data Analysis Project

This project explores IMDb movie and director datasets to uncover insights related to movie trends, popularity, ratings, director demographics, and revenue performance. Using Python (Pandas & NumPy), the notebook performs data cleaning, merging, exploratory analysis, and advanced querying to answer real-world analytical questions.

---

## 📁 Project Structure

├── imdb_analysis.ipynb # Main analysis notebook
├── movies.csv # Movies dataset
├── directors.csv # Directors dataset
└── README.md # Project documentation

markdown
Copy code

---

## 🚀 Project Objectives

- Analyze movie trends across 41 years of data  
- Study director demographics (gender distribution, activity since 2010)  
- Explore popularity, vote averages, and high-performing movies  
- Identify most productive decades and contributing directors  
- Create new metrics such as **revenue_per_budget**  
- Answer business-style analytical questions using Python  

---

## 🛠️ Tools & Technologies

- **Python 3**
- **Pandas**
- **NumPy**
- **Google Colab / Jupyter Notebook**

---

## 📊 Key Analyses Performed

### ✅ 1. Temporal Analysis
- Identified **41 unique years** of movie data.
- Created `release_date` column combining day, month, and year.
- Found the **2000s decade** produced the highest number of movies (640).

### ✅ 2. Director Demographics
- Found **91.3% male directors** → major gender imbalance.
- **163 unique directors** worked since 2010.
- Extracted director names for specific conditions (e.g., Spiderman 3 by *Sam Raimi*).

### ✅ 3. Movie Performance Insights
- Listed top 10 movies by popularity and vote average.
- Overlap movies in both top categories:  
  **Fight Club, The Dark Knight, Inception, Interstellar**
- Extracted the 2nd highest-rated movie among top 10 most popular.

### ✅ 4. Profitability Metric
- Created a new metric:
revenue_per_budget = revenue / budget

markdown
Copy code
- Rounded to 2 decimals for readability.
- Highlighted high-ROI films.

### ✅ 5. Director-Specific Insights
- Movies directed by **James Cameron (2005–2010)**.
- Most active director in the most productive decade.
- Top 5 directors contributing in the busiest decade.

### ✅ 6. High Production Years
- Displayed movie details for years where more than **70 movies** were produced.

---

## 🧹 Data Cleaning & Preparation

- Handled missing values in gender and budget.
- Merged movie and director datasets using:
data = movies.merge(directors, left_on='director_id', right_on='id', how='left')

yaml
Copy code
- Created new columns for analysis (release_date, decade).

---

## 📈 Key Insights Summary

- The **2000s decade** was the peak for movie production.
- The film industry shows a **strong gender bias**, with 91.3% male directors.
- Only a few movies achieved both **high popularity and high ratings**.
- Some low-budget films delivered massive ROI when evaluated using revenue_per_budget.

---

## 🔮 Future Enhancements

- Add visualizations using Matplotlib/Seaborn.
- Build an interactive dashboard (Power BI / Tableau).
- Apply ML models to predict movie popularity or revenue.
- Perform sentiment analysis using movie overview text (if available).

---

## 🤝 Contributing

Contributions, issues, and suggestions are welcome!  
Feel free to fork the repository and submit a pull request.

---

## 📜 License

This project is open-source and available under the **MIT License**.

---

## ⭐ Acknowledgements

- IMDb datasets  
- Python open-source community  

---

If you like this project, don’t forget to **star ⭐ the repository!**
