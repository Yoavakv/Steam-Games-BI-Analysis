# Steam Games BI Analysis

An academic group project analyzing historical Steam game data to identify characteristics associated with review-based success and support business decision-making. This portfolio edition preserves the original analytical approach while correcting documentation, execution and interpretation issues.

## Business question
Which game characteristics are associated with positive user reviews and player engagement, and how can these patterns inform development and pricing research?

## Workflow
1. **ETL:** Inspect two CSV datasets, repair a malformed source header, validate the `app_id` keys, perform a one-to-one inner join, and select 19 relevant attributes.
2. **Dimensional model:** Construct a fact table and four dimension tables with pandas, then export them to CSV.
3. **OLAP-style analysis:** Compare review positivity by genre and price, lifetime playtime by game mode, and estimated ownership lower bounds by price band.
4. **Data mining:** Classify review-based success with Random Forest and segment games with standardized K-Means (four clusters).
5. **Scalability:** Discuss a possible distributed architecture; no Spark or cloud deployment was implemented.

## Data model
![Star schema diagram](ERD_Diagram.png)

The conceptual star-shaped model uses one row per game (`app_id`) in `fact_performance`, linked to `dim_game`, `dim_content`, `dim_platform` and `dim_time`. It is implemented as pandas tables and CSV exports, not a deployed database or OLAP server.

## Results (verified with the supplied datasets)

| Metric | Result |
|---|---:|
| Steam Games source rows | 125,855 |
| Game Recommendations source rows | 50,872 |
| Matched games | 39,436 |
| Selected attributes | 19 |
| Random Forest holdout accuracy | 83.48% |
| Majority-class baseline | 77.64% |
| Positive-class precision / recall / F1 | 0.68 / 0.48 / 0.57 |
| K-Means clusters | 4 |

- Adventure, Casual and RPG have the highest mean positive ratios among eligible first-listed genres (at least 50 games).
- Multiplayer-only games average about 896 minutes of lifetime playtime versus 483 minutes for single-player-only games. This is an engagement proxy, not a direct retention measure.
- Among paid games, the $10–$20 band has the highest mean positive ratio (79.14%); the above-$60 band has the lowest (67%).
- The lowest paid price band has the highest sum of estimated ownership lower bounds. This is not a count of games, sales, revenue or distinct buyers.

The classifier uses price, genre indicators, lifetime playtime and peak concurrent users. The success label requires **more than 80% positive reviews AND more than 100 reviews**. Because engagement inputs are post-release and classes are imbalanced, the model is not a pre-release commercial success forecast. The clusters describe the sample; one cluster contains only nine games. Observational comparisons do not establish causation, and no revenue or cost data is available to calculate ROI.

## Repository files
- [Jupyter notebook](steam_games_analysis.ipynb) — complete workflow with executed outputs and charts.
- [Final presentation (PDF)](final_presentation.pdf) — corrected English portfolio summary.
- [ERD](ERD_Diagram.png) — original dimensional model diagram.
- `requirements.txt` — tested direct dependencies.
- `.gitignore` — excludes local data and generated files.

## Data sources and reproduction
The original submission identifies these Kaggle dataset titles. The links below are likely corresponding source pages; the exact historical release and redistribution rights have not been independently verified. Raw and processed CSV files are intentionally not redistributed here.

- [Steam Games Dataset](https://www.kaggle.com/datasets/fronkongames/steam-games-dataset) — original 125,855-row file, with a malformed header (39 header fields and 40 data fields).
- [Game Recommendations on Steam](https://www.kaggle.com/datasets/antonkozyriev/game-recommendations-on-steam) — original 50,872-row `games.csv` file, with 13 fields.

Use the original files if available, or obtain the matching historical dataset versions from Kaggle and comply with their terms. A newer snapshot may have different columns, formatting or results. The SHA-256 fingerprints of the supplied input files are:

| Local filename | SHA-256 |
|---|---|
| `games_DS.csv` | `1b48008b01a799d82385d6e66ba0cb65dd477b6aa4b6c2ec8c443025ab6880ad` |
| `games_R.csv` | `8886585fefd521f43a92d1018cd944a7265e82c0c509f0abb6103d38ae10072a` |

### Run locally
Tested using Python 3.13.5 and the pinned dependencies.

1. Download or clone this repository, and open a terminal in its root.
2. Create a folder named `data`, put the Steam Games CSV in it as `games_DS.csv`, and the Game Recommendations CSV as `games_R.csv`.
3. Optionally create and activate a virtual environment, then install dependencies:

```bash
python -m pip install -r requirements.txt
python -m notebook
```

4. Open `steam_games_analysis.ipynb` and select **Restart Kernel and Run All Cells**. The notebook creates `data/processed/` and exports five CSV tables. Run it from the repository root. The stored outputs can also be viewed without running the notebook.

## Portfolio contributor
Yoav Akirav

Originally completed as a collaborative academic group project. No software license has been added; third-party data remains subject to its respective terms.
