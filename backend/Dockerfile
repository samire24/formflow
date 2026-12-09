# backend image
FROM python:3.12-slim

# version label
ARG APP_VERSION=unknown
ENV APP_VERSION=${APP_VERSION} \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

# non-root user
RUN useradd --create-home appuser
USER appuser

EXPOSE 5000

# --preload: create the table once
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "--preload", "app:app"]
