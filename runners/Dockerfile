FROM n8nio/runners:1.121.0  # version must match your n8n image tag

USER root

# JS deps (optional – example from docs)
# RUN cd /opt/runners/task-runner-javascript && pnpm add moment uuid

# Python deps – here you install pandas
RUN cd /opt/runners/task-runner-python && uv pip install --no-cache-dir pandas

# Launcher config (where we allowlist modules)
COPY n8n-task-runners.json /etc/n8n-task-runners.json

USER runner