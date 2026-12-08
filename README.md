# Megamp Battery Warranty Claims Dashboard

A standalone, zero-build Battery Warranty Claims & QA Triage Dashboard built for **Megamp**, accompanied by a 1-page production backend architecture proposal and project notes.

## Repository Deliverables

| File | Description |
| --- | --- |
| [`index.html`](./index.html) | Single-file, self-contained HTML/CSS/vanilla JS dashboard with 15 hardcoded warranty claims, live KPI cards, real-time search & status filters, workflow transitions, and demo reset. |
| [`proposal.pdf`](./proposal.pdf) | Strict 1-page technical proposal detailing the production backend architecture (SVG flow diagram, managed PostgreSQL + API hosting, relational schema, and RBAC matrix). |
| [`notes.txt`](./notes.txt) | Planned future enhancements and transparent AI usage & verification disclosure. |

## Quick Start (Frontend Dashboard)

1. Open [`index.html`](./index.html) directly in any modern browser (`file://...`) — **no build tools, package install, or backend server required**.
2. Use the top **5 KPI Cards** (`Total Claims`, `New`, `Inspection`, `Approved`, `Rejected`) to monitor claim distribution in real time.
3. Filter records using the **Search Bar** (matches `claimNo` or `serial`, case-insensitive) combined with the **Status Pills** (`All`, `New`, `Inspection`, `Approved`, `Rejected`).
4. Execute warranty lifecycle transitions in the **Action** column:
   - `New` &rarr; **Move to Inspection** &rarr; `Inspection`
   - `Inspection` &rarr; **Approve** or **Reject** &rarr; `Approved` / `Rejected` (`Finalized` terminal state)
5. Click **Reset Demo Data** in the top header at any time to restore the initial 15 sample claims.

## Architecture Summary (`proposal.pdf`)

- **Frontend:** Static SPA / HTML+JS served over CDN.
- **API Layer:** FastAPI or Node.js/Express REST API enforcing JWT RBAC and server-side workflow state validation.
- **Database:** Managed PostgreSQL (`claims`, `claim_history`, `users`) for ACID transactions, relational integrity, and immutable audit trails.
- **RBAC Roles:** Support / Service Agent, QA / Battery Engineer, and Service Manager / Admin.
