# Robert Clausing

I put software into manufacturing companies and keep it running. Most of my work starts on site: a shared mailbox full of supplier PDFs, an ERP nobody wants to touch, a shop floor with one monitor. I build the integration, deploy it next to the systems already there, and stay with it until people trust it.

That makes me a fit for forward-deployed and DevOps work: I am comfortable in a customer's environment, and I treat deployment, access control and recovery as part of the product.

## How I deliver

| Practice | Where to see it |
| --- | --- |
| Every repo builds and tests in CI | The `checks` badge on each project below |
| Containers run locked down | [AG3NTS compose file](https://github.com/Aim67TQ7/AG3NTS/blob/main/docker-compose.yml): read-only filesystem, all capabilities dropped, health check |
| Operations problems get a tested fix, not a manual step | [Proxy firewall reconciler](https://github.com/Aim67TQ7/AG3NTS/blob/main/deploy/operis-proxy-firewall-sync.py) with a systemd timer and [unit tests](https://github.com/Aim67TQ7/AG3NTS/blob/main/deploy/test_proxy_firewall.py) |
| Infrastructure is code, and a bad release rolls itself back | [pete-mcp on AWS](https://github.com/Aim67TQ7/pete-mcp/tree/main/infra): Terraform for ECS Fargate, keyless deploys through OIDC, smoke test and automatic rollback. Validated in CI; not yet applied to a live account |
| Images are built in CI and released by tag | [pete-mcp workflows](https://github.com/Aim67TQ7/pete-mcp/tree/main/.github/workflows) |
| Tenants are isolated in the database, not in application code | [Operis schema](https://github.com/Aim67TQ7/Operis/blob/main/supabase/schema.sql) and its isolation tests |
| Secrets are referenced, never stored in a design or a repo | [AG3NTS design decisions](https://github.com/Aim67TQ7/AG3NTS#design-decisions) |
| Automation cannot act on a live system without a person approving it | [AG3NTS workflow governance](https://github.com/Aim67TQ7/AG3NTS/blob/main/docs/WORKFLOW-GOVERNANCE.md) |

## Platforms and integrations

| Project | What it is |
| --- | --- |
| [AG3NTS](https://github.com/Aim67TQ7/AG3NTS) | Agent workflow studio for back-office work such as order confirmations and supplier invoices. Single-responsibility agents, durable record handoffs, atomic change sets over MCP, human review. Python, FastAPI, React, PostgreSQL. |
| [pete-mcp](https://github.com/Aim67TQ7/pete-mcp) | One gateway that gives several AI clients the same policy-checked tools, shared memory and a durable job queue, with connectors for an ERP, mail and CRM. Python, PostgreSQL, Docker. |
| [Operis](https://github.com/Aim67TQ7/Operis) | Multi-organization workspace. Row-level security, HttpOnly cookie sessions, immutable audit records. React, FastAPI, PostgreSQL. |
| [GP3](https://github.com/Aim67TQ7/GP3) | A compact structured format for agent instructions, registered with IANA as `application/vnd.gp3`. |

## Shop floor

| Project | What it is |
| --- | --- |
| [FloorLens](https://github.com/Aim67TQ7/floorlens) | iPhone app for 5S audits where the reviewer grades and the model only assists. No backend. SwiftUI, Vision. |
| [Factory kiosks](https://github.com/Aim67TQ7/kiosk) | Offline displays for 5S, the eight wastes and shift handoffs. Plain HTML, Docker, Nginx. |
| [Ops Daily](https://github.com/Aim67TQ7/operis-production) | Re-brandable operations dashboard template. React, Supabase. |

## Range

| Project | What it is |
| --- | --- |
| [Receiver Studio](https://github.com/Aim67TQ7/receiver-studio) | macOS desktop app that pairs Logitech devices by speaking HID++ directly. Rust, egui. |
| [Local ERP](https://github.com/Aim67TQ7/local-erp) | Double-entry accounting and material planning in one binary and one SQLite file. Rust. |
| [Endzone Flick](https://github.com/Aim67TQ7/endzone-flick) | Kicking game for iPhone, iPad, Apple Watch and Apple TV from one codebase, with a physics model tested from the command line. Swift. |
| [Santa's on Your Roof!](https://github.com/Aim67TQ7/santas-on-your-roof) | Fly a sleigh over your own neighborhood. Real building footprints, a hand-written vector tile decoder, music synthesized in C. Swift, RealityKit, MapKit. |

[n0v8v](https://n0v8v.com)
