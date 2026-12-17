FROM cgr.dev/70470d9c60e7260a9e5dacb71eeeb4cb27fe3ad3/python:3.11-dev AS builder

USER root
WORKDIR /app

# Keep dependency installation cached when only application code changes.
COPY requirements.lock ./

# Authenticate only during installation; keep credentials and pip out of runtime.
RUN --mount=type=secret,id=chainguard_netrc,required=true \
    python -m venv --without-pip /opt/venv \
    && NETRC=/run/secrets/chainguard_netrc \
       python -m pip --python /opt/venv/bin/python install \
        --index-url https://libraries.cgr.dev/python/simple/ \
        --no-cache-dir --require-hashes --only-binary=:all: -r requirements.lock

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

# Keep one worker while schema initialization happens during app import.
ENTRYPOINT ["/opt/venv/bin/python", "-m", "gunicorn"]
CMD ["--bind", "0.0.0.0:8000", "--workers", "1", "--access-logfile", "-", "--error-logfile", "-", "app:app"]
