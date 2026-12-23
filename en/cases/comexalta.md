---
lang: en
title: "Comexalta: likely is not certain"
description: Case study of Comexalta, a foreign trade intelligence and operations system for freight forwarders and customs brokers. How to point out who likely imports each product in a country that does not publish that list, with a confidence level and the reasons, an AI that reads e-mails and documents and leaves the work ready for a person to approve, and the path from first version to the app stores in one week.
---

# Comexalta: likely is not certain

**Period:** December 2026 to date · **Role:** concept, research, architecture, code and operations · **Status:** live at app.comexalta.com.br, with an app on the App Store and Google Play; under evaluation by a freight forwarder · **Updated:** 2026-12-23

> One-sentence summary: Brazil does not publish who imports each product, so Comexalta cross-checks public records, points out the likely importers and exporters and shows the reasons and the confidence level for each one, in the same system the freight forwarder uses to run shipments.

**About this case study.** It covers the problem, the decisions, the engineering and the numbers. It leaves out the code, the list of sources, the weights behind the confidence level and any client data.

## 1. Context and problem

A freight forwarder lives on two things: finding companies that import or export, and keeping cargo moving. Both run into scattered information.

- **Who imports what is not public.** Official statistics show product, country, port and municipality, but not the company name. Prospecting relies on referrals, old lists or a paid platform.
- **Market and operations do not talk.** The market report lives in one place, the client list in a spreadsheet and the shipments in another. Nobody warns that the duty on a client's product has changed.
- **Delays are expensive and the evidence gets lost.** Every day of storage or container detention is charged. Disputing a charge means knowing what happened each day, and that is buried in e-mails.
- **Work arrives by e-mail.** Commercial invoices, packing lists and bills of lading come as PDFs, and someone checks one against the other by eye.

The product question was: **can we help this forwarder with public data and their own documents alone, without faking a certainty the data does not give?**

## 2. Principles

| Principle | What it means in practice |
|---|---|
| **Likely is not certain** | Every company listed comes with high, medium or low confidence and the reasons. The screen says "estimate" and warns that a listing does not prove an import |
| **Numbers come from the system, not the AI** | Deadlines, duties, storage and weight and value checks are computed by code. The AI reads, summarizes and drafts |
| **Nothing goes out on its own** | E-mail replies, client notices and product classification are drafts. A person checks and sends |
| **Market tied to the client list** | A rule change only becomes an alert when it affects a client's product or origin |
| **If it breaks, it rolls back** | No version goes live without a robot opening the screens before and after the switch |

## 3. How the system gets to "likely"

The starting point is what exists: statistics by product and municipality, the company registry, and public records of who is authorized to deal in certain products.

```mermaid
flowchart LR
  P[Product searched] --> M[Where it enters<br/>cities and countries]
  P --> R[Who holds a public record<br/>tied to the product]
  M --> C[Cross-check per company<br/>activity, size, clearance]
  R --> C
  C --> N[Confidence level<br/>high, medium or low]
  N --> L[List with the reasons<br/>for each company]
  L --> H[A person decides<br/>whom to contact]
```

The result is a list that can exceed three hundred companies for a single product. Each row opens a "why it is listed". The reverse path exists too: a company's page shows what it likely imports and exports, with the same confidence level. Companies in the same group can be merged, and existing clients can be hidden.

![Company search by product, with the confidence level and the reasons for the first company open](../../assets/comexalta/pesquisa-en.png)

*Search by product. The reasons are one click away. Names, tax IDs and contacts were replaced in this image.*

**The limit, stated plainly.** I have not measured the accuracy of this list yet. That requires comparing it with a real list of importers, and only a client can authorize that use. Until the measurement exists, the system promises no percentage.

## 4. The inbox that does the work

The team brings in the e-mail with its attachments. The AI says what it is about, sets the urgency, looks for the shipment, lists what is pending and drafts the reply.

![Inbox with the e-mail summary, what is pending from each party and the draft reply](../../assets/comexalta/caixa.png)

*A sample e-mail with made-up companies (screen in Portuguese). The AI found the discrepancies in the attachments and drafted the reply to the exporter; sending it is up to the person.*

For documents, the split of work is stricter. Claude extracts the fields from the invoice, the packing list and the bill of lading. From there on, **the checking is done by code**: invoice arithmetic, weights, volumes, parties and even the container's check digit.

![Cross-check between documents, with four errors, one warning and the items that match](../../assets/comexalta/documentos.png)

*Fictitious documents with errors planted on purpose: the line that does not add up, the different weight and the container with a wrong digit (screen in Portuguese).*

The AI also answers questions about the shipments, such as "which ones run out of free time this week?". It receives the shipment records with costs already computed and points to the ones that answer the question; the table on screen comes from the database.

## 5. Operations, from arrival to dispute

- **Delay clock:** every day the cargo spends at the terminal, with its cost and who is responsible, plus a dispute document in PDF.
- **Vessels:** arrivals at the ports of Santos and Paranaguá, with the history of every date change.
- **Release:** what is still missing before each shipment can be picked up.
- **Quotes:** the company's own freight table turns into options with margin, storage and transit time.
- **Landed cost in 2026 and in 2027:** the same shipment before and after Brazil's tax reform.
- **New rules:** official changes are read and matched against the products clients trade.

![Delay clock for a sample shipment, with the cost and the responsible party for each day](../../assets/comexalta/relogio-en.png)

*The system computes the cost of each day and the team marks who is responsible for it. The shipment and the client are samples.*

## 6. In the pocket of whoever is at the port

The app for iPhone, iPad and Android is not the website in a frame. It does what only a phone can do: it alerts when a vessel changes date, photographs documents, records inspections and deliveries with photo, time and place, and reads the container number.

![Three app screens: home, shipment details and vessels](../../assets/comexalta/app-en.png)

*Home, shipment details and vessels, with sample shipments.*

For people who already work with an AI assistant, there is a read-only **MCP connector**: they query shipments, vessels and the market from inside Claude, with the same permissions they have in the system.

## 7. One week, from first version to the stores

| Date | What went in |
|---|---|
| **Dec 15** | First version of the demo live |
| **Dec 16** | AI document reading, search for likely importers and exporters, help on every screen |
| **Dec 17** | Roles by department, two-factor login, a robot that checks the screens before release |
| **Dec 18** | Comexalta name and brand, system in English, Windows app |
| **Dec 19** | Inbox, 2027 cost, MCP connector, delay clock |
| **Dec 20** | Full review, daily cap on AI spending, data retention under Brazil's privacy law (LGPD) |
| **Dec 22** | App published on the App Store and Google Play |

**How it was built:** with AI agents (Claude Code) writing the code under my direction on research, business rules, architecture decisions and acceptance of each delivery. The speed also came from what the earlier products had already settled: server, backups, release routine and security standard.

## 8. Architecture and security

```mermaid
flowchart LR
  U[Browser and Windows] --> CF[Cloudflare]
  A[iPhone, iPad and Android] --> CF
  K[Claude, through MCP] --> CF
  CF --> CA[Caddy] --> APP[Next.js<br/>screens, API and rules]
  APP --> DB[(PostgreSQL)]
  APP --> IA[Claude API]
  F[Public sources] --> T[Collection jobs] --> DB
  DB --> B[Encrypted backup<br/>off the server]
```

- **Releases that undo themselves.** The new version starts in a copy alongside, a robot opens the screens and only then does the switch happen. If something breaks live, the previous image comes back.
- **Access by role.** Personal invitation, two-factor login, roles by department and an access log.
- **AI with limits.** A daily spending cap, and responses validated against a schema before they reach the screen.
- **Jobs with proof.** Each collection records when it ran, and a stopped job raises an alert.

The infrastructure is the same as the other products', told in the [disaster recovery case study](infraestrutura.md) and in [security and governance](seguranca-governanca.md).

## 9. Numbers

| Measure | As of 2026-12-23 |
|---|---|
| System screens | 66 |
| System code (TypeScript) | about 22,600 lines |
| App code | about 5,300 lines |
| Automated tests | 113 |
| Rows of import and export statistics | about 12 million |
| Companies in the database | about 525,000 |
| Languages | Portuguese and English |

These are build numbers, not business results. Time saved and clients won will only appear here once measured in real use.

## 10. Lessons

- **Saying "likely" builds trust.** A list with reasons can be challenged row by row. A list without them can only be accepted or ignored.
- **Public data does not come ready.** A vessel called "Navios Domino" was read as a header row ("navios" is Portuguese for ships) and stopped the collection for an entire port. Every source needs a test with the odd case.
- **The checker needs checking too.** The release robot was at one point testing the site already live instead of the new copy. It always passed. I only noticed when I verified which address it was opening.
- **AI does better with a clear boundary.** Reading and drafting stayed with the model; adding, comparing and computing deadlines stayed with the code. Every error now has an owner.

## 11. Next steps

1. **Measure the accuracy** of the likely list against a real, authorized set, and publish the method along with the number.
2. **Measure the time** spent checking documents before and after, with a team in operation.
3. **Connect the inbox to the company's e-mail**, so nobody has to bring the messages in.

## 12. Stack and code

Next.js 16 · React 19 · TypeScript · PostgreSQL (PGlite in development) · Claude API · MCP · Expo and React Native · Tauri on Windows · Python for collection · Docker on an ARM VM at Oracle Cloud in São Paulo, behind Caddy and Cloudflare.

The code is private. In interviews I show the architecture and the system with sample data. The product site is [comexalta.com](https://comexalta.com).
