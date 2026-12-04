# IPL Match Analyzer

## Project Description

IPL Match Analyzer is a Python-based data analysis project that analyzes Indian Premier League (IPL) match data.

The project uses Pandas, NumPy and Matplotlib to explore match statistics, team performance, toss results, venues, player awards and head-to-head records through an interactive menu-driven program.

## Features

1. **Dataset Overview** – View dataset information, columns, data types and missing values.
2. **Team Performance** – Analyze matches played, matches won and winning percentages for each team.
3. **Toss Analysis** – Analyze whether winning the toss leads to winning the match.
4. **Venue Analysis** – Compare match-winning results when batting first and fielding first.
5. **Top Player of the Match Winners** – Display players with the most Player of the Match awards.
6. **Head-to-Head Analysis** – Compare the match records of two selected teams.
7. **Data Visualization** – Generate bar charts, pie charts and line charts.
8. **Save Report** – Generate and save the analysis report in a text file named `THP1.txt`.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Google Colab

## Project Structure

    IPL-Match-Analyzer/
    │
    ├── main.py
    ├── analyzer.py
    ├── matches.csv
    ├── THP1.txt
    ├── README.md
    │
    └── charts/
        ├── team_wins.png
        ├── toss_analysis.png
        └── season_matches.png

## Python Concepts Used

- Classes and Objects
- User-defined Modules
- Functions
- Lists
- Tuples
- Dictionaries
- Loops and Conditional Statements
- Exception Handling
- File Handling

## Data Analysis and Visualization

The project generates three visualizations using Matplotlib to understand IPL match statistics.

### 1. Bar Chart – Matches Won by Each Team

**Chart:**

![Matches Won by Each Team](charts/team_wins.png)

**Description:**

The bar chart displays the total number of matches won by each IPL team.

- X-axis: IPL team names.
- Y-axis: Total number of matches won.
- Each bar represents one team.
- The height of each bar indicates the number of matches won.

**Explanation and Purpose:**

This chart helps compare the performance of different IPL teams and identify which teams have achieved the highest number of victories.

### 2. Pie Chart – Toss Winner Match Result Analysis

**Chart:**

![Toss Winner Match Result Analysis](charts/toss_analysis.png)

**Description:**

The pie chart represents the match results of teams that won the toss.

It divides matches into two categories:

- **Toss Winner Won:** The team that won the toss also won the match.
- **Toss Winner Lost:** The team that won the toss lost the match.

Each slice represents the proportion of matches in that category.

**Explanation and Purpose:**

This chart helps understand how often toss winners also win their matches and whether winning the toss is associated with winning the match.

### 3. Line Chart – Matches Played in Each IPL Season

**Chart:**

![Matches Played in Each IPL Season](charts/season_matches.png)

**Description:**

The line chart displays the total number of matches played in each IPL season.

- X-axis: IPL seasons.
- Y-axis: Number of matches played.
- Each point represents the number of matches in a particular season.
- The connecting line shows changes in match counts across seasons.

**Explanation and Purpose:**

This chart helps identify changes in the number of matches played across different IPL seasons and understand how the tournament's match count has changed over time.

### Overall Conclusion

These three visualizations provide different perspectives on IPL match data. The bar chart compares team victories, the pie chart examines toss outcomes, and the line chart shows seasonal match trends. Together, they make IPL match statistics easier to understand and interpret.

## Installation and Execution

### 1. Clone the Repository

    git clone https://github.com/Krish-cloud-47/IPL-Match-Analyzer.git

### 2. Open the Project Folder

    cd IPL-Match-Analyzer

### 3. Install Required Libraries

    pip install pandas numpy matplotlib

### 4. Run the Program

    python main.py

**Important:** Keep `matches.csv` in the same directory as `main.py` and `analyzer.py`.

## Dataset

The project uses the IPL Complete Dataset obtained from Kaggle.

**Dataset Source:**

https://www.kaggle.com/datasets/patrickb1912/ipl-complete-dataset-20082020

The dataset contains IPL match information, including teams, venues, toss decisions, match winners, seasons and Player of the Match awards.

## Author

**Krish Aghara**

GitHub Profile: https://github.com/Krish-cloud-47

**Project Repository:**

https://github.com/Krish-cloud-47/IPL-Match-Analyzer

---

*IPL Match Analyzer – Exploring IPL match statistics through Python and data visualization.*
