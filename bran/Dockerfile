FROM python:3.12-slim AS runtime

WORKDIR /app

COPY pyproject.toml poetry.lock ./

RUN pip install poetry && \
    poetry config virtualenvs.create false && \
    poetry install --no-root

COPY . .

COPY env.example .env

WORKDIR /app/backend

CMD ["python","manage.py","runserver","0.0.0.0:8000"]
