# Arbeits Finder

Daily job board for Mohamed (DevOps / Cloud / Linux, no helpdesk) and Badr (Kfz-Mechatroniker).

- `index.html` – the app (static, no build step)
- `data/jobs.json` – one entry per day, jobs split into apply-by-email and online portal
- `data/remote.json` – remote jobs open from Morocco

In the private copy of the app, every job also has download buttons: a tailored cover letter (DE/EN/FR) and one merged PDF with letter, CV and certificates (built in the browser with pdf-lib). CVs, letters and certificates are personal, so they are never stored in this public repository; here the buttons simply don't appear.

The data is refreshed every morning at 6:37 (Casablanca time) by a scheduled Claude run.
