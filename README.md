# Intersteno Internet Contest 2026 – Power BI report

An interactive Power BI map of the results of the **Intersteno Internet Contest 2026**, the online
typing competition organised by Intersteno (International Federation for Information and
Communication Processing).

825 participants from 20 countries. Hover over a country to see how it performed.

![Italy tooltip](images/Italy.png)

## What the report shows

For every country, the map tooltip shows:

| Field | How it is calculated |
|---|---|
| Number of participants | count of participants |
| Average score | mean of `Score` |
| Median score | median of `Score` |
| Best score | max of `Score` |
| Best rank | rank of the country's best score among all countries (DAX `RANKX`, dense) |

```DAX
Best Rank =
RANKX (
    ALL ( Intersteno_IC_2026[Country] ),
    CALCULATE ( MAX ( Intersteno_IC_2026[Score] ) ),
    ,
    DESC,
    DENSE
)
```

The largest teams came from Turkey (211), the Czech Republic (180), Croatia (155) and Slovakia (141).

![Slovakia tooltip](images/Slovakia.png)

## Data pipeline

1. **Source** – the official results table published by Intersteno (participant, city and
   country, club, characters typed, errors, penalty, net score, language, keyboard).
2. **Cleaning in Excel** – the country is extracted from the "City, Country" field with
   `TRIM(MID(... SEARCH(",", ...) + 1 ...))`, country codes are mapped to full names so the map
   visual geocodes them correctly, and only `Participant`, `Country`, `Score` are kept.
3. **Power Query** – the clean sheet is loaded, headers promoted, types set (`Score` as integer).
4. **Model and visual** – one table, one DAX measure, a filled map with tooltips.

The published dataset ([`data/`](data/)) contains only participant name, country and final score,
as shown in the public ranking.

## Repository structure

```
data/
  Intersteno_IC_2026.xlsx   clean dataset used by the report
  Intersteno_IC_2026.csv    same data as CSV
report/
  Intersteno_IC_2026.pbix   full report (data included)
  Intersteno_IC_2026.pbit   template that loads the data directly from this repository
images/                     screenshots
```

## How to open it

You need [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).

- **Quickest:** download `report/Intersteno_IC_2026.pbix` and open it.
- **Template:** open `report/Intersteno_IC_2026.pbit`. It reads the Excel file straight from
  GitHub with `Web.Contents`, so it works on any PC without changing paths. If Power BI asks how to
  connect, choose *Anonymous*.

## Tools

Excel · Power Query (M) · DAX · Power BI Desktop

## Author

**Andrea Akhlaghi Farsi** – data analyst, Milan.
I also took part in the contest: 3rd overall and best Italian score (7,307).
[LinkedIn](https://www.linkedin.com/in/andreaak)

Results data © Intersteno. This repository is an independent analysis and is not affiliated with
Intersteno.
