# Awlawiya | توقع تعثر طالب في مقرر دراسي

## What this service does

هي خدمة تتوقع تعثر طالب في مقرر دراسي في الجامعة. المدخلات: days_late, missed_classes, failed_midterm , والمخرجات: risk اذا كانت 'normal' فأن الطالب في المقرر الدراسي سليم, واذا كانت 'high' يكون الطالب معرض لخطر التعثر في المقرر الدراسي مع نتيجة score مابين 0 و1. البيانات المستخدمة اصطناعية, والنتيجة تستخدم لتنبيه المرشد الأكاديمي ليتواصل مع الطالب لمساعدته ودعمه.

## How to reproduce

1. Open [your notebook after merge](PASTE_NOTEBOOK_LINK) to see the three checkpoints.
2. Open the [green Stage 3 Actions run](PASTE_RUN_LINK) and download/extract `awlawiya-stage-3`.
3. From the extracted artifact directory, with Docker Compose available, run:

```sh
docker compose up --build --wait api
docker compose run --rm --no-deps smoke
docker compose down -v
```

If you do not have Docker locally, use the linked hosted run as your execution record.

## API contract

| Method and route | Meaning |
|---|---|
| `GET /health` | The API process is running. |
| `GET /ready` | The model is loaded; otherwise returns `503`. |
| `POST /v1/predict` | Validate and score a student. Invalid input returns `422`. |

Example request: `{"days_late":2,"missed_classes":0,"failed_midterm":false}`

Observed result: [status: 200, risk: normal, score: 0.004084, model version: synthetic lr-v1 ; النتيجة ظهرت عند تشغييل demo في Colab.]

## Architecture and evidence

See [ARCHITECTURE.md](ARCHITECTURE.md).
- Day 1 green run: https://github.com/athebiah-hub/Awlawiya-athebyah/actions/runs/49335863862
- Day 2 green run: https://github.com/athebiah-hub/Awlawiya-athebyah/actions/runs/49363168235
