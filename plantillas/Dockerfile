# syntax=docker/dockerfile:1.7
 
# === Stage 1: Builder ===
FROM python:3.12-slim AS builder
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /build
RUN pip install --no-cache-dir uv==0.5.*
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev
 
# === Stage 2: Runtime ===
FROM python:3.12-slim AS runtime
ENV PYTHONUNBUFFERED=1 PATH="/app/.venv/bin:$PATH"
WORKDIR /app
RUN groupadd --system app && useradd --system --gid app --create-home app
COPY --from=builder --chown=app:app /build/.venv ./.venv
COPY --chown=app:app src/ ./src/
USER app
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=3s CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/livez').read()" || exit 1
CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8000"]
