## Builder

FROM python:10.3-slim AS builder

WORKDIR /app

RUN pip install --no-cache-dir uv

COPY pyproject.toml uv.lock .

RUN uv sync --no-dev

## Image
