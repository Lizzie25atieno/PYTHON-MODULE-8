# COVID-19 Research Metadata Analysis

## 📌 Project Overview
This project analyzes the COVID-19 research metadata dataset to explore publication trends, top journals, and the most frequent words in paper titles.

---

## Part 1: Data Loading and Basic Exploration
- Imported and explored the dataset using **pandas**
- Displayed dataset info, shape, and missing values
- Computed basic statistics for numerical columns

---

## Part 2: Data Cleaning and Preparation
- Dropped columns with >80% missing data  
- Converted `publish_time` to datetime format  
- Extracted publication **year**  
- Added **abstract word count**  
- Replaced missing titles with `"No Title"`

---

## Part 3: Data Analysis and Visualization
- Visualized publication trends by year using Matplotlib  
- Displayed top 10 publishing journals with Seaborn  
- Created a Word Cloud of paper titles using WordCloud  

---

## 📊 Findings
1. Research publications spiked in **2020**, following the outbreak of COVID-19.
2. Most active journals included *BMJ*, *Nature*, and *The Lancet*.
3. Frequent title words: *COVID*, *Pandemic*, *Infection*, *Health*, *Vaccine*.

---

## 💭 Reflection

### Challenges
- Dealing with missing and inconsistent data  
- File loading path errors  
- Understanding new visualization libraries  

### Learning
- Data cleaning using pandas  
- Data visualization using Matplotlib and Seaborn  
- Word cloud generation  
- Importance of documentation and commenting  

---

## 🚀 Next Steps
- Perform advanced text analysis on abstracts  
- Build an interactive dashboard (Plotly or Streamlit)  
- Study collaboration patterns across authors and countries  

---

## 🧠 Author
**Elizabeth Atieno**  
Python Data Analysis Project — 2025
