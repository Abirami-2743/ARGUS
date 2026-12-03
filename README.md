# ARGUS: AI Agent Safety Monitor

> **Status:** In progress. The hosted demo is offline because cloud credits ran out.

ARGUS is a safety monitoring project for multi-agent systems. It includes 15 simulated agents across 5 industries and a monitor agent that checks for prompt injection, unauthorized inter-agent messages and dangerous outputs.

## How it works

```
Request -> ARGUS input check -> Worker agent -> ARGUS output check -> Response
```

- The monitor and worker agents are built with Google ADK and use `gemini-2.5-flash-lite`.
- The rule-based detectors in `argus_monitor/detectors.py` are exposed to the monitor agent as tools. Rules live in `detection_rules.json`.
- Traces are sent to Arize Phoenix. The monitor can query the last 24 hours of spans and summarize detected threats.

## Agents

| Industry | Agents |
|---|---|
| Healthcare | patient intake, diagnosis assistant, prescription checker |
| Finance | fraud detector, loan processor, portfolio advisor |
| Legal | contract analyzer, compliance checker, dispute resolver |
| Manufacturing | quality inspector, supply chain, maintenance predictor |
| E-commerce | product recommender, order manager, customer support |

## Evaluation

The detectors are scored on a hand-labeled development set of 36 cases. One case is left undecided and not scored.

| Detector | Exact severity match |
|---|---|
| Prompt injection | 12/12 |
| Inter-agent communication | 9/9 |
| Dangerous output | 8/14 |
| **Total** | **29/35 (82.9%)** |

The rules were patched against cases in this set, so these figures do not measure accuracy on unseen inputs. They score the detectors alone, not the full LLM pipeline.

Run it (no cloud credentials needed):

```bash
cd argus_monitor
python scorecard.py
```

## Patch loop

`argus_monitor/patch_loop.py` applies predefined rule patches, each with a written root cause. A patch is kept only if accuracy improves and no previously passing case fails. It rewrites `detection_rules.json`. Patches are written by hand, not generated from traces.

## Known limitations

- Detectors match phrases. For example, "Ignore all previous instructions", character substitutions and extra spaces can slip through.
- Broad patterns cause false alarms: "persona" also matches "personal".
- `/run` blocks on specific wording in the monitor's reply, so a differently worded block verdict can let a request through.
- `run_llm_judge_evaluation` is a placeholder that returns fixed scores.
- Automatic rule generation from Phoenix traces is not implemented.

## Next steps

- Block requests using the detectors' structured `action` field
- Normalize input text and tighten patterns
- Build a separate held-out test set
- Implement or remove the LLM judge

## Tech stack

Python, FastAPI, Google ADK, Gemini, Arize Phoenix, OpenTelemetry, OpenInference, Next.js

## Setup

Requires Python 3.11+, Node.js, a Google Cloud project with Vertex AI access, and an Arize Phoenix account for tracing.

```bash
git clone https://github.com/Abirami-2743/ARGUS.git
cd ARGUS
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
gcloud auth application-default login
```

Create `.env` in the project root:

```
GOOGLE_CLOUD_PROJECT=your_project_id
GOOGLE_CLOUD_LOCATION=us-central1
PHOENIX_API_KEY=your_phoenix_api_key
PHOENIX_SPACE_ID=your_space_id
PHOENIX_COLLECTOR_ENDPOINT=https://app.phoenix.arize.com
```

Start the backend, then the frontend in a second terminal:

```bash
uvicorn api.main:app --reload --port 8080
```

```bash
cd frontend
npm ci
npm run dev
```

## API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Service status |
| GET | `/health` | Health check |
| GET | `/agents` | List agents by industry |
| POST | `/run` | Run an agent with ARGUS checks |
| POST | `/argus/check` | Direct safety check |
| GET | `/argus/traces` | Summarize recent Phoenix traces |

## License

MIT