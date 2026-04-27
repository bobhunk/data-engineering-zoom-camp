FROM python:3.13.13-slim

COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/

WORKDIR /code
ENV PATH="/app/.venv/bin:$PATH"


COPY pyproject.toml .python-version uv.lock ./

RUN uv sync --locked

RUN pip install pandas pyarrow

WORKDIR /code

COPY pipeline.py .

ENTRYPOINT ["python", "pipeline.py"]