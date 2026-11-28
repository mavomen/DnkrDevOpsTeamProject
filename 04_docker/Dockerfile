# Build stage: install Python dependencies into an isolated prefix
FROM public.ecr.aws/docker/library/python:3.12-slim AS builder

WORKDIR /app

# Install build dependencies for psycopg2-binary
RUN apt-get update && apt-get install -y --no-install-recommends gcc libpq-dev && rm -rf /var/lib/apt/lists/*

COPY 03_project_clone/multi-service-docker-app/backend/requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt && \
    pip install --no-cache-dir --prefix=/install gunicorn==23.0.0

# Runtime stage: slim image with only installed packages and app code
FROM public.ecr.aws/docker/library/python:3.12-slim AS runtime

WORKDIR /app

# Copy installed packages from builder
COPY --from=builder /install /usr/local

# Copy application source
COPY 03_project_clone/multi-service-docker-app/backend/app.py .

# Run as non-root user
RUN useradd -m -u 1000 appuser && chown -R appuser:appuser /app
USER appuser

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "--timeout", "30", "--access-logfile", "-", "--error-logfile", "-", "app:app"]
