# Document Q&A with Role-Based Access

The same question can give a different answer depending on who asks. Admin, Staff and Intern each see a different set of documents, and the AI only receives the documents that role may open.

A learning project from June 2026, built with AI assistance.

## What it does

- Admin reads all documents, Staff reads staff and intern documents, Intern reads intern documents only.
- Search is simple keyword matching, not a vector database.
- Login with hashed passwords, automatic logout when idle, an access log, and user management for Admin.

## Good to know

The documents are sample text. The demo accounts are defined in `database.py` with simple passwords, so change them before using this for anything real.

## Run it

The AI features need a free [Groq](https://console.groq.com) API key in `GROQ_API_KEY`.

```bash
git clone https://github.com/qurrrrsebastian-prog/enterprise-rag-rbac.git
cd enterprise-rag-rbac
pip install -r requirements.txt
export GROQ_API_KEY="your_key"   # PowerShell: $env:GROQ_API_KEY="your_key"
streamlit run app.py
```

## Built with

Python, Streamlit, Groq (Llama 3.3 70B), SQLite, Plotly

MIT License · [Avatar Putra Sigit](https://github.com/qurrrrsebastian-prog)
