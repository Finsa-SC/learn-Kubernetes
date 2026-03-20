FROM python:10.3-slim

WORKDIR /app

COPY requirements.txt .
RUN apt-get update
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["uvicorn", "main:app", "--host", "--host", "0.0.0.0", "--port", "9001", "--reload"]
