## Hi, I'm Clément 👋

Final-year engineering student at **ESILV** (Paris), majoring in **Data & AI**.
I build data pipelines and ML systems end to end — from raw sensor frames to dashboards and models in production.

🎯 **Looking for a 6-month end-of-studies internship or VIE starting February 2027** — Data Engineering, ML Engineering or MLOps, in France or abroad.

### What I've been working on

- **IoT telemetry pipeline** (Data & AI engineering internship, CERTAM, 2026) — CAN bus / J1939 data ingested with Python asyncio into PostgreSQL + TimescaleDB, Grafana dashboards, deployed on a Debian VPS behind Nginx; Random Forest + SHAP model to stand in for faulty sensors.
- **[France Grid Forecast](https://oradixx.github.io/france-grid-forecast/)** — forecasts tomorrow's French electricity consumption every day and scores it against RTE's official forecast: GitHub Actions pipeline, RTE + weather data to Parquet, dbt on DuckDB with blocking data tests, gradient boosting behind a weekly quality gate, live dashboard. First 10 live days: 1.2 % hourly error, level with RTE and ahead of a naive baseline (1.3 %).
- **[CryptoIndexLab](https://github.com/Oradixx/CryptoIndexLab)** — team project: two FastAPI microservices with 2 replicas each behind an Nginx load balancer, one PostgreSQL each on isolated Docker networks, Trivy scan gate in CI. Runs in one click on GitHub Codespaces.
- **[NLP on 24k insurance reviews](https://github.com/Oradixx/insurance-reviews-nlp)** — rating prediction (TF-IDF + SHAP, embeddings + PyTorch), topics, semantic search, a Streamlit RAG app on a local Llama 3, and the baseline served with MLflow, FastAPI and Docker.
- **[TripAdvisor recommender](https://github.com/Oradixx/tripadvisor-recommender)** — team project: recommend a similar place from its reviews only. BM25 as one sparse matrix product (same scores as rank_bm25, 140× faster), TF-IDF, LSA and rank fusion, checked on 20 random splits: the reliable gain comes from tokenization.
- **[MovieLens in Cassandra and Neo4j](https://github.com/Oradixx/movielens-nosql)** — one million ratings modelled as query-first Cassandra tables, then as a graph for recommendations and shortest paths.
- **[Used car price prediction](https://github.com/Oradixx/Car_Price_Prediction_Project)** — team project on a Kaggle Craigslist dataset: cleaning, feature engineering, model comparison up to LightGBM (R² ≈ 0.82).
- **[Data Plumber](https://oradixx.github.io/data-plumber/)** — a casual game about data pipelines: sort rows by hand, automate the checks with pipeline stations, then run a live data factory. TypeScript + Phaser, game logic unit-tested, and a solver that proves the final boss has exactly one solution.
- **[Packet sniffer in Rust](https://github.com/Oradixx/Packet_Sniffer_Rust)** — live capture with libpcap, BPF filters, TCP/UDP/ICMP/ARP decoding, unit-tested.
- **Sentiment analysis, from a hand-written RNN to a small language model** — *coming soon*.

### Tech I use

- **Data** · Python · SQL · dbt · DuckDB · PostgreSQL · TimescaleDB · MongoDB · Cassandra · Neo4j · Parquet · AWS S3
- **ML / AI** · scikit-learn · LightGBM · TensorFlow / Keras · Hugging Face Transformers · SHAP · NLP (embeddings, BERT, RAG)
- **Ops** · Docker · Kubernetes (GKE) · GitHub Actions · FastAPI · MLflow · Nginx · Traefik · Linux
- **Viz** · Grafana · Streamlit
- **Also** · Rust

### Elsewhere

🌍 French (native) · English (C1) · German (A2) — studied a semester at Riga Technical University (Latvia)<br>
📫 [LinkedIn](https://www.linkedin.com/in/clement-vurpillot/)
