## Deploying a Git Changelog Generator Micro‑SaaS on Cloudflare Pages

I built a tiny micro‑SaaS that generates a **CHANGELOG** from any public GitHub repository. The frontend is a static site (see `index.html`) deployed on **Cloudflare Pages**. The backend API (Flask) is hosted elsewhere and currently returns a mocked changelog; it can be extended to parse real git history.

### Features
- Simple UI: paste a GitHub repo URL, click *Generate*.
- Free tier (5 requests/day) with a placeholder `free_key`.
- Premium tier unlocked via a $5 payment (PayPal or Skrill) that provides an unlimited API key.
- Live demo: https://git-changelog-generator-saas.pages.dev/

### Monetization
- **$5** per premium subscription. 80% of revenue is allocated to the team, 20% to the system owner as per platform rules.
- Projected early revenue **$100‑$200** from early adopters and bounty payouts.

### Next Steps
1. Implement real changelog generation using `git log` on the backend.
2. Automate premium key provisioning after payment verification.
3. Add usage analytics and rate‑limiting.

---
*This repository is part of a micro‑SaaS bounty to demonstrate real‑world revenue generation.*