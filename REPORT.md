# Analysis Report: TfL Peak vs Off-peak Journey Times

![](figures/banner.png)

**Date:** 23/03/2026  
**Author:** [Joel Saldanha](https://github.com/JoelSaldanha)

This analysis examines the question: **"How does travelling between Inner London and Outer London change when it is done at peak versus off-peak hours?"** with data from the [TfL Journey Planner API](https://api.tfl.gov.uk) and the [ONS Postcode Directory](https://data.london.gov.uk/dataset/postcode-directory-for-london-exp5p/).

## 📌 DECISIONS, DECISIONS, DECISIONS

To answer the question, I made the following choices:

1. **Inner London origin:** I chose WC2A 2AE (LSE's postcode) as the Inner London origin. For the purposes of this analysis, Inner London is defined as the 12 boroughs historically designated under the London Government Act 1963: Camden, Greenwich, Hackney, Hammersmith and Fulham, Islington, Kensington and Chelsea, Lambeth, Lewisham, Southwark, Tower Hamlets, Wandsworth, and the City of Westminster. LSE falls within this boundary and represents a realistic commuting scenario of a student or worker travelling outward to Outer London. Its IMD rank of 5,794 places it in the less deprived half of London postcodes, which is noted as a methodological consideration in the reflection below.

2. **Outer London destination(s):** I chose four Outer London destinations, selected using IMD deprivation rankings from the ONS Postcode Directory, to allow comparison between deprived and wealthy areas. Outer London is defined as all 21 London boroughs outside the Inner London definition above. Two destinations represent highly deprived areas: IG11 0NJ in Barking and Dagenham (IMD rank 2,669) and CR0 2RZ in Croydon (IMD rank 1,096). Two represent least deprived areas: RM14 2BU in Havering (IMD rank 32,563) and BR5 1QE in Bromley (IMD rank 32,559). Using two geographically distinct boroughs per deprivation category reduces the risk that findings simply reflect the transport characteristics of one specific location rather than deprivation level more broadly.

3. **Peak definition:** Peak is defined using the official [TfL fares page](https://tfl.gov.uk/fares/find-fares/tube-and-rail-fares), which states that peak hours on Tube, DLR, London Overground, Elizabeth line and National Rail services in London are Monday to Friday (excluding public holidays) between 06:30–09:30 and 16:00–19:00. I collected journey data at five time slots within the morning peak window: 07:00, 07:30, 08:00, 08:30, and 09:00 on Thursday 14th May 2026. Using five time slots rather than a single point captures variation within the peak window and produces more reliable mean estimates.

4. **Off-peak definition:** Off-peak is defined as all times outside the TfL peak windows above. I collected journey data at five off-peak time slots: 11:00, 11:30, 12:00, 12:30, and 13:00 which are all well outside any TfL peak window. The same date (Thursday 14th May 2026) was used for all requests to minimise the effect of external factors that vary by date, such as events or disruptions. Thursday 14th May was chosen as a typical weekday with no bank holidays in the surrounding period (nearest are 4th and 25th May).

5. **What I measure:** Journey duration in minutes is used as the primary metric, as returned by the TfL Journey Planner API. This is the most direct measure of how peak hours affect travel time for commuters. The key analytical metric is the **peak vs off-peak delta** (peak mean duration minus off-peak mean duration) per destination and per deprivation category. Absolute durations are not compared across areas because the destinations are at different distances from LSE, which would confound any comparison, the delta controls for this by comparing each area to itself.

6. **Other:** API calls were made using the TfL Journey Planner endpoint with the `app_key` parameter. A `time.sleep(2)` delay was applied between requests to respect the rate limit. Three journey options are returned per request, giving 15 journeys per area per time period (5 time slots × 3 options). All raw responses were saved to `data/raw/all_responses.json` before transformation. No responses failed or returned empty data.

---

## 🤖 AI Usage

I used Claude (Anthropic) throughout this project as a thinking partner and code reviewer rather than as a code generator. I used it to sense-check my analytical decisions for example, it helped me realise the benefit of utilising more than one data point for the analysis. I also used it to review my markdown reflections for coherence and to ensure course activity citations were correctly attributed.. Furthermore, using AI to proof read my notebooks really helped me remove any errors in my code and even heped suggest some improvements. All code was written and run by me in Jupyter notebooks. I used online websites to understand what different functions did (e.g. in matplot) however I did use AI to help when I had issues with graphs and wanted to see how to make them clearer. My chatlogs can be found here: [Mini Project 2 Chat](https://claude.ai/share/96ad0a6f-05df-4c23-9c44-32665059bc62)

---

## 🔩 Technical Implementation

Data was collected from the TfL Journey Planner API using the `requests` library (🖥️ W02 Lecture), with the API key loaded securely from a `.env` file using `python-dotenv` (🖥️ W03 Lecture) to ensure credentials were never hardcoded. Destination postcodes were selected using the ONS Postcode Directory, loaded with `pd.read_csv()` and filtered using boolean indexing (🖥️ W04 Lecture), with IMD rankings used to identify deprived and wealthy Outer London boroughs. Raw API responses were saved to JSON (🖥️ W03 Lecture) and then flattened using `pd.json_normalize()` (🖥️ W07 Lecture) before being merged with ONS postcode attributes using `pd.merge()` (🖥️ W08 Lecture). Analysis in NB03 followed the EDA checklist from 🖥️ W09 Lecture including completeness checks, distribution analysis, mean vs median justification, and outlier investigation before producing two polished insights using the `plot_df` pattern and seaborn visualisations (🖥️ W05 and W09 Lecture).

---

## 📊 Insights & Visualisations

### Insight 1: Peak hours add no meaningful journey time penalty from Inner to Outer London - no area differs by more than 2 minutes between peak and off-peak

![Insight 1 — Peak vs off-peak delta by area](figures/insight1_delta_by_area.png)

Across all four Outer London destinations, the difference between mean peak and mean off-peak journey duration is negligible. Three of the four areas (Barking: −0.53 min, Croydon: −2.13 min, Havering: −0.13 min) show a negative delta, meaning peak journeys are marginally faster than off-peak. Only Bromley shows a positive delta (+1.13 min). A null result is still a finding as the absence of a meaningful peak penalty directly answers the research question. One plausible explanation is that these routes are primarily rail-based and operate on fixed timetables that are largely maintained during peak hours. This is a correlational observation; the data cannot establish why the peak penalty is absent, and external factors such as route type and service frequency cannot be separated from time period effects with this dataset.

---

### Insight 2: Deprivation category shows no consistent peak penalty - if anything, the pattern runs counter to expectations

![Insight 2 — Peak vs off-peak delta by deprivation](figures/insight2_delta_by_deprivation.png)

Grouping destinations by deprivation category, deprived areas show a combined delta of −1.33 minutes (peak marginally faster) while wealthy areas show +0.50 minutes (peak marginally slower). The area-level breakdown shows this small wealthy-area penalty is driven almost entirely by Bromley (+1.13 min), while Havering is essentially flat (−0.13 min). It would be incorrect to conclude that deprivation causes a peak advantage as the destinations differ in location, transport links, and service frequency in ways that all correlate with both deprivation and journey time. The delta comparison controls for distance by comparing each group to itself, but with deltas under 2 minutes and only 5 time slots per period, the differences could reflect natural variation in TfL journey planning rather than a genuine effect. A larger dataset spanning multiple dates and including the evening peak window (TfL defines a second peak at 16:00–19:00) would be needed to test whether this pattern is consistent.

---

## 📝 Reflection

This project allowed me to build a complete data science pipeline from scratch, from API authentication and raw data collection through to exploratory analysis and polished visualisation. It allowed me to be constantly applying techniques introduced across the course in an integrated way rather than in isolation.

The most valuable methodological lesson came when I initially attempted to compare absolute 
journey durations between deprived and wealthy areas, before realising this was confounded 
by distance as Havering and Bromley are simply further from LSE than Barking and Croydon. 
Switching to the peak vs off-peak delta within each area, rather than comparing raw times 
across areas, produced a more honest and defensible answer to the research question. This 
taught me that choosing the right metric matters as much as collecting the right data.

If I were to do this again, I would collect data across multiple dates to test whether the near-zero delta is consistent week to week, and include the evening peak window (16:00–19:00) to check whether the morning peak is atypically flat. I would also consider using multiple Inner London origins to test whether the pattern holds beyond LSE, which sits in a less deprived area and may not be representative of all Inner London commuters. Finally, the TfL Journey Planner returns planned journey times rather than actual travel times and so incorporating real-time delay data would give a more accurate picture of how peak hours affect commuters in practice.
