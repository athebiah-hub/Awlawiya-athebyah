# Architecture | Awlawiya (Student Course Risk)

## Repository source of truth

```text
Awlawiya-athebyah/
├── README.md
├── ARCHITECTURE.md
├── notebooks/Awlawiya.ipynb
├── tools/materialize.py
└── .github/workflows/workshop.yml
```

## Generated Stage 3 artifact

```text
awlawiya-stage-3/
├── app/                  # API, domain rule, model adapter, settings
├── model/priority.json   # Synthetic model parameters and version
├── tests/                # Unit, HTTP integration, and model behavior
├── scripts/smoke.py
├── requirements.txt
├── requirements-dev.txt
├── Dockerfile
├── compose.yaml
├── pyproject.toml
└── REVIEW.md
```

## Request flow

```mermaid
flowchart LR
  Client["Client(127.0.0.1:8081)"] --> API["FastAPI(port 8000): validate input"]
  API --> UseCase["Prediction use case: label rule"]
  UseCase --> Model["Model adapter: score"]
  Config["Settings: MODEL_PATH"] --> Model
  Weights["JSON model and version"] --> Model
  UseCase --> API
  API --> Response["risk, score, model version"]
```

## Delivery flow

```text
Colab GitHub save → workshop branch commit → Actions verification → artifact
            → reviewed PR to own main → new release tag → GHCR image digest
            → fresh staging job pulls that digest and checks HTTP
```

## Explain your decisions

- **Separation:** 'predict' is pure python code, so we can test it directly without the FastAPI or Docker.
- **Failure behavior:** if the model file is missing /health returns 200 while /ready and /v1/predict returns 503 when no model is loaded.
- **Reproducibility:** [Explain how the source commit, artifact, model version, and image digest let a reviewer trace the result.]
- **Limit:** the data tests are fake examples to check that the API and container work, not real student outcome accuracy.
