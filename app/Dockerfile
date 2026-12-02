FROM python:3.11-slim
WORKDIR /app
COPY logsum.py .
RUN useradd -m appuser
RUN mkdir -p /out && chown appuser:appuser /out
USER appuser
ENTRYPOINT ["python", "logsum.py"]