FROM python:3.12-slim@sha256:df5f432ededef71dda688441d1e57f631b2427541ac6cce5cf65da41745d3f76
RUN apt-get update && apt-get upgrade -y && rm -rf /var/lib/apt/lists/*
RUN groupadd -g 1234 customgroup; \
    useradd -m -u 1234 -g customgroup user

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
USER user
EXPOSE 5001
CMD ["flask", "--app", "app:create_app", "run", "--host", "0.0.0.0", "--port", "5001"]
