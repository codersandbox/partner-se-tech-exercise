FROM cgr.dev/70470d9c60e7260a9e5dacb71eeeb4cb27fe3ad3/python:3.11-dev AS builder

USER root
WORKDIR /app

# Keep dependency installation cached when only application code changes.
COPY requirements.txt ./

# Install into a virtual environment without copying pip into the runtime.
RUN python -m venv --without-pip /opt/venv \
    && python -m pip --python /opt/venv/bin/python install \
        --no-cache-dir -r requirements.txt

FROM cgr.dev/70470d9c60e7260a9e5dacb71eeeb4cb27fe3ad3/python:3.11 AS runtime

WORKDIR /app

ENV PATH="/opt/venv/bin:${PATH}"
ENV FLASK_APP=app.py
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

COPY --from=builder /opt/venv /opt/venv
COPY app.py ./
COPY templates/ ./templates/
COPY static/ ./static/

USER 65532:65532

EXPOSE 8000

# The minimal runtime has no shell; start Python directly.
ENTRYPOINT ["/opt/venv/bin/python", "app.py"]
