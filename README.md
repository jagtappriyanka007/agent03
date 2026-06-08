# Agent Service

FastAPI + LangGraph + LangChain + Cython service

## Quick Start

```bash
uv venv --python 3.11
uv sync
uv run --python 3.11 uvicorn app.main:app --app-dir src --reload --port 8000
```

## Test

```bash
uv run --python 3.11 pytest -q
```

## Build Cython

```bash
uv run --python 3.11 python setup.py build_ext --inplace
```

## Docker

```bash
docker compose up --build
```
