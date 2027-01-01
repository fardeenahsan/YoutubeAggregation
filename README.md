# YouTube Channel Comment Analyzer

A full-stack application for analyzing public comments from a YouTube channel across two date ranges. It retrieves comments through the YouTube Data API, classifies sentiment with Cardiff NLP's RoBERTa model, extracts recurring keyword themes, and presents the results in an interactive dashboard.

> **Project owner / maintainer:** Muhammad Fardeen Ahsan ([`@fardeenahsan`](https://github.com/fardeenahsan))  
> **Implementation branch:** [`feature/full-stack-implementation`](https://github.com/fardeenahsan/YoutubeAggregation/tree/feature/full-stack-implementation)  
> **Mentor review documentation:** [`mentor-review-ready`](https://github.com/fardeenahsan/YoutubeAggregation/tree/mentor-review-ready)

The repository's default `main` branch contains this project overview. The application source code currently lives in the implementation branch linked above.

## What it does

Given a YouTube channel identifier and two date ranges, the application:

1. Resolves the channel and retrieves eligible public video comments.
2. Runs transformer-based sentiment classification on the collected comments.
3. Maps model outputs into **praise**, **neutral**, and **criticism** categories.
4. Extracts recurring keywords and groups them by sentiment.
5. Compares sentiment distributions and trends between the selected periods.
6. Presents analysis results and comment evidence in a React dashboard.

## Key features

- Supports YouTube channel handles, channel IDs, and channel URLs.
- Compares comments across two date ranges.
- Uses Cardiff NLP's RoBERTa sentiment model through Hugging Face Transformers and PyTorch.
- Includes contextual classification rules alongside model predictions.
- Extracts sentiment-associated keywords using scikit-learn.
- Provides an interactive dashboard for sentiment distributions, trends, and keyword themes.
- Runs analyses as asynchronous backend jobs and exposes status polling so the frontend does not have to hold one long-running request open.
- Current collection limits are capped at **20 videos per period** and **100 comments per video** (up to 2,000 comments per period, subject to available comments and YouTube API quota).

## Architecture

| Layer | Technologies | Responsibility |
|---|---|---|
| Frontend | React, TypeScript, Vite, Recharts | User inputs, analysis progress, visualizations, and comment evidence |
| Backend API | Python, FastAPI, Pydantic | Request validation, job orchestration, and API responses |
| Comment collection | YouTube Data API v3 | Channel/video discovery and public comment retrieval |
| Sentiment analysis | PyTorch, Hugging Face Transformers, Cardiff NLP RoBERTa | Comment-level sentiment classification |
| Keyword analysis | scikit-learn | Keyword extraction and sentiment grouping |

### Analysis workflow

```text
User selects channel + two date ranges
                |
                v
        React / TypeScript UI
                |
                v
          FastAPI backend
                |
                v
       Asynchronous analysis job
                |
        +-------+--------+
        |                |
        v                v
 YouTube Data API    Job status polling
        |
        v
  Comment collection
        |
        v
 RoBERTa sentiment classification
        |
        v
 Keyword extraction + aggregation
        |
        v
 Dashboard visualizations and comment evidence
```

## Repository structure

The source tree is maintained in the [implementation branch](https://github.com/fardeenahsan/YoutubeAggregation/tree/feature/full-stack-implementation).

```text
.
├── backend/
│   ├── app/                 # FastAPI application and analysis services
│   ├── requirements.txt     # Python dependencies
│   └── .env.example         # Backend environment template
└── frontend/
    ├── src/                 # React + TypeScript application
    ├── package.json         # Frontend scripts and dependencies
    └── .env.example         # Frontend environment template
```

## Run locally

For the complete, branch-matched setup instructions, see the [implementation branch README](https://github.com/fardeenahsan/YoutubeAggregation/blob/feature/full-stack-implementation/README.md), [backend README](https://github.com/fardeenahsan/YoutubeAggregation/blob/feature/full-stack-implementation/backend/README.md), and [frontend README](https://github.com/fardeenahsan/YoutubeAggregation/blob/feature/full-stack-implementation/frontend/README.md).

### Requirements

- Python 3.12 (recommended by the project setup documentation)
- Node.js 20.19+ and npm 10+
- A YouTube Data API v3 key
- Internet access for installing dependencies and downloading the model on first use

### 1. Start the backend

From the repository root, switch to the implementation branch, then:

```powershell
cd backend
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install torch --index-url https://download.pytorch.org/whl/cpu
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Add your YouTube Data API v3 key to `backend/.env`. Do not commit this file.

Start the API:

```powershell
uvicorn app.main:app --reload
```

The API is available at:

- Health check: http://localhost:8000/health
- Interactive API docs: http://localhost:8000/docs

### 2. Start the frontend

Open a second terminal from the repository root:

```powershell
cd frontend
npm ci
Copy-Item .env.example .env
npm run dev
```

Open http://localhost:5173.

For macOS/Linux, use `python3.12 -m venv .venv`, `source .venv/bin/activate`, and `cp .env.example .env` for the corresponding environment-file steps.

### 3. Model initialization

The first real analysis may require downloading the Cardiff NLP model into the local Hugging Face cache. This is a sizeable download (approximately 500 MB); later runs can reuse the cached model.

Model: [`cardiffnlp/twitter-roberta-base-sentiment-latest`](https://huggingface.co/cardiffnlp/twitter-roberta-base-sentiment-latest)

## API overview

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/health` | Backend health check |
| `POST` | `/analyses` | Submit an analysis and receive a job identifier |
| `GET` | `/analyses/{key}` | Poll job status and retrieve completed analysis |
| `GET` | `/analyses/{key}/comments` | Retrieve paginated comment evidence |

See the interactive Swagger documentation at http://localhost:8000/docs after starting the backend.

## Current limitations and next steps

This is an actively developed prototype. The current backend keeps job state and comment evidence in process memory, so restarting the backend clears active and completed job data. The current design is intended for local evaluation and is not yet hardened for concurrent public production traffic.

Potential next steps include:

- Durable job storage and a persistent database.
- A task queue and independently scalable worker processes.
- Database-backed caching and request deduplication.
- Authentication, rate limiting, monitoring, and deployment hardening.
- Benchmarking CPU and GPU inference configurations and evaluating cloud deployment options.

YouTube API quota, comment availability, and the selected date ranges affect the amount of data that can be collected and analyzed. The current setup uses CPU-based PyTorch installation instructions; GPU acceleration should not be assumed.

## Security

- Never commit `backend/.env`, API keys, or other secrets.
- Keep the YouTube API key on the backend; it should not be exposed in frontend code.
- Use the provided `.env.example` files as templates and supply your own credentials locally.

## Credits

- **Project owner / maintainer:** Muhammad Fardeen Ahsan — [GitHub](https://github.com/fardeenahsan)
- **Sentiment model:** [Cardiff NLP](https://huggingface.co/cardiffnlp), using [`cardiffnlp/twitter-roberta-base-sentiment-latest`](https://huggingface.co/cardiffnlp/twitter-roberta-base-sentiment-latest). The pretrained model is an external research artifact and is credited to its authors; it is not claimed as an original model developed in this repository.
- **Core technologies:** React, TypeScript, Vite, FastAPI, Pydantic, Hugging Face Transformers, PyTorch, scikit-learn, and YouTube Data API v3.

---
This project is maintained for software engineering and applied machine learning development.