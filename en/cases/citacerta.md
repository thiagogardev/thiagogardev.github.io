---
title: "Citacerta: legal AI that cites or abstains"
description: Full case study of Citacerta, an AI product for Brazilian lawyers in which no citation goes through without being checked against the official source. How the verification engine works, the draft that cannot invent precedents, the connector for Claude and ChatGPT, the court-notice desk, social security calculations, the benchmark against AI alone and the phases, from the first line to version 0.59.
lang: en
---

# Citacerta: legal AI that cites or abstains

**Period:** November 2026 to date · **Role:** concept, research, architecture, code and operations · **Status:** live at app.citacerta.com.br since 2026-11-09, version 0.59.2, open to pilot law firms by invitation

> One-sentence summary: an AI product for lawyers built around one rule: no citation goes through without being checked against an official source, and when the source does not confirm it, the system says "not found" instead of guessing. On our own benchmark it got 97.6% of the cases right and let no wrong citation through; a frontier model on its own, with no access to the databases, got 36%.

**About this case study.** For its first month Citacerta was kept confidential, and this portfolio had only an [unnamed summary](ia-juridica.md). I decided to open it up: the product's edge is showing what it checked and how often it is wrong, and that does not go well with silence. This case study covers the problem, the method, how the engine works and the numbers. The code, prompts, test set, costs and the names of pilot firms stay out.

## 1. Context and problem

After building [Clinalta](clinalta.md) for clinics and [Escrituro](escrituro.md) for accounting firms, I asked whether an "AI legal ERP" was feasible. A five-track research effort, with 139 dated sources, said yes, but not as a broad ERP. Case management is a commodity, and AI drafting already comes bundled in cheap plans.

The gap was elsewhere: **trust**. Almost nine in ten Brazilian lawyers already use generative AI, and more than half name hallucination as the biggest risk. Models write well, but they cite precedents that do not exist, or that exist and do not say what the brief claims, with a plausible number, reporting judge and date. Brazilian courts have already fined lawyers for non-existent case law and reported them to the Bar.

The literature confirms that connecting a search engine to the model reduces the problem but does not solve it. Stanford studies measured hallucination on legal questions both in general-purpose models (Dahl et al., 2024) and in legal tools with document retrieval (Magesh et al., 2024).

The product question became: **how do you build legal AI that a lawyer can trust without re-reading everything?**

## 2. Principles

Six rules went into the product definition before the first line of code and apply to every screen.

| Principle | What it means in practice |
|---|---|
| **Cite or abstain** | Every claim that relies on a precedent needs a retrieved official source. Without one, the system does not fill the gap: it flags the item for review |
| **Check by entities, not by similarity** | Two rulings can have similar text and come from another court, another judge or another year. Similarity helps find candidates; confirmation uses the data that identify the ruling. In the code the rule reads: "similar is wrong" |
| **"Not found" is a valid answer** | A false "confirmed" costs a fine; a "not found" costs a manual check. The system errs on the side of doubt |
| **Personal data never leaves unmasked** | Names, taxpayer IDs and other identifiers become placeholders before anything is sent to an AI model, and turn back into real names only in the answer, inside the system |
| **Measure before promising** | An in-house test set measures the verifier on every change, compared with AI alone |
| **The lawyer decides, the tool checks** | Every result comes with the link to the official source, and what the AI did and who reviewed it goes into an exportable trail |

## 3. Phases: the plan and what happened

The technical plan foresaw 24 weeks: foundation, the verifier as a standalone product, the court-notice desk and, in the following months, drafting with a public benchmark and an API. With AI agents writing code under my direction, what was planned for six months was ready in about three weeks. Every version has a document with the problem, the rule, the tests and the release record.

| Phase | Versions | What it delivered |
|---|---|---|
| **Foundation** | Phase 0 and 0.1.0 (11/08) | Skeleton, live tests of the official sources, login with two-factor authentication required from the first access, first load of the case-law corpus |
| **Verifier** | 0.2.0 (11/09) | Citation checking against official sources and a PDF report with an integrity code. In production on day two |
| **Intake desk** | 0.3.0 to 0.25.4 (11/09 to 11/18) | Court notices collected twice a day, triage, suggested deadline with local holidays, tasks, alerts, cases with court files and social security records (CNIS) read, OCR, semantic search over the corpus, descriptive viability, names masked before the AI, full export, invite-only sign-up, plans and billing |
| **Firm money** | 0.20.0 to 0.23.0 (11/14 and 11/15) | Fees and court payment orders (RPV) rebuilt from the court notices themselves, with an alert to request the fee split in time, client pass-through and cash |
| **Drafts that cannot invent** | 0.26.1 to 0.41.0 (11/24 to 11/26) | Public benchmark v1 and drafts of nine brief types in which the AI does not write citations, with letterhead in .docx and party details taken from the court files |
| **Connector** | 0.31.0 to 0.32.1 (11/25) | API and MCP server: search precedents, check citations and fetch a verification from inside Claude or ChatGPT |
| **Living databases** | 0.33.0 to 0.38.1 (11/25) | Official databases refreshed every night, alert when a cited precedent changes, follow a binding theme or a summary ruling, pending themes linked to the case |
| **Social security** | 0.42.0 to 0.58.0 (11/26 and 11/27) | Explaining a ruling, expert report, calculation or social security (INSS) letter to the client, deadline for the administrative appeal, rejection checked against the CNIS, retirement rules, special-time work, insured status, survivor's pension and planning |
| **Security** | 0.59.0 to 0.59.2 (11/29 to 12/09) | Full security audit, monthly AI spend cap per firm, limits per IP and per usage, container without root |

## 4. How the verification engine works

The lawyer pastes the brief, whether it came from any AI tool or was written by hand. The system extracts each citation, looks it up in the official databases and checks it in five layers. Each citation gets its own result, with the reason and the link to the source.

```mermaid
flowchart TB
  DOC[Firm's brief] --> PSE[Rule-based pseudonymization] --> EXT[Citation extraction] --> LOC[Exact lookup: court, class, number, date]
  LOC --> CAM
  subgraph CAM[Verification]
    direction LR
    C1[1 · Existence] --> C2[2 · Entities] --> C3[3 · Validity] --> C4[4 · Literal quote] --> C5[5 · Support]
  end
  CAM --> REL[Report per citation, with official link and integrity code]
  REL --> ADV[Lawyer review, recorded in the trail]
```

| Layer | Question | What the lawyer sees |
|---|---|---|
| **1. Existence** | Does the cited ruling, binding theme or summary ruling exist in the official source? | "Confirmed" or "Not found". If the cited date falls outside the covered period, "Outside coverage": the system does not conclude that it does not exist |
| **2. Entities** | Do the reporting judge, panel, date, class, number and internal appeal match? | "Divergent", saying which field does not match. When more than one ruling is possible, the report says so instead of picking one |
| **3. Validity** | Is the binding theme or summary ruling still in force? | "Validity compromised" for a cancelled or revised theme cited as current. At the Superior Court of Justice (STJ), close to a quarter of the binding themes have already been cancelled or revised |
| **4. Quote** | Does the quoted passage exist in the headnote or in the full text? | "Divergent" if the passage is not in the original. If the full text was not published, it becomes a warning, not an accusation |
| **5. Support** | Does the original support what the brief claims? | "Supports", "Partly supports", "Does not support" or "Cannot be concluded from the available official text" |

Three engineering decisions hold the table together:

- **The AI is never the source of truth.** Existence, entities, validity and quotes are checked by code against the official database. The language model comes in only where language helps: reading the brief and judging whether an official text, already retrieved and checked, supports a claim. Even there it has to point to the literal passage it relies on.
- **Search and verification are different things.** To research precedents, search is hybrid: first the exact lookup by theme, summary or ruling number (whatever is found this way never leaves the top), then semantic search with embeddings and reranking. To verify, no similarity at all. I measured both ways of searching on a set of 50 questions: keyword search alone found the right answer in the top ten in 10% of cases; hybrid search, in 100%.
- **What the database does not cover is said, not hidden.** A court not yet covered becomes "Outside the database", not "Not found". Absence of evidence is not evidence of absence.

### The draft that cannot invent

Brief drafting (initial petition, reply, appeal, questions to the expert, civil appeal, appellee's brief, response to an expert report, motion for clarification and internal appeal) follows the same rule by construction, not by instruction:

1. The system retrieves sources from the official database and hands them to the model, numbered.
2. **The model does not write citations.** It only points to the numbered source and to the passage it relies on.
3. Code checks that the passage is literally in the official text. If it is, the system itself writes the citation with the official data. If not, the citation leaves the text with the mark "[citation removed: not confirmed in the source]".
4. Any citation the model tries to write from memory, outside the sources, gets "[CITATION NOT CHECKED]".
5. The lawyer reviews and marks "reviewed by me", and that is recorded.

### The connector for Claude and ChatGPT

Many lawyers already write with a general-purpose assistant. Instead of asking them to switch tools, Citacerta became a piece inside it: an MCP server and an API with three read-only tools (search precedent, check citations and fetch a verification). The server instructions tell the assistant to search before citing and never to replace a citation that was not found with another one from memory. A precedent no longer in force comes back marked "do not use as grounds".

In the first real use, inside Claude, a non-existent summary ruling came back as not found, and the assistant did not replace it with an invented one.

### Living databases and precedent watch

A verification done today can be wrong tomorrow: a theme is revised, a summary ruling is cancelled. Every night the system refreshes the official databases, detects changes in status and holding, and crosses them with what each firm cited in the last 12 months. Whoever cited it gets an alert and, in serious cases, a task. Lawyers can also follow a theme or a summary ruling without having cited it. In its first run, the refresh found 53 status changes the database did not have yet, among them cancelled themes.

### Pseudonymization

Before anything is sent to an external model, individual and company taxpayer IDs, social security numbers, benefit numbers, postal codes, e-mails, phone numbers and people's names become placeholders. The same name always gets the same placeholder, so the text stays coherent. Detection is rule-based inside the server, without sending anything out to find what to mask. Public bodies and companies stay as they are. When in doubt, mask.

## 5. Beyond verification: the firm's daily work

Verification is the entry point, but lawyers need a reason to open the system every day. I picked social security law as the first area: high volume, objective calculation rules and one central document, the CNIS statement of contributions, which code can read and check.

**Court-notice desk.** Notices from the national electronic court gazette arrive twice a day by the firm's Bar number. Whether a notice is addressed to the firm is a deterministic rule. The AI reads the act and says who must act and what the deadline is, always with the literal passage behind each reading, and code discards anything that is not in the text. The notice lands in one of three lanes: "Your action", "Check" or "For information only"; when in doubt, "Check". The deadline is counted by code, without AI: business days, court recess, national and local holidays taken from each court's ordinances, with the rule and the discounted days shown. When a holiday is uncertain, the day is left out of the count, because an extra holiday pushes the due date later.

**Cases with court files and CNIS.** The system reads the CNIS (employment records, indicators, gaps) and the court files, and every fact stays linked to its source page. Calculations are built on top of that, each with the article of law cited in its test:

- comparison of what the social security agency (INSS) counted against the case's CNIS, done by code;
- retirement by age, the four transition rules of Constitutional Amendment 103/2019 and special-time work with conversion;
- insured status and grace period on the date of the event, including interleaved disability benefits;
- survivor's pension with shares and duration, including whether the deceased was already entitled to retire at death;
- deadline for the administrative appeal counted from the date the letter was received, with a task.

**Explaining to the client.** A ruling, appellate decision, expert report, calculation or INSS letter becomes a plain message for the client, with no promise of outcome, which the lawyer reviews before sending.

**Firm money.** From the court notices themselves, the system rebuilds the fee and court payment order (RPV) stages of each case and creates a task to request the attorney-fee split before the payment request. In a test with real notices from a federal regional court, 13% carried that deadline warning.

## 6. The benchmark: Citacerta against AI alone

A word like "reliable" means nothing without a number. I built a set of 125 reproducible cases, generated from the official databases with a fixed seed, in four groups: rulings in three citation formats, summary rulings, binding themes and attributed quotes. Fifty correct and 75 tampered with (wrong number, wrong reporting judge, cancelled theme cited as current, quote that is not in the original). I ran the product pipeline and, as a reference, a frontier model on its own, with no access to the databases.

| System | Overall accuracy | Wrong ones flagged | Wrong ones let through | Correct ones confirmed | "Don't know" |
|---|---|---|---|---|---|
| **Citacerta** | **97.6%** | **97.3%** | **0 of 75** | **98.0%** | 2 |
| Frontier model alone | 36.0% | 45.3% | 1 of 75 | 22.0% | 78 |

The reading is more interesting than "AI makes things up". The model alone was cautious: it answered "don't know" in 78 of 125 cases. The problem is that caution is not checking. It confirmed only 22% of the correct citations and failed to flag more than half of the wrong ones. On cancelled themes it scored 0%; Citacerta, 100%.

The benchmark also found a real defect in the product: when the citation put the panel before the class, the extractor misread it and confirmed the citation with the wrong panel. I fixed the extractor and added a test for the case. That was the only change to the product; the rest were defects in the case generator itself, filtered out before the result. Before the benchmark, an internal evaluation with 1,299 synthetic cases had already scored 100%, but it measured the logic with a single citation format. It took the more varied benchmark to find the bug.

## 7. Security and compliance

- **Access.** Two-factor authentication required from the first access, lockout after failed attempts, per-IP limit on login, revocable sessions and expiry after inactivity.
- **Audit of 2026-11-29.** Full code review. What changed:
  - the session is now checked through the signed cookie;
  - API and MCP usage got an atomic limit, and each firm got a monthly AI spend cap;
  - an open redirect was closed;
  - document content is now neutralized before it reaches the model, against prompt injection;
  - the application container now runs without root;
  - the dependency audit came out with zero vulnerabilities.
- **Trail.** Every AI call is recorded together with the human review, exportable to the client or to the Bar. Access logs kept for six months, as Brazil's Internet Civil Framework requires.
- **CNJ Resolution 615/2025 and Bar Recommendation 01/2024.** Client acknowledgment form, recorded human review and descriptive-only viability, with no single "chance of winning" number.
- **LGPD (Brazil's data protection law).** The firm is the controller. The full export comes out in an open format, with a cryptographic hash of each file. Cancellation is one click, with deletion within 30 days. Hosting and database are in São Paulo; AI providers only receive text that has already been pseudonymized.
- **Backups.** Encrypted before leaving the server, which holds only the public key (without the right key nothing is sent), plus a separate immutable copy.

## 8. Numbers

| Indicator | Value |
|---|---|
| First commit to production | 1 day (2026-11-08 to 2026-11-09) |
| Versions shipped | from 0.1.0 to 0.59.2 in 31 days, each with a document and a release record |
| Commits | 200 |
| Code | 41 thousand lines of TypeScript in 360 files |
| Database | 54 tables, 33 migrations |
| Screens and routes | 37 pages and 15 API routes |
| Automated checks | 1,408, run before every release |
| Project documents | 62, one per feature, with rule, tests and release record |
| Indexed corpus | over 3.5 million official publications, about 90 thousand rulings with full text or headnote, 1,475 summary rulings and over 4,200 binding themes from the STJ, the Supreme Court (STF) and the federal small-claims uniformization panel (TNU) |
| Semantic search | 68 thousand passages with embeddings; right answer in the top ten for 100% of the 50 test questions |
| Benchmark v1 | 97.6% accuracy and no wrong citation let through, against 36% for the model alone |
| Notice triage | 87.3% lane agreement with a reference model on 150 real notices, 0 serious errors |

## 9. Lessons

- **In a regulated domain, "I don't know" is a feature.** Users trust a tool that admits it found nothing more than one that always answers.
- **Retrieval is not verification.** Finding the right document is half the job. Confirming that it says what the brief claims is the other half, and that is the half that avoids the fine.
- **A guarantee by construction beats a guarantee by instruction.** Telling the model "don't make things up" is not enough. Taking the citation pen away from it and letting code write the citation from the source solves it.
- **The benchmark finds what the internal evaluation does not.** 100% on a homogeneous set became 97.6% on a varied one, and the difference exposed a real bug.
- **Building fast is not validating.** Six months of plan became three weeks of building. From here on, the pilot firms decide the roadmap.
- **Secrecy protects less than it seems.** Software cannot be patented in Brazil, and the idea of checking citations is public in the literature. What protects is execution, well-kept databases and measured results. That is why I opened up the case study.

## 10. Next steps

1. **Pilot** with invited firms, measuring checking time saved and citations blocked.
2. **Benchmark v2** with real anonymized briefs and with the regional and state courts the verifier comes to cover, published with method and limits.
3. **Missing sources.** The STF and TNU themes depend on portals that today block robots or are out of date. Requests for the data in an open format have already been drafted.
4. **Labor law** as the second area, after social security.

## 11. Stack

Next.js 16 · React 19 · TypeScript · Drizzle ORM · PostgreSQL with pgvector, pg_trgm and unaccent (PGlite in development) · Claude API · embeddings with reranking · MCP · Docker on an ARM VM in Oracle Cloud São Paulo, behind Caddy and Cloudflare.

## 12. Code

The code is private. In interviews I show the architecture and the report of a verification. The product site is [citacerta.com.br](https://citacerta.com.br).
