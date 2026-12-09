# Calcusite

Calcusite is a responsive online calculator website built with HTML, CSS, JavaScript and Cloudflare Workers. It includes a collection of calculators and a GitHub-backed blog with a private Admin Panel.

## Project structure

- `src/index.js` — Cloudflare Worker routes, blog rendering, sitemap/robots, and Admin API
- `public/index.html` — homepage, calculator registry, and rule-based AI calculation assistant
- `public/style.css` — website styling
- `public/script.js` — calculator logic
- `public/admin/` — private blog Admin Panel
- `public/favicon.svg` and `public/manifest.webmanifest` — branded app icon and install metadata
- `content/blog/` — blog articles stored as Markdown
- `tests/smoke.test.js` — automated regression, security-header, metadata, and Admin API tests
- `wrangler.jsonc` — Cloudflare Worker and static assets configuration

## AI assistant scope

The current assistant is a **rule-based calculator helper**, not a connected generative AI/LLM. It safely evaluates supported arithmetic expressions and recognizes a limited set of EMI/loan, SIP, FD, GST, and BMI prompts. It does not send prompts to an external AI service, and it may not understand open-ended questions. Treat financial results as estimates, not financial advice. BMI is a screening measure, not a diagnosis.

A future LLM integration should be opt-in, document the provider and data sent, handle API keys only as server-side Worker secrets, enforce rate limits, and retain a reliable deterministic calculator fallback. Do not place API keys in browser JavaScript.

## Requirements

- Node.js 22 or newer
- A Cloudflare account for deployment
- A GitHub token with permission to read and write repository contents for the blog Admin Panel

## Install and run locally

```bash
npm install
npm test
npm run dev
```

Open the local URL printed by Wrangler. The Admin Panel is available at `/admin/`.

## Deploy to Cloudflare

Authenticate Wrangler first, then deploy:

```bash
npx wrangler login
npm run deploy
```

The deployment must target the same Cloudflare account and Worker used by your public site. A successful GitHub Actions test does **not** automatically deploy the Worker.

## Configure Admin Panel secrets

Set these as **Worker secrets/environment variables in the Cloudflare dashboard** for the `calcusite` Worker. Never put real values in `public/admin/admin.js`, HTML, source control, or screenshots.

| Variable | Purpose |
| --- | --- |
| `ADMIN_PASSWORD` | Strong password used to sign in to `/admin/` |
| `SESSION_SECRET` | Long random secret used to sign session cookies; keep it private |
| `GITHUB_TOKEN` | GitHub token allowed to read and update repository contents for `Avdhesh-khutar/calcusite` |

Use a separate, long random value for `SESSION_SECRET`. Give the GitHub token only the minimum required repository access. If any secret has ever been exposed publicly, rotate it immediately.

After setting the secrets, redeploy the Worker if your deployment process requires it, then verify:

1. `/admin/` loads.
2. An incorrect password is rejected.
3. The correct password opens the Admin Panel.
4. The article list loads from GitHub.
5. Save a test article as a draft and confirm it does not appear on public `/blog` or in `/sitemap.xml`.
6. Publish the article and confirm its public page appears. Delete the test article from the repository after testing if it is no longer needed.

Do not test publishing against the live blog unless you are comfortable creating a real commit in the repository.

## Quality checks

- Run `npm test` before shipping changes. The Cloudflare deployment workflow runs the full regression suite before attempting deployment, so a failing test prevents a new deployment.
- A green test suite verifies the covered code paths; it does not replace checking the live website on real mobile devices or confirming that Cloudflare secrets are configured.
- Before a release, check the live homepage and representative calculator flows on mobile and desktop, verify keyboard access, and confirm the production Worker version.

## Production verification checklist

These checks require access to the live Cloudflare and Google Search Console dashboards; repository CI cannot verify them.

### Cloudflare admin login rate limiting

1. Open Cloudflare for the zone `calcusite.in` and find **Security → WAF → Rate limiting rules** (dashboard labels may vary by plan).
2. Create a rule scoped to hostname `calcusite.in`, path `/api/admin/login`, and HTTP method `POST`.
3. Start with a threshold of 5 requests per IP per 1 minute and a 10-minute block, then tune to avoid locking out legitimate users. Use only options available in the current plan.
4. Save the rule and confirm it is enabled. Test carefully without repeatedly submitting real passwords; confirm the dashboard records matching requests.
5. Do not treat this README entry or a green deployment as evidence that the rule is active.

### Live site and sitemap

1. Open `https://calcusite.in/`, `https://calcusite.in/blog`, `https://calcusite.in/sitemap.xml`, and `https://calcusite.in/robots.txt` in a browser.
2. Confirm the pages return successfully, the sitemap contains the canonical `https://calcusite.in` origin, and robots.txt points to `https://calcusite.in/sitemap.xml`.
3. Test one calculator and one published blog article on both mobile and desktop. Check browser console/network errors if something fails.

### Google Search Console

1. Open the verified `calcusite.in` property in Google Search Console.
2. In **Sitemaps**, submit `https://calcusite.in/sitemap.xml` and check the latest processing status and discovered URL count.
3. Use **URL inspection** for the homepage, `/blog`, and a representative article. Run a live test and review indexing eligibility.
4. Request indexing only for important updated URLs when available; submission is not a guarantee of indexing. Record any excluded URLs and their reported reasons.

## Notes

- The Admin Panel writes Markdown articles directly to the repository's `main` branch.
- Drafts are stored with `published: false`; published articles are included in public blog routes and the sitemap.
- The Admin API uses signed, HttpOnly, Secure, SameSite=Strict session cookies.
- The production Cloudflare zone enforces HTTPS redirects and a TLS 1.2 minimum; TLS 1.3 is enabled. Keep these settings aligned with any future hostname or origin changes.
- Worker responses apply baseline browser security headers (content-type sniffing protection, referrer policy, frame protection, and restricted camera/microphone/location permissions).
- The web manifest provides basic install metadata; installability and appearance should still be checked on target mobile browsers.
- Automated Admin tests mock GitHub API responses. They validate code paths but do not prove that live Cloudflare secrets are configured or that the latest Worker has been deployed.
