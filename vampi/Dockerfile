FROM python:3.11-alpine AS builder
WORKDIR /build
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

FROM python:3.11-alpine
RUN addgroup -S -g 10001 vampi && adduser -S -u 10001 -G vampi -H vampi
WORKDIR /vampi
COPY --from=builder /install /usr/local
COPY . /vampi/
RUN chown vampi:vampi database
ENV vulnerable=1
# tokentimetolive is a lifetime in seconds, not a secret (Hadolint matches "token")
# hadolint ignore=DL3064
ENV tokentimetolive=60
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
EXPOSE 5000
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:5000/')"]
USER 10001:10001
ENTRYPOINT ["python"]
CMD ["app.py"]
