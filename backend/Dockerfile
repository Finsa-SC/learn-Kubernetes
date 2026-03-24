## Builder

FROM python:3.10-slim AS builder

WORKDIR /app

RUN pip install --no-cache-dir uv

COPY pyproject.toml uv.lock ./

RUN uv sync --no-dev

## Image

FROM python:3.10-slim

WORKDIR /app

COPY --from=builder /root/.venv .venv

ENV PATH="/app/.venv/bin:$PATH"

COPY . .

EXPOSE 9002

CMD ["uv", "run", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "9002", "--reload"]