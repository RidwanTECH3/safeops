# Base image pinned by digest: refresh it regularly to pick up security fixes
FROM python:3.11-alpine@sha256:7fbad8e4652eae0186429a6f26cf5b23e27e8c6fd7ac4d0cfd7a6988cdeea1e1 AS builder
WORKDIR /build
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

FROM python:3.11-alpine@sha256:7fbad8e4652eae0186429a6f26cf5b23e27e8c6fd7ac4d0cfd7a6988cdeea1e1 AS runtime
# Fixes already published by Alpine but not yet in the base image
RUN apk upgrade --no-cache
RUN addgroup -S -g 10001 vampi && adduser -S -u 10001 -G vampi -H vampi
WORKDIR /vampi
COPY --from=builder /install /usr/local
# Installer tools are not needed at runtime
RUN pip uninstall -y pip setuptools wheel
COPY . /vampi/
RUN chown vampi:vampi database
ENV vulnerable=0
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
