# KolybaResume

A web app that finds the IT vacancies that best match your resume and tells you which skills to add to your resume for a specific vacancy.

You upload your resume, and the app:
- ranks vacancies collected from several job sites by how relevant they are to you,
- shows which keywords from a chosen vacancy are missing from your resume,
- emails you when new relevant vacancies appear.

Matching is done with neural networks: a fine-tuned BERT classifier, sentence embeddings and a skill extractor.

Built as a team diploma project at Igor Sikorsky Kyiv Polytechnic Institute (2025).

## Features

- **Sign-up and login.** Email and password through Firebase Authentication, with email verification and password reset.
- **Resume upload.** Accepts `.pdf`, `.docx` and `.doc`. Resumes in other languages are translated to English automatically.
- **Vacancy search.** Ranks vacancies by relevance to your resume. You can filter by title and location, and each vacancy links to its original posting.
- **Resume adaptation.** Paste a vacancy link or its text to get a match score and the list of skills from the vacancy that your resume is missing.
- **Vacancy aggregation.** Vacancies are collected from [DOU](https://jobs.dou.ua) and [PostJobFree](https://www.postjobfree.com) and synced once a day.
- **Email notifications.** You are emailed about new vacancies that match your resume.

## Architecture

The app is a single-page frontend backed by two services that share one PostgreSQL database.

```mermaid
flowchart LR
    U[User] --> FE[Angular SPA]
    FE -->|Firebase ID token| API[ASP.NET Core API]
    FE --> FB[(Firebase Auth)]
    API --> FB
    API --> DB[(PostgreSQL)]
    API -->|resume / vacancy IDs| ML[FastAPI ML service]
    ML --> DB
    ML --> HF[(Hugging Face Hub models)]
    ML --> GT[Google Translate]
    API --> MJ[Mailjet]
    API -->|daily sync| SRC[DOU export, PostJobFree]
```

| Service | Stack | Responsibility |
|---|---|---|
| `frontend/` | Angular 19, NgRx Store, Angular Material | User interface. NgRx keeps data and API calls separate from presentation. |
| `backend/` | ASP.NET Core (.NET 9), Entity Framework Core | API gateway in three layers (API, business logic, data access): users and resumes, vacancy aggregation, scraping vacancy text from links, email notifications, and calls to the ML service. |
| `ml_backend/` | Python 3.11, FastAPI, PyTorch, Transformers | Resume and vacancy preprocessing, resume classification, vacancy ranking and resume adaptation. |

### How a request flows

1. **Vacancy sync (daily at 09:00, Quartz job).**
   - The backend downloads every company's DOU vacancy export (`https://jobs.dou.ua/companies/{company}/vacancies/export/`) and scrapes PostJobFree search results with Selenium.
   - It deletes vacancies that are no longer active and inserts new ones.
   - It sends the new vacancy IDs to the ML service, which cleans and embeds them and returns relevance scores for every user. Users with matches get an email.
   - On the first start, the backend scrapes the list of the top 1,500 DOU companies to build the export list.
2. **Resume upload.**
   - The backend extracts the text (PdfPig, OpenXML, NPOI) and saves it.
   - It then asks the ML service to process the resume: translate, clean, classify, embed and extract keywords. The results are stored, so searching later is fast.
3. **Vacancy search.** The ML service compares the resume embedding only with vacancies in the same category, and returns them sorted by cosine similarity.
4. **Resume adaptation.** The ML service extracts skills from the vacancy text and compares them with the resume's keywords. It returns the missing skills and a keyword similarity score.

## Machine learning

| Task | Approach |
|---|---|
| Resume category | [`Kipish/resume_classifier`](https://huggingface.co/Kipish/resume_classifier): `bert-base-uncased` fine-tuned on 191,202 IT resumes in 12 categories. Macro F1 is **0.909** on a 10% validation split. |
| Text embeddings | [`all-mpnet-base-v2`](https://huggingface.co/sentence-transformers/all-mpnet-base-v2) Sentence Transformer (768 dimensions), used for resumes, vacancies and keyword sets. |
| Vacancy ranking | Cosine similarity between the resume and each vacancy in the resume's category. |
| Skills in a vacancy | [`ihk/skillner`](https://huggingface.co/ihk/skillner) token classification, intersected with [KeyBERT](https://github.com/MaartenGr/KeyBERT) keywords to remove false positives. |
| Missing skills | Skills in the vacancy minus the keywords in the resume. |
| Adaptation score | Cosine similarity between the embeddings of the resume's keywords and the vacancy's keywords. |

**Why classify first.** Classifying the resume narrows the search to one category. That makes ranking faster and avoids the hubness effect, where vacancies with generic descriptions score highly against almost every resume.

**Long texts.** BERT models accept at most 512 tokens, so vacancy and resume texts are split into overlapping chunks of up to 512 tokens. Skills and keywords are extracted from each chunk and merged.

**Categories.** web, mobile, data, devops/cloud, qa engineer, ux, business analyst, product/project manager, marketing, sales manager, hr, customer support.

The training data came from three sources: the [Djinni Recruitment Dataset](https://huggingface.co/datasets/lang-uk/recruitment-dataset-candidate-profiles-english), new profiles scraped from Djinni, and resumes scraped from PostJobFree. The model card has the full dataset breakdown, training setup and per-class results.

## Repository structure

```
backend/KolybaResume/
  KolybaResume.Api/      # controllers, middleware, Quartz jobs, startup
  KolybaResume.BLL/      # services: users, vacancies, aggregators, scrapers, email, ML client
  KolybaResume.DAL/      # EF Core context, entities, migrations
  KolybaResume.Common/   # DTOs and enums (e.g. JobCategory)
frontend/kolyba-resume/  # Angular app
ml_backend/
  api/                   # FastAPI app: config, database, schemas, routers
    services/            # model loading, resume and vacancy processing, adaptation, keywords, text cleaning
  resume_classifier/     # BERT training loop and dataset class
  scrapers/              # Djinni and PostJobFree resume scrapers
  scripts/               # data pipeline and training scripts
  utils/                 # text cleaning for the training data
docs/                    # diploma documentation (in Ukrainian)
requirements.txt         # Python dependencies for the ML service and pipeline
```

## Getting started

### Prerequisites

- PostgreSQL
- .NET 9 SDK
- Node.js and the Angular CLI (Angular 19)
- Python 3.11
- Google Chrome, which Selenium uses to scrape PostJobFree
- A Firebase project with email/password sign-in enabled, plus a service account key
- A Mailjet account (API key and secret)

### 1. Database

Create an empty PostgreSQL database. The backend applies its EF Core migrations when it starts, which creates the `Users`, `Resumes`, `Vacancies` and `Companies` tables. The ML service then reads and writes those same tables.

### 2. ML service

Run these commands from the repository root:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

cat > .env <<'EOF'
DATABASE_URL=postgresql://<user>:<password>@localhost:5432/<database>
ENVIRONMENT=development
EOF

uvicorn ml_backend.api.main:app --port 8000
```

`requirements.txt` installs `psycopg2` from source, so the PostgreSQL client headers must be available (`pg_config` on your `PATH`).

On first start the service downloads its models from the Hugging Face Hub: over 1 GB in total across the classifier, `all-mpnet-base-v2` and `ihk/skillner`. It runs on a GPU automatically if CUDA is available. Interactive API docs are at `http://localhost:8000/docs`.

### 3. Backend

Set the configuration through `appsettings.Development.json`, user secrets or environment variables:

| Key | Meaning |
|---|---|
| `ConnectionStrings:KolybaResumeDBConnection` | PostgreSQL connection string |
| `MachineLearningBackendApi` | ML service URL, e.g. `http://localhost:8000` |
| `Jwt:Firebase:ValidIssuer`, `Jwt:Firebase:ValidAudience` | Your Firebase project's token issuer and audience |
| `MailjetApiKey`, `MailjetSecretKey` | Mailjet credentials |
| `FIREBASE_CONFIG_JSON` (environment variable) | Firebase service account JSON |

```bash
cd backend/KolybaResume
dotnet run --project KolybaResume.Api      # http://localhost:5050
```

### 4. Frontend

Put your Firebase web config and the backend URL in `src/environment/environment.ts`, then:

```bash
cd frontend/kolyba-resume
npm install
npm start                                   # http://localhost:4200
```

### Docker

The backend has a Dockerfile, `backend/KolybaResume/Dockerfile`. It installs Chrome for Selenium and listens on port 5050. The ML service has no Dockerfile; run it with `uvicorn` as shown above.

## API

### Backend (used by the frontend; every request needs a Firebase ID token)

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/user` | Get the current user |
| `POST` | `/user` | Create a user |
| `GET` | `/user/check-email` | Check whether an email is already registered |
| `POST` | `/user/resume` | Upload a resume file |
| `GET` | `/vacancy` | Get vacancies ranked for the user's resume |
| `POST` | `/vacancy/recommendations` | Get adaptation advice for a vacancy text |
| `POST` | `/vacancy/recommendations/{vacancyId}` | Get adaptation advice for a stored vacancy |
| `POST` | `/vacancy/description` | Read a vacancy's text from its URL |

### ML service (called only by the backend)

| Method | Path | Body | Returns |
|---|---|---|---|
| `PUT` | `/resume` | `{"resume_id": int}` | Processes a resume: translate, clean, classify, embed, extract keywords. `404` if the resume doesn't exist. |
| `POST` | `/vacancies` | `{"vacancy_ids": [int]}` | Processes new vacancies and returns `[{user_id, vacancy_id, score}]` for matching users. `400` if the list is empty. |
| `GET` | `/vacancies/score/{resume_id}` | — | `[{vacancy_id, score}]` for the resume's category, best first |
| `POST` | `/adaptation` | `{"resume_id": int, "vacancy_text": str}` | `{score, missing_keywords}` |

## Training the classifier

The data pipeline lives in `ml_backend/scripts`. Each step runs as a module from the repository root:

```bash
python -m ml_backend.scripts.run_scrapers         # scrape Djinni and PostJobFree resumes
python -m ml_backend.scripts.load_huggingface     # map the Djinni dataset into categories
python -m ml_backend.scripts.merge_files          # merge sources into 12 classes
python -m ml_backend.scripts.preprocess_resumes   # English only, clean, deduplicate
```

- The Djinni dataset step expects its parquet export at `ml_backend/data/train-00000-of-00001.parquet`.
- Every step reads from and writes to `ml_backend/data/`. The final training file is `ml_backend/data/processed/preprocessed_resumes.parquet`.

Training itself, `ml_backend/scripts/train_bert_classifier.py`, was written for Google Colab. It reads the training file from Google Drive and saves the model back there (`/content/drive/MyDrive/...`), so change those paths before running it anywhere else. The published model was trained for 2 epochs on an NVIDIA A100.

## Deployment

The production setup ran on [Render](https://render.com) and had four parts:
- a managed PostgreSQL database,
- the ML service as a native Python web service,
- the backend as a Docker web service,
- the frontend as a static site.

Render's auto-deploy redeploys every service whenever `main` changes.

## Authors

- **Yurii Riabov**: web application (Angular frontend, ASP.NET Core backend, vacancy aggregation, notifications)
- **Kyryl Sidak**: machine learning (data collection, resume classifier, vacancy ranking, resume adaptation, ML API)

## License

[MIT](LICENSE)
