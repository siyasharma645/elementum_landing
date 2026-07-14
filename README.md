# Elementum Landing

## Run locally
```
npm install
npm run dev
```

## Deploy to Vercel

**Option A — Vercel CLI (fastest)**
```
npm install -g vercel
vercel
```
Follow the prompts (link/create a project, accept defaults). It'll detect Vite automatically. Run `vercel --prod` to push to production.

**Option B — GitHub + Vercel dashboard**
1. Push this folder to a new GitHub repo.
2. Go to vercel.com → New Project → Import the repo.
3. Framework preset: Vite (auto-detected). Build command: `npm run build`. Output dir: `dist`.
4. Deploy.
