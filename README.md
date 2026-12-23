# Use-It-Up — Pantry Expiry Radar

See what expires first, cook it first, waste less.

Built for the AWS **Amplify Your Ideas** hackathon (category: **Daily Life Enhancement**).

## What it does
- Track fridge/pantry items with expiry countdown and approximate value
- Urgency-ranked radar (today / tomorrow / soon / fine)
- One-click "Tonight's use-it-up plan" that ranks the 3 most urgent items with a cooking idea each
- "Value rescued" counter when you mark items as used
- Demo pantry seed data for instant evaluation
- Data persists in the browser via `localStorage` — no account needed

## Run locally
Open `index.html` in any browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy on AWS Amplify (free tier)
1. Push this folder to a public GitHub repository.
2. In the AWS Amplify console, choose **Create new app → Host web app**, connect the GitHub repo and branch.
3. Amplify auto-detects `amplify.yml` (static site, no build step). Confirm and deploy.
4. The app is served at the Amplify-provided public URL with HTTPS.

## Cost to run
Static hosting on the Amplify free tier (Basic plan, $0/month): well within the
100 GB data transfer / 1M CDN requests monthly allowance for a hackathon demo.
Expected running cost: **$0/month**.

## Tech
Single-file HTML/CSS/JS, zero dependencies, responsive layout, accessible labels.
