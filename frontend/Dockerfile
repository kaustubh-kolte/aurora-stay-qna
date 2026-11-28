
# Use a minimal base image with Python 3.13.15-slim installed
FROM python:3.13.15-slim

COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

WORKDIR /app
COPY . .

RUN uv pip install --system --no-cache --no-index --find-links=/app/wheels \
    -r requirements.txt \
    && rm -rf /app/wheels

CMD ["streamlit", "run", "app.py", "--server.port=8501", "--server.address=0.0.0.0", "--server.enableXsrfProtection=false"]
