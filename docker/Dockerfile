FROM python:3.11-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    APP_DATA_DIR=/app/data \
    PORT=7860

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential curl ca-certificates openbabel autodock-vina \
    && rm -rf /var/lib/apt/lists/*

COPY app/requirements.txt .
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt

COPY app/app.py .

RUN mkdir -p /app/data/brca /app/data/metabric /app/data/outputs /app/data/prism \
    /app/data/string /app/data/hetionet /app/data/alternatives

EXPOSE 7860

CMD ["python", "app.py"]
