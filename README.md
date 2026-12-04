#  Cricket Sports Analytics

A Python-based cricket data analytics project that explores Nepal Premier League (NPL) ball-by-ball data to generate meaningful insights into player and team performance.

The project uses Python, Pandas, NumPy, Object-Oriented Programming (OOP), and data analysis techniques to process cricket data and generate statistical reports.

##  Project Overview

Cricket Sports Analytics focuses on transforming raw ball-by-ball cricket data into useful performance statistics.

The program loads the dataset, cleans and processes the records, performs batting and bowling analysis, calculates team statistics, and generates reports in CSV and TXT formats.

##  Key Features

- **Data Cleaning:** Handles missing values, numeric data, and duplicate records.
- **Batting Analysis:** Calculates runs, balls faced, fours, sixes, strike rate, and boundary percentage.
- **Bowling Analysis:** Calculates runs conceded, legal deliveries, wickets, economy rate, and bowling average.
- **Recent Batting Form:** Uses moving averages to analyze a batter's recent recorded performances.
- **Statistical Analysis:** Uses NumPy to calculate Z-scores and compare player performance.
- **Team Statistics:** Summarizes team runs, extras, and the number of matches represented in the dataset.
- **Net Run Rate (NRR):** Estimates team NRR using innings-level runs and overs.
- **Object-Oriented Programming:** Uses classes, inheritance, and polymorphism to organize player-related calculations.
- **Report Generation:** Exports analytical results into CSV files and a text report.

##  Technologies Used

- Python
- Pandas
- NumPy
- Object-Oriented Programming (OOP)
- CSV and TXT File Handling

##  Project Structure

```text
cricket-sports-analytics/
│
├── main.py
├── player.py
├── data_processing.py
├── analytics.py
├── reports.py
├── check_nrr.py
├── requirements.txt
├── README.md
├── .gitignore
├── NPL_final.csv
│
└── output/
    ├── batting_leaderboard.csv
    ├── bowling_leaderboard.csv
    ├── team_statistics.csv
    ├── player_match_form.csv
    ├── team_nrr.csv
    └── cricket_report.txt
```

*Note: The output files are generated when the program runs.*

##  Getting Started

Follow these steps to run the project on your computer.

### 1. Clone the Repository

```bash
git clone https://github.com/sugamjoshi87-web/cricket-sports-analytics.git
```

### 2. Navigate to the Project Folder

```bash
cd cricket-sports-analytics
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

On Windows, you can use `py` instead of `python` if needed.

### 4. Prepare the Dataset

Place the `NPL_final.csv` dataset in the same directory as `main.py`.

Make sure you have permission to use and redistribute the dataset.

### 5. Run the Project

```bash
python main.py
```

The program displays analytical results in the terminal and generates reports inside the `output/` directory.

## 📊 Generated Reports

The project generates the following reports:

| Report | Description |
|---|---|
| `batting_leaderboard.csv` | Batting performance statistics |
| `bowling_leaderboard.csv` | Bowling performance statistics |
| `team_statistics.csv` | Team performance summaries |
| `player_match_form.csv` | Recent batting form |
| `team_nrr.csv` | Estimated team Net Run Rate |
| `cricket_report.txt` | Overall project report |

##  My Contribution

I independently developed this Cricket Sports Analytics project, working across all major components:

- **Object-Oriented Programming:** Designed and implemented classes using inheritance and polymorphism.
- **Data Processing:** Loaded, cleaned, and prepared ball-by-ball cricket data using Pandas.
- **Batting Analytics:** Calculated player batting statistics, including runs, strike rate, boundaries, and other performance metrics.
- **Bowling Analytics:** Analyzed wickets, economy rate, bowling average, and legal deliveries.
- **Advanced Analytics:** Used NumPy for statistical calculations, moving averages, and z-scores.
- **Team Analytics:** Analyzed team performance and calculated Net Run Rate (NRR).
- **Report Generation:** Generated CSV and text-based analytical reports.

This project helped me strengthen my Python programming, data analysis, object-oriented programming, and problem-solving skills.

##  Learning Outcomes

Through this project, I gained practical experience in:

- Working with real-world datasets.
- Data cleaning and preprocessing using Pandas.
- Applying NumPy for statistical calculations.
- Using Object-Oriented Programming in Python.
- Analyzing sports performance through data.
- Generating automated reports using Python.

##  Notes and Limitations

- Results depend on the accuracy and completeness of the input dataset.
- Bowling statistics depend on correctly identifying legal deliveries and dismissals credited to bowlers.
- Recent batting form is based on recorded batting appearances, not necessarily every match.
- NRR calculations are estimates and should be checked against official tournament rules, especially for all-out innings and shortened matches.
- Dataset and generated reports should only be shared when permitted by their source or applicable licensing terms.

##  Author

**Sugam Joshi**

Computer Engineering Student | Interested in Python, Data Analytics, and AI.

- GitHub: https://github.com/sugamjoshi87-web
- LinkedIn: https://linkedin.com/in/sugam-joshi

---

⭐ If you find this project interesting, feel free to explore the repository!
