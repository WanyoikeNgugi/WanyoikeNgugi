# James Ngugi

**Data and AI Engineer | Business Intelligence Developer** in Nairobi, Kenya. I build data pipelines, warehouse models, dashboards and AI features that turn raw data into answers people can rely on.

As a BI and Data Developer at Equity Group Holdings, I work on ETL pipelines, performance scorecards, and anti-money-laundering and regulatory reporting across several East and Central African markets. My degree is in actuarial science, and I moved into data engineering from AML analytics.

## Featured project: [football-intelligence](https://github.com/WanyoikeNgugi/football-intelligence)

A Fantasy Premier League data platform that runs itself after every finished gameweek.

```mermaid
flowchart LR
    A[FPL API<br/>Understat<br/>10 seasons of history] --> B[(Postgres)]
    B --> C[dbt<br/>staging to marts]
    C --> D[Points predictor<br/>scikit-learn]
    C --> E[FastAPI and Streamlit]
    D --> E
```

- **Orchestration:** Airflow runs extract, load, transform and predict.
- **Modelling:** three dbt layers, with 30 schema tests on every build.
- **Prediction:** 20% lower error than a rolling-average baseline on a held-out season.
- **Plain-English questions:** Claude writes the SQL. It is checked against a table allowlist, then run by a read-only database role.

[How it works](https://github.com/WanyoikeNgugi/football-intelligence/blob/HEAD/docs/architecture.md) · [Run it yourself](https://github.com/WanyoikeNgugi/football-intelligence/blob/HEAD/docs/running.md)

## Building now

A crypto market lakehouse on my home server, combining live Binance trades with historical data. I'm using it to learn Apache Iceberg.

## Tools

| | |
| --- | --- |
| **At work** | Oracle, PL/SQL, Oracle Data Integrator, Python, Power BI |
| **In my projects** | PostgreSQL, dbt, Airflow, Docker, FastAPI, Streamlit, scikit-learn |
| **Certifications** | CAMS (Certified Anti-Money Laundering Specialist), Microsoft Azure Data Fundamentals (DP-900) |

## Contact

[LinkedIn](https://www.linkedin.com/in/james-ngugi-a236b5112) · [jamesngugi967@gmail.com](mailto:jamesngugi967@gmail.com)
