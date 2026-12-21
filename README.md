# JeetXToppers — LEARN • PRACTICE • ACHIEVE
Developed by **Prince**

## Project Structure
- `index.html`: Self-contained responsive web application (HTML5, CSS3, Vanilla JS ES6+, PDF.js, Chart.js).
- `supabase-schema.sql`: Complete PostgreSQL schema + Row Level Security (RLS) policies for Supabase.
- `api/ai-assistant.js`: Serverless AI proxy function (keeps `AI_API_KEY` secret on the server).
- `manifest.json` & `sw.js`: Progressive Web App (PWA) manifest and offline caching service worker.

## Demo Mode vs Production Mode
1. **Demo Mode (Default):** Open `index.html` directly in any modern browser. Uses `localStorage` and `IndexedDB` with clearly labelled sample syllabus data (CBSE, BSE Odisha, ICSE, NEET, JEE Main).
2. **Production Mode:**
   - Create a Supabase project and run `supabase-schema.sql`.
   - Deploy `api/ai-assistant.js` (e.g., Vercel/Netlify) with `AI_API_KEY` set in environment variables.
   - Open **Settings → Backend** inside JeetXToppers, switch to **Production Mode**, and enter your public Supabase URL, Anon Key, and Serverless AI Endpoint.
