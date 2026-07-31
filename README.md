
# Mexico Tariff Exposure Map

An interactive web map showing how U.S. tariffs impact different municipalities and economic sectors across Mexico. Built with Python, SvelteKit, and MapLibre GL, and hosted on GitHub Pages.

---

## About the Project

Changes in U.S. trade policy affect local economies differently depending on their industries. This tool combines business data from DENUE with official map boundaries from INEGI to calculate a local tariff risk score for Mexican municipalities.

---

## Acknowledgments

This project adapts the open-source methodology and web framework developed for mappingtariffs.org by the School of Cities. The adaptation extends the approach to analyze tariff exposure across Mexico. Please see mappingtariffs.org for the original project and methodology.

---

## Key Features

- **Interactive Map:** View municipality-level vulnerability scores using MapLibre GL.
- **Industry Breakdown:** See which sectors (automotive, agriculture, manufacturing) are most exposed.
- **Trade Timeline:** Follow key U.S.–Mexico trade events and policy shifts from 2025 to 2026.
- **Search and Filter:** Find specific states or municipalities quickly.
- **Static Hosting:** Runs entirely on GitHub Pages without needing a dedicated backend server.

---

## How It Works

1. **Data Processing (Python):** Clean DENUE business records, aggregate them by industry code, and join them with INEGI spatial boundaries.
2. **Risk Calculation:** Weight each municipality's vulnerability based on local employment in export-heavy sectors.
3. **Web Interface (SvelteKit):** Render vector tiles and interactive charts on the web.

---

## Tech Stack

- **Data Pipeline:** Python, Pandas, GeoPandas
- **Frontend:** SvelteKit, MapLibre GL JS, Tailwind CSS
- **Hosting:** GitHub Pages (`@sveltejs/adapter-static`)
- **Template Base:** Adapted from open-source mapping code by the School of Cities

---
