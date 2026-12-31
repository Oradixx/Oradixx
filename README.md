<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Clément Vurpillot · Data &amp; AI at ESILV · Incoming Data Quality Challenge Intern at Aubay, Feb–Aug 2027">
</picture>

I’m a final-year **Data & AI** engineering student at **ESILV** in the Paris region. I build pipelines for time series, from ship engine readings every second to electricity demand across France every hour.

**Incoming Data Quality Challenge Intern at Aubay** · Feb–Aug 2027 · 6 months

[Portfolio · Éditorial](https://oradixx.github.io/) · [Marée · interactive edition](https://oradixx.github.io/showcase/) · [My Software Factory](https://github.com/Oradixx/my-software-factory) · [LinkedIn](https://www.linkedin.com/in/clement-vurpillot/)

*The waves trace 336 hourly readings from France Grid Forecast. Éditorial and Marée show the same data in two of the portfolio’s six styles.*

## Featured Projects

**[France Grid Forecast](https://github.com/Oradixx/france-grid-forecast)** · [Live forecasts](https://oradixx.github.io/france-grid-forecast/)

Every day, my pipeline runs 19 dbt checks before publishing tomorrow’s hourly forecast. Over 90 days of live forecasts (September 27 to December 30, 2026), the model’s **mean absolute percentage error was 2.28%**, compared with **1.64%** for RTE and **6.70%** for a baseline that repeats the previous week’s demand.

**[Sluice](https://github.com/Oradixx/sluice)** · [Simulate a task](https://oradixx.github.io/sluice/)

I built Sluice to plan how a coding agent assigns work across AI subscriptions, APIs and local models. You can trace a task, see who reviews it and simulate what happens when a quota runs out. The simulation runs in your browser without calling any models.

**[My Software Factory](https://github.com/Oradixx/my-software-factory)** · [How it fits together](#software-factory)

I document how I route coding tasks, review changes and test local models. On my 24 GB Mac, `qwen4` generated **69 tokens per second** and passed **30 of 32** held-out runs across 16 tasks.

**[Bief](https://github.com/Oradixx/Bief)**

I built a Swift app for the macOS menu bar to see how quickly I’m using my AI quotas. It compares current usage with a steady pace and keeps **eight weeks** of weekly peaks.

**[Chip Advisor](https://github.com/alvaro-serero/nfl-chip-advisor)** · [Live demo](https://chip-advisor-rouge.vercel.app/)

Our team of three took **2nd place** at the NFL Big Data Bowl Paris Side Quest. In eight weeks of 2021 tracking data, edge rushers applied **26% less pressure** when an in-line tight end briefly blocked them before running a route.

**[Insurance Reviews NLP](https://github.com/Oradixx/insurance-reviews-nlp)**

We used about 24,000 French insurance reviews to study rating prediction. On 4,814 test reviews, our MiniLM model matched **54%** of ratings exactly and came within one star on **89%**.

**[Data Plumber](https://github.com/Oradixx/data-plumber)** · [Play in the browser](https://oradixx.github.io/data-plumber/)

Sort records by hand, automate the checks, then keep a live pipeline running. On the final puzzle, the solver found **one winning layout** among roughly 500 legal routes.

## More Public Projects

- **Analytics** · [Rift Scout](https://github.com/Oradixx/rift-scout) · [TripAdvisor Recommender](https://github.com/Oradixx/tripadvisor-recommender) · [Car Price Prediction](https://github.com/Oradixx/Car_Price_Prediction_Project)
- **Systems** · [CryptoIndexLab](https://github.com/Oradixx/CryptoIndexLab) · [MovieLens NoSQL](https://github.com/Oradixx/movielens-nosql) · [Packet Sniffer in Rust](https://github.com/Oradixx/Packet_Sniffer_Rust)
- **Resources** · [AI-library](https://github.com/Oradixx/AI-library) · [Data Interview Prep](https://github.com/Oradixx/data-interview-prep)
- **Templates** · [Data Pipeline](https://github.com/Oradixx/data-pipeline-template) · [Python](https://github.com/Oradixx/python-project-template) · [Course Projects](https://github.com/Oradixx/course-project-template)

## Software Factory

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/factory-dark.svg">
  <img src="assets/factory-light.svg" width="100%" alt="T3 Code routes tasks by role. My Apple M5 Mac with 24 GB RAM can wake the InstaBox Linux VM. My iPhone connects to the VM through T3 Connect. Local models stay on the Mac.">
</picture>

- **Routing** · T3 Code selects models by task, from research and implementation to testing and review.
- **Review** · I use a second model family for critical changes involving security, risk of data loss, backups, concurrency or public releases. I can also request a review for any other change.
- **Local work** · I run `qwen4` for text and `mflux` for images on the Mac under `sandbox-exec` with no outbound network access.

[Read the benchmarks and lessons learned](https://github.com/Oradixx/my-software-factory)

## Experience & Background

**Aubay** · Incoming Data Quality Challenge Intern · Feb–Aug 2027

**CERTAM** · Data & AI Engineering Intern · Apr–Aug 2026<br>
I built a pipeline for 1 Hz ship engine telemetry. SQL materialized views cut dashboard load time from **3 hours to 30 seconds**. A random forest reconstructed missing particle measurements with **R² up to 0.96**.

**Diduenjoy** · Data Labeling & Quality Supervisor · Internship (Jul–Oct 2024) and freelance work (Aug 2025)<br>
I supervised five interns, audited labels weekly and tracked precision and recall for production NLP models.

**Education** · ESILV, Paris La Défense · Engineering degree in Data & AI, expected Aug 2027. Exchange semester in Data Science & AI at Riga Technical University (RTU), Latvia, Jan–Jun 2025.

**Languages** · French (native) · English (C1, TOEFL ITP 633/677) · German (A2)

## Stack

- **Data engineering** · Python, SQL, dbt, DuckDB, PostgreSQL, TimescaleDB, Parquet, AWS S3, Spark
- **Machine learning** · scikit-learn, LightGBM, PyTorch, Hugging Face, SHAP, MLflow
- **Deployment & monitoring** · Linux, Docker, GitHub Actions, FastAPI, Nginx, Grafana, Streamlit
- **Apps & systems** · Swift, TypeScript, Rust
