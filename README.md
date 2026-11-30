# Auspify Business Analytics Internship

## Task 1: Netflix Content Portfolio Analysis

**Author:** [Wisdom Chibuike Ukah]
**Program:** Auspify Technologies - Business Analytics Internship
**Tools Used:** Microsoft Excel (Pivot Tables, Data Visualization)

---

### 📌 Project Overview
The objective of this task was to analyze Netflix's content portfolio to understand the distribution of Movies versus TV Shows, and to categorize the content by genre to identify the platform's primary focus areas. 

### 🗂️ Dataset
The dataset used for this analysis is the **Netflix Movies and TV Shows** dataset (publicly available on Kaggle), containing information on thousands of titles including their type, release year, rating, genre, and country of origin.

### 📊 Key Metrics & Insights
Based on the analysis performed in Excel, the following key observations were made:

*   **Content Mix:** The Netflix library is heavily skewed toward Movies, which account for approximately **69.69%** of the total content portfolio, compared to **30.31%** for TV Shows.
*   **Top Genres:** The platform's content is highly concentrated in specific categories. **Stand-up Comedy**, **Dramas**, and **Documentaries** are among the most prominent genres.
*   **Global Strategy:** There is a significant presence of "International" content within the top categories, highlighting Netflix's strategic push toward global content diversity.


**1. Content Distribution (Movies vs. TV Shows)**
- A Doughnut chart visualizing the percentage split between Movies and TV Shows.

**2. Top 10 Content Categories**
- A Horizontal Bar Chart showing the top 10 most frequent genres by volume, filtered to exclude clutter and focus on the highest-performing categories.

### 📁 Repository Structure
*   `README.md` - Project documentation (this file).
*   `Netflix_Task1_Analysis.xlsx` - The Excel workbook containing the raw data, Pivot Tables, and charts.
*   `Task1_Report.pdf` - The formal submission document containing the charts and written observations.

---

## Task 2: Global Market Performance Analysis

**Objective:** Evaluate Netflix content availability across countries to identify major content markets and expansion opportunities.

### 📊 Visualizations
*   **Top 10 Global Content Markets:** Analyzed the volume of titles per country. The United States dominates with 47.8%, followed by India (15.6%) and the UK (9.4%).
*   **Geographical Distribution:** Created a filled map to visualize content concentration globally.

### 💡 Key Insights & Recommendations
1.  **Market Concentration:** Over 70% of the content originates from just three countries (US, India, UK).
2.  **Expansion Opportunity:** Significant gaps exist in South America and Africa. Netflix should invest in localized content (e.g., Nollywood, Brazilian productions) to capture emerging markets.

### 📁 Files
*   Task 2 Report (PDF)
*   Task 2 Excel Data

## Task 3: Audience Segmentation Analysis

**Objective:** Analyze content ratings to understand audience segments and evaluate Netflix's content targeting strategies across Movies and TV Shows.

### 📊 Visualizations
*   **Overall Audience Ratings:** A bar chart highlighting the dominance of mature content. TV-MA and TV-14 are the most frequent ratings on the platform.
*   **Movies vs. TV Shows Segmentation:** A clustered column chart comparing how ratings differ between movies and TV shows.

### 💡 Key Insights
1.  **Mature Audience Dominance:** The library is heavily targeted at adults. TV-MA (3,205 titles) and TV-14 (2,157 titles) lead by a wide margin.
2.  **Movie vs. TV Trends:** Movies heavily outnumber TV Shows in mature categories (e.g., 2,063 TV-MA movies vs. 1,143 TV-MA shows). However, TV Shows have a strong, targeted presence in the TV-14 category (730 titles), indicating a focus on teen/young-adult serialized content.
3.  **Children's Content Gap:** Family-friendly ratings (G, TV-Y, TV-G) make up a very small fraction of the library.

### 🚀 Strategic Recommendations
*   **Expand Family Content:** Invest in G and TV-Y rated content to capture the family demographic and improve household retention.
*   **Double Down on TV-14:** Continue producing multi-season teen dramas, as this is a highly engaged demographic.
*   **Maintain Adult Movie Dominance:** Continue securing high-budget R-rated and TV-MA movies to retain adult subscribers.

### 📁 Files
*   [Task 3 Report (PDF)](./Task3_Audience_Segmentation.pdf)
*   [Task 3 Excel Data](./Netflix_Analysis_Workbook.xlsx)

---

## Task 4: Content Growth & Trend Analysis

**Objective:** Analyze historical content release trends (2000-Present) to evaluate Netflix's growth strategy and content expansion over time.

### 📊 Visualizations
*   **Overall Content Growth:** A line chart showing the total volume of titles added per year, highlighting the exponential growth phase leading up to 2018.
*   **Movies vs. TV Shows Trend:** A comparative line chart showing how the production of movies versus TV shows has shifted over the last two decades.

### 💡 Key Insights
1.  **Exponential Growth:** Netflix experienced massive expansion between 2015 and 2018, peaking in 2018 with 1,146 titles added in a single year. 
2.  **Pandemic Impact:** A visible decline in 2020 and 2021 aligns with global COVID-19 production shutdowns, proving the platform's historical reliance on physical production pipelines.
3.  **The Pivot to TV Shows:** While movies have always dominated volume, TV show additions accelerated significantly from 2015 onward. By 2020, the volume of new TV shows nearly caught up to new movies, showing a strategic shift toward serialized content.

### 🚀 Strategic Recommendations
*   **Focus on Series for Retention:** Continue heavily investing in multi-season TV shows, as they drive long-term subscriber engagement and binge-watching.
*   **Diversify Production:** To avoid future supply chain disruptions like the pandemic, Netflix should diversify its filming locations globally (expanding further into Asia, Africa, and South America).
*   **Maintain Movie Volume:** Ensure a balanced portfolio by reviving movie production volume to pre-pandemic levels, as blockbuster movies are essential for acquiring *new* subscribers.

### 📁 Files
*   [Task 4 Report (PDF)]
*   [Task 4 Excel Data]

---

## Task 5: Content Category Performance Dashboard

**Objective:** Build an interactive dashboard to evaluate the performance of different content categories and provide executives with a dynamic tool for data-driven decision-making.

**Tool Used:** Microsoft Power BI

### 📊 Dashboard Overview

**Key Features:**
*   **KPI Cards:** Dynamic counts for Total Titles (8,790), Total Movies (6,126), Total TV Shows (2,664), and Unique Genres (513).
*   **Interactive Slicers:** Filters for Release Year, Content Rating, and Content Type that update the entire dashboard instantly.
*   **Visualizations:** 
    *   *Top Content Categories:* A horizontal bar chart showing the most dominant genres.
    *   *Global Content Distribution:* A Treemap highlighting the top content markets (US, India, UK, Pakistan).
    *   *Content Growth:* A line chart visualizing historical release trends.
    *   *Content Mix:* A donut chart showing the Movie vs. TV Show split.

### 💡 Key Insights
1.  **Interactivity:** The dashboard allows users to drill down into specific segments. Selecting the "TV Show" tile instantly filters the map and bar charts to show only TV Show data, revealing a much higher concentration of "TV Dramas" and "Kids' TV."
2.  **Category Dominance:** "International Movies" and "Dramas" are the highest-performing categories overall, proving Netflix's strong push into global content.
3.  **Visual Storytelling:** The dashboard consolidates insights from Tasks 1-4 into a single, cohesive view, demonstrating the full Business Analytics lifecycle from data cleaning to executive reporting.

### 🚀 Actionable Business Recommendations
*   **Prioritize International Dramas:** Continue investing in localized storytelling outside the US to drive global subscriber growth.
*   **Capitalize on TV Shows:** Shift a larger portion of the budget toward multi-season TV series to reduce subscriber churn and drive binge-watching engagement.
*   **Target the Family Gap:** Expand the Kids & Family catalog to capture household subscriptions, as mature content currently dominates the library.

### 📁 Files
*   [Task 5 Dashboard PDF]
*   [Power BI Source File]
*   [Task 5 Report (PDF)]
