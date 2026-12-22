# Full Tutorial — Confidential Enterprise Chatbot

## 1. Project objective

Build a private company website where employees sign in and ask questions about internal documents. The chatbot retrieves only the information assigned to the signed-in user's role.

This demonstration has four roles:
- Admin: manages users and uploads documents; can retrieve all indexed documents.
- HR: retrieves documents assigned to HR.
- Finance: retrieves documents assigned to Finance.
- Employee: retrieves documents assigned to Employee.

## 2. Requirements

- Windows 10/11 64-bit
- Python 3.10 or newer (Python 3.12 recommended)
- Visual Studio Code (recommended)
- Ollama for local AI inference
- Internet access for first-time package and embedding model downloads
- Preferably 8 GB RAM or more

This is a local educational prototype, not a production-certified enterprise system. Use dummy documents until your organization approves a production security design.

## 3. Download and extract

1. Download the project ZIP.
2. Right-click it and select **Extract All**.
3. Open the extracted `confidential_enterprise_chatbot` folder.
4. Open VS Code.
5. Choose **File → Open Folder** and select that folder.
6. Choose **Terminal → New Terminal**.

## 4. Install Python

1. Open https://www.python.org/downloads/windows/
2. Download Python 3.12 (64-bit).
3. Run the installer.
4. Tick **Add Python to PATH**.
5. Choose **Install Now**.
6. Close and reopen VS Code.
7. In the terminal, check:
```powershell
python --version
pip --version
```

## 5. Create a virtual environment

In the VS Code PowerShell terminal, make sure the current folder is the project folder. Then run:
```powershell
python -m venv .venv
```

Activate it:
```powershell
.venv\Scripts\Activate.ps1
```

If PowerShell blocks script execution, run this for the current terminal session:
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```
Then activate again:
```powershell
.venv\Scripts\Activate.ps1
```

You should see `(.venv)` at the beginning of the prompt.

## 6. Install dependencies

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Wait for installation to finish. ChromaDB and Sentence Transformers may take several minutes.

Verify:
```powershell
python -c "import streamlit, chromadb, bcrypt, sentence_transformers, pypdf, requests; print('ALL LIBRARIES INSTALLED')"
```

## 7. Install Ollama

1. Download and install Ollama from https://ollama.com/download.
2. Open a new terminal.
3. Download the model:
```powershell
ollama pull llama3.2
```
4. Check:
```powershell
ollama list
```
Ollama generally runs in the background. If it is not running, open a separate terminal and run:
```powershell
ollama serve
```
Keep Ollama running while using the chatbot.

## 8. Configure the first administrator

In the same PowerShell terminal that will run Streamlit, set the initial admin credentials. Choose your own unique password of at least 12 characters:
```powershell
$env:BOOTSTRAP_ADMIN_USERNAME="admin"
$env:BOOTSTRAP_ADMIN_PASSWORD="Choose-Your-Own-Long-Unique-Password"
```

The admin account is created when the app initializes the database, and only if that username does not already exist. Keep the terminal session open so the environment variables remain available.

Do not use the sample values for real accounts. Do not share or commit passwords.

## 9. Start the website

From the project folder, with `.venv` active:
```powershell
streamlit run app.py
```
Open the local URL printed by Streamlit, usually:
`http://localhost:8501`

To stop the website, return to the terminal and press `Ctrl+C`.

## 10. Use the website

1. Sign in as `admin` using the credentials configured above.
2. Open **User management**.
3. Create test accounts for HR, Finance and Employee. Passwords must be at least 12 characters.
4. Open **Knowledge base**.
5. Upload a text-based PDF or TXT file.
6. Select which roles may read it.
7. Click **Upload and index document**.
8. Sign out and test the other accounts.

The website includes Chat, Tutorial, System status, Knowledge base and User management pages. Admin-only pages are hidden from non-admin users and authorization is checked again on the server-side page routing.

## 11. Demonstrate role-based retrieval

Create two harmless TXT files:

`hr_only.txt`:
```text
The fictional company Northstar uses form HR-17 for leave requests.
```
Assign this document to HR only.

`employee_info.txt`:
```text
The fictional staff portal is called Northstar Desk.
```
Assign this document to Employee.

Test:
- HR asks: “Which form is used for leave requests?” — should retrieve HR content.
- Employee asks the same question — should not retrieve HR-only content.
- Employee asks: “What is the staff portal called?” — should retrieve employee content.
- Finance asks about HR-only content — should not retrieve it.
- Ask about a fact absent from allowed documents — assistant should say it cannot find enough information.

## 12. How secure RAG works

RAG means Retrieval-Augmented Generation.

1. Login verifies the password against a bcrypt password hash.
2. The signed-in session has a user role.
3. On upload, each document chunk is indexed with role metadata for the selected roles. An admin-scoped copy is also indexed.
4. At question time, ChromaDB searches with a metadata filter for the user's role.
5. The app checks the returned metadata role again before using the chunk.
6. Only accepted chunks are sent to the local Ollama model.
7. The assistant answers from the supplied context and the app displays source names and page numbers.

The AI model is not the security boundary. Server-side authentication, authorization and retrieval filtering are the security boundary.

## 13. Common problems

**Python is not recognized:** reinstall Python and tick Add Python to PATH; reopen the terminal.

**Virtual environment activation blocked:** run the process-scope ExecutionPolicy command in Step 5, then activate again.

**Streamlit not found:** activate `.venv`, then run:
```powershell
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

**Ollama is unreachable:** check `ollama list`; start `ollama serve` in a separate terminal if needed.

**Model missing:** run `ollama pull llama3.2`.

**PDF has no readable text:** it may be a scanned PDF. Use a text-based PDF or OCR it using an approved process.

**Port 8501 is busy:**
```powershell
streamlit run app.py --server.port 8502
```

**Embedding model cannot download:** the first indexing operation may need to download the Sentence Transformers model. Check internet access and retry.

## 14. Project structure

```text
confidential_enterprise_chatbot/
├── app.py
├── auth.py
├── rag.py
├── requirements.txt
├── README.md
├── FULL_TUTORIAL.md
├── .env.example
├── .gitignore
├── .streamlit/
│   └── config.toml
└── data/
    ├── uploads/
    └── chroma/
```

- `app.py`: website UI, navigation, chat, tutorial and admin pages.
- `auth.py`: SQLite users, bcrypt password hashing and account management.
- `rag.py`: PDF/TXT extraction, chunking, embeddings, vector search, role filters and Ollama requests.
- `data/users.db`: local user accounts; created automatically.
- `data/chroma/`: vector database; created automatically.
- `data/uploads/`: uploaded source files.

## 15. Production security checklist

Before connecting real enterprise data:
- Integrate company SSO using OIDC/SAML and MFA.
- Enforce server-side authorization for every action and data request.
- Add session expiry, rate limiting, account lockout and audit logging.
- Deploy behind HTTPS and a trusted reverse proxy.
- Encrypt storage and backups; restrict operating-system file permissions.
- Scan uploads for malware and validate file contents, not only file extensions.
- Implement document versioning, deletion and permission-change propagation.
- Test prompt injection, malicious files, cross-role retrieval and data leakage.
- Review model network access and retention with the security team.
- Connect SAP only through approved APIs and the company's authorization model.

Do not expose Streamlit's development server directly to the public internet.
