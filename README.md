# CyberGuard AI

A responsive cybersecurity-awareness web app for a university project. Includes a URL text-pattern review, phishing-message review, AI learning assistant, local-only password-strength feedback, and a short cyber-safety quiz.

## Important limitations
- This is an educational prototype, not a security scanner or professional threat-intelligence service.
- The URL tool analyzes the URL text only. It does not open, crawl, or verify the destination.
- The heuristic score is not a probability that a URL is malicious. A low score does not mean safe.
- The password checker runs in the browser and does not send the entered sample to the server. Only test with made-up passwords.
- Do not paste private messages containing personal information, access tokens, passwords, or one-time codes.
- AI can make mistakes. Verify important security decisions independently.

## Run locally
1. Install Python 3.10+.
2. Open a terminal in this folder.
3. Create and activate a virtual environment:
   - Windows: `py -m venv .venv` then `.venv\\Scripts\\activate`
   - macOS/Linux: `python3 -m venv .venv` then `source .venv/bin/activate`
4. Install dependencies: `pip install -r requirements.txt`
5. Optional: copy `.env.example` to `.env`, then set `GEMINI_API_KEY` in your environment. Do not commit `.env` to GitHub. Flask does not automatically load `.env`; export the variables in your terminal or use a local dotenv tool.
6. Start: `python app.py`
7. Visit `http://127.0.0.1:5000`

Without an API key, the app runs in Demo mode with limited heuristic/fallback responses.

## Enable Gemini AI
Create an API key from Google AI Studio. Set the environment variable `GEMINI_API_KEY` in your local shell or hosting provider's secret/environment settings. Keep the key on the server. Never put it in `static/app.js`, HTML, or a public GitHub repository. `GEMINI_MODEL` defaults to `gemini-2.5-flash` and can be changed if your account/provider lists a different supported model.

## Publish on Render
1. Create a GitHub repository and upload the contents of this folder.
2. Sign in to Render and choose **New → Web Service**.
3. Connect the repository. Render can detect `render.yaml`; otherwise choose Python and set:
   - Build command: `pip install -r requirements.txt`
   - Start command: `gunicorn app:app`
4. In Render Environment, add `GEMINI_API_KEY` as a secret. Optionally set `GEMINI_MODEL`.
5. Deploy. Render provides a public `onrender.com` URL when deployment succeeds.
6. Open the URL and test all tools. The AI status should show **AI connected** after the secret is configured.

Hosting free-tier availability, sleep behavior, and limits may change. Do not add a paid plan unless you have permission and understand the costs.

## Project structure
- `app.py` — Flask backend and AI API calls
- `static/index.html` — application pages
- `static/style.css` — responsive dark UI
- `static/app.js` — navigation and browser interactions
- `requirements.txt` — Python dependencies
- `render.yaml` / `Procfile` — deployment configuration
- `.env.example` — environment variable template
