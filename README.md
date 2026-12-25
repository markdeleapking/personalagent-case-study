# PersonalAgent

**An AI agent with its own computer. It browses, fills in forms, researches, writes and handles email in a sandbox you can watch and take over.**

[Live site](https://personalagent.onelifevibe.com) · Built and run by [Mark DeLeap King](https://markdeleapking.com)

![PersonalAgent home page](screenshots/desktop.png)

## The problem

Chat assistants can tell you how to do something, but they rarely do it. An agent that actually clicks buttons on the open web needs three things most demos skip: real isolation between customers, a clear line where the human takes over, and a bill that matches what was used.

## What I built

- **A fresh computer for every task.** Each browser task runs in its own short-lived container. Its network can reach the public internet but not the host, other containers or private address ranges.
- **Live view and handover.** People watch the agent work step by step. When a site asks for a sign-in, a texted code, a password or a captcha, the agent stops and hands the screen to the person. If nobody takes over, it saves its place and parks the task.
- **Runs on its own clock.** Scheduled tasks in the person's local time, email-triggered tasks, page watches, reminders and a morning brief.
- **Works where people already are.** Web app, installable PWA, Telegram with action buttons, web push and voice in and out.
- **Connectors.** MCP connectors (Streamable HTTP) plus one-click access to every OneLifeVibe site through [OneLifeVibe Connect](https://github.com/markdeleapking/onelifevibe-platform).
- **Memory and documents.** Nightly memory of people and preferences, long conversation compaction, and a library of documents that print to PDF. Reads PDFs, Word files and spreadsheets.

## Architecture

```mermaid
flowchart LR
  U[Person: web, PWA, Telegram, voice] --> W[App server]
  W --> L[Agent loop<br/>LLM tool calling]
  L --> T[Tools: email, docs,<br/>search, connectors]
  L --> Q[Task queue]
  Q --> R[Browser runner]
  R --> C1[Sandbox container]
  R --> C2[Sandbox container]
  C1 -. live view and handover .-> U
  W --> D[(Postgres)]
  W --> B[Stripe billing]
```

## Engineering highlights

- **Tenant isolation is enforced by tests.** Every workspace has its own derived encryption keys (HKDF) and its own storage area, and the test suite fails any workspace query that does not filter on the tenant.
- **Prompt injection guard.** Outward actions are refused in any turn where content from a web page or email tried to give the agent orders. Rules the owner writes always apply.
- **Exact metering.** Every completion writes one usage row and updates the daily rollup in the same request. Costs are integers in micro-dollars, so there is no floating point drift.
- **No double runs.** Scheduled runs are claimed with `UPDATE ... RETURNING`, so two schedulers can never pick up the same job.
- **Entitlement comes from billing state,** never from a column a bug could flip.
- **Network egress firewall** for the sandbox network, restored automatically at boot.
- **Signed agent identity** published as a JWKS document so other services can verify requests from an agent.

## Stack

Node.js · Postgres · Docker and Playwright for sandboxed browsers · DeepSeek models with tool calling · Model Context Protocol · Stripe · Web Push (VAPID) · Telegram Bot API · vanilla ES modules front end with no build step

## Screens

<p>
  <img src="screenshots/mobile.png" alt="PersonalAgent on a phone" width="300">
</p>

---

<sub>The product source is private. This repository documents the product and the engineering decisions behind it. © 2026 [CloudVerg](https://cloudverg.com/) LLC. All rights reserved.</sub>
