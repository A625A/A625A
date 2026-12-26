<div align="center">

# Andrew Arrivillaga Arana

**Data Science Engineering student at Universidad del Valle de Guatemala (UVG)**

I work on applied statistics, machine learning, data engineering, and backend development through academic, personal, and hackathon projects. I am particularly interested in building reliable data pipelines and integrating analytical models into software systems.

[LinkedIn](https://www.linkedin.com/in/andrew-arrivillaga-arana-2a898a340/) · [Email](mailto:andrewalexander05626@gmail.com)

</div>

## Technical Skills

**Programming**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?logo=postgresql&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

**Data & Analytics**

![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?logo=duckdb&logoColor=black)
![Apache Parquet](https://img.shields.io/badge/Apache%20Parquet-50ABF1)
![MiniZinc](https://img.shields.io/badge/MiniZinc-3855A3)

Applied statistics · Monte Carlo simulation · Feature engineering · Data quality · Classification · Clustering · Time-series analysis

**Software & Databases**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST-APIs-005571)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?logo=sqlalchemy&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![Drizzle ORM](https://img.shields.io/badge/Drizzle-ORM-C5F74F?logo=drizzle&logoColor=black)

**Development & Testing**

![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker%20Compose-2496ED?logo=docker&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?logo=pytest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?logo=vitest&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=black)

**Frontend & Apps**

![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![React Native](https://img.shields.io/badge/React%20Native-61DAFB?logo=react&logoColor=black)
![Expo](https://img.shields.io/badge/Expo-000020?logo=expo&logoColor=white)
![Jinja2](https://img.shields.io/badge/Jinja2-B41717?logo=jinja&logoColor=white)

## Featured Projects

### [Banking Support ML System](https://github.com/A625A/factored-ai-banking-agent)

Team project for the Factored AI & Data Hackathon 2026. The system integrates a bilingual intent classifier into FastAPI and was deployed as a public demo on Oracle Cloud using synthetic customer data.

- Built a reproducible evaluator covering 60 Spanish/Portuguese scenarios.
- Developed DuckDB/SQL data quality checks and PostgreSQL-backed workflows for controlled actions and human handoff.
- Added backend operational metrics and contributed to model-to-backend integration.

Classifier training, AWS S3 ingestion and public deployment were team contributions, not individual work.

`Python` `scikit-learn` `FastAPI` `PostgreSQL` `DuckDB` `Docker`

[Demo video](https://youtube.com/watch?v=WtR6R8uWQwY&feature=youtu.be)

---

### [INE FARO — Statistical & Territorial Intelligence](https://github.com/A625A/INE-FARO)

Team project developed for the INE Guatemala Datathon 2026. An interactive platform for exploring Guatemala's informal economy and identifying territorial contrasts using official data.

- Integrates INE and Banco de Guatemala data across 22 departments.
- Uses a deterministic rule-based radar with 44 findings and 21 sensitivity scenarios.
- Includes survey-weighted estimates, approximate statistical precision measures, reproducible processing and a documented suite of 231 passing software tests.

These are team-level results from the prototype, not individual contributions or an official INE deployment.

`Python` `Pandas` `NumPy` `Streamlit` `Altair` `Pytest`

[Live Demo](https://ine-faro.streamlit.app/) · [Demo video](https://youtu.be/GJHaQwxRxqs)

---

### [Fuel Inventory Optimization with R and MiniZinc](https://github.com/A625A/fuel-inventory-optimization-r)

Academic project using 731 historical UK petrol sales observations to study replenishment policies under uncertain demand.

- Compared 36 candidate policies and validated finalists using 500 simulation trajectories.
- Used R for Monte Carlo simulation, confidence intervals and sensitivity analysis, and MiniZinc for constrained policy selection.
- Achieved a 55.91% reduction in simulated average inventory with a 99.55% volume-based service level. These are simulation results, not measured commercial savings.

`R` `MiniZinc` `Monte Carlo` `Statistical validation`

---

### [Crypto Market Intelligence Pipeline](https://github.com/A625A/Crypto-Market-Intelligence-Pipeline)

Data pipeline and dashboard for BTC, ETH and SOL. It combines market, macroeconomic and sentiment data for research, forecasts the next day from Binance prices, and tests each forecast on past days.

- Implemented time-aware feature engineering, source validation, auditable news snapshots and FinBERT sentiment features.
- The 80% price range contained 80.0% of 4,290 daily closes in a backtest from January 2023 to November 2026.
- The move size forecast missed by 1.73 percentage points on average over 96 days, against 2.14 for assuming the same move as today.
- Up or down calls did not reliably beat a simple guess, even after testing news, Fear & Greed, longer history and buying pressure.

These are results on past days, not live performance or trading returns.

`Python` `Pandas` `NumPy` `scikit-learn` `Streamlit` `Parquet` `FinBERT` `Pytest`


## Additional Projects

- [Fuel Station Operations & Analytics Prototype](https://github.com/A625A/GasolineraGestion) — fuel inventory, forecasting and location analytics prototype using demo data.
- [Güteli Bakery](https://github.com/A625A/guteli-bakery) — full-stack ordering application with PostgreSQL, protected admin routes and automated tests.
- [Fuel Rewards Mobile App](https://github.com/A625A/GasStationApp) — React Native / Expo loyalty-app prototype.
- [TempCheck](https://github.com/A625A/TemptCheck) — transport-risk MVP using a rule-based score, not a trained predictive model.

Other repositories include university coursework in Java, SQL, databases and numerical methods.
