# Insurance Claim Approval System

An AI-powered Insurance Claim Approval System built using **LangGraph** and **OpenAI**. The system automates insurance claim processing by analyzing claim details, assessing risk, retrieving supporting evidence, calculating a risk score, requesting human review when necessary, and producing the final claim decision.

---

## Features

- Claim Classification
- Evidence Retrieval
- Risk Assessment
- Automatic Claim Approval
- Human-in-the-Loop Review
- Final Claim Decision
- LangGraph Workflow Orchestration
- Checkpointing and State Management

---

## Workflow

```
                    Insurance Claim
                           │
                           ▼
                Claim Classification
                           │
                           ▼
                 Evidence Retrieval
                           │
                           ▼
                  Risk Score Calculation
                           │
                           ▼
                  Is Risk Score < 0.7?
                    ┌────────┴────────┐
                  Yes               No
                   │                 │
                   ▼                 ▼
           Auto Approval      Human Review
                   │                 │
                   └────────┬────────┘
                            ▼
                   Final Claim Decision
```

---

## Technologies Used

- Python
- LangGraph
- LangChain
- OpenAI
- Python Dotenv
- Jupyter Notebook

---

## Prerequisites

- Python 3.11 or later
- Git
- Jupyter Notebook
- OpenAI-compatible API Key
- OpenAI-compatible Base URL

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/Insurance-Claim-Approval-System.git

cd Insurance-Claim-Approval-System
```

---

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 3. Configure Environment Variables

Create a file named **`.env`** in the project root.

Example:

```env
OPENAI_API_KEY=your_api_key_here
OPENAI_BASE_URL=https://api.openai.com/v1
```

Example:

```env
OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
OPENAI_BASE_URL=https://api.openai.com/v1
```

If you're using another OpenAI-compatible provider, replace the Base URL accordingly.

---

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```
Insurance Claim.ipynb
```

---

### 5. Run the Notebook

Execute all notebook cells from top to bottom.

The workflow will:

- Analyze the insurance claim
- Retrieve supporting evidence
- Calculate the claim risk score
- Automatically approve low-risk claims
- Send high-risk claims for human review
- Generate the final approval or rejection decision

---

## Project Structure

```
Insurance-Claim-Approval-System/
│
├── Insurance Claim.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── .env (Create this file yourself)
```

---

## Environment Variables

| Variable | Description |
|----------|-------------|
| `OPENAI_API_KEY` | Your OpenAI-compatible API Key |
| `OPENAI_BASE_URL` | OpenAI-compatible API Base URL |

---

## requirements.txt

```text
langgraph
langchain
langchain-openai
langchain-core
openai
python-dotenv
jupyter
ipykernel
rich
```

---

## .gitignore

```gitignore
.env
.venv/
venv/
__pycache__/
.ipynb_checkpoints/
*.pyc
```

---

## Notes

- This project demonstrates conditional routing and decision-making using LangGraph.
- Low-risk claims are automatically approved.
- High-risk claims are routed to a human reviewer before the final decision.
- The repository does **not** include API keys.
- Create your own `.env` file before running the notebook.
- Never commit your `.env` file to GitHub.

---
