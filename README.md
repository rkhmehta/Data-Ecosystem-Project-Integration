# Data Ecosystem Integration: Yelp and NFT Sales

Builds a small data ecosystem that pulls from two very different sources (Yelp business data and NFT sales from a blockchain analytics API), stores both in **MongoDB Cloud**, and analyzes them with **KNIME** workflows.

## Architecture

```
Yelp dataset ──► KNIME ETL workflow ─────────────┐
                                                  ├──► MongoDB Cloud ──► KNIME insights workflows
Flipside API ──► Python (JSON → DataFrame) ──────┘
```

## Pipelines

**Yelp data**
- Extracted, transformed and loaded into a MongoDB cluster with the KNIME "Yelp DataBase" workflow.

**NFT sales (Pudgy Penguins collection)**
- A Python script calls the Flipside data API, converts the JSON response into a pandas DataFrame, and loads it into MongoDB.
- The KNIME "NFT Sales Insights" workflow analyzes and visualizes sales activity.

## Tech stack

Python · pandas · REST API (Flipside) · MongoDB Cloud · KNIME

## Skills demonstrated

- Integrating structured and API-sourced data into one NoSQL store
- Low-code ETL and analytics with KNIME
- Working with JSON from an external API

## Author

**Raj Mehta** · [LinkedIn](https://www.linkedin.com/in/rajmehta1120)
