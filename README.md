# DEMS — Digital Evidence Management System

A responsive, browser-based **prototype** of a digital evidence management workstation built with HTML, CSS, and vanilla JavaScript.

## Pages

- **index.html** — main entry point with demo sign-in, investigator dashboard, and integrated evidence submission.
- **dashboard-preview.html** — opens the investigator dashboard directly to make previewing easier.
- **evidence-submission.html** — standalone evidence submission screen with the four-column workspace and action toolbar.

## Run locally

Open `index.html` directly in a modern browser. No build tools or external dependencies are required.

For the demo login, enter:

- Officer ID: `2841`
- Password: `demo123`

After sign-in, use the dashboard navigation to open the evidence submission workspace. To bypass login during design review, open `dashboard-preview.html`.

## Prototype functionality

- Responsive dark navy and teal evidence-management layout
- Evidence item metadata and case/officer details
- Evidence submission action toolbar
- Browser-local draft saving and JSON export
- Evidence file imports with SHA-256 hashing using the Web Crypto API, where supported
- Dashboard cards, recent activity, forensic requests, and chain-of-custody display

## Important security warning

**This is a frontend demonstration, not a production forensic system.** Demo credentials are hard-coded, login is simulated, and data is not stored in a controlled forensic repository. Local browser storage is not a tamper-evident custody ledger. Do **not** use this application to store real investigative records or sensitive digital evidence.

Before real deployment, implement server-side authentication, RBAC, encrypted evidence storage, immutable audit trails, evidence retention controls, and verified chain-of-custody workflows.
