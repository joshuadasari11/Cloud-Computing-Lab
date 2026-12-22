FROM python:3.12-slim

WORKDIR /app

# Install Python dependencies
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt

# Copy application files
COPY app.py ./
COPY templates/ ./templates/

# Create directory for persistent SQLite database
RUN mkdir -p /data

ENV PORT=5000
ENV DATABASE_PATH=/data/talenthub.db
ENV PYTHONUNBUFFERED=1

EXPOSE 5000

CMD ["python", "app.py"]
