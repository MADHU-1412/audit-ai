# Audit AI Assistant

AI-powered audit document analysis tool built with FastAPI + Claude.

## Features
- Upload PDF, DOCX, TXT audit documents
- AI-generated executive summary, key findings, risks, recommendations
- Q&A chat about uploaded documents (RAG-style)
- Download structured Word (.docx) report
- Clean professional UI

## Project Structure
```
audit-ai/
├── backend/
│   ├── main.py           # FastAPI app
│   └── requirements.txt
├── frontend/
│   └── index.html        # Full UI
├── render.yaml           # Render deploy config
└── README.md
```

## Run Locally

### 1. Install dependencies
```bash
cd backend
pip install -r requirements.txt
```

### 2. Set your API key
```bash
# Windows
set ANTHROPIC_API_KEY=sk-ant-your-key-here

# Mac/Linux
export ANTHROPIC_API_KEY=sk-ant-your-key-here
```

### 3. Start the server
```bash
cd backend
uvicorn main:app --reload
```

### 4. Open in browser
```
http://localhost:8000
```

---

## Deploy Free on Render

1. Push this folder to a GitHub repo
2. Go to https://render.com → New → Web Service
3. Connect your GitHub repo
4. Render auto-detects `render.yaml`
5. Add environment variable: `ANTHROPIC_API_KEY` = your key
6. Click Deploy — get a free public URL in ~3 minutes

---

## How It Works (for interviews)

```
User uploads docs → FastAPI extracts text (PDF/DOCX/TXT)
                  → Text stored in memory (simulates SharePoint)
                  → Claude analyzes → returns structured JSON
                  → UI renders findings, risks, recommendations
                  → Chat Q&A uses document context (RAG pattern)
                  → Download generates real .docx via python-docx
```

This is the same architecture as:
- Copilot Studio agent + SharePoint connector
- Azure AI Search (RAG) + GPT/Claude model
- Power Automate flow → document → output
