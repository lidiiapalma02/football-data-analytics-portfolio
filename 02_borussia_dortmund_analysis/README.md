# Borussia Dortmund Player Performance Analysis

## Overview

This project analyses the attacking contributions of Borussia Dortmund players during the 2024/25 Bundesliga season using Python, Pandas and Matplotlib.

The main objective is to identify which players made the greatest attacking contributions, considering goals, assists and goal contributions per 90 minutes.

## Research Question

**Which Borussia Dortmund players made the greatest attacking contributions during the 2024/25 Bundesliga season?**

## Dataset

The analysis uses player performance statistics obtained from FBref.

Players who played at least 900 minutes during the season were included in the main comparison to reduce the influence of small sample sizes.

## Tools & Technologies

- Python
- Pandas
- Matplotlib
- Google Colab

## Key Metrics

- **Goals:** Total goals scored.
- **Assists:** Total assists recorded.
- **Goal Contributions per 90:** Goals and assists combined, adjusted for playing time.

## Key Findings

- Serhou Guirassy led the selected players with 21 goals and 0.87 goal contributions per 90 minutes.
- Karim Adeyemi ranked second with 0.82 goal contributions per 90.
- Maximilian Beier ranked third with 0.74 goal contributions per 90.
- Julian Brandt recorded the highest number of assists, with 10.

## Visualisations

The project includes:
- A horizontal bar chart comparing the top five players by goal contributions per 90 minutes.
- A scatter plot comparing total goals with goal contributions per 90 minutes.

## Limitations

The analysis focuses on attacking statistics and does not include advanced metrics such as expected goals (xG) or expected assists (xA). It also does not account for tactical roles or overall defensive contributions.

## Project Structure

- `02_borussia_dortmund_analysis.ipynb`: Full analysis and visualisations.
- `dortmund_top5_attacking.png`: Top five players bar chart.
- `dortmund_scatter_plot.png`: Goals vs goal contributions scatter plot.
- `dortmund_final_ranking.csv`: Final player ranking.

## Conclusion

The analysis identified Serhou Guirassy as Borussia Dortmund's leading attacking contributor among players with at least 900 minutes played in the 2024/25 Bundesliga season.

This project demonstrates the use of Python for football data cleaning, analysis and visualisation.

## Visualisations

### Top 5 Players by Goal Contributions per 90

![Top 5 Players](dortmund_top5_attacking.png)

### Goals vs Goal Contributions per 90

![Scatter Plot](dortmund_scatter_plot.png)
