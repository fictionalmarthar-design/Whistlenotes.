# WhistleNote — Emerald Crystal v1.0 beta

This repository contains the approved standalone HTML/CSS/JavaScript interface and a real AI integration for Cloudflare Workers. It has not been deployed yet. No API key is required: the Cloudflare Workers AI binding uses the hosting account's quota. The AI model is Meta Llama 3.1 8B Instruct FP8, hosted by Cloudflare. It is not a proprietary WhistleNote-trained model.

## Deploy from a tablet

1. Extract the ZIP in your tablet's Files app. In Chrome, open https://github.com/new and create a repository named `whistlenote`. Choose Private if desired. GitHub may be easier in Desktop site mode. Upload the extracted contents, not the ZIP. The three required files are `public/index.html`, `worker.mjs`, and `wrangler.jsonc`, with these exact paths. You can create `public/index.html` through GitHub's Add file > Create new file, typing the full path and pasting the HTML, if folder upload is unavailable. The other two files go at the repository root. Commit the files. This README and the tests are optional to upload.
2. Open https://dash.cloudflare.com/ and select Workers & Pages > Create application > connect/import a Git repository (wording can vary). Authorize GitHub, select `whistlenote`, and use Worker name `whistlenote` to match the config. Choose the main branch, repository root, no build command, and deploy command `npx wrangler deploy`. Deploy on the free plan if available. If the project name is already taken in your account, use the same new name in the config and dashboard.
3. Open the deployed Worker > Settings > Variables and Secrets (runtime, not build settings). Add a Secret named `BETA_ACCESS_CODE` with a unique, randomly generated password of at least 20 characters. Use a password manager to generate and remember it. Save/deploy. Never put the secret into GitHub or the HTML. The API stays disabled until this secret is present. Use a separate access code, not your account password.
4. Open the Worker website URL provided by Cloudflare. Select an example, click Get clarity, and enter the beta code. The first live reply should be from the configured AI. `/api/health` should return `{"ready":true}` (this checks configuration, not actual model availability). If AI fails, check deployment and quota in Cloudflare. A 401 means the access code is wrong; retry to enter it again. Keep this a private test, share the code only with trusted testers, and rotate it if exposed.

GitHub Pages alone cannot run the backend. Use the Cloudflare URL to access the connected website. No command line is needed for the dashboard workflow. If opening the downloaded HTML directly (file://), examples show explicitly labeled sample responses. On a hosted site the backend is required for analysis.

## Features and limits

- Approved white/emerald UI, responsive sidebar, hover/touch glass, animated porcelain ribbon and reduced motion.
- Simplify, Summarize, Explain, Action plan; actual AI requests through a same-origin backend.
- Plain text, Markdown and CSV uploads (2 MB maximum; 12,000 characters maximum for analysis). This is text extraction, not spreadsheet or PDF parsing.
- History for the last five results in the current page only; no database, registration, payments, persistent cloud accounts, PDF/OCR, voice/live translation, or web browsing.
- Backend keeps the AI binding and access secret server-side; checks origin, method, authentication, input size and allowed modes. No request text is intentionally stored or logged by this application, but processing occurs on Cloudflare and provider policies apply. Avoid private/sensitive documents. No claim of guaranteed accuracy or moderation; this is not ready for unrestricted public access. The shared beta code is not a full user authentication system. Use robust authentication, per-user rate limiting, moderation, privacy/legal review and evaluation before public launch.
- Keep the free plan for initial testing; AI usage is subject to Cloudflare's current free allocation and model availability. Review account terms, and involve a parent/guardian for any account or billing requirements where applicable.

## Local developer test (optional)

`node --test worker.test.mjs` tests the API using a mocked AI service. No account is needed. This does not test real AI inference or a real deployment.

Official docs: https://developers.cloudflare.com/workers/ci-cd/builds/git-integration/ ; https://developers.cloudflare.com/workers-ai/platform/pricing/ ; https://developers.cloudflare.com/workers/configuration/secrets/ .
