# StudySprint – Smart Study Planner

A browser-based personal study tracker. Log study sessions, set a weekly hours goal, see which subjects are neglected or weak, and get smart revision alerts. Includes a "Calm corner" with guided breathing and 100 motivational quotes.

**Live demo:** https://danish-jaiswal.github.io/DANISH-JAISWAL-IAIB-2026/

## Features

### Required features
| # | Feature | What it does |
|---|---------|--------------|
| F1 | Add an entry | Form for date, subject, optional topic, minutes and confidence (1–5). Rejects blank fields, future or impossible dates, and negative, zero, decimal or over-1440 minute values. |
| F2 | Saved history | All sessions listed newest first and saved in the browser (`localStorage`), so they survive refresh and reopening. |
| F3 | Edit and delete | Correct or remove any session. Dashboard, charts, progress and alerts update immediately. |
| F4 | Filter and search | Filter by subject and date range, or search subject and topic text. |
| F5 | Goal and dashboard | Weekly study-hours goal, hours studied in the last 7 days, weakest subject, per-subject chart, daily chart and a progress bar. |
| F6 | Smart alerts | Inactive-subject alert (e.g. "You haven’t studied Science for 3 days. Time to revise it!"), weekly-target shortfall alert, and a low-confidence alert. They change as data changes. |

### Extras
- Study streak
- Calm corner: breathing exercise (Easy 5-5, Box 4-4-4-4, Relax 4-7-8) with an animated circle and countdown
- 100 original motivational quotes shown in random order, with no repeats until all have been shown
- Light and dark themes
- Works on laptops and small phone screens

## How "this week" works
"This week" means the last 7 days, including today and the 6 days before it.

## Weakest subject
The subject with the lowest average confidence across all its recorded sessions.

## Run it
No build step, login or server is needed.

1. Download or clone this repository.
2. Open `index.html` in a browser.

## Deploy with GitHub Pages
1. Push this repository to GitHub (public).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. Your live link will be `https://<your-username>.github.io/<repo-name>/`.

## Data and privacy
- All data stays in your browser's `localStorage`. Nothing is sent anywhere.
- No accounts, no backend, no API keys or secrets.
- Sample data (the "Load sample data" button) is fictional.
- The motivational quotes are original short messages, not quotes from real people.

## Tools used
- **AI tool:** Claude (Anthropic), used to write the code
- **Libraries:** none (plain HTML, CSS and JavaScript)
- **Font:** Bricolage Grotesque via Google Fonts, with a system-font fallback
- **Hosting:** GitHub Pages (add your own link above)

## Files
- `index.html` – the whole app (HTML, CSS and JavaScript in one file)
- `README.md` – this file
