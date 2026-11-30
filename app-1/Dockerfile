FROM python:3.11.14-alpine AS builder
ENV PIP_NO_CACHE_DIR=1 PIP_DISABLE_PIP_VERSION_CHECK=1
RUN python -m venv /opt/venv
WORKDIR /build
COPY requirements.txt .
RUN /opt/venv/bin/pip install -r requirements.txt "gunicorn==23.0.0" "itsdangerous<2.1" "Jinja2<3.1" "MarkupSafe<2.2" \
    && /opt/venv/bin/pip uninstall -y pip setuptools wheel 2>/dev/null || true

FROM python:3.11.14-alpine
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 PATH="/opt/venv/bin:$PATH" PORT=5000
RUN apk upgrade --no-cache \
    && rm -rf /usr/local/lib/python3.11/site-packages/pip* /usr/local/lib/python3.11/site-packages/setuptools* /usr/local/lib/python3.11/site-packages/wheel* /usr/local/bin/pip* /usr/local/bin/wheel \
    && rm -rf /usr/local/lib/python3.11/ensurepip /usr/local/lib/python3.11/idlelib /usr/local/lib/python3.11/test /usr/local/lib/python3.11/turtledemo /usr/local/lib/python3.11/tkinter \
    && find / -xdev -perm /6000 -type f -exec chmod a-s {} + || true
COPY --from=builder /opt/venv /opt/venv
WORKDIR /app
COPY --chown=10001:10001 app.py ./
COPY --chown=10001:10001 templates ./templates
USER 10001
EXPOSE 5000
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "app:app"]
