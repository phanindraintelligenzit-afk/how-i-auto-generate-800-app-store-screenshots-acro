# Setup Guide — How I Auto Generate 800 App Store Screenshots Acro

## Prerequisites

- Python 3.11+
- Docker (optional)
- Git

## Installation

```bash
git clone https://github.com/phanindraintelligenzit-afk/how-i-auto-generate-800-app-store-screenshots-acro.git
cd how-i-auto-generate-800-app-store-screenshots-acro
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

## Run Tests

```bash
pytest tests/ -v
```

## Run Locally

```bash
uvicorn src.pipeline:app --reload
```

## Deploy with Docker

```bash
docker build -t how-i-auto-generate-800-app-store-screenshots-acro .
docker run -p 8000:8000 how-i-auto-generate-800-app-store-screenshots-acro
```
