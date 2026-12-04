FROM ghcr.io/astral-sh/uv:python3.12-bookworm-slim

# Install dependencies
RUN apt-get update && \
    apt-get install -y --no-install-recommends ca-certificates curl wget git bubblewrap openssh-client libmagic1 cron supervisor && \
    rm -rf /var/lib/apt/lists/*

# Install Node.js 24
RUN curl -fsSL https://deb.nodesource.com/setup_24.x | bash - && \
    apt-get update && \
    apt-get install -y --no-install-recommends nodejs && \
    npm install -g pnpm && \
    rm -rf /var/lib/apt/lists/*

# Set working directory
WORKDIR /app

# Keep the virtualenv inside /app so it ships with the image. Enabled channels
# may install their manifest-declared dependencies at startup.
ENV VIRTUAL_ENV=/app/.venv
ENV PATH="/app/.venv/bin:$PATH"
RUN uv venv --seed "$VIRTUAL_ENV"

# Install the published package with its prebuilt WebUI.
ARG NANOBOT_EXTRAS=""
ARG NANOBOT_VERSION=""
RUN uv pip install --python "$VIRTUAL_ENV/bin/python" --no-cache "nanobot-ai${NANOBOT_EXTRAS:+[$NANOBOT_EXTRAS]}${NANOBOT_VERSION:+==$NANOBOT_VERSION}"

COPY scripts/install_channel_dependencies.py scripts/
# Preinstall selected channel dependencies from their manifests. A comma-separated
# list keeps the image configurable while preserving WhatsApp in the default image.
ARG NANOBOT_CHANNELS=whatsapp
RUN for channel in $(printf '%s' "$NANOBOT_CHANNELS" | tr ',' ' '); do \
        python -m scripts.install_channel_dependencies "$channel" || exit 1; \
    done

# Config directory for root
RUN mkdir -p /root/.nanobot

COPY supervisor/ /etc/supervisor/conf.d/
COPY cron.d/nanobot-sync /etc/cron.d/nanobot-sync
COPY cron.d/nanobot-cron-sync.sh /usr/local/bin/nanobot-cron-sync
COPY entrypoint.sh /usr/local/bin/entrypoint.sh
RUN sed -i 's/\r$//' /usr/local/bin/entrypoint.sh /usr/local/bin/nanobot-cron-sync && \
    chmod 0755 /usr/local/bin/entrypoint.sh /usr/local/bin/nanobot-cron-sync && \
    chown root:root /etc/cron.d/nanobot-sync && \
    chmod 0644 /etc/cron.d/nanobot-sync

# Set apt-get source
RUN test -f /etc/apt/sources.list.d/debian.sources && \
    sed -i 's|deb.debian.org|mirrors.aliyun.com|g; s|security.debian.org/debian-security|mirrors.aliyun.com/debian-security|g' \
    /etc/apt/sources.list.d/debian.sources || true

# Set pip source
ENV PIP_INDEX_URL=https://mirrors.aliyun.com/pypi/simple/

# Set uv source
ENV UV_INDEX_URL=https://mirrors.aliyun.com/pypi/simple/
ENV UV_DEFAULT_INDEX=https://mirrors.aliyun.com/pypi/simple/

# Set npm,pnpm,yarn source
RUN npm config set registry https://registry.npmmirror.com && \
    pnpm config set registry https://registry.npmmirror.com

# Run the gateway and its managed services as root.
USER root
ENV HOME=/root
ENV XDG_CONFIG_HOME="/root/.nanobot/.config"
# Ensure crash output reaches Render logs (app output is otherwise swallowed on
# non-graceful exit).
ENV PYTHONUNBUFFERED=1 PYTHONFAULTHANDLER=1

# Gateway health endpoint and optional WebUI/WebSocket channel ports
EXPOSE 18790 8765

ENTRYPOINT ["entrypoint.sh"]
