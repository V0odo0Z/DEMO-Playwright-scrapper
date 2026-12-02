# Playwright Job Scraper Demo (Indra Careers)

Automated web scraper built with **Python** and **Playwright** to extract and filter entry-level / junior IT job openings in real time.

> **Context:** This repository is a single-portal public demo extracted from a broader personal automation engine that monitors multiple job boards simultaneously to streamline job hunting.

## Features
* **Headless Browser Automation:** Navigates dynamic JavaScript-rendered portals (SAP SuccessFactors) using Firefox via Playwright.
* **Keyword Filtering:** Extracts job titles and direct URLs, filtering opportunities by customizable junior/entry-level keywords (`junior`, `entry-level`, `starter`).
* **Performance Tracking:** Measures execution time per scraping cycle.

## Tech Stack
* **Language:** Python 3.x
* **Automation:** Playwright (`sync_api`)

## Quick Start

1. **Clone the repository:**
   ```bash
   git clone https://github.com/V0odo0Z/DEMO-Playwright-scrapper
   cd DEMO-Playwright-scrapper
   ```

2. **Install dependencies:**
   ```bash
   pip install playwright
   playwright install firefox
   ```

3. **Run the script:**
   ```bash
   python DemoPlaywrightScrapper.py
   ```
   *(Note: Change `UI = True` in the script configuration if you want to watch the browser execution visually).*

## Example Output
```text
Iniciando automatización con Playwright...
Iniciando busqueda en INDRA...
Página cargada.
----- Ofertas encontradas: 12 -----
...
--------- OFERTAS JUNIOR --------- (2)
Junior Backend Developer --> Link: https://indragroup.com...
Automatización finalizada en 4.3210 segundos.
```
