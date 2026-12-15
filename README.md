![Time-Series Investigation Platform — distribution of local API latency](portfolio/cover.webp)

**Which alerts should an analyst review first?** Ranking alerts by an explainable anomaly score reduced simulated review volume by **44.63% at equal detected-positive recall**. Every decision stays in a SQLite history for later review.

[API guide](docs/api_guide.md) · [Dashboard](#analytics-and-ai-adoption) · [Methodology](docs/evaluation_methodology.md) · [Run locally](#run-locally)

![Synthetic benchmark scale, chronological and ranked review counts, and local API timings](evidence/full/evaluation.png)

## From a signal to a decision

1. **Estimate normal behavior.** The [scoring pipeline](src/investigation.py) learns each asset’s median and median absolute deviation from a separate baseline window.
2. **Rank deviations.** Across **12M synthetic observations and 32 assets**, the detector flagged **96.03% of injected anomalies**. Ground-truth labels stay out of the review queue. [Inspect the benchmark](evidence/full/metrics.json).
3. **Record the review.** Analysts can confirm, dismiss or request context for an alert. The [FastAPI service](src/api.py) appends each decision and note to SQLite. The simulation measures reviews required to reach the same recall. Analyst time was outside its scope.

The [local HTTP benchmark](evidence/full/http_metrics.json) recorded **14.55 ms median latency and 100% correct responses across 1,500 requests**. Critical-module coverage was **96.34%**. [Request log](evidence/full/http_requests.csv) · [Coverage](evidence/full/coverage.json) · [Container CI](.github/workflows/api.yml)

## Run locally

Use Python 3.12 and a POSIX shell from the repository root. The API can start with the committed review queue.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt
python -m pytest -q
python -m uvicorn src.api:app --host 127.0.0.1 --port 8000
```

Open `http://127.0.0.1:8000/docs`. Try `GET /alerts`, submit a decision to `POST /reviews` and inspect `GET /reviews`. Keep this unauthenticated demo on loopback.

To rebuild the benchmark in a Git checkout, stop the first server and run the following commands. Use `python scripts/load_test.py --output evidence/reproduced` in a second activated terminal for the local HTTP test.

```bash
python -m src.investigation --full --output evidence/reproduced
EVIDENCE_DIR=evidence/reproduced python -m uvicorn src.api:app --host 127.0.0.1 --port 8000
```

## Analytics and AI adoption

The separate Streamlit dashboard uses a smaller market dataset and synthetic operations and sales examples. Follow one flag from the chart to its SQL output, then inspect the evidence behind the analyst’s explanation.

![Streamlit dashboard showing the investigation queue and rule catalogue](screenshots/explainable_investigation.png)

```bash
python src/main.py --offline
python src/preflight.py
python -m streamlit run app.py
```

[Dashboard guide](docs/dashboard_guide.md) · [Adoption playbook](docs/AI_ADOPTION_PLAYBOOK.md) · [AI assistance log](docs/ai_assistance_log.json) · [Verification record](evidence/full/verification.md) · [Dockerfile](Dockerfile)

The offline path needs no Snowflake account. The benchmark measures injected anomalies and local requests. Production accuracy, latency and availability depend on the deployment and its data.

[Reginold Raj Malge](https://github.com/reginoldraj7777-code) · [All projects](https://github.com/reginoldraj7777-code#selected-projects)
