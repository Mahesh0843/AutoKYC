# ⚡ AutoKYC – Intelligent KYC in 8 Seconds

> **AI-powered, multi-agent Know Your Customer (KYC) verification platform built with LangGraph, FastAPI, and Streamlit. Verifies Aadhaar, PAN, face match, AML screening, and risk scoring in under 8 seconds.**

---

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Agent Pipeline](#agent-pipeline)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Setup & Installation](#setup--installation)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [API Reference](#api-reference)
- [Frontend Pages](#frontend-pages)
- [LLM Providers](#llm-providers)
- [Testing](#testing)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

AutoKYC automates the entire KYC workflow using a **multi-agent LangGraph pipeline**. A team of specialised AI agents collaborates in parallel and in sequence to:

1. Extract data from uploaded documents (Aadhaar PDF, PAN card image, selfie)
2. Validate document authenticity
3. Verify identity via government APIs (Aadhaar OTP / DigiLocker, PAN verification)
4. Perform biometric face matching
5. Screen against AML/sanctions databases
6. Enrich customer profiles with external data
7. Score financial risk
8. Make an automated approve / manual-review / reject decision
9. Generate a compliance-grade PDF report

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     Streamlit Frontend                          │
│   New KYC │ Dashboard │ Customer Profile │ Agent Monitor │ Reports │
└─────────────────────────┬───────────────────────────────────────┘
                          │ REST / HTTP
┌─────────────────────────▼───────────────────────────────────────┐
│                  FastAPI Backend  (:8000)                       │
│  /upload  │  /customer  │  /verification  │  /reports           │
└─────────────────────────┬───────────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────────┐
│              LangGraph Workflow (Orchestrator)                  │
│                                                                 │
│  ┌────────────┐    ┌──────────────┐    ┌───────────────────┐   │
│  │ Supervisor │───▶│ Document     │───▶│  Parallel Agents  │   │
│  │   Agent    │    │ Agent        │    │                   │   │
│  └────────────┘    └──────────────┘    │ ┌───────────────┐ │   │
│                                        │ │ Aadhaar Agent │ │   │
│                                        │ ├───────────────┤ │   │
│                                        │ │  PAN Agent    │ │   │
│                                        │ ├───────────────┤ │   │
│                                        │ │  Face Agent   │ │   │
│                                        │ ├───────────────┤ │   │
│                                        │ │  AML Agent    │ │   │
│                                        │ └───────────────┘ │   │
│                                        └──────────┬────────┘   │
│                                                   │            │
│  ┌──────────────┐    ┌─────────────┐    ┌─────────▼──────┐    │
│  │ Report Agent │◀───│Decision     │◀───│  Risk Agent    │    │
│  └──────────────┘    │ Agent       │    └────────────────┘    │
│                      └─────────────┘                          │
└─────────────────────────────────────────────────────────────────┘
                          │
          ┌───────────────┼───────────────────┐
          │               │                   │
   ┌──────▼──────┐ ┌──────▼──────┐ ┌─────────▼──────┐
   │  SQLite DB  │ │  FAISS      │ │  Local / S3    │
   │  (kyc.db)   │ │  Vector DB  │ │  File Storage  │
   └─────────────┘ └─────────────┘ └────────────────┘
```

---

## Agent Pipeline

| # | Agent | Role | Avg Time |
|---|-------|------|----------|
| 1 | **Supervisor** | Orchestrates the pipeline, routes tasks | ~50ms |
| 2 | **Document Agent** | Classifies uploaded documents | ~200ms |
| 3 | **Validation Agent** | Checks document integrity & quality | ~150ms |
| 4 | **Aadhaar Agent** | OCR extraction + Aadhaar API verification | ~1.2s |
| 5 | **PAN Agent** | OCR extraction + PAN verification | ~1.0s |
| 6 | **Face Agent** | Selfie vs Aadhaar biometric match via DeepFace | ~1.5s |
| 7 | **AML Agent** | Sanctions & watchlist screening | ~0.8s |
| 8 | **Enrichment Agent** | External data enrichment | ~0.5s |
| 9 | **Financial Agent** | Financial risk signals | ~0.4s |
| 10 | **Risk Agent** | Composite risk score (0–100) | ~0.3s |
| 11 | **Decision Agent** | Auto approve / manual review / reject | ~0.2s |
| 12 | **Report Agent** | PDF compliance report generation | ~0.6s |

Agents 4–9 run **in parallel** via LangGraph's parallel node execution.  
Total wall-clock time: **~6–8 seconds** (LLM inference is the bottleneck).

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Orchestration** | LangGraph 0.1.x |
| **Backend API** | FastAPI + Uvicorn |
| **Frontend** | Streamlit |
| **LLMs** | AWS Bedrock (Claude 3.5) / Gemini 1.5 Pro / Groq (Llama 3.1) / Ollama |
| **OCR** | Tesseract + OpenCV |
| **Face Match** | DeepFace |
| **Vector DB** | FAISS + Sentence-Transformers |
| **Database** | SQLite (via SQLAlchemy) |
| **PDF Reports** | ReportLab |
| **Storage** | Local filesystem / AWS S3 |

---

## Project Structure

```
AutoKYC/
├── README.md
├── requirements.txt
├── .env.example                    # Copy to .env and fill in keys
├── .gitignore
│
├── backend/
│   ├── main.py                     # FastAPI app entry point
│   ├── config.py                   # Pydantic settings
│   ├── database.py                 # SQLAlchemy engine & session
│   ├── constants.py                # Enums, thresholds, codes
│   │
│   ├── api/                        # Route handlers
│   │   ├── upload.py               # Document upload endpoints
│   │   ├── customer.py             # Customer CRUD endpoints
│   │   ├── verification.py         # Trigger & status endpoints
│   │   ├── reports.py              # Report download endpoints
│   │   └── dashboard.py            # Dashboard stats endpoints
│   │
│   ├── graph/                      # LangGraph workflow
│   │   ├── workflow.py             # Graph definition & compilation
│   │   ├── nodes.py                # Node functions (wrap agents)
│   │   └── state.py                # KYCState TypedDict
│   │
│   ├── agents/                     # Individual AI agents
│   │   ├── supervisor.py           # Master orchestrator
│   │   ├── document_agent.py       # Document classification
│   │   ├── validation_agent.py     # Document quality check
│   │   ├── aadhaar_agent.py        # Aadhaar verification
│   │   ├── pan_agent.py            # PAN verification
│   │   ├── face_agent.py           # Biometric face match
│   │   ├── aml_agent.py            # AML / sanctions screening
│   │   ├── enrichment_agent.py     # Data enrichment
│   │   ├── financial_agent.py      # Financial risk
│   │   ├── risk_agent.py           # Risk scoring
│   │   ├── decision_agent.py       # Final decision
│   │   └── report_agent.py         # PDF report generation
│   │
│   ├── services/                   # External service clients
│   │   ├── llm.py                  # Unified LLM interface
│   │   ├── providers/
│   │   │   ├── bedrock_client.py   # AWS Bedrock client
│   │   │   ├── gemini_client.py    # Google Gemini client
│   │   │   ├── groq_client.py      # Groq client
│   │   │   └── ollama_client.py    # Ollama (local) client
│   │   ├── ocr.py                  # Tesseract OCR wrapper
│   │   ├── face.py                 # DeepFace wrapper
│   │   ├── storage.py              # Local / S3 storage
│   │   ├── embeddings.py           # Sentence-Transformers
│   │   ├── vector_service.py       # FAISS vector operations
│   │   ├── pdf_service.py          # ReportLab PDF builder
│   │   ├── aadhaar_service.py      # Aadhaar API integration
│   │   ├── pan_service.py          # PAN verification API
│   │   └── sanctions_service.py    # OpenSanctions / OFAC
│   │
│   ├── models/                     # SQLAlchemy ORM models
│   │   ├── customer.py
│   │   ├── document.py
│   │   ├── verification.py
│   │   ├── audit.py
│   │   └── report.py
│   │
│   ├── db/
│   │   ├── init.py                 # DB initialisation
│   │   └── repositories/           # Data access layer
│   │       ├── customer_repo.py
│   │       ├── audit_repo.py
│   │       └── review_repo.py
│   │
│   ├── prompts/                    # LLM prompt templates
│   │   ├── intake_prompt.txt
│   │   ├── aml_prompt.txt
│   │   ├── risk_prompt.txt
│   │   ├── decision_prompt.txt
│   │   └── report_prompt.txt
│   │
│   └── utils/
│       ├── helpers.py              # Shared utility functions
│       └── logger.py               # Structured logging setup
│
├── frontend/
│   ├── app.py                      # Streamlit entry point
│   ├── pages/
│   │   ├── 1_New_KYC.py            # Upload & start KYC
│   │   ├── 2_Dashboard.py          # Ops dashboard
│   │   ├── 3_Customer_Profile.py   # Customer detail view
│   │   ├── 4_Agent_Monitor.py      # Live agent trace viewer
│   │   └── 5_Reports.py            # Report browser
│   ├── components/
│   │   ├── risk_card.py            # Risk score card widget
│   │   ├── timeline.py             # Agent execution timeline
│   │   └── document_viewer.py      # Document preview widget
│   ├── services/
│   │   └── api.py                  # Backend API client
│   └── assets/
│       └── styles.css              # Custom CSS
│
├── uploads/                        # Uploaded documents (git-ignored)
├── reports/                        # Generated PDF reports (git-ignored)
├── sample_documents/               # Sample test documents
│   ├── aadhaar.pdf
│   ├── pan.jpg
│   └── selfie.jpg
├── kyc.db                          # SQLite database
└── tests/
    ├── test_agents.py              # Unit tests for agents
    └── test_api.py                 # Integration tests for API
```

---

## Setup & Installation

### Prerequisites

| Requirement | Version |
|-------------|---------|
| Python | 3.10 or 3.11 |
| Tesseract OCR | 5.x |
| pip | latest |
| (Optional) Ollama | latest |

#### Install Tesseract

**Ubuntu / Debian:**
```bash
sudo apt-get update && sudo apt-get install -y tesseract-ocr tesseract-ocr-hin
```

**macOS:**
```bash
brew install tesseract
```

**Windows:**
Download installer from https://github.com/UB-Mannheim/tesseract/wiki

---

### 1. Clone the Repository

```bash
git clone https://github.com/your-org/autokyc.git
cd autokyc
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
source venv/bin/activate        # Linux / macOS
# or
venv\Scripts\activate           # Windows
```

### 3. Install Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure Environment

```bash
cp .env.example .env
# Edit .env and fill in your API keys and configuration
nano .env
```

### 5. Initialise the Database

```bash
cd backend
python -c "from database import engine; from models import customer, document, verification, audit, report; from database import Base; Base.metadata.create_all(bind=engine)"
```

---

## Configuration

All configuration is managed via the `.env` file. Key variables:

### LLM Provider Selection

Set `LLM_PROVIDER` to one of: `bedrock`, `gemini`, `groq`, `ollama`

```env
LLM_PROVIDER=groq
GROQ_API_KEY=gsk_xxxxxxxxxxxxxxxxxxxx
```

### KYC Thresholds

```env
RISK_SCORE_LOW=30       # Below this = low risk
RISK_SCORE_MEDIUM=60    # Below this = medium risk  
RISK_SCORE_HIGH=80      # Above this = high risk
AUTO_APPROVE_THRESHOLD=25   # Auto-approve if score <= this
AUTO_REJECT_THRESHOLD=80    # Auto-reject if score >= this
```

### Face Match Sensitivity

```env
FACE_MATCH_THRESHOLD=0.6    # 0.0 (strict) to 1.0 (lenient)
FACE_DETECTOR_BACKEND=opencv  # opencv | retinaface | mtcnn
```

---

## Running the Application

### Start the Backend

```bash
cd backend
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Backend will be available at: http://localhost:8000  
API docs (Swagger UI): http://localhost:8000/docs  
ReDoc: http://localhost:8000/redoc

### Start the Frontend

In a second terminal:

```bash
cd frontend
streamlit run app.py --server.port 8501
```

Frontend will be available at: http://localhost:8501

---

## API Reference

### Upload Documents

```http
POST /api/upload
Content-Type: multipart/form-data

Fields:
  aadhaar_doc   file   Aadhaar PDF or image
  pan_doc       file   PAN card image
  selfie        file   Customer selfie photo
  customer_name string Full name
  mobile        string 10-digit mobile number
  email         string Email address (optional)
```

### Trigger Verification

```http
POST /api/verification/start/{customer_id}
```

### Check Status

```http
GET /api/verification/status/{verification_id}
```

### Get Customer

```http
GET /api/customer/{customer_id}
```

### List Customers

```http
GET /api/customer?page=1&limit=20&status=pending
```

### Download Report

```http
GET /api/reports/{customer_id}/download
```

### Dashboard Stats

```http
GET /api/dashboard/stats
GET /api/dashboard/recent
GET /api/dashboard/risk-distribution
```

---

## Frontend Pages

| Page | URL | Description |
|------|-----|-------------|
| **New KYC** | `/1_New_KYC` | Upload documents and start a new KYC |
| **Dashboard** | `/2_Dashboard` | Operations overview, stats, charts |
| **Customer Profile** | `/3_Customer_Profile` | Detailed per-customer view |
| **Agent Monitor** | `/4_Agent_Monitor` | Live agent execution trace & timeline |
| **Reports** | `/5_Reports` | Browse and download compliance reports |

---

## LLM Providers

### Groq (Recommended for Speed)

```env
LLM_PROVIDER=groq
GROQ_API_KEY=gsk_...
GROQ_MODEL=llama-3.1-70b-versatile
```
Sign up at https://console.groq.com

### AWS Bedrock (Recommended for Production)

```env
LLM_PROVIDER=bedrock
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_REGION=us-east-1
BEDROCK_MODEL_ID=anthropic.claude-3-5-sonnet-20240620-v1:0
```

### Google Gemini

```env
LLM_PROVIDER=gemini
GEMINI_API_KEY=AIza...
GEMINI_MODEL=gemini-1.5-pro
```

### Ollama (Local / Offline)

```bash
ollama pull llama3.1
```
```env
LLM_PROVIDER=ollama
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=llama3.1
```

---

## Testing

```bash
# Run all tests
pytest tests/ -v

# Run agent unit tests only
pytest tests/test_agents.py -v

# Run API integration tests
pytest tests/test_api.py -v

# With coverage report
pytest tests/ --cov=backend --cov-report=html
```

---

## KYC Decision Logic

```
Risk Score 0–100
│
├── 0–25   → ✅ AUTO APPROVE
├── 26–79  → 🔍 MANUAL REVIEW
└── 80–100 → ❌ AUTO REJECT
```

Risk factors include:
- Document authenticity score
- Face match confidence
- AML / sanctions hits
- PEP (Politically Exposed Person) status
- Aadhaar & PAN verification status
- Data consistency across documents
- Financial risk signals

---

## Compliance & Audit

Every KYC event is logged to the `audit` table with:
- Timestamp
- Agent name
- Action performed
- Input/output hash
- Operator ID

Audit logs are immutable and support export for regulatory review.

---

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m 'Add your feature'`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

Please ensure all tests pass and new features include tests.

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

## Disclaimer

AutoKYC is a framework for building KYC workflows. Ensure compliance with applicable laws (RBI KYC Master Directions, PMLA, GDPR, etc.) before deploying in production. Always engage a compliance officer before going live.

---

*Built with ❤️ using LangGraph, FastAPI, and Streamlit*
