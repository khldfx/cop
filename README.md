# Trade Copier Test Platform (Railway-ready)

This repo is a *single service* app that gives you a public HTTPS URL on Railway:
- **FastAPI** backend with a built-in **simulator**
- **React** frontend built with Vite
- The backend serves the built frontend as static files

## Local dev (optional)
```bash
pip install -r app/requirements.txt
cd ui && npm i && npm run build && cd ..
uvicorn app.app:app --reload --port 8000
# open http://localhost:8000
```

## Deploy to Railway
1. Create a new GitHub repo and upload these files.
2. Go to https://railway.app → New Project → Deploy from GitHub → choose your repo.
3. Railway auto-detects the Dockerfile and builds it.
4. When deployment turns green, click the URL it gives you. That's your public link.
