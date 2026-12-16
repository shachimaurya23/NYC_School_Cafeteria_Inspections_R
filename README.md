# Exploring Food-Safety Inspection Patterns in NYC School Cafeterias

**STAT GR5702 – Exploratory Data Analysis & Visualization · Fall 2026 · Group 12**
Submitted to Prof. Joyce Robbins

| Team member | UNI |
|---|---|
| Fnu Astha | fa2793 |
| Greeshma Govula | grg2132 |
| Shachi Maurya | sm6166 |

---

## Overview

School cafeterias play an important role in students' health, which makes food safety in schools a public-health issue. The NYC Department of Health and Mental Hygiene (DOHMH) inspects public and private school cafeterias across all five boroughs and records every food-safety violation it finds.

This project uses exploratory data analysis and interactive visualization to find out **which food-safety rules are violated most often, where and in which kinds of cafeterias problems are concentrated, how patterns change over time, and whether problems persist at the same cafeteria**. The results are patterns, not ratings of individual schools or measures of how safe any borough or school type is.

## Research questions

1. What food-safety regulations tend to be violated?
2. How do inspection results differ across the five boroughs of New York City?
3. How have inspection trends changed over time, and how do the boroughs differ?
4. How do inspections of public and private school cafeterias differ?
5. How do the five boroughs' inspection results differ at different times?

## Data

- **Source:**[DOHMH School Cafeteria Inspections (2020–Present)*, NYC Open Data (extract downloaded 22 November 2026)](https://data.cityofnewyork.us/Health/DOHMH-School-Cafeteria-Inspections-2020-Present-/5ery-qagt/about_data).
- **Size:** 20,535 rows and 25 columns.
- **Coverage:** inspections from **21 November 2023 to 19 November 2026** (despite the "2020–Present" label), at **2,282 cafeterias**.
- **Key variables:** cafeteria ID (`Record ID`), school name, borough, inspection date, cafeteria type (`Site Type`), violation code, description and severity level, permit holder (`Permittee`), neighbourhood (`NTA`) and latitude/longitude.

**Unit of analysis.** Each row of the raw file is *one violation*; an inspection that found nothing appears as a single row with a blank violation code. To avoid counting an inspection once per violation, we define an **inspection event = Record ID + Inspection Date**. This gives **11,363 inspections**, and every rate in the project (e.g. "% of inspections with a violation") is computed on inspections, not rows.

## Repository contents

| File | Description |
|---|---|
| `EDAV_School_Cafeteria_Inspections_R.ipynb` | Main analysis notebook (R kernel): data cleaning, all charts and written findings |
| `DOHMH_School_Cafeteria_Inspections_(2020-Present)_20261122_2.csv` | Raw data from NYC Open Data (not modified) |

| `README.md` | This file |

## How to run

The notebook is written in **R** and runs in **Google Colab** (R runtime) or **Jupyter** with the R kernel (IRkernel).

1. **Google Colab:** open the notebook, choose *Runtime → Change runtime type → R*, then upload the CSV using the folder icon on the left sidebar. **Local Jupyter:** put the CSV in the same folder as the notebook and select the R kernel.
2. Run *Runtime → Run all* (or run all cells in order). The first cell installs any missing packages: `tidyverse`, `plotly` and `scales` (`jsonlite` comes with tidyverse). In Colab this takes a few minutes.
3. The notebook finds the CSV automatically; if it can't, set `DATA_PATH` in the first code cell to the file's full path.

**Notes**
- An internet connection is needed: charts load the plotly.js library from `cdn.plot.ly`, and the maps load background tiles from CARTO / OpenStreetMap.
- Colab cannot display R's interactive htmlwidgets by itself, so the notebook includes a small
