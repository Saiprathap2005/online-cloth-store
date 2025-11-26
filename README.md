# Online Clothes Store (Monorepo)

This repository contains three separate apps:
- `backend` — Express/MongoDB API server
- `frontend` — Customer-facing React app (Vite)
- `admin` — Admin dashboard React app (Vite)

No code has been changed; this README only simplifies setup and usage.

## Project Structure
- `backend/` — Node.js API, scripts: `start`, `server`
- `frontend/` — React client, scripts: `dev`, `build`, `preview`
- `admin/` — React admin, scripts: `dev`, `build`, `preview`

## Quickstart
Run each app independently in separate terminals.

### Backend (API)
- `cd backend`
- `npm install`
- Create `.env` (see existing `backend/.env` for reference)
- Start in dev: `npm run server` (nodemon) or production: `npm start`

### Frontend (Customer App)
- `cd frontend`
- `npm install`
- Set API base URL in `frontend/.env` if applicable
- Run dev server: `npm run dev` (opens on `http://localhost:5173`)

### Admin (Dashboard)
- `cd admin`
- `npm install`
- Set API base URL in `admin/.env` if applicable
- Run dev server: `npm run dev` (opens on `http://localhost:5173`)

## Environment & Secrets
- `.env` files are ignored by Git (see root `.gitignore`).
- Do not commit any keys or credentials.
- Create separate `.env` files in each app as needed.

## Upload to GitHub
1. Create a new empty repository on GitHub (public or private).
2. In this project folder, run:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: admin, frontend, backend"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```

## Notes
- Keep apps running separately; they communicate via HTTP.
- For production, deploy `backend` to a server (e.g., Render/Vercel/EC2) and build `frontend`/`admin` with `npm run build` then host the `dist` outputs (e.g., Netlify, Vercel).
