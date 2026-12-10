FROM python:3.12-slim
WORKDIR /app

# Installa git e clona il branch develop
RUN apt-get update && \
    apt-get install -y --no-install-recommends git && \
    rm -rf /var/lib/apt/lists/* && \
    git clone --depth 1 -b develop https://github.com/mmenapace/SomeBankingApp.git /repo

WORKDIR /repo/backend
RUN pip install --no-cache-dir -r requirements.txt

EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]