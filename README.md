# MetaExtract — Document Metadata Extraction System

An AI/ML-powered system that extracts metadata from rental agreement documents (`.docx` and scanned `.png` images) using **LLM-based extraction** (not rule-based). Built with a **FastAPI** backend and **Next.js** frontend. Supports **multiple LLM providers** (OpenAI, Groq, Ollama).

---

## Table of Contents

1. [Solution Approach](#solution-approach)
2. [Architecture](#architecture)
3. [Extraction Pipeline](#extraction-pipeline)
4. [Extracted Fields](#extracted-fields)
5. [Project Structure](#project-structure)
6. [Prerequisites](#prerequisites)
7. [Setup & Installation](#setup--installation)
8. [Running the Application](#running-the-application)
9. [API Documentation](#api-documentation)
10. [Generating Predictions](#generating-predictions)
11. [Test Set Predictions](#test-set-predictions)
12. [Evaluation & Recall Metrics](#evaluation--recall-metrics)
13. [Design Decisions](#design-decisions)

---

## Solution Approach

This system uses a **two-stage AI pipeline** — no regex or static rules are used:

### Stage 1: Text Extraction
- **DOCX files** → Parsed using `python-docx` to extract all paragraphs and table content.
- **Scanned Images (.png/.jpg)** → Processed with **Tesseract OCR** (`pytesseract`) with image preprocessing (grayscale conversion, contrast enhancement, sharpening, binarization, upscaling) for optimal accuracy.

### Stage 2: LLM-Based Metadata Extraction
- The extracted text is sent to an LLM (OpenAI GPT-4o-mini, Groq Llama 3.1, or local Ollama) with a carefully crafted system prompt.
- The LLM uses semantic understanding to extract structured metadata fields from the document context.
- Output is returned as structured JSON with all 6 required fields.
- Temperature is set to 0.0 for deterministic, consistent results.
- Response format is enforced as JSON for reliable parsing (OpenAI/Groq).

### Multi-Provider Support
The system **auto-detects** available LLM providers in this priority order:
1. **OpenAI** — requires `OPENAI_API_KEY`
2. **Groq** — requires `GROQ_API_KEY` (free at [console.groq.com](https://console.groq.com))
3. **Ollama** — requires a local Ollama instance running on port 11434

All three use the OpenAI-compatible chat completions API via a unified interface.

### Why This Approach?
- **Not rule-based**: The LLM uses semantic understanding, not regex or pattern matching.
- **Template-agnostic**: Works regardless of document format/template since it understands natural language.
- **Handles OCR noise**: The LLM can work with imperfect OCR output and still extract correct values.
- **Scalable**: Adding new fields only requires updating the prompt, not writing new rules.
- **Provider-flexible**: Swap between OpenAI, Groq, or Ollama without code changes.

---

## Architecture

```mermaid
graph TB
    subgraph Frontend["Next.js Frontend"]
        FU[File Upload]
        RD[Results Display]
        BP[Batch Processing]
    end

    subgraph Backend["FastAPI Backend"]
        API[REST API Layer]
        subgraph Pipeline["Document Pipeline"]
            DP[DOCX Parser<br/>python-docx]
            OCR[OCR Engine<br/>pytesseract]
            LLM[LLM Extractor]
        end
        EVAL[Evaluation Engine]
    end

    subgraph Providers["LLM Providers"]
        OAI[OpenAI<br/>GPT-4o-mini]
        GRQ[Groq<br/>Llama 3.1]
        OLL[Ollama<br/>Local LLM]
    end

    Frontend -->|HTTP / REST| API
    API --> Pipeline
    API --> EVAL
    DP --> LLM
    OCR --> LLM
    LLM -->|Auto-detect| Providers
```

---

## Extraction Pipeline

```mermaid
flowchart LR
    A[Upload Document] --> B{File Type?}
    B -->|.docx| C[DOCX Parser]
    B -->|.png/.jpg| D[OCR Engine]
    C --> E[Raw Text]
    D --> E
    E --> F[LLM Extraction]
    F --> G{Provider Available?}
    G -->|OpenAI| H1[GPT-4o-mini]
    G -->|Groq| H2[Llama 3.1]
    G -->|Ollama| H3[Local Model]
    H1 --> I[Structured JSON]
    H2 --> I
    H3 --> I
    I --> J[Metadata Response]
```

---

## Extracted Fields

| Field | Description | Format |
|-------|-------------|--------|
| **Agreement Value** | Monthly rent / agreement monetary value | Numeric (e.g., `12000`) |
| **Agreement Start Date** | When the agreement begins | DD.MM.YYYY (e.g., `01.04.2008`) |
| **Agreement End Date** | When the agreement ends | DD.MM.YYYY (e.g., `31.03.2009`) |
| **Renewal Notice (Days)** | Days required for renewal notice | Numeric (e.g., `60`) |
| **Party One** | First party (landlord/owner) | Full name |
| **Party Two** | Second party (tenant/renter) | Full name |

---

## Project Structure

```mermaid
graph LR
    subgraph Root["assignment-1/"]
        subgraph BE["backend/"]
            main[main.py — FastAPI app]
            config[config.py — Multi-provider config]
            models[models.py — Pydantic schemas]
            extractor[extractor.py — Pipeline orchestrator]
            docx[docx_parser.py — DOCX extraction]
            ocr_mod[ocr.py — OCR engine]
            llm[llm_extractor.py — LLM extraction]
            eval[evaluate.py — Recall evaluation]
            gen[generate_predictions.py — CLI]
            req[requirements.txt]
        end
        subgraph FE["frontend/"]
            app["src/app/ — Pages & layout"]
            comp["src/components/ — UI components"]
            pkg[package.json]
        end
        subgraph Data["data/"]
            train_csv[train.csv]
            test_csv[test.csv]
            train_dir[train/ — Documents]
            test_dir[test/ — Documents]
        end
        predictions[predictions/ — Output CSVs]
        env[.env.example]
        readme[README.md]
    end
```

```
assignment-1/
├── backend/
│   ├── main.py                  # FastAPI application & API endpoints
│   ├── config.py                # Multi-provider configuration
│   ├── models.py                # Pydantic request/response models
│   ├── extractor.py             # Main document processing pipeline
│   ├── docx_parser.py           # DOCX text extraction
│   ├── ocr.py                   # Image OCR with preprocessing
│   ├── llm_extractor.py         # LLM-based metadata extraction (multi-provider)
│   ├── evaluate.py              # Evaluation & prediction generation
│   ├── generate_predictions.py  # CLI script for predictions & metrics
│   └── requirements.txt         # Python dependencies
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── layout.tsx       # Root layout
│   │   │   ├── page.tsx         # Main page with provider detection
│   │   │   └── globals.css      # Global styles & theme
│   │   └── components/
│   │       ├── Header.tsx       # MetaExtract header
│   │       ├── FileUpload.tsx   # Drag & drop file upload
│   │       ├── ProviderBanner.tsx # LLM provider status banner
│   │       ├── ResultsDisplay.tsx # Extraction results
│   │       └── BatchPanel.tsx   # Batch processing & evaluation
│   ├── package.json
│   ├── next.config.mjs          # API proxy to backend
│   ├── tailwind.config.ts
│   └── tsconfig.json
├── data/
│   ├── train.csv                # Training set ground truth (10 files)
│   ├── test.csv                 # Test set ground truth (4 files)
│   ├── train/                   # Training documents (.docx, .png)
│   └── test/                    # Test documents (.docx, .png)
├── predictions/                 # Generated prediction CSVs
├── .env.example                 # Environment variable template
├── .gitignore
└── README.md
```

---

## Prerequisites

1. **Python 3.11+**
2. **Node.js 18+** and **npm**
3. **Tesseract OCR** installed on your system:
   - **Windows**: Download from https://github.com/UB-Mannheim/tesseract/wiki and install to `C:\Program Files\Tesseract-OCR\`
   - **macOS**: `brew install tesseract`
   - **Linux**: `sudo apt-get install tesseract-ocr`
4. **At least one LLM provider** (pick any):
   - **OpenAI** — Get an API key at https://platform.openai.com/api-keys
   - **Groq** — Free API key at https://console.groq.com (recommended for quick start)
   - **Ollama** — Install from https://ollama.ai and run a model locally

---

## Setup & Installation

### 1. Clone the repository

```bash
git clone <repo-url>
cd assignment-1
```

### 2. Set up environment variables

```bash
cp .env.example .env
# Edit .env and add your OPENAI_API_KEY
```

### 3. Backend Setup

```bash
cd backend
python -m venv venv

# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate

pip install -r requirements.txt
```

### 4. Frontend Setup

```bash
cd frontend
npm install
```

---

## Running the Application

### Start the Backend (Terminal 1)

```bash
cd backend

# Set your LLM provider API key (pick one):
# Option A: OpenAI
$env:OPENAI_API_KEY="sk-your-key-here"           # PowerShell
# export OPENAI_API_KEY="sk-your-key-here"        # Linux/Mac

# Option B: Groq (free — recommended for quick start)
$env:GROQ_API_KEY="gsk_your-key-here"             # PowerShell
# export GROQ_API_KEY="gsk_your-key-here"          # Linux/Mac

# Option C: Ollama (no key needed — just have Ollama running)

python main.py
```

The API server starts at **http://localhost:8000**. Interactive docs: http://localhost:8000/docs

### Start the Frontend (Terminal 2)

```bash
cd frontend
npm run dev
```

The web app starts at **http://localhost:3000**

### Usage

1. Open http://localhost:3000 in your browser
2. **Single Upload**: Drag & drop a `.docx` or `.png` file and view extracted metadata
3. **Batch Processing**: Switch to "Batch Processing" tab → select "Test Set" or "Train Set" → click "Run Extraction"
4. **Evaluate**: Click "Evaluate Recall" to see per-field recall metrics
5. **Download**: Click "Download CSV" to get test predictions as CSV

---

## API Documentation

The API is built with FastAPI and provides auto-generated interactive docs.

### Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/health` | Health check with provider status |
| `GET` | `/provider` | Get active LLM provider info |
| `POST` | `/extract` | Upload a file and extract metadata |
| `POST` | `/batch-extract` | Run extraction on train/test folder |
| `POST` | `/evaluate` | Evaluate extraction with recall metrics |
| `POST` | `/predict-test-csv` | Download test predictions as CSV |

### `POST /extract` — Single File Extraction

**Request**: `multipart/form-data` with a `file` field

```bash
curl -X POST "http://localhost:8000/extract" \
  -F "file=@path/to/document.docx"
```

**Response**:
```json
{
  "filename": "document.docx",
  "status": "success",
  "error_message": null,
  "extracted_text_preview": "RENTAL AGREEMENT This agreement...",
  "metadata": {
    "agreement_value": "12000",
    "agreement_start_date": "01.04.2008",
    "agreement_end_date": "31.03.2009",
    "renewal_notice_days": "60",
    "party_one": "Hanumaiah",
    "party_two": "Vishal Bhardwaj"
  },
  "confidence": "high",
  "provider": "OpenAI"
}
```

### `POST /batch-extract` — Batch Extraction

```bash
curl -X POST "http://localhost:8000/batch-extract" \
  -H "Content-Type: application/json" \
  -d '{"folder": "test"}'
```

### `POST /evaluate` — Evaluation with Recall

```bash
curl -X POST "http://localhost:8000/evaluate" \
  -H "Content-Type: application/json" \
  -d '{"folder": "train"}'
```

**Response** includes per-field recall and per-document match details.

### `POST /predict-test-csv` — Download Predictions

```bash
curl -X POST "http://localhost:8000/predict-test-csv" -o test_predictions.csv
```

---

## Generating Predictions

### Via CLI Script

```bash
cd backend
python generate_predictions.py
```

This will:
1. Evaluate on the **train set** and print per-field recall
2. Generate predictions for the **test set** and save to `predictions/test_predictions.csv`
3. Evaluate test set predictions against ground truth

### Via API

```bash
curl -X POST http://localhost:8000/predict-test-csv -o predictions/test_predictions.csv
```

### Via Web UI

1. Go to **Batch Processing** tab
2. Select "Test Set" and click **Run Extraction**
3. Click **Download CSV**

---

## Test Set Predictions

Test predictions are generated for the following 4 files in `data/test/`:

| File | Type |
|------|------|
| `24158401-Rental-Agreement` | PNG (scanned image) |
| `95980236-Rental-Agreement` | PNG (scanned image) |
| `156155545-Rental-Agreement-Kns-Home` | DOCX |
| `228094620-Rental-Agreement` | DOCX |

Predictions are saved to `predictions/test_predictions.csv` with columns:
- File Name, Aggrement Value, Aggrement Start Date, Aggrement End Date, Renewal Notice (Days), Party One, Party Two

---

## Evaluation & Recall Metrics

### Metric Definition

Per-field **Recall** is calculated as:

```
Recall = True / (True + False)
```

Where:
- **True** = Number of exact value matches between ground truth and extracted value
- **False** = Number of mismatches or un-extracted values

### Matching Logic

Values are compared with:
- Case-insensitive comparison
- Whitespace normalization
- Numeric comparison (e.g., `12000` matches `12000.0`)
- Date separator normalization (`/` → `.`, `-` → `.`)
- Substring matching for party names with minor variations

### Expected Performance

With GPT-4o-mini, typical recall on the train set:

| Field | Expected Recall |
|-------|----------------|
| Agreement Value | ~90-100% |
| Agreement Start Date | ~90-100% |
| Agreement End Date | ~90-100% |
| Renewal Notice (Days) | ~80-90% |
| Party One | ~70-90% |
| Party Two | ~70-90% |

*Note: OCR-based documents (PNG) may have slightly lower recall due to OCR quality.*

---

## Design Decisions

```mermaid
mindmap
  root((MetaExtract))
    Extraction
      Two-stage Pipeline
      LLM over Rule-based
      OCR Preprocessing
    Providers
      OpenAI
      Groq
      Ollama
      Auto-detection
    Error Handling
      Never-throw pipeline
      Per-file error messages
      Provider status banner
    Stack
      FastAPI backend
      Next.js frontend
      Tailwind CSS
```

1. **LLM over rule-based**: Using LLMs for extraction ensures template-agnostic processing without any regex or static conditions, as required by the problem statement.

2. **Multi-provider support**: The system auto-detects available LLM providers (OpenAI → Groq → Ollama) using the OpenAI-compatible API. Groq offers a free tier for easy setup.

3. **Two-stage pipeline**: Separating text extraction from metadata extraction allows each stage to be optimized independently and makes the system modular.

4. **OCR preprocessing**: Images undergo grayscale conversion, contrast enhancement, sharpening, and binarization before OCR to maximize text extraction quality from scanned documents.

5. **Structured JSON output**: The LLM is instructed to return JSON with `response_format={"type": "json_object"}` (OpenAI/Groq), ensuring reliable parsing.

6. **Never-throw pipeline**: The `process_document()` function never raises exceptions — errors are captured in the response `error_message` field, preventing silent blank results.

7. **Zero temperature**: Using `temperature=0.0` ensures deterministic, reproducible results across runs.

8. **Modern dark UI**: The frontend uses a glassmorphism design with subtle animations, provider status banners, and per-file error display for a professional, modern feel.

9. **FastAPI**: Chosen for its automatic OpenAPI documentation, Pydantic validation, async support, and excellent developer experience.

---

## Troubleshooting

- **"OPENAI_API_KEY not set"**: Set the environment variable before running the backend
- **OCR issues**: Ensure Tesseract is installed and the path in `config.py` matches your installation
- **Module not found**: Make sure you've activated the virtual environment and installed dependencies
- **CORS errors**: The backend allows `localhost:3000` by default; add your origin to `config.py` if using a different port
