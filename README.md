# Bangladesh news digest: setup

1. Gemini key: create one at aistudio.google.com. Leave billing off.
2. Google Cloud console: create a project, enable the Google Sheets API, create a service account, and download a JSON key.
3. Create a blank Google Sheet. Share it (Editor) with the service account's email. The sheet ID is the long part of its URL.
4. Create a public GitHub repo and upload these files, keeping the .github folder.
5. Settings > Secrets and variables > Actions: add GEMINI_API_KEY, GOOGLE_CREDENTIALS (whole JSON file), SHEET_ID.
6. Settings > Pages > Source: GitHub Actions.
7. Actions > Daily digest > Run workflow. Read the log.

# Notes
- Log shows FEED FAILED or 0 entries: fix or remove that URL in feeds.json.
- Never commit the JSON key.
- The site and repo are public. The Sheet stays private.
- The workflow also runs on every push to main.
- For an exact 6:00 start, use an outside scheduler (for example cron-job.org). Set it to 06:00 Asia/Dhaka and have it send a POST to
  `https://api.github.com/repos/Tanveer2719/BD-News-Digest/actions/workflows/digest.yml/dispatches`
  with headers `Authorization: Bearer <token>` and `Accept: application/vnd.github+json`, and body `{"ref":"main"}`.
  The token is a fine-grained personal access token for this repo only, with Actions: read and write. Keep it out of the repo. It expires, so renew it.
- GitHub may delay scheduled runs, and disables them after 60 days without repo activity (re-enable in the Actions tab).
- Change model with GEMINI_MODEL in the workflow env.
