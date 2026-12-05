# Overview of International Data in Tourism

## Summary

The aim of this project is to analyze international tourism data from
[UN Tourism](https://www.untourism.int/tourism-statistics/tourism-statistics-database)
using R. I cleaned and combined five data sets and created an R Markdown report
with two figures and one table. The results show that domestic tourism had the
most trips in 2019 and was the most resilient type of tourism during the
COVID-19 pandemic, and that tourism direct GDP is highest in small islands and
territories.

## Data

The tourism data cover 201 countries and territories and are organized in five groups:

- Inbound: trips by non-resident tourists, by purpose (business, personal or total)
- Outbound: trips by residents to other countries, by visitor type
- Domestic: trips by residents within their own country, by visitor type
- TDGDP: tourism direct GDP as a percentage of total GDP (SDG indicator 8.9.1)
- Employment: number of employed persons in the tourism industries (SDG indicator 8.9.2)

Countries report these data to UN Tourism (2025a, 2025b) through annual
statistical questionnaires, following the International Recommendations
for Tourism Statistics 2008 (United Nations & World Tourism Organization, 2010).
Important detail about trips and people: the data count trips, not people, so one
person can make several trips. Tourists stay overnight, excursionists return
the same day, and visitors are the total of both.


## Files 

| File / folder | Description |
|---|---|
| `README.md`             | Description of the project, data and files |
| `tourism_data_pbv.Rmd`  | R Markdown report with all the code: data cleaning, figures, table and results |
| `tourism_data_pbv.html` | Knitted version of the report |
| `tourism_data_pbv.pdf`  | Knitted version of the report  |
| `tourism_data_pb.Rproj` | RStudio project file |
| `.gitignore`            | Files that Git ignores |
| `data/clean/`           | Clean data exported from the report (5 CSV files, same names as the raw files) |

Raw data
- 1._UN_Tourism_inbound_arrivals_by_purpose_12_2025.xlsx | Inbound trips
- 2._UN_Tourism_outbound_departures_12_2025.xlsx         | Outbound trips
- 3._UN_Tourism_domestic_trips_12_2025.xlsx              | Domestic trips
- 4._UN_Tourism_8_9_1_TDGDP_04_2025.xlsx                 | Tourism direct gross domestic product
- 5._UN_Tourism_8_9_2_employed_persons_04_2025.xlsx      | Employment in tourism
- Also, this data can be downloaded here: https://outlookuga-my.sharepoint.com/:u:/g/personal/pjb00600_uga_edu/IQAU_Lw2_Sb-TKapmW9Ta5_aAePG_4YSnvILr5948ecC114?e=aqazMh

## How to reproduce

Install the packages:

`install.packages(c("tidyverse", "here", "readxl"))`

Then open `tourism_data_pb.Rproj` in RStudio and knit `tourism_data_pbv.Rmd`.

Observations:
- For definitions of tourism terms, see the
  [UN Tourism glossary](https://www.untourism.int/glossary-tourism-terms) and the
  [IRTS 2008](https://unstats.un.org/unsd/publication/Seriesm/SeriesM_83rev1e.pdf).
- The raw files include a `notes` column with country-specific comments. For
  example, for Chile, tourist travel estimates are derived from big data methods
  using telecommunications records, and the Chilean Antarctic region is excluded
  as both a point of origin and destination.


## Sources
- UN Tourism. (2025a). *Tourism statistics database*. [Data set] Retrieved
  November, 2, 2026, from https://www.untourism.int/tourism-statistics/tourism-statistics-database
- UN Tourism. (2025b). *Key tourism statistics: Macroeconomic indicators*. [Data set]
  Retrieved November, 2, 2026, from https://www.untourism.int/tourism-statistics/tourism-data-macroeconomic-indicators
- UN Tourism. (2025c). *50 years of tourism: 1975–2025*. Retrieved December 4,
  2026, from https://www.untourism.int/50-years-of-tourism-1975-2025
- United Nations & World Tourism Organization. (2010). *International
  Recommendations for Tourism Statistics 2008* (Studies in Methods, Series M
  No. 83/Rev.1). United Nations.
  
## Author and contact

Peter Bravo V. – University of Georgia
FANR 5050/7050 Data Management and
Reproducible Science (Fall 2026). Questions and comments are welcome through
[Issues](https://github.com/pbravovi/tourism_data_pb/issues) or by email:
peter.bravo@uga.edu.



