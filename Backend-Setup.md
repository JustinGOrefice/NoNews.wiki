# Backend setup

Python 3.12 + [uv](https://docs.astral.sh/uv/). The backend is the ingest pipeline, the Claude
classifier, and a read-only FastAPI API.

```bash
cd backend
uv sync
export ANTHROPIC_API_KEY=sk-ant-...        # from https://platform.claude.com
uv run nonews ingest -v                    # fetch feeds and classify new articles
uv run nonews serve                        # API on http://localhost:8000
```

## Options

- `uv run nonews ingest --fetch-only`: fetch and store without calling Claude (free).
- `--per-source 15 --classify-limit 200`: cap how much one run fetches and classifies.
- `NONEWS_EFFORT=medium`: more careful classification at higher cost (default `low`).
- `NONEWS_DB=path/to/nonews.db`: database location (default `./nonews.db`).

## Scheduling

Run `ingest` on a schedule (for example, cron every 30 minutes). Each run classifies only new
articles. Failed classifications are retried up to 3 times.

## Cost

Each article is one short Claude call (about 1.5k input tokens with the policy cached, and a few
hundred output tokens). A run of 150 new articles costs well under a dollar. Check the Anthropic
console after your first runs.
