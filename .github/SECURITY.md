# Security Policy

## Protecting data

- Never commit API keys, passwords, access tokens, private keys, `.env` files, database dumps, logs containing personal data, or confidential project/customer information.
- Keep credentials in a secrets manager or GitHub Actions secrets. Give tokens only the permissions they need and rotate them periodically.
- Publish personal contact details, resumes, certificates, and project data only when they are intentionally public and you have permission to share them.
- Before pushing, review the staged diff and scan for secrets and personal data. Removing a secret from the latest commit does not invalidate it or remove it from Git history.

## Reporting a vulnerability or exposure

Do not post credentials, personal records, or exploitable details in a public issue. If GitHub's private vulnerability reporting is enabled for this repository, use **Report a vulnerability** on the repository's Security tab. For an exposed credential, revoke or rotate it immediately, then remove the exposure from the repository and its history.
