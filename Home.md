# Welcome to the DSS5105_Automating_ESG_Insights wiki!

## Documentation on project progress. 

Team: Jonah Goh Yu An (A0182741E), Neo Jun Wei (A0297703W), Patel Heenal (A0297706N), Wang Shiyi (A0297468E), Wang Wanting (A0196802Y), Wang Xin (A0297274N), Wong Siew Koon (A0298736H), Zhou Yiwen (A0297337N)

---

# ESG Dashboard Architecture Overview

The ESG Dashboard is a multi-page web application that integrates ESG data visualization, AI-driven forecasting, and financial impact analysis. It uses a modular front-end with dynamic JavaScript components and two backends—Python Flask for AI and Node.js for storage.

---

## 🌐 HTML Page Architecture

| Page              | Filename              | Purpose                                                                 |
|------------------|-----------------------|-------------------------------------------------------------------------|
| Landing Page      | `index.html`          | Introduction to ESG concepts, methodology, and rating scale            |
| ESG Scores        | `esg-scores.html`     | Interactive table and chart for ESG score filtering                    |
| Trends            | `trends.html`         | Time-series visualization of ESG trends                                |
| AI Forecast       | `ai-forecast.html`    | Embedded AI assistant for ESG predictions                              |
| Finance Impact    | `finance-impact.html` | ESG-financial metric correlation analysis                              |
| Reports           | `reports.html`        | ESG report upload, analysis, and insights generation                   |

All pages share a consistent UI design (`styles.css`) and dynamic rendering via JavaScript modules.

---

## ⚙️ Technology Stack

| Category            | Technologies / Tools                          | Purpose / Notes                                      |
|---------------------|------------------------------------------------|-------------------------------------------------------|
| Frontend            | HTML5, CSS3, JS, Font Awesome, Chart.js       | Dashboard UI and charts                               |
| JS UI Libraries     | Tom Select, PapaParse                         | Dropdowns, CSV parsing                                |
| Backend (Python)    | Flask, joblib, OpenAI API                     | ML scoring, GPT summaries                             |
| Backend (Node.js)   | Express.js, SQLite3, fs module                | Data storage and REST APIs                            |
| Database            | SQLite                                        | Lightweight local DB                                  |
| AI Integration      | Open WebUI, GPT, Ollama                       | Embedded AI assistant                                 |
| Containerization    | Docker                                        | AI assistant hosting                                  |
| Dev Tools           | VS Code, Postman, dotenv, npm, pip           | Local testing & API development                       |

---

## 🔄 Data Flow & Integration

1. Frontend JS fetches ESG data (JSON/CSV) and renders tables/charts.
2. Flask backend handles predictions and GPT summaries via API calls.
3. ESG reports and scores are stored via Node.js + SQLite3.
4. AI Forecast page embeds Open WebUI via iframe from Docker instance.

---

## 📦 JavaScript Modules

| File                     | Purpose                                                             |
|--------------------------|---------------------------------------------------------------------|
| `main.js`                | Shared UI logic (e.g., sidebar)                                     |
| `load-esg-table.js`      | Loads ESG scores into tables                                        |
| `esg-prediction-chart.js`| Renders ESG prediction bar charts                                   |
| `esg-filter.js`          | Company filter + dropdown logic                                     |
| `esgChart.js`            | Trends chart renderer (Chart.js)                                    |
| `finance-impact-chart.js`| ESG-financial scatter plot + regression                             |
| `esg-analyzer.js`        | Parses uploaded ESG PDFs                                            |
| `esg-uploader.js`        | Handles uploads, triggers insights                                  |
| `esg-reports.js`         | Generates score distribution charts                                 |

---

## 🧠 AI & Flask Backend

**Key Endpoints:**
- `GET /ping` — Health check
- `POST /predict` — Predicts ESG score from features
- `POST /generate_summary` — Extracts ESG summaries
- `POST /esg_score` — Structured scoring from report content

Uses:
- `model_overall.pkl` (via `joblib`)
- OpenAI API key (via `.env`)

---

## 🗃️ Node.js API + SQLite

**Express Server Routes:**
- `GET /api/esg` — Retrieve ESG data
- `POST /api/esg` — Add new record
- `PATCH /api/esg/:id` — Update a record
- `DELETE /api/esg` — Delete all data

**Logs** written to `/logs` with timestamps.

---

## 🤖 AI Forecast (Docker Integration)

- AI interface embedded via `<iframe src="http://localhost:3000">`
- Powered by Open WebUI (running in Docker container)

**Benefits:**
- Isolated AI module
- Easy to scale and replicate
- Keeps AI separate from core backend/frontend

---
### End to end work flow

<img width="928" alt="03d7f6293cdd503fb3d352a91800a275" src="https://github.com/user-attachments/assets/dfc52f1f-0dd6-466b-94f7-fa9dfb5363af" />

---
### Webpage Architecture

![ChatGPT Image Apr 14, 2025, 07_53_49 PM](https://github.com/user-attachments/assets/689231f1-3140-41c7-b179-654876a9f07b)

