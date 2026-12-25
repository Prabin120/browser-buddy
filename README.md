# Browser Buddy

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![Manifest V3](https://img.shields.io/badge/Chrome-Manifest%20V3-4285F4?style=flat-square&logo=googlechrome&logoColor=white)](browser-buddy/src/manifest.json)
[![FastAPI](https://img.shields.io/badge/Backend-FastAPI%20%2B%20LangChain-009688?style=flat-square&logo=fastapi)](browser-buddy-backend/main.py)
[![Topmate](https://img.shields.io/badge/Book%201%3A1-Topmate-FF5E5B?style=flat-square)](https://topmate.io/prabin_sharma10)

A **Chrome Manifest V3 extension + FastAPI RAG backend** that lets you chat with the webpage you are currently viewing using LangChain and ChromaDB.

## Architecture

```text
browser-buddy/                  # Chrome MV3 extension
├── src/manifest.json           # Permissions: activeTab, scripting, storage
├── src/content.js              # Extracts active page content
├── src/background.js           # Extension service worker
└── src/options.html / .js      # API key configuration

browser-buddy-backend/          # FastAPI + LangChain + ChromaDB API
├── main.py                     # FastAPI app entrypoint
├── routers/chat.py             # POST /chat, POST /test-api-key
├── controllers/chat_controller.py
├── db/chroma_db.py             # Vector store helpers
└── utils/langchain_setup.py    # LLM chain configuration
```

## Quickstart

### 1. Run the FastAPI backend

```bash
cd browser-buddy-backend
uv sync
uvicorn main:app --reload
```

Available endpoints (`routers/chat.py`):
- `POST /chat` — Ask a question against the extracted page content (`api_key`, `content`, `question`, `history`, `url`)
- `POST /test-api-key` — Validate your API key before chatting

### 2. Load the Chrome extension

1. Open `chrome://extensions` and enable **Developer mode**.
2. Click **Load unpacked** and select `browser-buddy/src/`.
3. Open **Options** to configure your API key.
4. Visit any webpage and open **Browser Buddy** to ask questions about it.

## Need help building production AI agents or passing Claude Certified Architect?

- **Claude Certified Architect Exam Prep (1:1 & Notes):** [Book on Topmate](https://topmate.io/prabin_sharma10/2481091)
- **Architecture Reviews & Custom AI Agents:** [Book a 1:1 call](https://topmate.io/prabin_sharma10)
- **Portfolio & Case Studies:** [prabin-sharma-portfolio.vercel.app](https://prabin-sharma-portfolio.vercel.app/)

## License

[MIT](LICENSE) © 2026 Prabin Sharma
