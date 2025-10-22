# Jupyter Notebook: CSV to Parquet Data Converter for Pharmaceutical Experiment Logs

## Overview
This project provides a **ready-to-run Jupyter Notebook** that converts pharmaceutical experiment data from **CSV** format to **Parquet**, improving performance for analytics pipelines such as **Apache Spark** or **Zeppelin notebooks**.

The notebook uses a **public Kaggle dataset** containing chemical experiment logs with **SMILES strings** and related compound information. It automates loading, conversion, and export of Parquet files with reproducible steps.

---

## Features
- Fetches real-world data directly from Kaggle.
- Converts large CSV datasets to efficient Parquet format.
- Validates successful conversion using pandas DataFrame inspection.
- Easily extensible for bioactivity, drug screening, or chemical analytics.

---

## Prerequisites
- Python 3.9+
- Jupyter Notebook
- Kaggle account and API key (`kaggle.json`)

---

## Setup Instructions

1. **Clone or download** this project folder.

2. Place your Kaggle API key file in the root directory:
   ```bash
   kaggle.json
