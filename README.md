# Ford GoBike System Data Analysis

**by Arein Fetyani**

A two-part exploratory and explanatory data analysis of the Ford GoBike bike-sharing system in the San Francisco Bay Area, using trip data from February 2019.

## Project Overview

This project investigates **ride timing patterns** and **demographic behaviors** among Ford GoBike users. It is structured in two parts:

- **Part I — Exploratory Analysis:** Uncovers patterns and relationships in the data through univariate, bivariate, and multivariate visualizations.
- **Part II — Explanatory Analysis:** Presents the most compelling findings in a polished, story-driven format suitable for a general audience.

## Dataset

- **Source:** Ford GoBike System Data — February 2019
- **Size:** 183,412 trips, 16 columns
- **Key features used:** `start_time`, `user_type`, `member_gender`, `member_birth_year`, `duration_sec`
- **Derived features:** `hour`, `weekday`, `rider_age`, `age_group`

## Research Questions

1. When are people riding the most? (by hour of day and day of week)
2. Do usage trends differ between **subscribers** and **casual customers**?
3. How do **age** and **gender** influence ride timing?

## Key Findings

- **Commuter peaks** at 8 AM and 5 PM are driven almost entirely by subscribers.
- **Customers** ride more casually — higher activity during midday and on weekends.
- **Male riders** outnumber females but both follow similar timing patterns.
- **Riders aged 26–35** dominate usage; older customers tend to avoid peak hours.
- Combining user type, gender, and age reveals that commuting behavior is strongest among younger male subscribers.

## Project Structure

```
├── Part_I_exploration_template.ipynb    # Exploratory data analysis
├── Part_I_exploration_template.html     # HTML export of Part I
├── Part_II_explanatory_template.ipynb   # Explanatory presentation notebook
├── Part_II_explanatory_template.html    # HTML export of Part II
└── 201902-fordgobike-tripdata.csv       # Raw dataset
```

## Tools & Libraries

- Python 3
- pandas
- numpy
- matplotlib
- seaborn
- Jupyter Notebook

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/areen-fetyani/ford-gobike-data-analysis.git
   cd ford-gobike-data-analysis
   ```

2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

4. Open `Part_I_exploration_template.ipynb` for the full exploratory analysis, or `Part_II_explanatory_template.ipynb` for the presentation.

## License

This project is for educational purposes as part of the Udacity Data Analyst Nanodegree program.
