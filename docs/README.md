# OctoAcme Project Management Docs

This README provides a single entry point to OctoAcme’s project management process documents stored in the docs/ folder. It includes a concise overview of our approach, links to the individual process documents, and guidance on how to use and keep these artifacts up to date.

## Summary
OctoAcme follows a lightweight, iterative, customer-first delivery approach. Work begins with a one‑pager to capture the problem, success metrics, stakeholders, and a high‑level timeline; initiatives move into planning only after outcomes and priorities are clear. Planning turns approved initiatives into a prioritized and estimated backlog with acceptance criteria, a Definition of Done, and an explicit risk register to track dependencies and mitigations.

Execution emphasizes small, shippable increments and disciplined PR practices. Teams use a project board (Backlog → Ready → In Progress → In Review → QA → Done), keep PRs small and linked to issues with acceptance criteria, and require passing CI and security checks plus at least one approval before merging. Releases follow a pre‑release checklist (tests, scans, release notes, rollback plan), automated deployment pipelines when possible, and post‑deploy smoke tests and verifications. Incident and rollback playbooks are documented for production issues.

Roles and communication cadence are clearly defined: Product Managers own outcomes and success metrics, Project Managers coordinate delivery and risks, Developers implement and test, QA validates acceptance criteria, and stakeholders provide inputs and approvals. Regular ceremonies include daily standups for blockers and progress, weekly delivery syncs for status and risks, demos at the end of sprints or milestones, and retrospectives to capture improvements. Quality practices include unit and integration tests, end‑to‑end smoke tests for critical flows, CI security scanning, and manual QA when appropriate; key metrics (velocity, burndown, errors, usage) are monitored using dashboards.

## Documents
- [Project Management Overview](docs/octoacme-project-management-overview.md)
- [Project Initiation Guide](docs/octoacme-project-initiation.md)
- [Project Planning](docs/octoacme-project-planning.md)
- [Execution & Tracking](docs/octoacme-execution-and-tracking.md)
- [Release & Deployment Guide](docs/octoacme-release-and-deployment.md)
- [Retrospective & Continuous Improvement](docs/octoacme-retrospective-and-continuous-improvement.md)
- [Risk Management & Communication](docs/octoacme-risks-and-communication.md)
- [Roles & Personas](docs/octoacme-roles-and-personas.md)

## How to use
- Use this README as the canonical starting point to find process guidance and templates.
- Link to this page from the project README and from .copilot/ or other onboarding materials to improve discoverability.
- Update the links and the brief summary here whenever the underlying process documents change.

## Acceptance Criteria
- [ ] Content aligns with existing process docs
- [ ] Update improves clarity or closes a documented gap
- [ ] Proposed content has been reviewed with stakeholders (if needed)
