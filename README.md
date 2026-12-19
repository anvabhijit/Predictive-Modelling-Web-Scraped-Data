# Book Price & Rating Analysis

**Web scraping · Exploratory data analysis · Regression modelling · Power BI**

An end-to-end data analytics capstone project completed as part of the Internshala Data Science training program. The project collects sample book listings, explores price and rating patterns, compares regression models, and presents findings through a Power BI dashboard.

![EDA summary of book prices and ratings](assets/eda_summary.png)

*The figure above is an exploratory-data summary generated from the included snapshot, not a screenshot of the Power BI report.*

## Project workflow

1. **Data collection:** Scrape book titles, listed prices, star ratings and availability from Books to Scrape with Requests and BeautifulSoup.
2. **Data preparation:** Convert GBP prices using the original project's fixed rate of INR 105 per GBP; assign price bands; validate data types, ranges and missing values.
3. **Exploratory analysis:** Compare rating frequencies, price distributions, price bands, average prices by rating and price-rating correlation.
4. **Model evaluation:** Compare Linear Regression and Decision Tree Regression against a mean-price baseline on the same 80/20 train-test split.
5. **Business intelligence:** Review the descriptive findings through the interactive Power BI report.

## Dataset

The [historical dataset](data/books_dataset.csv) contains 1,000 records and five fields.

| Column | Description |
| --- | --- |
| `Title` | Book title |
| `Price_INR` | Listed price converted to INR using a fixed illustrative rate |
| `Rating` | Star rating, from 1 to 5 |
| `Availability` | Stock availability |
| `Price_Category` | Low (< INR 3,000), Medium (INR 3,000 to below 5,000), or High (INR 5,000+) |

Source: [Books to Scrape](https://books.toscrape.com/), a practice scraping website. The snapshot contains demo listings. The fixed GBP conversion is not a live foreign-exchange rate.

## Key findings

| Metric | Result |
| --- | ---: |
| Books analyzed | 1,000 |
| Average price | INR 3,682.39 |
| Median price | INR 3,777.90 |
| Minimum / maximum price | INR 1,050.00 / INR 6,298.95 |
| Average rating | 2.923 / 5 |
| Price-rating Pearson correlation | 0.0282 |
| Missing values / duplicate rows | 0 / 0 |

Medium-priced books account for 38.2% of the snapshot, followed by low-priced books (37.0%) and high-priced books (24.8%). The near-zero price-rating correlation suggests that star rating alone provides very little information about the exact listed price.

## Predictive modelling

The primary evaluation uses the independently available rating feature; availability is constant, and title text is not modelled in this reproduction. The models share an 80/20 split with random state 42. RMSE is expressed in INR; lower is better. Higher R² is better.

| Model | Held-out RMSE | Held-out R² |
| --- | ---: | ---: |
| Mean-price baseline | 1,525.70 | -0.0051 |
| Linear Regression | 1,526.85 | -0.0066 |
| Decision Tree Regressor | 1,530.74 | -0.0117 |

**Conclusion:** the models do not beat the mean-price baseline. More independently available book features are needed for useful price predictions.

### Original experiment and target leakage

The training submission reported R² of approximately 0.884 (Linear Regression) and 0.881 (Decision Tree). These scores included `Price_Category`, a feature calculated from the target `Price_INR` itself. They are **not valid measures of the ability to predict an unknown price**. The original method is retained as a separate leakage demonstration in the updated notebook, not as a predictive success claim. The archived report contains those historical results and should be read alongside this correction.

## Power BI dashboard

The original [Power BI report](dashboard/book_price_rating_analysis.pbix) is included. Its report layout contains KPI cards, price and rating charts, a scatter plot and interactive slicers. Open the PBIX in Power BI Desktop on Windows. If the data source points to the original computer, use **File → Options and settings → Data source settings → Change Source** to locate the included [Excel workbook](data/books_dataset.xlsx), then refresh. The report package was inspected but its live visuals and refresh were not tested in Power BI Desktop in this environment.

## Getting started

With Python 3.12 recommended, create a virtual environment from the repository root:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab
```

Run the notebooks in this order. They load the supplied snapshot by default, so the analysis can be reproduced offline after dependencies are installed.

| Notebook | Purpose |
| --- | --- |
| [01 — Web scraping](notebooks/01_web_scraping.ipynb) | Scraper and data validation; optional live refresh |
| [02 — Exploratory data analysis](notebooks/02_exploratory_data_analysis.ipynb) | Descriptive statistics and visualization |
| [03 — Price prediction](notebooks/03_price_prediction.ipynb) | Baseline comparison, model evaluation and leakage demonstration |

To collect fresh data, set `RUN_LIVE_SCRAPE = True` in notebook 01. Use `MAX_PAGES = 1` for a quick test or 50 for the original full scrape. The result is saved separately as `data/books_scraped.csv`; the original CSV and Excel files are not overwritten. Change the EDA and modelling input to that new file if you want to analyze the refreshed dataset.

## Repository structure

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── assets/
│   └── eda_summary.png
├── dashboard/
│   └── book_price_rating_analysis.pbix
├── data/
│   ├── books_dataset.csv
│   └── books_dataset.xlsx
├── notebooks/
│   ├── 01_web_scraping.ipynb
│   ├── 02_exploratory_data_analysis.ipynb
│   └── 03_price_prediction.ipynb
└── reports/
    └── original_submission_report.pdf
```

## Validation and limitations

- All 23 Python code cells ran successfully against the included dataset using a sequential Python cell runner. A Jupyter kernel could not be launched in the validation environment; the notebooks were validated against the notebook format.
- A one-page live scraper smoke test retrieved 20 listings. The full 50-page refresh was not rerun.
- The original Excel and PBIX binaries are preserved; the CSV is a direct export of the Excel data.
- The original submission report is retained for context with its video link removed. Its model scores describe the historical, leaky experiment and are not the primary results.
- The source is a demonstration website, so findings should not be generalized to actual market prices or buying behavior.

## Author

**Annavarapu Naga Venkata Abhijit** — Computer Science (Data Science)

Completed as an Internshala Data Science training capstone. Original coursework logic and artifacts are retained; portability, documentation and model evaluation were revised for the portfolio.
