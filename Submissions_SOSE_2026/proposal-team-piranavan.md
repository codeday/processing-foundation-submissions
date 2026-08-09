# Proposal Submission Jesse Baugh — SOSE+ 2026

> This proposal outlines a new Diagnostics & Health Dashboard designed to give Maxun’s no‑code users clear, readable insight into robot failures. As Maxun continues to expand its automation capabilities, the need for accessible, structured diagnostics becomes increasingly important. This project introduces a foundation for consistent, user‑friendly error visibility through backend state aggregation, log‑parsing and clustering, and a dedicated frontend health page.

---

## Team Details* 👥

**Mentor's Name: Piranavan Selvanandan**

**Team Members: Jesse Baugh**

| GitHub Username | Full Name |
|---|---|
| @jessebaugh | Jesse Baugh |

---

## p5.js Issue* 📋

*Details about the first issue assigned to your team.*

- Link to Issue: https://github.com/getmaxun/maxun/issues/1110 

- Issue Title: Feat: Add image (JPG/PNG) OCR support to document parsing and extraction

- Repository: maxun

---

## Abstract* 📝

*3–5 sentences. What is the idea, why does it matter, and what do you plan to do?*

The goal of this project is to build a Diagnostics & Health Dashboard that gives no‑code users clear, 
human‑readable explanations of why their robots fail. Today, users must interpret raw logs and technical 
error messages, which creates confusion and slows down troubleshooting. This proposal introduces a backend 
state aggregation service, a log‑parsing and clustering engine, and a dedicated frontend diagnostics page. 
Together, these components surface the latest run status, consecutive failures, and grouped selector‑level 
errors in a simple, accessible format.

---

## Problem Statement* 📑

*What problem are you solving and who is affected by it?*

No‑code users rely on automated robots to perform tasks, but when a robot fails, the platform currently exposes 
only raw logs or technical error strings. These logs are difficult for non‑technical users to interpret, leading 
to frustration, support tickets, and delays in resolving issues. The absence of a structured diagnostics system 
prevents users from understanding what went wrong and how often it has been happening. This project addresses 
that gap by providing a clear, accessible health dashboard that translates technical failures into understandable 
insights.

---

## Proposed Solution* 💡

*High-level description of your approach and why you chose it.*

The solution consists of three coordinated components:

Backend State Aggregation — Efficient queries retrieve the latest run status and consecutive failure counts, 
enabling fast and accurate health summaries.

Log Parsing & Error Clustering — A module that parses execution logs, identifies repeated selector‑level failures, 
and groups them into meaningful diagnostic clusters.

Dedicated Diagnostics UI — A Robot Health Page that displays diagnostic cards showing failing selectors, 
grouped errors, and recent run history in a format understandable to no‑code users.

This approach was chosen because it balances backend accuracy with frontend clarity, 
ensuring that users receive actionable, readable information without needing technical expertise.

---

## Research on old issues* 🔭

*If there are existing open issues that align with or validate your proposed idea, reference them here. Your proposal may also help revive or advance work that has stalled. If no directly related issue exists, demonstrate that you have researched the project's backlog by identifying similar or relevant issues. Include links to those issues and briefly explain.*

While no single Maxun issue captures the full scope of this proposal, multiple long‑standing issues point to recurring problems in error reporting, log readability, and user visibility into failed runs. Together, they show a clear need for a structured diagnostics system.

Log output difficult to interpret — Several issues note that raw Playwright logs and stack traces surface directly to no‑code users.
Evidence: Issue #633 and Issue #492 expose low‑level Chromium DevTools Protocol exceptions in the UI instead of providing actionable error states.

Unclear or inconsistent failure messages — Timeout errors, selector failures, and “element not found” exceptions often appear without context, making it hard to understand what actually failed.
Evidence: Issue #160 shows a mismatch between UI output and actual robot behavior (“The output is empty” despite a reported success). Issue #1165 reports a system endpoint returning “success” even when the configured proxy is invalid.

Requests for better run history and failure patterns — Users want visibility into repeated failures, recent error trends, and side‑by‑side comparisons.
Evidence: Issue #1163 requests a run comparison view to help identify recurring failure patterns.

Lack of structured debugging tools — Multiple issues highlight silent failures or missing diagnostic states.
Evidence: Issue #632 describes interactions failing with no visible feedback, leaving users without any path to troubleshoot.

These issues collectively show that Maxun needs a centralized, readable, and pattern‑aware diagnostics layer. The proposed Diagnostics & Health Dashboard addresses these gaps by introducing structured error clustering, clear run summaries, and a dedicated UI for robot health.

## Impact* 🛠️

*Select all that apply and add a one-line explanation for each.*

- [x] **Feature Implementation** — Developing a dedicated Robot Health Page and new analytical API endpoints for diagnostics.
- [ ] **Bug Fix** —
- [ ] **Performance** — 
- [ ] **Scalability** —
- [ ] **Documentation** —
- [ ] **Testing** —
- [x] **Other** — Reduce support burden by enabling users to resolve their own issues

---

## Inclusivity and Accessibility 🤝

> Required for proposals that are not bug fixes. If this is a bug fix, write "Not applicable — bug fix".

*How does your proposal increase inclusivity or accessibility?*

This proposal increases accessibility by translating technical logs and error messages into plain language 
that non‑technical users can understand. It empowers users who do not have programming experience to diagnose 
issues independently, reducing reliance on engineering support and making the platform more inclusive 
for beginners, students, and non‑developers.

---

## Implementation Plan* ⏳

*Week-by-week breakdown of how you plan to complete the work.*

Week 1 (Aug 1 – Aug 7)
Finish proposal for UX‑focused, actionable diagnostics.
Deliverables: formal proposal, DB schema draft, and API contract.

Week 2 (Aug 8 – Aug 14)
Develop endpoints for latest run status and consecutive failures.
Deliverables: migration file, /robot/:id/health endpoint, and unit tests.

Week 3 (Aug 15 – Aug 20) — Dedicated Health Page 
Build the Dedicated Health Page and main table jump links to establish an end‑to‑end prototype.
Deliverables: RobotHealthPage.tsx and clickable status indicators in RecordingsTable.tsx.

Week 4 (Aug 21 – Aug 25) — Clustering 
Implement log parser and failure grouping once the UI and endpoints are in place.
Deliverables: failure clustering engine and Run.log parsing module.

Week 5 (Aug 26 – Aug 28)
Finalize i18n support, integration testing, and PR review.
Deliverables: multi‑language strings, E2E validation, and submitted GitHub PR.

---

## Deliverables* 📦

*What will concretely exist at the end of the internship that does not exist today?*

- A dedicated frontend route and UI component (RobotHealthPage.tsx) for actionable diagnostics.

- An updated GET /robot/:id/health endpoint returning clustered errors and consecutive failures.

- A log parsing module capable of identifying Playwright exceptions (TimeoutError and Element not found).

- A Sequelize database migration adding a composite index on the runs table for fast retrieval of the latest runs.

---

## Anything Else?

*Anything you'd like maintainers to know that doesn't fit above.*

\This work is intended to establish the foundation for Maxun’s long‑term vision of accessible, 
no‑code diagnostics. As the platform grows and introduces more advanced automation features, 
this diagnostic page will serve as a stable, scalable framework that helps non‑coding users 
understand system behavior, navigate new capabilities, and interpret future errors in a way 
that stays true to Maxun’s mission of making automation intuitive, transparent, and approachable for everyone.
