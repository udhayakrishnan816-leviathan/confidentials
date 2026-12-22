# Confidential Enterprise Chatbot

A local educational website built with Streamlit, SQLite, bcrypt, ChromaDB, Sentence Transformers and Ollama.

## Quick start (Windows PowerShell)

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
ollama pull llama3.2
$env:BOOTSTRAP_ADMIN_USERNAME="admin"
$env:BOOTSTRAP_ADMIN_PASSWORD="Choose-Your-Own-Long-Unique-Password"
streamlit run app.py
```

Open the local URL printed by Streamlit, usually http://localhost:8501.

For full setup, account creation, document upload, role-based tests and troubleshooting, read **FULL_TUTORIAL.md**. The website also includes a Tutorial page.

## Features
- Login with bcrypt-hashed passwords
- Roles: admin, HR, Finance, Employee
- Admin-only user and document management
- PDF/TXT upload, chunking and local vector indexing
- Role-filtered retrieval with a second metadata check
- Local Ollama inference
- Sources displayed with filename and page
- Built-in setup tutorial and system status page

## Security notice
This is a prototype for learning and demonstration, not a production-certified enterprise system. Use synthetic documents. Before production, add enterprise SSO/MFA, audit logging, HTTPS, hardened sessions, encryption, upload scanning, security testing and formal review. Never expose the Streamlit development server directly to the public internet.
