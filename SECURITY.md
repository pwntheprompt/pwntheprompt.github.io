# Security Policy

This repository hosts the **PwnThePrompt** landing site (static, zero-dependency).

## Reporting a vulnerability

**Please do not open a public issue for a security problem.** Instead:

1. **Preferred:** use GitHub's private vulnerability reporting — the **"Report a
   vulnerability"** button on this repo's **Security** tab.
2. **Backup:** DM **[@PwnThePrompt](https://x.com/pwntheprompt)** on X.

I aim to acknowledge reports within **5 business days**. Reporters are credited if they
wish.

## What's in scope

- **XSS / HTML or script injection** in the page.
- Any **external resource or network call** the page makes — it is designed to load no
  third-party scripts, fonts, or trackers.
- Misleading or malicious outbound links.

## Out of scope

- The linked tools — report those in their own repositories
  ([ptp-gateway-scan](https://github.com/pwntheprompt/ptp-gateway-scan),
  [ptp-scam-checker](https://github.com/pwntheprompt/ptp-scam-checker)).
- Social-engineering or account-takeover attacks on the maintainer.

## Supported versions

Only the latest commit on `main` / the live GitHub Pages build is supported.

## Safe harbor

Good-faith research that respects this policy is welcome.
