# Global Power Plant Database: Exploratory Data Analysis and Visualization

An exploratory data analysis of the World Resources Institute (WRI) Global Power
Plant Database, examining the composition, history, and geographic spread of
power generation infrastructure worldwide.

## Overview

This project analyses 34,936 power plants across 167 countries using the WRI
Global Power Plant Database (v1.3.0). The work covers a full data cleaning and
auditing process followed by four focused visual analyses, each answering a
specific research question.

The four research questions are:

1. **Fleet composition** — how power generation capacity is split across fuel types.
2. **Temporal evolution** — how the mix of plants and capacity has changed over the decades.
3. **Geographic distribution** — how plants and capacity are spread across countries and continents.
4. **Capacity factor analysis** — how reported generation compares to installed capacity.

## Dataset

- **Source:** WRI Global Power Plant Database, v1.3.0
- **Coverage:** 34,936 plants across 167 countries
- **Access:** [WRI Global Power Plant Database](https://datasets.wri.org/dataset/globalpowerplantdatabase)

## Methods

The analysis follows an incremental, documented workflow:

- Library imports and data loading
- Missingness auditing across all columns
- Column removal with recorded justification
- Row-level integrity checks
- Derived variables: log capacity, decade, continent mapping, and a reported-generation flag
- Four question-specific visualizations

## Tech Stack

- Python
- Jupyter Notebook
- pandas, matplotlib, seaborn

## Repository Structure
