# 📊 ML Pricing Intelligence Platform

A full-stack machine learning application for pricing analysis and prediction, featuring a real-time data pipeline, REST API, and an interactive Streamlit dashboard.

---

## 🗂️ Project Structure

```
├── .streamlit/          # Streamlit configuration and theme settings
├── api/                 # REST API layer (FastAPI / Flask)
├── dashboard/           # Streamlit dashboard UI
├── data/                # Raw and processed datasets
├── deployment/          # Docker, CI/CD, and cloud deployment configs
├── kafka/               # Kafka producers/consumers for real-time streaming
├── models/              # Trained ML models and model artifacts
├── tests/               # Unit and integration tests
├── Pricing-dataset/     # Source pricing datasets
├── fix_encoding.py      # Utility to fix character encoding in data files
├── inject_sidebar.py    # Streamlit sidebar injection helper
├── ml_training.py       # Model training pipeline entry point
├── Dockerfile           # Container build configuration
└── .gitignore
```

---

## 🚀 Features

- **ML-Powered Pricing**: Train and serve models to predict or optimize pricing
- **Real-Time Streaming**: Kafka-based pipeline for live data ingestion
- **Interactive Dashboard**: Streamlit UI for visualization and exploration
- **REST API**: Serve model predictions via a clean API
- **Containerized**: Fully Dockerized for consistent deployment

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.x |
| Dashboard | Streamlit |
| Streaming | Apache Kafka |
| API | FastAPI / Flask |
| ML | scikit-learn / pandas / numpy |
| Containerization | Docker |

---

## ⚙️ Getting Started

### Prerequisites

- Python 3.9+
- Docker & Docker Compose
- Apache Kafka (or use the provided Docker setup)

### 1. Clone the repository

```bash
git clone https://github.com/shrijithgowda/<repo-name>.git
cd <repo-name>
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Fix data encoding (if needed)

```bash
python fix_encoding.py
```

### 4. Train the model

```bash
python ml_training.py
```

### 5. Run the dashboard

```bash
streamlit run dashboard/app.py
```

### 6. Run with Docker

```bash
docker compose up --build
```

---

## 🧪 Running Tests

```bash
pytest tests/
```

---

## 📁 Data

Place your raw pricing datasets in the `Pricing-dataset/` directory. Processed outputs will be written to `data/`.

---

## 👥 Contributors

- **Shrijith J A** ([@shrijithgowda](https://github.com/shrijithgowda))

---

## 📄 License

This project is currently unlicensed. Add a `LICENSE` file to define usage terms.
