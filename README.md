# JESUSTYSON AI – Universal Question Explainer

A responsive study assistant that answers open-ended academic questions with a secure Gemini API backend. The existing JESUSTYSON dark interface, Tamil/Tanglish/English explanations, browser speech, copy buttons and question history are retained.

## Features

- Any question and subject; the subject selector is a hint, not a filter.
- Tamil and Tanglish explanations, an English exam answer, a real-life example, keywords, revision points and simple meanings for difficult terms.
- 2, 5, 10 and 12 mark answer lengths.
- Browser speech with adjustable speed and a stop control.
- Retry on errors and duplicate-request prevention.
- Last 10 question/answer pairs stored in the current browser only.
- Gemini API key held as a Cloudflare Worker secret, never in browser code.
- Backend validation, origin checks, timeouts, friendly error handling and Cloudflare rate limiting.

## Run and deploy on Cloudflare Workers

The repository includes the frontend as a static asset and the API in the same Worker. This gives the app one origin and keeps the API key server-side.

1. Create a Gemini API key in Google AI Studio.
2. Install a current Node.js LTS release and authenticate Wrangler with your Cloudflare account:
   npx wrangler login
3. From the repository root, install Wrangler on demand and save the key as a Cloudflare secret:
   npx wrangler secret put GEMINI_API_KEY
   Paste the key only into the Wrangler prompt. Do not put it in index.html, wrangler.toml, or GitHub.
4. Preview locally:
   npx wrangler dev
5. Deploy:
   npx wrangler deploy

The deployed Worker serves the page and /api/explain. The public Cloudflare URL is shown by Wrangler after deployment. The repository's GitHub Pages URL will not run the Worker backend by itself; use the deployed Cloudflare Worker URL or configure a separate API deployment and set window.JESUSTYSON_API_URL in index.html to that API's origin. For a separate frontend origin, set the Cloudflare Worker environment variable ALLOWED_ORIGIN to the exact frontend origin.

The Worker expects the secret GEMINI_API_KEY. The model defaults to gemini-3.5-flash and can be changed using the non-secret GEMINI_MODEL variable. Do not commit .dev.vars or any API key.

## Local development

Create a local-only .dev.vars file beside wrangler.toml with:

GEMINI_API_KEY=your_key_here

The file is ignored by Git. Use the key prompt above for production deployment.

The Cloudflare rate limit is 12 questions per minute per IP, enforced by the Workers Rate Limiting API. Cloudflare documents that this limit is approximate and scoped to a data-center location. Provider-side quotas and billing also apply.

## Accuracy notes

Gemini generates the explanations dynamically; the app does not contain hardcoded question-answer mappings. AI answers can still be wrong. The prompt asks it to show calculation steps, avoid inventing standards or rules, signal uncertainty, and request context where legal or tax rules depend on jurisdiction. Students should verify high-stakes or syllabus-specific answers against their course materials.
