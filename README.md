# TfL Journey Times: Peak vs Off-peak Across Deprivation Categories

Analysing how London journey times vary between peak and off-peak hours, grouped by destination deprivation ranking.

## Research Question

How does travelling between Inner London and Outer London change when it is done at peak versus off-peak hours, and does that difference vary by destination deprivation?

## Headline Finding

Peak hours add no meaningful journey time penalty for travel from Inner to Outer London. No destination differs by more than two minutes between peak and off-peak windows, and three of four areas are marginally faster at peak than off-peak. Grouping by deprivation category shows no consistent pattern.

Both findings are reported with explicit narrative titles and a caution against causal interpretation: the delta comparison controls for distance but not for other variables (location, transport links, service frequency) that correlate with both deprivation and journey time.

## Data Sources

| Source | Used For |
|--------|----------|
| [TfL Journey Planner API](https://api.tfl.gov.uk) | Journey time collection across 10 time slots per destination |
| [ONS Postcode Directory](https://data.london.gov.uk/dataset/postcode-directory-for-london-exp5p/) | IMD (Index of Multiple Deprivation) destination ranking |

Destinations were selected pairing two deprived boroughs (Barking and Dagenham, Croydon) with two wealthy boroughs (Havering, Bromley) to enable comparison across deprivation categories. Origin point: LSE (WC2A 2AE).

## Methodology

* **Peak window:** 07:00 to 09:00 (five time slots)
* **Off-peak window:** 11:00 to 13:00 (five time slots)
* **Collection date:** Thursday 14 May 2026
* **Delta measure:** Used per-area deltas (peak vs off-peak within each destination) rather than absolute durations, to avoid confounding by distance from origin
* **Peak boundaries** sourced directly from the official TfL fares page (06:30 to 09:30 and 16:00 to 19:00)

## Tech Stack

* Python: pandas, NumPy, Matplotlib, Seaborn
* pandas operations: json_normalize, merge, groupby, agg, pivot, unstack, method chaining, vectorised filtering
* TfL Journey Planner API for journey time data
* ONS Postcode Directory for geographic and deprivation classification
* python-dotenv for API key management

## Repository Structure

```
/
├── data/
│   ├── processed/
│   │   └── journeys_processed.csv
│   ├── raw/
│   │   ├── all_responses.json
│   │   └── london_postcodes-ons-postcodes-directory-feb22.csv  (download separately)
├── figures/
│   ├── banner.png
│   ├── insight1_delta_by_area.png
│   └── insight2_delta_by_deprivation.png
├── notebooks/
│   ├── .env                              (create this; not tracked)
│   ├── NB01-Data-Collection.ipynb
│   ├── NB02-Data-Transformation.ipynb
│   └── NB03-Exploratory-Data-Analysis.ipynb
├── .gitignore
└── README.md
```

## How to Run

1. Register for a TfL API key at api-portal.tfl.gov.uk

2. Clone this repository:

```bash
   git clone https://github.com/JoelSaldanha/tfl-journey-times-deprivation.git
   cd tfl-journey-times-deprivation
```

3. Create a .env file inside notebooks/ with your TfL API key:

```text
   API_KEY=your_key_here
```

4. Install the required Python packages:

```bash
   pip install requests pandas python-dotenv seaborn matplotlib
```

5. Download the ONS Postcode Directory and save london_postcodes-ons-postcodes-directory-feb22.csv to the data/raw/ folder.

6. Run notebooks/NB01-Data-Collection.ipynb to collect TfL API data. Populates data/raw/all_responses.json.

7. Run notebooks/NB02-Data-Transformation.ipynb to flatten the JSON, merge with the ONS Postcode Directory, and save the cleaned DataFrame to data/processed/journeys_processed.csv.

8. Browse notebooks/NB03-Exploratory-Data-Analysis.ipynb to see the analysis and the polished insight charts.

## Limitations

* Single collection date (Thursday 14 May 2026); results may differ on other days
* Morning peak only; the evening peak window (16:00 to 19:00) was not collected
* Four destinations is a small sample for deprivation-category comparison
* TfL Journey Planner returns estimated, not actual, journey times

## Background

This analysis was originally completed for an LSE undergraduate course in data engineering and analysis. The repository has been cleaned up and republished for portfolio purposes. The research design, methodological choices, and analysis are my own.

## Get in touch

If you like the work, get in touch on [LinkedIn](https://www.linkedin.com/in/joel-saldanha-a63020308/) or [GitHub](https://github.com/JoelSaldanha).

## License

MIT
