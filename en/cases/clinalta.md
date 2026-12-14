---
lang: en
title: "Clinalta: from market research to a working product in one day"
description: Case study of Clinalta, a practice management system for clinics with up to 20 professionals. Research with dated sources, product definition and a tested foundation phase, built in a single day with AI agents under human direction, and what the product became by December 2026, with medical records, the physician's tax-aware finance, TISS insurance billing, telemedicine, AI and apps in the stores.
---

# Clinalta: from market research to a working product in one day

**Period:** November 2026 to date · **Role:** concept, research direction, architecture, code and verification · **Status:** live since 2026-11-05; medical records, finance, TISS insurance billing, telemedicine and AI in production; apps on the App Store and Google Play

> One-sentence summary: in a single working day I went from a question ("can I build a practice management system better than the market leaders?") to a product with a name, registered domains, market research with dated sources, a product definition and the first phase of the system working, tested and versioned.

## 1. Context and problem

After rebuilding the ERP of the industrial group I run, with AI, in six weeks and after a ransomware attack, I wanted to test whether the same method would work for a commercial product outside the group, in a regulated market with established competitors.

The chosen target was practice management for medical offices and clinics with up to 20 professionals, private and insurance patients. Three reasons: the market is large (635 thousand physicians in Brazil), the pain is known (a physician in my network agreed to validate the product) and there is a set of recent legal obligations that current systems still handle poorly: the Receita Saúde tax receipt since 2025, the national electronic service invoice in 2026, numbering of controlled prescriptions through the national registry (SNCR) and the medical council's resolution on AI in consultations.

The condition I set: not to build "yet another one". First understand how today's leaders work, in Brazil and worldwide, and only then decide what to build.

## 2. A four-step method

Four chained steps, each with an exit criterion, all in the same day. Verification sends the work back to construction when something fails; nothing moves on without passing it.

```mermaid
flowchart LR
  P[1. Research<br/>5 parallel fronts<br/>source and date on everything] --> S[2. Synthesis<br/>market report<br/>product definition]
  S --> C[3. Construction<br/>Phase 0: foundation<br/>reuses the group's ERP]
  C --> V{4. Verification<br/>build, 105 assertions,<br/>browser flow}
  V -- failed --> C
  V -- passed --> OK[Initial commit<br/>name and domains]
```

1. **Research on five parallel fronts** (about ten minutes of wall time). Five research agents, each with a scope and closed questions: leaders in Brazil, leaders worldwide, legal and tax requirements, module map and user pain points, integrations and technology. Rule: every claim with a source and a date, and gaps declared instead of invented.
2. **Synthesis into two documents.** A market report and a product definition, written by separate agents from the same notes, under fixed constraints I gave: the group's stack, the initial audience, non-negotiable principles and the section structure.
3. **Construction of Phase 0.** I reused from the group's ERP what was already proven in production (login, two-factor authentication, sessions, audit trail, multi-company) and wrote the rest: data schema, schedule, patients, master data, administration, help, demo data and tests.
4. **Verification.** Clean build, 105 assertions in four suites and a manual browser test of the full flow: book in three clicks, confirm, check in, a receptionist login blocked from administration, export downloaded.

What stayed with me at every step: the right question, the constraints, the critical reading of the results and the product decisions. What went to the AI: volume, parallelism and consistency.

## 3. What the research revealed

The fight in the Brazilian medical office is not about features. Every leader has scheduling, medical records, signed prescriptions, WhatsApp, finance, insurance billing and telemedicine, and AI transcription became table stakes in 18 months. The difference lies in reliability, the commercial relationship and the new legal obligations that nobody covers well.

| Finding | Evidence (2026-11-04) | What it changes in the product |
|---|---|---|
| Three groups dominate the medical office | Each uses the software as a gateway to another business (medical education, booking marketplace, marketing) | Compete on the customer relationship, not on subsidy |
| Prices from R$ 89 to R$ 299 per professional per month | Tiered plans; WhatsApp, digital signature and AI charged as add-ons | A single, all-inclusive plan |
| Complaints are about trust | On public complaint channels: records locked over a few cents of debt, no way to export records when leaving, replies taking more than two weeks | Never lock data; full export in one click; support with a deadline |
| Instability is the number one pain | 51% of physicians suffer slowness or outages every month (Black Book 2025) | Installable app tolerant to network loss, pages under 1 s |
| No-shows and claim denials hurt cash flow | 48% of clinics name no-shows as their biggest challenge; initial denial rate of 7.3% (ANS) | Confirmation through the official WhatsApp API and anti-denial checks at reception |
| New obligations with no answer in the market | Receita Saúde receipt mandatory since 2025 with no API; national service invoice in 2026; SNCR for controlled drugs until March 2027; CFM Resolution 2.454/2026 on AI | Native compliance as a barrier to entry |
| Worldwide, the bar went up | Patient portals reach more than half of US patients; ambient AI inside the record at every leader | Patient portal and AI with consent from the design stage |

A process lesson: research with dated sources avoided two wrong decisions. Without it, I would have treated SBIS certification as mandatory (it is voluntary) and the Receita Saúde receipt as automatable through an API (there is no API).

## 4. Product decisions

Eight non-negotiable principles, each tied to a proven pain and a measurable target. They entered the definition before the first line of code.

- **Never lock the medical record over billing.** Overdue accounts drop to read-only mode with export. Legal retention is 20 years; the data belongs to the physician, not to the system.
- **Full export in one click.** Patients, schedule, consents, audit trail and access log as CSV, without asking support. Signed clinical notes come out as PDF since 2026-11-20; FHIR remains on the roadmap.
- **Simple pricing with no add-on modules**, charged only per healthcare professional (the price table goes in the proposal); reception and accountant at no cost. Third-party costs passed through at cost and shown on the invoice.
- **Few clicks, with targets.** Book in 3, finish a consultation with a signed prescription in 5, receive payment and issue a receipt in 2.
- **Tolerant to network loss.** Today's schedule and the records of booked patients cached; anything written offline enters a queue and syncs later, never overwriting.
- **Native compliance.** ICP-Brasil signature, patient tax ID on documents, consent for diagnosis codes, telemedicine and AI terms are part of the flow, not a paid module.
- **AI always reviewed.** Transcription and draft notes only with recorded consent, never a diagnosis suggestion to the patient, so the product does not become software as a medical device (RDC 657/2022).
- **Human support with a deadline.** Reply on the same business day and help on every screen.

Two scope decisions: start with offices and clinics of up to 20 professionals, and leave dentistry out, because it is a separate market with its own leaders. The second was revised: dedicated research on the dental market showed the same pains (billing, locked records and export), and on 2026-11-15 dentistry came in as a module enabled per clinic, inside the same system.

## 5. What was built in Phase 0

The foundation: everything the later phases will use, and what a clinic can already operate day to day at the front desk. The proxy layer decides who gets in and into which clinic; the layers below trust it and filter everything by the active clinic.

| Module | What it does | Origin |
|---|---|---|
| Access | Password login, two-factor authentication (TOTP), per-device sessions, connected devices with remote sign-out | Reused from the group's ERP |
| Roles per clinic | One login, one role in each clinic: administrator, healthcare professional, reception, finance, read-only accountant | Adapted: the model was per module, became per role and per clinic |
| Clinic | Tax ID, national health facility code (CNES), tax regime, data protection officer; units, rooms, appointment types with duration and price | Adapted from multi-company |
| Professionals | Council, number, state, specialist registration (RQE), occupation code (CBO), calendar color, weekly availability per unit | New |
| Patients | Validated tax ID, unique per clinic, social name, legal guardian, insurance; versioned consents by type, channel and signer | New |
| Schedule | Daily grid per professional in 15-minute slots; book in 3 clicks; time and room conflicts; blocks; squeeze-ins; daily flow with timestamps; waiting room | New |
| Dashboard | Booked, confirmed, at reception, seen, no-shows for today; next appointments; next 7 days | New |
| Audit | Every change field by field; record of who opened each patient file and why (LGPD art. 37); CSV export | Audit reused; record access and export new |
| Infra | Installable PWA, health route, Docker with Postgres and daily backup, help by chapter, demo clinic | Reused |

Screens of the system as it is today are in section 7.

### Built-in compliance

The research surveyed 22 rules and turned them into software requirements, classified as mandatory, differentiator or uncertain. Examples that already shaped Phase 0:

| Rule | What it requires | How it is in the system |
|---|---|---|
| LGPD art. 11 §4 | Health data is not shared between controllers for commercial purposes | Patients belong to the clinic, not to the group: every table carries the clinic id and every query filters by it |
| LGPD art. 37 | Record of processing operations | Access log for medical records by user, patient, purpose and screen |
| LGPD art. 14 §1 | Specific consent from the guardian for minors | Legal guardian in the registration; consent recorded as given by the guardian; warning on a minor's file without a guardian |
| CFM Resolution 2.381/2024 | Patient tax ID and physician's specialist registration on documents; diagnosis code only at the patient's request | Tax ID validated by check digit; RQE and CBO in the professional's registration; "diagnosis code on document" consent as its own type |
| CFM Resolution 1.821/2007 and Law 13.787/2018 | Medical records kept for 20 years | Nothing is deleted: patients and appointments are deactivated or cancelled, never removed |
| CFM Resolution 2.454/2026 | Patient informed and able to refuse AI; usage recorded | "Recording and AI" consent in the catalog since Phase 0 and required by the AI draft of clinical notes since 2026-11-20 |

## 6. After day one: live, and the phases that followed

Phase 0 went into production the next day, and Phase 1 started with what matters most to a physician: the medical record. Every delivery shipped with tests, a dated release note in the help and a backup before the switch. The table below covers the first ten days; what came after is in section 7.

| Date | Delivery |
|---|---|
| 2026-11-04 | Embedded ICD-10: the official DATASUS table, 14,233 codes, searchable by name or by code, with or without the dot |
| 2026-11-05 | Live at app.clinalta.com.br, with domain, certificate, daily backups and a tested restore (dump restored into a fresh database with the same tables and the 14,233 ICD-10 codes). Same day: front-desk waiting queue, tasks with due dates and owners, keyboard shortcuts |
| 2026-11-09 | Trademark filed with the Brazilian patent and trademark office (INPI), class 42 |
| 2026-11-12 | Server in Brazil: the system moved to a VM on Oracle Cloud in São Paulo. Help per screen (F1 opens the explanation of the current screen, with search across the manual) |
| 2026-11-12 | Prescriptions through Memed integrated into the appointment, in sandbox; production keys since 2026-11-20 (details below) |
| 2026-11-13 | Medical record with a single patient timeline: clinical notes, prescriptions, attachments and appointments, filterable by type |
| 2026-11-13 | Clinical notes by template: 7 templates (SOAP, free text and five specialties), with ICD-10; the draft saves itself and stays on the device if the connection drops |
| 2026-11-13 | Attachments in the record (PDF and images, up to 10 MB), included in the daily backup; anything uploaded by mistake is flagged, never deleted |
| 2026-11-13 | Temporary passwords: administrators no longer type anyone else's password; the system generates one valid for 7 days and forces a change at first login |
| 2026-11-13 | Help reviewed screen by screen against the system, with a "When something goes wrong" section in every topic, for support |

### Immutable clinical notes in three layers

Medical records must be kept for 20 years and cannot be silently rewritten. A finalized note cannot be edited: a correction is a new version with a reason, and the previous one stays visible. Protection has three independent layers:

1. **Application.** There is no screen or action to change or delete a version.
2. **Chained SHA-256 hash.** Each version stores the hash of its canonical content and the hash of the previous version. When a note is opened, the system recomputes the chain and points to the first version that does not match.
3. **Database.** A PostgreSQL trigger rejects any UPDATE or DELETE on the versions table, even for someone with direct database access.

The export carries every version with its hash, so the clinic can verify it outside the system.

### Prescriptions through Memed, stated honestly

The physician clicks Prescribe in the appointment, Memed opens with the patient filled in (including the address the health regulator requires together with the tax ID), and the issued prescription is stored in the appointment and on the timeline; a prescription deleted in Memed is flagged, never lost. The integration started in Memed's sandbox, where **prescriptions have no legal validity**, and the case, the help and the website said so in the same words until the switch: since 2026-11-20 it runs with the production keys. Integrating instead of building covered controlled-drug prescriptions, which Memed handles. An in-house prescription module with SNCR numbering was planned for Phase 3 and left the roadmap on 2026-11-19, on the list of things not to build.

## 7. Where Clinalta stands today

Between 14 November and 13 December 2026, Clinalta stopped being a medical record with prescriptions in sandbox and became what the gap research of 2026-11-19 named as its thesis: the system that closes the physician's month. Ten fronts sum up the state on 2026-12-13.

1. **Video telemedicine (2026-11-20).** An in-house LiveKit video server, with no third-party platform in between; tested with a phone and a computer, including switching networks mid-call.
2. **AI in the consultation, under CFM Resolution 2.454/2026.** A draft clinical note from the transcription, only with the patient's consent and with mandatory review by the physician before finalizing, also inside the telemedicine room (2026-11-20); AI-assisted medical reports (2026-11-22); a daily AI spending cap that suspends calls when reached (2026-12-03).
3. **Documents with cloud ICP-Brasil signatures.** Medical certificates, attendance statements, exam requests, reports and referrals as PDF, with an in-house signing engine (2026-11-20) and a QR code for public validation of the document (2026-11-22). Signing in production is waiting for the cloud signature providers' credentials; until then, documents are printed.
4. **Closing the physician's month.** Pix with QR code, Receita Saúde receipts and batch, cash book and the monthly income tax preview (carnê-leão) (2026-11-19); accounts payable, cash flow and OFX bank statement reconciliation (2026-11-22); a monthly package for the accountant.
5. **Service invoices on the national issuer (2026-11-19 to 21).** One invoice per payment, with the reform's IBS/CBS group, and a bridge to [Escrituro](escrituro.md): the accounting firm pulls the month's finance with no clinical data at all.
6. **TISS 4.03.00 insurance billing (2026-11-21).** Claims and batches validated against the official XSD, denials, physician payouts and the dental claim form.
7. **Official WhatsApp (2026-11-15 to 24).** Reminders the day before and two days before, a waiting list that offers the freed slot on its own, online booking with a Pix deposit, prescription renewal alerts and follow-up, birthday and survey messages, each with its own consent term.
8. **Dentistry (2026-11-15 to 22).** Odontogram, treatment plans with partial approval and approval by phone, periodontal chart, dental lab orders, radiographs with a viewer and biosafety under RDC 1.002/2025.
9. **Native apps.** iOS and Android from the same Expo codebase; on the App Store since 2026-11-24 (version 1.0 on 2026-11-25) and on Google Play since 2026-11-21.
10. **Quality and security.** End-to-end tests and a production test on every deployment (2026-11-20); mandatory two-factor authentication for administrators and professionals, and writes to the medical record only by someone with a care relationship to the patient (2026-11-29 to 2026-12-03); a value dashboard, "What Clinalta did for the clinic", with no-shows avoided by reminders, recovered slots and receipts issued (2026-12-13).

On 2026-12-13 two free public tools went live on the website, at clinalta.com.br/ferramentas: a monthly and yearly carnê-leão calculator and a generator for the Receita Saúde batch file. They run in the browser, send no data, and use the same calculation code as the system.

### Screens of the demo clinic

The data in the screens below is fictitious, from the local demo environment, captured in December 2026.

![Finance, Payments tab for 2026: received in the period, receivable, overdue installments and Receita Saúde receipts to issue](../../assets/clinalta/financeiro.png)

*Finance, Payments tab (2026). The cards show the amount received in the period (R$ 8,816.68), what is still receivable, overdue installments and four Receita Saúde receipts to issue, with a notice at the top and the Generate batch link. Each payment shows the method (Pix, card, cash), its status and the Receita Saúde column (receipt to issue or no receipt). The tabs continue with Accounts payable, Cash flow, Reconciliation, Packages, Receita Saúde, Cash book, Carnê-leão, Service invoice, DMED and Accountant.*

![Receita Saúde: batch issuing, deadline alert and list of receipts to issue for one professional in 2026](../../assets/clinalta/receita-saude.png)

*Receita Saúde. The screen explains batch issuing (up to 1,000 receipts per file, imported into Carnê-Leão Web on the tax authority's e-CAC portal) and warns that retroactive receipts are due by the end of February, under penalty. The "to issue" list filters by professional and year (here, a physician with occupation code 225 in 2026), has the Generate batch button, flags the status "Ready, late" and points to the row missing a tax ID before the file is generated.*

![Manager reports for November 2026: revenue in, result, appointments, no-shows and the revenue and result table](../../assets/clinalta/relatorios.png)

*Manager reports, November 2026: R$ 8,816.68 in, a result of R$ 2,318.18, 24 appointments, 2.6% no-shows, average per appointment and new patients. The revenue and result table separates private payments received, insurance paid, payouts, cash book expenses and denials. The buttons print, download the spreadsheet and open the "What Clinalta did for the clinic" dashboard.*

![Medical record of a fictitious 7-year-old patient with allergies, clinical note, overdue vaccines, vital signs and exams](../../assets/clinalta/prontuario.png)

*Medical record of a fictitious 7-year-old patient. Tabs for clinical photos, treatment plan, injection map, vaccines (with an overdue warning) and the patient file; allergies at the top; a new clinical note, which only the healthcare professional writes, and attachment storage; overdue vaccines; vital signs and measurements classified by age (weight, height, BMI, normal weight); exam results.*

![Dentistry: open and expired treatment plans, treatments in progress and work at the lab](../../assets/clinalta/odonto.png)

*Dentistry, treatment plans and treatments. Cards for open plans, plans expired without an answer, treatments in progress and work at the lab; a new plan per patient; open plans past their validity; treatments in progress marked "Partly approved". The buttons lead to commissions, the lab, biosafety and reports.*

## 8. Numbers

On day one, 4 November 2026, between the first question and the initial commit:

| Measure | Value |
|---|---|
| Parallel research fronts | 5 |
| Words of research notes | 28,500 |
| Distinct sources cited with URL | 501 |
| Product definition | 5,400 words, 13 modules, 22 rules, 17 integrations, 5 phases |
| Files in the initial commit | 116 |
| Lines of TypeScript | 6,444 |
| Database tables | 18 |
| Screens and routes | 31 |
| Automated assertions | 105, in 4 suites |
| Clicks to book an appointment | 3, verified in the browser |
| Names tested at the Brazilian domain registry | 150, 33 available |

Ten days later, on 14 November 2026, recounted in the repository:

| Measure | Value |
|---|---|
| Commits | 24 |
| Versioned files | 211 |
| Lines of TypeScript | 16,421 |
| Database tables | 24 |
| Screens and routes | 44 |
| Automated assertions | 377, in 10 suites |
| Clinical note templates | 7 |
| Embedded ICD-10 codes | 14,233 |

Today, on 13 December 2026, recounted in the repository:

| Measure | Value |
|---|---|
| Commits | 140 |
| Versioned files | 957 |
| Lines of TypeScript | 92,538 |
| Database tables | 89 |
| Migrations | 58 |
| Screens and routes | 227 (145 screens and 82 server routes) |
| Automated assertions | 4,166, in 70 suites |
| End-to-end browser test | 130 checks, plus the production test on every deployment |

What is not done, stated just as clearly: cloud ICP-Brasil signing is ready in the system but is waiting for the signature providers' production credentials, and until then documents are printed; the DMED annual report already adds up amounts per payer and beneficiary and produces the spreadsheet, but does not yet generate the official import file, because this year's layout has not been published; and the service invoice passed the tax authority's schema check in restricted production, but has not yet authorized an invoice with a real certificate.

## 9. Lessons

- **Time zone is a requirement, not a detail.** The production server runs in UTC; "today" and "08:30" change day if computed in the process's zone. A date library computes everything in São Paulo time, with a test proving that 22:30 in São Paulo is still the same day.
- **A blocked source becomes a declared gap.** Several vendors' sites refused automated access. Their prices were marked as "third-party source, with date" and not as official.
- **A generic name is debt.** The first impulse was a category name that mixed languages and would hardly pass the trademark office. The final choice came from criteria (short, pronounceable, fits in an icon, .com.br available), 150 candidates checked automatically at the registry, and a rationale rather than taste.
- **Dated research avoids expensive decisions.** Two rules I would have taken for granted were wrong in my head; the research corrected them before the code.
- **Integrate before building, and state the real status.** Prescribing through Memed covered controlled drugs without waiting for an in-house module. While the integration was in sandbox, with no legal validity, the case, the help and the website said so in the same words; the production keys arrived on 2026-11-20.

## 10. Roadmap: shipped and still missing

Five phases, each with a verifiable completion criterion and no promised dates. The gates stay the same and only count with real use; the first pilot clinic has been in production since 2026-11-18.

1. **Phase 0, foundation (live since 2026-11-05).** Deployed with domain, backups and a tested restore; trademark filed. Gate met: the demo clinic books, registers and sees the audit trail in production.
2. **Phase 1, MVP for private practice (shipped).** Medical record with timeline, SOAP notes and specialty templates, searchable ICD-10, immutable versions with chained hashes, attachments, signed clinical notes, documents with QR validation, Memed prescriptions with production keys, finance with Pix, Receita Saúde receipts and batch, official WhatsApp and a schedule that works offline; offline reading of the medical record is not done yet. Gate: a real office uses it for 30 days without losing a single appointment.
3. **Phase 2, clinics and insurers (shipped).** Validated TISS claims, batches, denials, national service invoice, physician payouts, patient area, follow-up and NPS survey; the DMED report adds up and produces the spreadsheet, and the official file waits for this year's layout. Gate: a full month closed at a clinic with insurance, batch accepted by the insurer and payouts checked by the accountant.
4. **Phase 3, AI, telemedicine, BI and inventory (shipped).** AI drafts of clinical notes and reports, with terms and logging; telemedicine; manager reports with no-shows, denials and results; supplies inventory with batch and expiry. In-house prescriptions with SNCR numbering left the roadmap on 2026-11-19. Gate: a pilot physician approves the AI draft in 20 consultations with minimal editing.
5. **Phase 4, certification and ecosystem.** SBIS certification also went to the list of things not to build on 2026-11-19 (it is voluntary and rare in the segment). Still missing: the national health data network (RNDS) in FHIR and ICD-11.

## 11. Stack

Next.js 16.4 with server actions · React 19 · TypeScript · Tailwind 4 · Drizzle ORM · PGlite in development and PostgreSQL in production · Docker on an ARM VM on Oracle Cloud in São Paulo, behind Cloudflare and Caddy · in-house LiveKit for telemedicine video · native iOS and Android apps in Expo (React Native). Conventions inherited from the group: money in cents, dates always in São Paulo time, every table with the clinic id, every action writes to the audit trail, nothing is deleted.

## 12. Code

The repository is private: the product is commercial and handles health data. It can be shown in interviews or academic evaluation with the demo clinic. Product definition and architecture documents exist in the repository and follow this case.
