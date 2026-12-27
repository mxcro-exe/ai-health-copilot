<div align="left">

<img src="assets/banner.svg" alt="AarogyaAI Copilot: Multilingual Clinical Record Decoder and Safety Engine" width="100%">

<br><br>

[![Backend Tests](https://img.shields.io/badge/Backend_Pytest-10_Modules-0F766E?style=flat-square&logo=pytest&logoColor=white)](final/praveen/backend/tests/)
[![AI Engine Tests](https://img.shields.io/badge/AI_Engine_Pytest-12_Modules-0284C7?style=flat-square&logo=python&logoColor=white)](final/yogesh/healthcare_copilot_AI-Engine-main/tests/)
[![Frontend](https://img.shields.io/badge/React_19_+_TypeScript-Vite_8-1E293B?style=flat-square&logo=react&logoColor=61DAFB)](final/naveen/hi-main/hi-main/frontend/package.json)
[![Standard](https://img.shields.io/badge/ABDM-FHIR_R4_Bundle-7C3AED?style=flat-square)](final/praveen/backend/app/services/fhir/)
[![Languages](https://img.shields.io/badge/Languages-EN_%7C_தமிழ்_%7C_हिन्दी-EA580C?style=flat-square)](final/naveen/hi-main/hi-main/frontend/src/i18n/)

</div>

> **Clinical Case Study & Multi-Team Copilot** — Decodes handwritten/printed prescriptions, lab panels, and discharge summaries into **ABDM FHIR R4** bundles, checks drug-drug interactions (`ddi_rules.json`), maps **Jan Aushadhi** affordable generics (`jan_aushadhi.csv`), and translates plain-language patient guidance across **English, Tamil (`தமிழ்`), and Hindi (`हिन्दी`)**.

---

## Clinical Processing Sequence (`final/`)

```mermaid
sequenceDiagram
    autonumber
    actor P as Patient / Caregiver
    participant UI as React 19 Portal (Naveen)
    participant API as FastAPI Core (Praveen)
    participant AI as Clinical AI Engine (Yogesh)
    participant FHIR as ABDM FHIR R4 + Safety

    P->>UI: Upload Prescription / Lab PDF or Image
    UI->>API: POST multipart document (/api/records)
    API->>AI: OCR + Gemini Vision Extraction (ocr.py / extract.py)
    AI->>AI: Normalize units, reference_ranges.json & ICD-10
    AI->>FHIR: Run ddi_rules.json + jan_aushadhi.csv + FHIR R4 bundle
    FHIR-->>API: Return structured diagnoses, flags & safety alerts
    API-->>UI: Persist SQLite record & render Summary / Timeline / Trends
    UI-->>P: Plain-language EN / தமிழ் / हिन्दी brief + Emergency SOS
```

---

## Three-Subsystem Engineering Matrix

<table>
<tr>
<th width="33%" align="left">1. Clinical AI Engine (Yogesh)</th>
<th width="33%" align="left">2. Backend & FHIR Core (Praveen)</th>
<th width="34%" align="left">3. Patient Portal UI (Naveen)</th>
</tr>
<tr>
<td valign="top">

Located in `final/yogesh/healthcare_copilot_AI-Engine-main/ai_engine/`

- **Extraction & OCR:** `ocr.py`, `extract.py`, `cache.py`, `privacy.py`
- **Clinical Reasoning:** `ddi_rules.json`, `interactions.py`, `dosage.py`, `crosscheck.py`, `flags.py`
- **Catalogs & Coding:** `icd10.json`, `reference_ranges.json`, `brands.csv`, `jan_aushadhi.csv`, `affordability.py`
- **Output & Voice:** `fhir.py`, `summarize.py`, `voice.py`

</td>
<td valign="top">

Located in `final/praveen/backend/app/`

- **API Routers:** `records.py`, `profiles.py`, `fhir.py`, `ask.py`, `abha.py`, `upload_ui.py`
- **FHIR Builders:** `services/fhir/` (`condition.py`, `diagnostic_report.py`, etc.)
- **Alert Rules:** `services/alerts/duplicate_generic.py` & interaction checks
- **Persistence:** SQLAlchemy ORM + SQLite + `/uploads` storage

</td>
<td valign="top">

Located in `final/naveen/hi-main/hi-main/frontend/src/`

- **14 Screens (`screens/`):** `LoginScreen`, `Upload`, `Verify`, `Summary`, `Timeline`, `Medicines`, `Trends`, `Compare`, `Alerts`, `Ask`, `DoctorPrep`, `Abha`, `Emergency`, `Settings`
- **Visualization:** `recharts` biomarker trend charts
- **Multilingual UI:** `i18n/` (`en`, `ta`, `hi`) + floating `AiCopilotWidget`

</td>
</tr>
</table>

---

## Deployment & Local Execution

<details open>
<summary><b>Option A — Docker Compose Stack (`final/docker-compose.yml`)</b></summary>

```bash
git clone https://github.com/mxcro-exe/ai-health-copilot.git
cd ai-health-copilot/final
cp .env.example .env
docker-compose up -d --build
# Frontend Nginx: http://localhost:5173  |  Backend FastAPI: http://localhost:8000/api/health
```

</details>

<details>
<summary><b>Option B — One-Click Windows Launcher (`final/start_all.bat`) or Manual Run</b></summary>

```powershell
# Windows 1-click launcher
cd final
.\start_all.bat

# Or manual two-terminal launch:
# Terminal 1 (Backend :8000)
cd final/praveen/backend
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000

# Terminal 2 (Frontend :5173)
cd final/naveen/hi-main/hi-main/frontend
npm install && npm run dev -- --host 127.0.0.1 --port 5173
```

</details>

---

<details>
<summary><b>Verified Repository Structure (`final/`)</b></summary>

```text
ai-health-copilot/
├── assets/banner.svg                       # ECG & clinical card hero artwork
├── final/
│   ├── docker-compose.yml                  # Backend (:8000) + Frontend (:5173) orchestration
│   ├── Dockerfile.backend & render.yaml    # Container & Render cloud deploy specs
│   ├── start_all.bat & start_all.ps1       # Windows full-stack launchers
│   ├── praveen/backend/                    # FastAPI app, FHIR services, 10 test modules
│   ├── yogesh/healthcare_copilot_AI-Engine-main/  # 24 clinical AI modules + 12 test modules
│   ├── naveen/hi-main/hi-main/frontend/    # React 19 SPA (14 screens, contract tests)
│   └── qa/ & QA_REPORT.md                  # Integration verification reports
└── render.yaml
```

</details>
