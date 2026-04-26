# War Chamber — Guild Training Tracker

A dark-fantasy guild rank & training progress tracker. Fully static — no backend required. Data persists in `localStorage`.

## Deploy to Vercel (3 steps)

### Option A — Vercel CLI (fastest)
```bash
npm i -g vercel
cd guild-tracker
vercel
```
Follow the prompts. Done.

### Option B — GitHub + Vercel dashboard
1. Push this folder to a GitHub repository.
2. Go to [vercel.com](https://vercel.com) → **New Project** → Import your repo.
3. Leave all settings as default and click **Deploy**.

No build step, no environment variables needed.

---

## Features
- Rank progression: Ashborn → Vassal → Direbound → Dreadfang → Warbringer
- Auto-promotion with point carry-over
- Per-member change history log
- Search & sort toolbar
- Admin mode (toggle in header) — only admins can add points or manage members
- Add / Edit / Remove members (admin only)
- All data saved to localStorage (survives page refresh)

## Rank Requirements
| Rank        | Points Required |
|-------------|----------------|
| Ashborn     | 12             |
| Vassal      | 20             |
| Direbound   | 30             |
| Dreadfang   | 35             |
| Warbringer  | 75 (max)       |
