# Yugal's Premier Smile — Upgraded Clinic Website & Ask SmileAI

Upgraded single-page website for **Yugal's Premier Smile Dental Clinic (Ranchi)** featuring responsive mobile navigation, refined typography & layout fixes, interactive service drawers, a multi-step booking modal with WhatsApp + `.ics` calendar export, and **Ask SmileAI** powered by the Google **Gemini Interactions API (`gemini-4-hydrogen`)**.

## Files
- `index.html` — Complete upgraded website (HTML, CSS, animations, booking modal, service drawers, and Ask SmileAI UI with built-in clinic fallback).
- `worker/worker.js` — Cloudflare Worker proxy for the Gemini API (`POST https://generativelanguage.googleapis.com/v1/interactions`) supporting both multi-turn chat (`previous_interaction_id`) and structured JSON symptom triage (`response_format`).
- `worker/wrangler.toml` — Cloudflare Worker configuration.

## 1. Preview or Push to GitHub Pages
Replace `index.html` in your GitHub repository (`harshkishore50-dot-com/yugals-premier-smile`) with the upgraded `index.html` here and commit/push to publish on GitHub Pages.

> Note: Keep your existing `Picture/` folder (`logo.png`, `clinic-hero.jpg`, `doctor.jpg`) in the repository—`index.html` references those paths.

## 2. Enable Live Gemini API ("Ask SmileAI") Safely
Because GitHub Pages hosts static files, never embed your Gemini API key inside `index.html`. Instead, deploy the free Cloudflare Worker in `worker/`:

1. Install Wrangler and log in:
   ```bash
   cd worker
   npm install -g wrangler
   wrangler login
   ```
2. Add your Gemini API key (from Google AI Studio) as an encrypted Cloudflare secret:
   ```bash
   wrangler secret put GEMINI_API_KEY
   ```
3. Deploy the Worker:
   ```bash
   wrangler deploy
   ```
4. Copy the printed `https://yugals-smile-ai.<your-subdomain>.workers.dev` URL and paste it into `SMILE_AI_CONFIG.endpoint` near the top of `<script>` in `index.html`:
   ```js
   const SMILE_AI_CONFIG = {
     endpoint: "https://yugals-smile-ai.<your-subdomain>.workers.dev",
     bookingWebhook: ""
   };
   ```

Until `endpoint` is configured, **Ask SmileAI** automatically runs in **Built-in Clinic Assistant** mode so every button, symptom check, and booking handoff still works out of the box.
