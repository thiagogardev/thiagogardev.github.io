---
lang: en
title: "Trip Sound: replace the engine, keep the steering wheel"
description: Case study of the custom management system for Trip Sound Auto Care, a premium car services shop in São Paulo. An off-the-shelf cloud ERP stored the data but could not answer the questions asked at the counter. In three days, an in-house system with the same screen layout the team already knew, tax invoices, inventory, finance, point of sale and a license plate lookup showing the warranty of every service. In production since 2026-12-28, with an app on the App Store and Google Play.
---

# Trip Sound: replace the engine, keep the steering wheel

**Period:** December 2026 to date · **Role:** concept, requirements with the shop, architecture, code, data migration and operations · **Status:** in production since 2026-12-28; app on the [App Store](https://apps.apple.com/br/app/id6851447347) and [Google Play](https://play.google.com/store/apps/details?id=br.com.tripsound.app) since 2026-12-26 · **Updated:** 2026-12-31

> One-sentence summary: the shop had an ERP that stored everything and answered nothing; in three days it got its own system, with the same screen layout the team already used so nobody had to relearn anything, and with the question the counter asks most answered in one field: "what has been done to this car, and what is still under warranty?".

## 1. Context and problem

Trip Sound Auto Care is a premium car services shop in the east side of São Paulo: window films, paint protection film (PPF), audio, multimedia head units, detailing. The shop sells warranty: films and PPF carry long warranty periods, and customers come back to claim them.

The shop ran an off-the-shelf cloud ERP, accessed through remote desktop. It issued invoices, updated stock and had kept the orders since 2020. The problem was not missing features. It was something else:

- **It could not answer the questions asked at the counter.** A customer walks in and asks whether the film is still under warranty. The system had no vehicle record: the license plate was typed into the order notes, in 79% of 6,904 orders. Answering meant opening the sales order screen, setting the date two years back and hunting order by order.
- **It was slow.** Every screen went through remote desktop. The person who runs the shop complained about the slowness.
- **It could not be changed.** A closed product, with no customization and no API. No proper work order; card and instant payments (PIX) only as free text in the notes.
- **The data was locked in.** The contract forbids bots and screen scraping. Leaving required an official path for the data.

And one constraint outweighed all the others: **the people who use the system do not like technology**. Switching ERPs usually costs weeks of training and a drop in productivity at the counter. Handing the team a new system with a different look would trade one problem for another.

## 2. The decision: replace the engine, keep the steering wheel

The promise to the shop was simple: *"show me the screens and functions you use and what you want improved, and I will build the same thing, better, with the same layout"*.

- **The steering wheel stays.** The menus per module, the order of the items, the window with its browse and edit tabs, the field names, the buttons and the keyboard shortcuts (Insert to add an item, F4 for the price list, F2 to F9 at the cash register) follow what the team already did with their eyes closed. Screen layout is not copied like code: I reproduced the arrangement and the shortcuts, never the name, logo, icons or text of the previous product.
- **The engine is new.** Our own database, our own servers, a real vehicle record, warranty per product, tax invoices through an API, an audit trail of everything and help on every screen.

*Every screen in this case study comes from a demo database: customers, plates, cars and amounts are fictitious. The interface is in Portuguese, as the shop uses it.*

![Sales order with the browse and edit tabs, the vehicle record and the service items](../../assets/trip-sound/pedido.png)

*The sales order, which is also the work order. The layout, the tabs and the keys (Insert, Enter, Del, F4) are the ones the team already used; the vehicle record below the plate is new.*

## 3. Results

| Before | After |
|---|---|
| Warranty: open the sales order screen, go two years back and hunt order by order | Type the plate and see everything done to the car, with the warranty end date of each item and its status ("under warranty", "expired") |
| Plate as loose text in the notes | Vehicle record keyed by plate; since 2026-12-08 the vehicle window shows only plate, make, model and year. The old plates were read from the notes during migration |
| Screens through remote desktop | Web system straight in the browser, on a computer or a phone; searches in tens of milliseconds |
| Closed product | A request the shop sends as a WhatsApp voice note becomes a new screen the same day |
| Data locked in by the vendor | 7,977 orders since 2020, with customers, products and purchase invoices, migrated from the official backup |
| Database copy kept on a computer in the shop | Hourly backup off the server, an immutable copy and tested restores |

**In numbers, in the first three days:**

- from the request to the system live in a test environment: **less than one day**;
- **43 commits** and about **37 thousand lines** of TypeScript;
- **sales, inventory, finance, point of sale, HR** and **tax invoices** (NF-e, NFC-e, returns, correction letter, cancellation, number voiding), plus 15 reports with printing and Excel export;
- an in-app manual with **147 topics**: F1 opens the help for the current screen;
- the plate lookup with warranty: **requested by voice note and published the same day**.

**How it was built:** AI agents (Claude Code) wrote the code; I owned the requirements with the shop, the business rules, the architecture decisions and the check of every delivery in the browser before publishing. The same method that rebuilt the group's ERP after the ransomware attack.

![Plate lookup: the typed plate shows the car, the owner and each service with its warranty end date](../../assets/trip-sound/carro-placa.png)

*The counter's question answered in one field: the plate brings up the car, the owner and everything done to it since the first order, with the warranty of each item. Clicking a row opens the order.*

![Sales dashboard with the month's totals, sales per month and the best-selling products](../../assets/trip-sound/painel.png)

*Sales dashboard, the first screen after login.*

**As of 2026-12-31**, the system has 108 commits, about 52 thousand lines of TypeScript and 181 topics in the manual.

What I do not have yet, and the case study will show once I do: timing the same operations before and after. That depends on the shop's daily routine, and it reopens on 2027-01-04, already on the new system.

## 4. Architecture

```mermaid
flowchart LR
  U[Counter, cash register and office<br/>browser, computer or phone] -->|HTTPS| CF[Cloudflare]
  CF --> CA[Caddy<br/>HTTPS, CSP, real IP]
  CA --> APP[Next.js app<br/>screens and business rules]
  APP --> DB[(Postgres<br/>internal network only)]
  APP --> F[Focus NFe<br/>invoice API] --> S[SEFAZ<br/>tax authority]
  DB --> B1[Daily backup<br/>30 days]
  DB --> B2[Hourly copy<br/>outside the main cloud]
  B2 --> B3[Immutable B2<br/>and encrypted copies]
```

- **Next.js 16, React 19 and TypeScript:** light server-rendered screens and actions that validate and write in a single transaction.
- **Drizzle ORM with two databases behind the same API:** embedded PGlite in development (nothing to install) and Postgres 16 in production.
- **Focus NFe** for NF-e and NFC-e, with the XML and the printed invoice (DANFE) built by us.
- **Docker Compose on Oracle Cloud in São Paulo**, the same infrastructure behind the group's other systems, with the same backup and recovery scheme ([infrastructure case](infraestrutura.md)).

## 5. Engineering decisions

- **The sales order is the work order and updates stock by the difference.** The shop opens the order when the car arrives and keeps adding what it does. On every save the system compares the items before and after and posts only the difference; deleting the order returns everything. This also holds for the migrated orders.
- **Warranty per product, with the group as the default.** Each product or product group has a warranty in months. The lookup adds the months to the service date. A film's warranty is entered once, on the group, and applies to all films.

  ![Product groups with the Warranty (months) column](../../assets/trip-sound/grupos-garantia.png)

  *A warranty entered once on the group applies to every product in it; a product can have its own.*

- **Plates recognized in free text.** A recognizer for both the old Brazilian plate format and the Mercosur one read years of order notes and created the vehicles linked to their customers. The same recognizer powers the search: staff type the plate however it comes.
- **Nothing is saved twice.** A double click, a repeated key or a slow connection resending does not duplicate an order, a sale or a stock movement: every submission carries a unique key, and a repeat returns the result already saved.
- **Migration through official channels only.** The data came from the official database backup the system itself produces, restored on a throwaway server. The migration script can run as many times as needed; at cutover it ran one last time with that day's backup.
- **A manual inside the system.** For people who do not like technology, help has to be where the question comes up: F1 on any screen opens that screen's topic, with the steps, the fields, the rules and what the screen does not do.

  ![System manual with search and topics per module](../../assets/trip-sound/ajuda.png)

  *The whole manual, with search. Writing the help screen by screen also found defects before the team did.*

- **Security without friction.** Login with a password and a 6-digit code from an authenticator app, and an audit trail of every save and every login. So the friction would not turn into complaints, the "keep me signed in on this computer for 30 days" option shipped the same day it was requested.
- **No half cutover.** Because a sale updates stock, the two systems cannot run in parallel. The cutover happened at once, while the shop was closed for the holidays: last backup, rehearsal, migration and checks ([section 7](#7-the-production-cutover)).

## 6. Lessons

- **The pain that sells is not the feature list.** The old system had almost everything. What it lacked was an answer to the counter's question. One well-built plate field is worth more than ten modules.
- **A familiar interface is a requirement, not a detail.** For people who do not like technology, the cost of relearning outweighs the gain of any new screen. Keeping the screen layout took training out of the equation.
- **Messy data from the past has value.** The plate typed by hand into the notes looked like noise. Read carefully, it became the history of every car since 2020.
- **Writing documentation finds defects.** While writing the technical documentation, two things turned up that the code did not do the way the text said. They were taken out of the text and went onto the fix list.

## 7. The production cutover

The cutover took place on 2026-12-28, during the shop's holiday break, in the order the risk called for:

1. **Rehearse before writing.** That day's backup was restored on a throwaway server, and the migration ran first on a copy of the production database.
2. **Check against the source.** Orders, total sales, purchase invoices and stock balance had to match the old system. They did: 7,977 orders and 2,299 purchase invoices on both sides, with the same total.
3. **Back up the database, and only then write.** The final data went in at 1:05 pm.
4. **Tax invoices last.** As long as no invoice was legally valid, there was a way back. Real invoicing was switched on at 1:14 pm, continuing the old system's numbering.

The system is ready to issue invoices, but the first real one has not gone out yet: it comes with the first sale, when the shop reopens.

## 8. The app

The shop also works away from the counter, and customers want to ask for a quote without calling. The app serves both: first line of code on 2026-12-23, released on the [App Store](https://apps.apple.com/br/app/id6851447347) and [Google Play](https://play.google.com/store/apps/details?id=br.com.tripsound.app) on 2026-12-26, for iPhone, iPad and Android. It is available in Brazil, in Portuguese.

![Trip Sound app screens: home, services, one service and the quote request](../../assets/trip-sound/app.jpg)

*The customer app, as shown on the stores.*

- **For customers:** the services, the shop and a quote request with photos of the car, with no account needed.
- **For the team:** with the same login and 6-digit code as the system, the incoming requests, the quotes and the sales order, on the road or in the workshop.
- **One codebase.** Expo and React Native for all three devices. The app talks to the system through its own API, and the business rules stay on the server, in one place.
- **Customer records protected.** Store reviewers sign in to a demo that never queries the shop's database.

In testing for version 1.1: phone notifications, vehicle check-in with photos and signature, the workshop schedule, quote approval by the customer and the history of their own car.

## 9. Updates on 2026-12-08

- **Records for the old cars:** 5,230 vehicle records filled with the model (most also with make and color) from the notes on old orders, without overwriting what was already filled in.
- **Desktop app:** the system also opens in its own Windows app, downloadable from the shop's website.
- **PIX at the point of sale:** a counter sale paid by PIX (Brazil's instant payment) comes in already settled in the bank account registered in the system.
- **No sale without stock:** a product with no balance cannot go into a sales order or the point of sale.
- **Inventory like the old system:** product records in the same 9 tabs, stock locations, product adjustment and the inventory reports.

## 10. Next steps

- Timing the same operations before and after, with the shop open.
- Following the first NF-e and NFC-e invoices in production.
- NFS-e, the service invoice, which is still issued outside the system.
- Version 1.1 of the app on the stores.
- Entering the warranty periods per product group, with the shop.
- The old system's financial data, which sits in a separate database and has not been migrated yet.
