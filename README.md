# CV Analyzer

A production-ready CV analysis system that matches CVs to job descriptions using NLP embeddings.

## Features

- PDF text extraction
- Text cleaning and normalization
- Semantic similarity scoring using embeddings
- Role tagging based on keywords
- Missing keyword suggestions
- FastAPI backend API
- Streamlit web UI
- Embedding caching for performance

## Installation

1. Clone or download the project
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

### 1. Prepare Data

- Place CV PDFs in `data/cvs/`
- Place JD text in `data/jd/` or use the UI/API

### 2. Run API Server

```bash
python -m uvicorn app.api:app --reload
```

### 3. Run UI

```bash
streamlit run app/ui.py
```

### 4. Command Line

```bash
python main.py --jd data/jd/sample_jd.txt
```

## API Endpoints

- `POST /analyze` - Analyze CVs against JD
  - Input: `{"jd_text": "job description text"}`
  - Output: Ranked CV results

## Project Structure

```
cv-analyzer/
├── app/
│   ├── api.py          # FastAPI backend
│   └── ui.py           # Streamlit frontend
├── core/
│   ├── parser.py       # PDF text extraction
│   ├── cleaner.py      # Text cleaning
│   ├── embedder.py     # Embedding generation with caching
│   ├── scorer.py       # Similarity scoring
│   ├── tagger.py       # Role tagging
│   ├── suggester.py    # Keyword suggestions
│   └── pipeline.py     # Main orchestration
├── configs/
│   └── roles.yaml      # Role definitions
├── data/
│   ├── cvs/            # CV PDFs
│   ├── jd/             # Job descriptions
│   └── cache/          # Embedding cache
├── output/             # Results
├── main.py             # CLI entry point
└── requirements.txt    # Dependencies
```

## Requirements

- Python 3.8+
- Dependencies listed in requirements.txt