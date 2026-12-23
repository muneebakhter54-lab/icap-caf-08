# CAF 08 AI Grading Setup

1. Create a public GitHub repository `icap-caf08` and upload this package's files, preserving directories.
2. In `index.html`, replace `YOUR_GITHUB_USERNAME` with your GitHub username.
3. Create GitHub label `answer-submission` (Issues > Labels). Enable Issues and Actions.
4. At Google AI Studio, create a **free-tier** Gemini API key. Do not enable billing.
5. GitHub repository > Settings > Secrets and variables > Actions > New repository secret: `GEMINI_API_KEY`. Never paste the key into HTML.
6. GitHub repository > Settings > Pages > Deploy from branch > main > /(root) > Save.
7. Open the Pages URL. Write a test answer, click Submit for AI Grading, sign into GitHub, review the Issue body and submit.
8. Open Actions > CAF 08 AI Grading to inspect results, then the Issue for the comment.
9. To update questions, edit `data/questions.json` AND update the embedded BANK in `index.html` to keep the two question lists aligned. The JSON includes provisional rubrics derived from supplied answers; review and replace these with verified mark allocations.

Important: Public GitHub Issues expose student answers publicly. Do not include personal information. The local grading button still works offline; AI grading requires internet, a GitHub login and available Gemini free-tier quota. No payment method should be linked if zero charges are required. The tutor PIN in this public HTML is not secure authentication.
