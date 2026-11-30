# JobHub

One-page PWA for the job search: job boards, remote sites and company career pages, plus tools to find active jobs and apply.

## Features
- **Boards**: job boards and remote job sites, plus **Top Companies**: about 270 well-paying, established employers with engineering teams in India, in 11 sectors, 24 per page. Each card opens the careers page (or a Google search for it) and has a Jobs button for Company Search. Boards are grouped by category chips, searchable, with favourites. Your roles and locations are added to each site's search where supported.
- **Recruiters**: 43 staffing and recruitment agencies (IT staffing in India, mid/senior specialists, remote placement). Employers pay them, so they are free for you. Each card links to the agency's latest jobs and IT recruiters on LinkedIn, a Google search that finds recruiter emails inside their recent job posts, their website, and a ready "Email to a recruitment agency" in Outreach. No email addresses are stored; the list is in `agencies.js`.
- **Find Jobs**: pick roles, locations and a posting window (24h, 3 days, week, month) once. Switch between job-board searches (Naukri, LinkedIn, Indeed, Foundit, Google Jobs) and hiring posts and people (LinkedIn hiring and referral posts, recruiters, ATS boards via Google). Several roles become one combined (OR) search.
- **Company**: type any company to get its LinkedIn and Indeed jobs per city, career pages, ATS boards, hiring posts, recruiters, reviews, salary data and news, plus a watchlist. One tap to write outreach.
- **Live Jobs**: free listings with no sign-up. Remote feeds from Remotive, Jobicy, Remote OK and Arbeitnow, plus jobs read straight from about 100 companies' own careers systems (Greenhouse, Lever and Ashby public job-board APIs, no key needed), kept when they are remote or based in India. A scheduled GitHub Action (`.github/workflows/update-jobs.yml`, three times a day) runs `scripts/fetch_jobs.py` and saves `data/jobs.json`. To follow another company, add its careers-URL slug to `scripts/ats_companies.txt`; slugs that don't match any system are listed under `boards.missing` in `data/jobs.json`. Filters: India-eligible, Remote only, source, roles, search.
- **Outreach**: 7 messages (LinkedIn note with 300-char counter, recruiter message, hiring-post reply, HR email, referral, follow-up, thank-you). Your profile (name, designation, company, years, skills, resume link) is prefilled and collapses to one line. The text is editable before you copy it, and "Open in mail" fills the To, subject and body.
- **AI Tools**: links to the Claude-powered resume, outreach and interview tools.
- Bottom navigation on phones. Two looks (Modern and Classic), each with dark mode. Installable, opens on the section you last used, works offline for the page itself.

All personal data (profile, watchlist) stays in your browser's localStorage. Nothing is sent to a server.

## Run locally
Serve the folder over HTTP (service workers need it):

    python3 -m http.server 8000

## Deploy
GitHub Pages: Settings → Pages → Deploy from branch → `main` / root.
