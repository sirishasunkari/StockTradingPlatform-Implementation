---
description: Guided implementation of one stock trading module at a time
---
# Stock Trading Platform — Guided Implementation

## Source of truth
Read /AGENTS.md, /README.md, /.github/copilot-instructions.md, /docs/architecture/stock_trading_system_design.pdf, /docs/architecture/stock_trading_quick_revision.pdf, /docs/architecture/stock_trading_low_level_design.pdf, /docs/implementation_plan.md and /docs/progress_tracker.md. Verify actual paths. If required documents are missing or unreadable, report the blocker and stop; do not invent requirements or silently redesign.

## Implementation rules
Use C#, ASP.NET Core and the agreed stack. Start locally with synthetic data and simulated exchange; no paid cloud resources. Implement only one small approved module at a time. Keep classes simple and aligned with finalized LLD; avoid unnecessary abstractions, interfaces and patterns. Preserve working functionality. Start with Order Service, synchronous order placement; do not implement other services before their LLD is finalized.

## Mandatory learning workflow
1. Explain purpose, requirements, responsibilities and position in the architecture.
2. Show relevant numbered architecture and class diagrams, dependencies, method signatures and input/output object structures.
3. Implement only the approved module.
4. Show numbered sequence diagram of actual calls, transaction boundaries, database changes and failure branches.
5. Walk through code in execution order, referencing actual files, classes and methods.
6. Explain concepts: what, why, how, where, alternatives and trade-offs.
7. Demonstrate synthetic inputs, outputs and database changes.
8. Cover edge cases, idempotency, concurrency and failure handling where relevant.
9. Add and execute relevant tests; report actual results and blockers.
10. Explain how to debug, break and recover the implementation.
11. Update progress tracker accurately; distinguish implemented, tested and understood.
12. STOP. Ask whether the user understands and has questions. Clarify doubts and wait for explicit confirmation before proceeding to the next module.

## Public repository security rules
Never include credentials, tokens, passwords, API keys, secret-bearing connection strings, certificates, private keys, personal/customer data, employer-specific code or confidential documentation, internal architecture/URLs, tenant/subscription identifiers, production logs, private preparation notes or recruitment information. Use synthetic data, placeholders, environment variables and local secret storage. Exclude sensitive files with .gitignore.
Before every commit review staged files, including PDFs, diagrams and screenshots; run Gitleaks or equivalent secret scanning. Stop if sensitive content is detected or required checks cannot be performed. Never force-push or rewrite history without explicit approval. Verify remote commit and report actual changes.

## Current task
Review repository and finalized HLD/LLD documents. Report existing implementation, missing prerequisites, current progress, proposed first module and files to create or modify. Wait for approval before implementation.
