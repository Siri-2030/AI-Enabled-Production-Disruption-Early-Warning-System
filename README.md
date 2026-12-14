# ShiftWatch: AI-enabled production disruption early warning

ShiftWatch warns a manufacturing team which production lines are likely to be disrupted, what is at stake in rupees, why, and what to do next. The app screen is titled "Line Risk Desk".

> Project Prototype. All plant data is synthetic.

## Problem statement

**Domain:** Manufacturing

Plants face disruptions from machine downtime, material delays, quality deviations, workforce constraints and changing demand. These are often noticed only after output, delivery or cost has been hit. Reports are fragmented, escalation is manual, and existing dashboards show what happened but not what may happen next or how to respond.

The goal is to detect disruption signals early, rank them by business impact and guide plant teams to act before issues become critical.

## Our solution

| Question | What ShiftWatch does |
|---|---|
| What may go wrong? | Predicts a disruption probability for each of 6 lines |
| Why? | Shows the signals driving it, with a plain-language explanation |
| How much does it matter? | Converts the risk into rupees at risk |
| What should we do? | Suggests actions with owner and cost, and previews their effect |
| Who acts? | Role views and escalation tracking (open, acknowledged, closed) |

```mermaid
flowchart TD
    A[Line data and floor notes] --> B[8 risk signals]
    B --> C[Logistic regression model]
    C --> D[Probability and drivers]
    D --> E[Rupees at risk and ranking]
    E --> F[Explanation and recommended actions]
    F --> G[Role views]
    G --> H[Escalate, acknowledge, close]
```

### Signals

| Area | Signals |
|---|---|
| Machine | Vibration, preventive maintenance overdue |
| Material | Stock cover, inbound supplier delay |
| Quality | Defect rate |
| Workforce | Skilled-operator attendance |
| Demand | Schedule change from plan |
| Floor | Operator issue notes in the last 24 hours |

### How risk is calculated

- `rupees at risk = probability x (units x margin + order penalty)`
- **OK:** below 30%. **Watch:** 30% to below 60%. **Critical:** 60% and above.
- Each action sets target values for some signals. The model scores the line again to show the new risk.

### Role views

| Role | Lines ranked by | Actions shown |
|---|---|---|
| Plant manager | Rupees at risk | All |
| Supervisor | Probability of disruption | Supervisor actions |
| Maintenance | Risk that maintenance actions can remove | Maintenance actions |

## Results

Measured on 750 held-out synthetic shifts, from 3,000 generated. An alert is raised at 30% probability or higher.

| | Model | Limit alarms |
|---|---|---|
| Alerts that were right (precision) | 75% | 47% |
| Disruptions caught (recall) | 86% | 92% |

The model raises far fewer false alarms and catches slightly fewer disruptions. The alarm limits are our own assumption. These figures do not show how accurate the model would be in a real plant.

## Tech stack

Python, FastAPI, scikit-learn, SQLite, plain HTML, CSS and JavaScript, Docker.

## Run locally

Python 3.12 (same as the Docker image):

```
pip install -r deploy/requirements.txt
uvicorn api.main:app --port 8000
```

On Python 3.11:

```
pip install fastapi uvicorn pydantic httpx "numpy<2.5" scikit-learn==1.9.1 joblib==1.6.0 pytest
uvicorn api.main:app --port 8000
```

Open http://localhost:8000. Run the tests with `python -m pytest`.

## Deploy

See [deploy/README.md](deploy/README.md). No environment variables are required.

Optional, for explanations written by a language model: `LLM_API_KEY`, `LLM_BASE_URL` (OpenAI-compatible) and `LLM_MODEL`. Without them, or if the call fails, a template is used.

## API

| Method and path | Purpose |
|---|---|
| `GET /health` | Health check |
| `GET /api/risks?role=manager\|supervisor\|maintenance` | Ranked lines |
| `GET /api/risks/{line_id}` | One line |
| `POST /api/simulate` | Preview an action or changed signal values |
| `GET`, `POST /api/escalations` | List and create escalations |
| `PATCH /api/escalations/{id}` | Update status |
| `GET /api/metrics` | Summary and model metrics |

Full request and response shapes are in [CONTRACT.md](CONTRACT.md).

## Project structure

```
data/    Synthetic history and current lines
ml/      Model, saved model file and metrics
api/     Backend, actions, escalations
web/     Frontend
ai/      Explanations
deploy/  Dockerfile, requirements, end-to-end tests
```

## Limitations and next steps

- Data is synthetic. Next: train and check on real downtime, maintenance and quality logs.
- Action effects, costs and penalties are assumed values.
- No live machine or ERP connection.
- No login, and escalations do not send notifications.
- Escalations are stored in a local SQLite file, which a free hosting service may clear on restart.
