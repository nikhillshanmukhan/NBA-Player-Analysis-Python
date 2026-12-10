# NBA Player Data Analysis

A Python and Jupyter Notebook project exploring player demographics, team representation, positions and salary patterns in an NBA player dataset.

## Analysis areas
- Player distribution across teams.
- Player positions and role groupings.
- Age distribution and demographic patterns.
- Salary comparisons by team and position.
- Relationship between player age and salary.

## Repository contents
- `NBA-Player-Analysis.ipynb` — analysis notebook.
- `Data/raw_nba_players.xlsx` — raw dataset.
- `Data/cleaned_nba_players.xlsx` — cleaned dataset.
- `Age_Distribution.png` and `Images/` — exported visualizations.
- `README.md` — project overview and findings.

## Technology
- Python 3
- Jupyter Notebook
- pandas and NumPy
- Matplotlib and Seaborn

Install the main dependencies:

```bash
python -m pip install pandas numpy matplotlib seaborn openpyxl notebook
```

## Run the analysis
1. Clone the repository.
2. Start Jupyter from the repository root.
3. Open `NBA-Player-Analysis.ipynb`.
4. Confirm the notebook's data paths match the `Data/` directory.
5. Run the cells in order.

## Methodology note
The notebook and existing project notes describe data cleaning and salary analysis. In particular, the original README mentions replacing inconsistent height values with random values. Random replacement can distort statistical conclusions; treat any analysis involving that field cautiously and consider a documented, reproducible imputation method before using the results.

## Results
The existing project README reports descriptive findings and visualizations for its dataset. These are dataset-specific exploratory results, not current NBA statistics.

## License
No license is currently specified.
