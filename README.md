# Arbeits Finder

Daily job board for Mohamed (DevOps / Cloud / Linux, no helpdesk) and Badr (Kfz-Mechatroniker).

- `index.html` – the app (static, no build step)
- `data/jobs.json` – one entry per day, jobs split into apply-by-email and online portal
- `data/remote.json` – remote jobs open from Morocco

The data is refreshed every morning by a scheduled Claude run.
