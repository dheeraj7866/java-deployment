FROM python:3.12-slim
WORKDIR /app
ENV PYTHONDONTWRITEBYTECODE=1 \
PYTHONUNBUFFERED=1 \
PORT=5000
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py ./
EXPOSE 5000
# For simplicity use Flask dev server (ok for learning). In prod, prefer gunicorn/uvicorn.
CMD ["python", "app.py"]