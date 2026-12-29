FROM python:3.12-slim

WORKDIR /usr/app/dbt

COPY requirements.txt /tmp/requirements.txt

RUN pip install --no-cache-dir -r /tmp/requirements.txt

ENV DBT_PROFILES_DIR=/root/.dbt

ENTRYPOINT [ "dbt" ]

CMD ["--help"]