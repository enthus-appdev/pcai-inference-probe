FROM docker.io/library/python:3.13-slim-bookworm@sha256:f0fa218d5b06f9b9235024fa061cde2cb141f726de52134471053d2d9b5324a3
LABEL org.opencontainers.image.source="https://github.com/enthus-appdev/pcai-inference-probe" \
      org.opencontainers.image.title="pcai-inference-probe" \
      org.opencontainers.image.licenses="Apache-2.0"
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 NVIDIA_VISIBLE_DEVICES=void
WORKDIR /app
COPY app.py index.html app.js ./
USER 65532:65532
EXPOSE 8080
ENTRYPOINT ["python3", "/app/app.py"]
