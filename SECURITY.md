# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in MaternaLink, please do **not** open a public GitHub issue.

Instead, report it privately to the repository maintainers via GitHub Security Advisories (the **Security** tab of this repository) or direct maintainer contact, including:

- A clear description of the vulnerability and potential impact
- Steps to reproduce or a minimal proof of concept
- Affected components (API, Web, Speech STT, or deployment workflow)

We will acknowledge reports and coordinate remediation as promptly as possible.

## Security Best Practices for Deployments

- Never commit `.env`, `.env.production`, or real credentials to version control.
- Always set strong, unique values for `POSTGRES_PASSWORD` and `JWT_SECRET` in production.
- Serve production traffic over HTTPS and set `SESSION_COOKIE_SECURE=true` so session cookies are only transmitted over TLS (and browser microphone access for voice ANC recording remains functional).
- Keep `WEB_ORIGIN` strictly aligned with the public web origin to prevent unintended cross-origin credentialed requests.
