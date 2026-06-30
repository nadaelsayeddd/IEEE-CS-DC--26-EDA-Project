# IEEE-CS-DC--26-EDA-Project
## New Era of Gaming: Quality vs Market Success<br>

### Project Overview

This project explores the relationship between video game quality and commercial success.<br>
The main goal was to understand whether highly rated games usually achieve higher sales, or if the gaming market is influenced more by other factors such as genre, platform, or market trends.<br>
Two different datasets were combined and analyzed to build a clearer picture of the gaming industry.<br>

### Data Sources
This analysis integrates two primary datasets:<br>

- all_games.csv (The Critics' Voice): Contains historical data on game titles, platforms, release dates, and Metacritic review scores (Critic and User).<br>

- video_games.csv (The Market's Reality): Contains deep market metrics including global sales, genres, completion times, and multiplayer features.<br>

### Project Workflow
1. Data Understanding

Both datasets were explored to understand:<br>
- columns and data types<br>
- missing values<br>
- similarities between datasets<br>
- possible merge keys<br>

2. Data Cleaning

The datasets were cleaned by:<br>
- handling missing values<br>
- fixing data types (including converting "tbd" user review values to NaN)<br>
- standardizing game titles<br>
- removing unnecessary columns<br>

Game titles were normalized using:<br>
- lowercase conversion<br>
- punctuation removal<br>
- whitespace collapsing<br>
to improve matching between datasets.<br>

A fuzzy-matching pass (using rapidfuzz) was run on unmatched titles to detect near-duplicate names caused by typos and inconsistent spellings (e.g. "pokmon" vs "pokemon", "viva piata" vs "viva pinata"). Confirmed matches were resolved with a manual alias dictionary applied before merging.<br>

3. Data Integration

Each dataset was first summarized independently — aggregating to one row per game (max critic score, max user review, summed sales across platform releases) — before merging on a generated name_key.<br>

This summarize-then-merge order was a deliberate fix: merging the raw, un-aggregated datasets directly produced a many-to-many join, since both datasets contained multiple rows per game across different platforms. This silently inflated sales figures (e.g. a game's sales being double-counted). Aggregating each dataset first, then merging the two summaries, avoids this issue and ensures one accurate row per game.<br>

### Analysis Performed

The analysis focused on answering the main business question:<br>

Do highly rated games achieve better sales?<br>

The project included:<br>
- sales analysis by genre<br>
- global statistical analysis using NumPy<br>
- trend analysis over years<br>
- correlation analysis between critic score, user review, and sales<br>


### Visualizations

The following visualizations were created using Matplotlib and Seaborn:<br>

- Scatter Plot (critic score vs total sales)
- Bar Charts (top 10 games by sales, total sales by genre)
- Line Chart (average sales and average critic score over time)
- Heatmap (correlation between meta_score, user_review, and total_sales)
- Box Plot (sales distribution by genre)

Each visualization was designed to answer a specific business question rather than only presenting data visually.<br>


### Key Insights
- Critic score and sales show a weak positive correlation (r ≈ 0.30) — quality matters, but explains only a small portion of commercial success.<br>
- Some games achieved massive sales despite average critic scores (e.g. Wii Play, likely driven by hardware bundling rather than game quality), while other critically acclaimed games (GTA IV, Call of Duty, Halo 3) succeeded commercially alongside high reviews.<br>
- Genre matters more consistently than critic score: Racing/Driving and Sports show the highest average sales among large-sample genres, while RPG, Strategy, and Adventure consistently underperform.<br>
- Genres carry distinct risk profiles: Action, Sports, and Racing/Driving have wide sales variance with rare blockbuster outliers (high-risk, high-reward), while Strategy, Adventure, and RPG show tight, low, predictable sales distributions (low-risk, low-reward).<br>
- Sales are heavily right-skewed — the median game sells far less than the average, since a small number of breakout hits inflate the mean.<br>
- Within the dataset's available range (2004–2008), average critic scores stayed roughly flat while average sales per game and release volume both grew substantially, suggesting market expansion — not improving quality — drove industry growth in this period.<br>

### Limitations
- video_games.csv only covers releases from 2004–2008, so year-over-year trends are limited to this window and cannot be generalized to later eras of gaming.<br>
- Some genre categories (e.g. "Educational") have very small sample sizes and should not be treated as statistically reliable trends.<br>
- A small number of titles (~31 unmatched after cleaning) could not be confidently matched between datasets and were excluded from the merged analysis.<br>

### Tech Stack
- Language: Python

- Data Manipulation: pandas, numpy

- Fuzzy Matching: rapidfuzz

- Data Visualization: matplotlib, seaborn


### How to Run the Project
1. Clone the repository to your local machine.

2. Ensure you have Jupyter Notebook installed, along with the required libraries (pip install pandas numpy matplotlib seaborn rapidfuzz).

3. Place all_games.csv and video_games.csv in the same directory as the notebook.

4. Run Project.ipynb cell-by-cell to view the data cleaning process and interactive visualizations.


Author: [Nada Elsayed]

Date: [May 7, 2026]