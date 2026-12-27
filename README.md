# Touchline (static site)
No build step. The whole app is `index.html`. Host this folder as a static site.
- Data and videos are stored in each user's own browser (IndexedDB). Nothing is uploaded to a server.
- No environment variables, API keys or secrets are used.
- `.gitignore` blocks video files and .env files so footage is never committed by accident.
