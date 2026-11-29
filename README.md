# JobHub

One-page PWA for the job search: job boards, remote sites and company career pages, plus tools to find active jobs and apply.

## Features
- **Boards**: 125+ job boards, remote sites and company career pages, grouped by category chips, searchable, with favourites. Your roles and locations are added to each site's search where supported.
- **Find Jobs**: pick roles, locations and a posting window (24h, 3 days, week, month) once. Switch between job-board searches (Naukri, LinkedIn, Indeed, Foundit, Google Jobs) and hiring posts and people (LinkedIn hiring and referral posts, recruiters, ATS boards via Google). Several roles become one combined (OR) search.
- **Company**: type any company to get its LinkedIn and Indeed jobs per city, career pages, ATS boards, hiring posts, recruiters, reviews, salary data and news, plus a watchlist. One tap to track it or write outreach.
- **Live Remote**: remote software listings from Remotive, Jobicy, Remote OK and Arbeitnow. A scheduled GitHub Action (`.github/workflows/update-jobs.yml`, three times a day) runs `scripts/fetch_jobs.py` and saves `data/jobs.json`, which the app reads. If the file is empty the app falls back to calling Remotive directly (cached, max 4 fetches a day).
- **Tracker**: Saved / Applied / Interview / Offer / Rejected board with follow-up dates, notes and a due-count badge. "Message" on a card opens Outreach with the right template for that stage. Export and import a JSON backup.
- **Outreach**: 7 messages (LinkedIn note with 300-char counter, recruiter message, hiring-post reply, HR email, referral, follow-up, thank-you). Your profile (name, designation, company, years, skills, resume link) is prefilled and collapses to one line. The text is editable before you copy it, and "Open in mail" fills the To, subject and body.
- **AI Tools**: links to the Claude-powered resume, outreach and interview tools.
- Bottom navigation on phones. Two looks (Modern and Classic), each with dark mode. Installable, opens on the section you last used, works offline for the page itself.

All personal data (tracker, profile, watchlist) stays in your browser's localStorage. Nothing is sent to a server.

## Run locally
Serve the folder over HTTP (service workers need it):

    python3 -m http.server 8000

## Deploy
GitHub Pages: Settings → Pages → Deploy from branch → `main` / root.
