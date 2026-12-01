# Security notes

This project is a static educational website. It does not collect accounts, passwords, payment details, or submit student code to a project-owned server.

## Defensive design
- Python examples are executed in a dedicated browser Web Worker, not on the website host.
- The worker is terminated after a 12-second execution limit to reduce runaway-code impact.
- The site uses no backend API, database, authentication, or privileged server credentials.
- Do not add secrets, API keys, passwords, or private student data to this repository.
- Keep dependencies pinned and review updates before changing the Pyodide CDN version.
- Use HTTPS only when publishing.
- Enable GitHub account two-factor authentication and avoid sharing repository write access.

## Important limitations
This is a learning sandbox, not a hardened hostile-code execution service. Browser-side limits are not a complete security boundary: code can still consume browser resources, and browser or dependency vulnerabilities are possible. Never run untrusted code on a server with secrets or access to private systems.

GitHub Pages does not provide arbitrary custom HTTP security headers for a repository site. For stronger deployment headers, use a hosting provider that supports response headers and configure a restrictive Content-Security-Policy, X-Content-Type-Options: nosniff, Referrer-Policy: no-referrer, and frame-ancestors 'none'. Do not claim the site is immune to hacking.
