# Architecture

## Problem framing

- User: Merchant risk and onboarding teams
- Problem: High-risk merchants can look clean in isolation but reveal hidden exposure through devices, owners, and payout networks.
- Decision: Approve, review, or reject merchant onboarding based on network-level risk.

## System flow

1. A user submits case context, business signals, or a search question.
2. The API exposes scoring, analysis, and recommendation endpoints.
3. The web application turns those outputs into an operator-facing workflow.
4. Observability, docs, and runbooks make the project easier to evaluate and extend.

## Production posture

- Separate app, docs, demo, and data folders
- Container-ready packaging
- API endpoints for health and workflow actions
- Screenshot-ready demo surface
- Research and upstream audit artifacts included in-repo
