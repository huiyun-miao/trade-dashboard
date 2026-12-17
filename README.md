# Trade Dashboard

An interactive dashboard for exploring international trade data, built with Python and Dash.

**[Live Demo](https://trade-dashboard-tnw4.onrender.com)**

## Overview

This project visualises Finland's international trade statistics through an interactive dashboard. It provides an overview of trade trends and allows users to explore trade relationships across countries, continents, and product categories.

## Features

- **Trade Trends:** Explore import and export trends, including overall trade balance over time.
- **Top Trading Partners:** Compare trade volumes across the top 20 trading partners.
- **Trade by Continent:** Examine the distribution of international trade across continents.
- **Trade by Categories:** Explore the breakdown of trade by goods and services.

## Technologies

- **Python** – Data processing and application logic
- **Dash** – Interactive web application framework
- **Plotly** – Data visualisation
- **Pandas** – Data manipulation and analysis
- **OpenPyXL** – Excel data handling
- **Bootstrap Components** – Dashboard layout and styling

## Run Locally

Clone the repository:

```bash
git clone https://github.com/huiyun-miao/trade-dashboard.git
cd trade-dashboard
```

Create and activate a virtual environment:

```bash
python3.10 -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
python src/app.py
```

Open `http://127.0.0.1:8050/` in your browser.

## Data

The dashboard uses trade statistics stored in an Excel file (`Trade.xlsx`) included in the repository.
