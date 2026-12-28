# Data Analytics Portfolio: Ashutosh Tembhekar

A single-page portfolio of end-to-end data analytics and engineering projects built with Python, SQL, R, DuckDB, Apache Airflow, Kafka and Tableau. Each project has automated tests, CI checks and either a live dashboard or a runnable pipeline, and the model results are reported as they came out, including near-chance scores.

## Live Site

**https://ashutoshtembhekar.github.io/Data-Analytics-Portfolio-Reproducible-Pipelines-Honest-Metrics/**

## What Is on the Page

```mermaid
flowchart LR
    N["Sticky navigation"] --> H["Home<br/>intro, portrait, links"]
    H --> A["About<br/>journey and four strengths"]
    A --> E["Experience<br/>Accenture, KPMG"]
    E --> P["Portfolio<br/>4 featured + 11 more projects"]
    P --> ED["Education and certifications"]
    ED --> S["Skills<br/>4 skill groups"]
    S --> C["Contact<br/>LinkedIn, GitHub, email form"]
```

## Featured Projects

| Project | Headline result | Links |
| :--- | :--- | :--- |
| **IMDb Box-Office Intelligence** | Logistic model, ROC-AUC **0.771** | [Dashboard](https://ashutoshtembhekar.github.io/imdb-box-office-intelligence/) · [Repo](https://github.com/AshutoshTembhekar/imdb-box-office-intelligence) |
| **Retail ELT with Airflow and Tableau** | 4-task Airflow DAG, baseline ROC-AUC **0.4974** | [Dashboard](https://ashutoshtembhekar.github.io/retail-elt-airflow-tableau/dashboard.html) · [Repo](https://github.com/AshutoshTembhekar/retail-elt-airflow-tableau) |
| **Retail Analytics in R and Spark** | `testthat` data contract, baseline ROC-AUC **0.5126** | [Repo](https://github.com/AshutoshTembhekar/retail-spark-r-analytics) |
| **AdTech Real-Time ROAS Guardrail** | Kafka and PostgreSQL streaming pipeline | [Repo](https://github.com/AshutoshTembhekar/adtech-realtime-roas-guardrail) |

## More Projects

| Project | Links |
| :--- | :--- |
| **SaaS Revenue Audit (MongoDB + Iceberg)**: $49,038 of exposure found in a synthetic ledger | [Scorecard](https://ashutoshtembhekar.github.io/saas-revenue-audit-mongo-iceberg/) · [Repo](https://github.com/AshutoshTembhekar/saas-revenue-audit-mongo-iceberg) · [Case study](https://github.com/AshutoshTembhekar/saas-revenue-audit-mongo-iceberg/blob/main/CASE_STUDY.md) · [Success story](https://github.com/AshutoshTembhekar/saas-revenue-audit-mongo-iceberg/blob/main/SUCCESS_STORY.md) · [Slide deck](https://github.com/AshutoshTembhekar/saas-revenue-audit-mongo-iceberg/raw/main/SaaS%20Revenue%20Leakage%20%26%20ASC%20606%20Close-Integrity%20Audit.pptx) |
| **Adidas pricing elasticity** | [Simulator](https://ashutoshtembhekar.github.io/adidas-sales-pricing-analytics/) · [Repo](https://github.com/AshutoshTembhekar/adidas-sales-pricing-analytics) |
| **AirPulse air quality engine** | [Simulator](https://ashutoshtembhekar.github.io/air-quality-intelligence-engine/) · [Repo](https://github.com/AshutoshTembhekar/air-quality-intelligence-engine) |
| **Blinkit retail data warehouse** | [Dashboard](https://ashutoshtembhekar.github.io/blinkit-qcommerce-dw/blinkit_dashboard.html) · [Repo](https://github.com/AshutoshTembhekar/blinkit-qcommerce-dw) |
| **Credit risk lakehouse** | [Simulator](https://ashutoshtembhekar.github.io/credit-risk-lakehouse/) · [Repo](https://github.com/AshutoshTembhekar/credit-risk-lakehouse) |
| **Healthcare ingestion pipeline** | [Repo](https://github.com/AshutoshTembhekar/healthcare-analysis) |
| **Pokémon TCG ingestion API** | [Explorer](https://ashutoshtembhekar.github.io/pokemon-tcg-fde-api/) · [Repo](https://github.com/AshutoshTembhekar/pokemon-tcg-fde-api) |
| **Pokémon TCG market and combat API** | [Explorer](https://ashutoshtembhekar.github.io/pokemon-tcg-fde-api-v2/) · [Repo](https://github.com/AshutoshTembhekar/pokemon-tcg-fde-api-v2) |
| **Steam market intelligence** | [Dashboard](https://ashutoshtembhekar.github.io/steam-market-intelligence/) · [Repo](https://github.com/AshutoshTembhekar/steam-market-intelligence) |
| **Supply chain inventory optimization** | [Simulator](https://ashutoshtembhekar.github.io/supply-chain-inventory-optimization/) · [Repo](https://github.com/AshutoshTembhekar/supply-chain-inventory-optimization) |
| **Zomato market intelligence** | [Repo](https://github.com/AshutoshTembhekar/zomato-market-analysis) |

## Tech Stack

`HTML` · `CSS` · `JavaScript` · `GitHub Pages`. There is no build step and no framework.

## Files

| File | Purpose |
| :--- | :--- |
| `index.html` | The whole portfolio: dark theme, responsive layout, sticky navigation and a contact form |
| `60972.png` | Portrait used in the home and About sections |
| `README.md` | This file |

## Run Locally

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Set Up the Contact Form

The form opens the visitor's email app with a pre-filled message. Set the recipient near the bottom of `index.html`:

```javascript
var CONTACT_EMAIL = "you@example.com";
```

Until it is set, the form tells visitors to use LinkedIn instead.

## Deploy

1. Push `index.html` and `60972.png` to the repository root.
2. Go to **Settings → Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.
3. The site updates within a minute or two of each push.

## Author

**Ashutosh Tembhekar**: Data Analytics Portfolio

[GitHub](https://github.com/AshutoshTembhekar) | [LinkedIn](https://www.linkedin.com/in/ashutoshtembhekar/)