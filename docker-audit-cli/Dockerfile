FROM python:3.15-slim@sha256:0f67aa500f18586fe4e9bb124c4431661e28e5254fddab76027fc8b8fc751b8a

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    UV_LINK_MODE=copy \
    UV_PROJECT_ENVIRONMENT=/opt/venv \
    HOME=/home/audit-runner \
    XDG_CACHE_HOME=/home/audit-runner/.cache

WORKDIR /app

RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates \
    && rm -rf /var/lib/apt/lists/*

RUN python -m pip install --no-cache-dir --upgrade pip uv

# Copy dependency metadata first for better layer caching.
COPY pyproject.toml uv.lock README.md ./
RUN uv sync --frozen --no-dev --no-install-project

COPY . .

# Create non-root user for security (org-wide, scheduled deployments).
RUN groupadd -r audit-runner && useradd -r -m -d /home/audit-runner -g audit-runner audit-runner

# Create volume directories and set ownership.
RUN mkdir -p outputs internal && \
    mkdir -p /home/audit-runner/.cache && \
    chown -R audit-runner:audit-runner /app /home/audit-runner /opt/venv

# Switch to non-root user.
USER audit-runner

VOLUME ["/app/outputs", "/app/internal"]

# Unified CLI entrypoint; runtime args are appended by docker run / Make targets.
ENTRYPOINT ["uv", "run", "--no-dev", "python", "main.py"]