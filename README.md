<div align="left">

<img src="assets/banner.svg" alt="AarogyaAI Copilot: Multilingual Clinical Record Decoder and Safety Engine" width="100%">

<br><br>

[![Backend](https://img.shields.io/badge/FastAPI-0.111%2B-0F766E?style=for-the-badge&logo=fastapi&logoColor=white)](final/praveen/backend/requirements.txt)
[![AI Engine](https://img.shields.io/badge/AI_Engine-Gemini_Vision_%2B_OCR-0284C7?style=for-the-badge&logo=googlegemini&logoColor=white)](final/yogesh/healthcare_copilot_AI-Engine-main/requirements.txt)
[![Frontend](https://img.shields.io/badge/React_19-TypeScript_%2B_Vite_8-1E293B?style=for-the-badge&logo=react&logoColor=61DAFB)](final/naveen/hi-main/hi-main/frontend/package.json)
[![ABDM FHIR](https://img.shields.io/badge/ABDM-FHIR_R4_Bundles-7C3AED?style=for-the-badge)](final/praveen/backend/app/services/fhir/)
[![Languages](https://img.shields.io/badge/Languages-EN_%7C_தமிழ்_%7C_हिन्दी-EA580C?style=for-the-badge)](final/naveen/hi-main/hi-main/frontend/src/i18n/)
[![Docker](https://img.shields.io/badge/Docker-Compose_Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](final/docker-compose.yml)

[**🧬 Sequence Flow**](#-clinical-processing-sequence) &nbsp;•&nbsp; [**🧰 Tools & Stack**](#️-tools--tech-stack) &nbsp;•&nbsp; [**🏥 Subsystems**](#-three-team-engineering-matrix) &nbsp;•&nbsp; [**⚙️ Config**](#️-environment--safety-flags) &nbsp;•&nbsp; [**🚀 Run & Test**](#-deployment--testing)

</div>

> **🩺 Clinical Case Study — AarogyaAI Copilot:** Transforms handwritten prescriptions, lab reports, and discharge summaries into **ABDM FHIR R4** clinical bundles, flags **drug-drug interactions (`ddi_rules.json`)**, finds **Jan Aushadhi** affordable generic alternatives (`jan_aushadhi.csv`), and explains care steps in **English, Tamil (`தமிழ்`), and Hindi (`हिन्दी`)**.

> [!TIP]
> **Instant Evaluation Without API Keys:** Set `USE_MOCK_AI=true` (enabled by default in [`final/.env.example`](final/.env.example)) to explore OCR decoding, lab biomarker charts, FHIR R4 export, and emergency guidance without hitting Gemini API rate limits.

---

## 🧬 Clinical Processing Sequence

```mermaid
sequenceDiagram
    autonumber
    actor P as 👤 Patient / Caregiver
    participant UI as 🌐 React 19 Portal
    participant API as ⚡ FastAPI Core (:8000)
    participant OCR as 🔍 OCR + Gemini Vision
    participant CLIN as 🛡️ DDI + Jan Aushadhi + FHIR R4

    P->>UI: Upload Prescription / Lab PDF / Photo
    UI->>API: POST /api/records (SlowAPI 10/min rate limit)
    API->>OCR: PyMuPDF + Tesseract + Gemini Vision Extraction
    OCR->>CLIN: Normalize Units, LOINC Ranges & ICD-10 Codes
    CLIN->>CLIN: Check ddi_rules.json & Map jan_aushadhi.csv Generics
    CLIN-->>API: Return ABDM FHIR R4 Bundle + Risk Flags
    API-->>UI: Persist SQLite Record & Render Timeline / Trends
    UI-->>P: Plain-Language EN / தமிழ் / हिन्दी Brief + SOS Card
```

---

## 🛠️ Tools & Tech Stack

| Layer | Tools & Packages Verified | Role in Pipeline |
| --- | --- | --- |
| **⚡ Backend Core** | `FastAPI >=0.111`, `Uvicorn`, `SQLAlchemy 2`, `Alembic`, `SlowAPI`, `python-magic` | REST routers, SQLite persistence, rate-limited uploads (`10 MB` cap), MIME verification |
| **🧠 Clinical AI & OCR** | `PyMuPDF (fitz)`, `pytesseract`, `pdf2image`, `Pillow`, `Google Gemini Vision`, `tenacity` | PDF/image OCR, resilient retries, structured medical entity extraction & disk cache |
| **💊 Pharmacopeia & FHIR** | `ddi_rules.json`, `icd10.json`, `reference_ranges.json`, `brands.csv`, `jan_aushadhi.csv` | Drug-drug interaction alerts, ICD-10 tagging, lab flag detection, generic savings |
| **🎨 Patient Portal** | `React 19.2`, `TypeScript 6`, `React Router 7`, `Recharts 3.10`, `Tailwind CSS`, `Vite 8` | 14 interactive clinical screens, longitudinal biomarker charts, `EN`/`TA`/`HI` UI |
| **🐳 Infra & QA** | `Docker`, `Nginx`, `render.yaml`, `pytest`, `node --test`, `pip-audit` | Multi-container orchestration, cloud deploy blueprint, automated security & contract tests |

---

## 🏥 Three-Team Engineering Matrix

<table>
<tr>
<th width="33%" align="left">1. 🧠 AI Engine (Yogesh)</th>
<th width="33%" align="left">2. ⚡ Backend & FHIR (Praveen)</th>
<th width="34%" align="left">3. 🎨 Hospital UI (Naveen)</th>
</tr>
<tr>
<td valign="top">

[`final/yogesh/healthcare_copilot_AI-Engine-main/`](final/yogesh/healthcare_copilot_AI-Engine-main/)

- 📄 **OCR & Privacy:** `ocr.py`, `extract.py`, `cache.py`, `privacy.py`
- ⚠️ **Safety Checks:** `ddi_rules.json`, `interactions.py`, `dosage.py`, `crosscheck.py`, `flags.py`
- 💰 **Affordability:** `brands.py`, `brands.csv`, `jan_aushadhi.csv`, `affordability.py`
- 🩺 **Standards & Voice:** `fhir.py`, `icd10.json`, `reference_ranges.json`, `summarize.py`, `voice.py`

</td>
<td valign="top">

[`final/praveen/backend/`](final/praveen/backend/)

- 🔌 **API Routers:** `records.py`, `profiles.py`, `fhir.py`, `ask.py`, `abha.py`, `upload_ui.py`
- 📦 **FHIR R4 Builders:** `services/fhir/` (`condition.py`, `diagnostic_report.py`)
- 🔔 **Duplicate Alerts:** `services/alerts/duplicate_generic.py`
- 🧪 **Tests:** `10` backend `pytest` modules

</td>
<td valign="top">

[`final/naveen/hi-main/hi-main/frontend/`](final/naveen/hi-main/hi-main/frontend/)

- 🖥️ **14 Patient Screens:** `LoginScreen`, `Upload`, `Verify`, `Summary`, `Timeline`, `Medicines`, `Trends`, `Compare`, `Alerts`, `Ask`, `DoctorPrep`, `Abha`, `Emergency`, `Settings`
- 📊 **Trends & Copilot:** `Recharts` biomarker graphs + floating `AiCopilotWidget`
- 🌍 **i18n & Contracts:** `en` / `ta` / `hi` + `mock_*.json` schema contracts

</td>
</tr>
</table>

---

## ⚙️ Environment & Safety Flags

| Variable (`final/.env.example` & `backend/.env.example`) | Default | Purpose |
| --- | --- | --- |
| `USE_MOCK_AI` / `ALLOW_MOCK_FALLBACK` | `true` | Offline deterministic clinical extraction & fallback safety |
| `LLM_PROVIDER` / `LLM_MODEL` | `google` / `gemini-3.8-flash` | Clinical vision & Q&A provider configuration |
| `MAX_UPLOAD_MB` / `UPLOAD_RATE_LIMIT` | `10` / `10/minute` | Prevents oversized payloads and upload abuse |
| `FEATURE_ASK` / `FEATURE_ABHA_MOCK` / `FEATURE_FAMILY_PROFILES` | `true` | Toggles Q&A assistant, ABHA ID preview, and multi-profile family support |

---

## 🚀 Deployment & Testing

<details open>
<summary><b>🐳 Docker Compose (Recommended Full Stack)</b></summary>

```bash
git clone https://github.com/mxcro-exe/ai-health-copilot.git
cd ai-health-copilot/final
cp .env.example .env
docker-compose up -d --build
# 🌐 Frontend UI: http://localhost:5173  |  ⚡ FastAPI Swagger: http://localhost:8000/docs
```

</details>

<details>
<summary><b>🪟 Windows 1-Click, Manual Run & Automated Test Suites</b></summary>

```powershell
# Windows 1-click launcher
cd final && .\start_all.bat

# Manual Terminal 1 (Backend :8000)
cd final/praveen/backend
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000

# Manual Terminal 2 (Frontend :5173)
cd final/naveen/hi-main/hi-main/frontend
npm install && npm run dev -- --host 127.0.0.1 --port 5173

# Automated Test Suites
python -m pytest final/praveen/backend/tests -v
python -m pytest final/yogesh/healthcare_copilot_AI-Engine-main/tests -v
npm --prefix final/naveen/hi-main/hi-main/frontend test
```

</details>

<details>
<summary><b>📁 Verified Project Structure (`final/`)</b></summary>

```text
ai-health-copilot/
├── assets/banner.svg                       # ECG & clinical card header banner
├── render.yaml                             # Cloud blueprint
└── final/
    ├── docker-compose.yml                  # Backend (:8000) + Frontend (:5173) containers
    ├── Dockerfile.backend & start_all.bat  # Container spec & Windows runner
    ├── praveen/backend/                    # FastAPI app, FHIR builders, 10 test suites
    ├── yogesh/healthcare_copilot_AI-Engine-main/  # 24 clinical AI modules + 12 test suites
    ├── naveen/hi-main/hi-main/frontend/    # React 19 SPA (14 screens + contract tests)
    └── qa/ & QA_REPORT.md                  # Integration verification reports
```

</details>
