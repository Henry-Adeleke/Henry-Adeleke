# Hi, I'm Henry Adeleke

**AI Product & Engineering Leader · Full-Stack & Mobile Engineer**

I design products and build them end to end: requirements, architecture, code, payments, AI and deployment. Then I run them in production.

In 2026 I personally built two large production platforms: about **494,000 lines of code**, **1,100+ API endpoints**, **244 database models and tables**, **3 mobile apps** and **1,800+ commits**. Before that, I led product on a government revenue platform that has processed **₦6B+ (about $4M)** across **4M+ transactions**.

Based in Nigeria · Open to remote roles (US, UK, EU hours) · [Portfolio](https://henry-adeleke.github.io) · [LinkedIn](https://linkedin.com/in/henryadeleke) · henrysolomon50@gmail.com

> These platforms belong to clients, so their code is private. This page summarises what I built. For the full technical write-ups (architecture, data models, workflows, AI design and engineering decisions), read the case studies:
>
> 📘 **[Enterprise operating system case study](https://github.com/Henry-Adeleke/enterprise-operating-system-case-study)** · 📗 **[Commerce, logistics and AI platform case study](https://github.com/Henry-Adeleke/commerce-logistics-platform-case-study)**
>
> 💻 **Public code:** [wallet-payouts-api](https://github.com/Henry-Adeleke/wallet-payouts-api): double-entry ledger, idempotent payouts, signed webhooks and reconciliation in TypeScript, with 39 tests and CI.

---

## Projects at a glance

| | Enterprise operating system | Commerce, logistics and AI platform | Government revenue platform |
| --- | --- | --- | --- |
| **My role** | Product owner, architect, main engineer | Product owner, architect, lead engineer | Founding PM, then Head of Product & Platform |
| **Code** | 287,000 lines · 807 of 827 commits | 207,000 lines · 1,025 of 1,206 commits | Product leadership |
| **API** | 47 modules · 277 route files · 440 endpoints | 45 route groups · 702 endpoints | Bank-grade integrations |
| **Data** | 171 data models | 73 tables | 4M+ transactions |
| **Apps** | Web dashboard, staff portal, 2 Flutter apps, kiosks | Storefront, back office (100+ screens), driver app, POS | Web, agent and merchant channels |
| **Stack** | Next.js, TypeScript, Fastify, Prisma, PostgreSQL, Redis, Flutter, n8n | React, Express, PostgreSQL, Socket.io, n8n, Gemini | Access, Keystone, GTBank, Monnify, Paystack |

---

## 1. Enterprise operating system for a multi-subsidiary group

➡️ **[Read the full case study](https://github.com/Henry-Adeleke/enterprise-operating-system-case-study)**

**The problem:** a group of companies ran money, people and work across spreadsheets, chats and separate tools. There was no single view, approvals were slow, and little could be audited.

**What I built:** one operating system for the whole group. It covers finance, wallets and payouts, payroll, procurement, HR, biometric attendance, project and product management, operations and internal communication, across web, mobile and kiosk. An AI layer lets the managing director ask questions and prepare actions by text or voice, with a human approving every change.

```mermaid
flowchart LR
    W[Web dashboard and<br/>staff portal - Next.js] --> API
    S[Staff app<br/>Flutter] --> API
    G[Executive AI app<br/>Flutter, voice] --> API
    K[Attendance kiosks<br/>face, QR, geofence] --> API
    N[n8n AI agent] -- signed delegation --> API
    API[Fastify API<br/>47 modules, 440 endpoints] --> DB[(PostgreSQL<br/>171 Prisma models)]
    API --> Q[Redis / BullMQ<br/>workers and schedules]
    Q --> M[Monnify<br/>payouts, bank checks]
    M -- HMAC webhooks --> API
    API <--> B[WhatsApp · Slack · email<br/>· push notifications]
```

<details>
<summary><b>AI infrastructure: the backend is the AI layer</b></summary>

- The intelligence runs in **n8n**. The backend exposes **20 tool APIs** covering finance, cash forecasting, payroll, HR and leave, attendance, approvals, budgets, wallets, vendors, intercompany notes, policies, tasks, messages, subsidiaries and analytics.
- The agent can prepare **12 kinds of action**: approvals, payment records, salary changes, budget moves, staff and vendor approvals, deadline extensions, treasury accounts, accountability clearances, intercompany notes and emergency overrides. Each is **staged**, needs human confirmation, and can be cancelled, verified or retried.
- **Short-lived signed delegation tokens** tie the agent to one user, conversation and workspace. Scope can narrow but never widen, and the agent can never approve money or withdraw funds by itself.
- **AI governance:** per-account AI access policies in a control centre; prompt-injection defence that treats documents and screen text as untrusted data.
- **AI experience:** conversation memory and history, "click to ask" on any screen, ambient copilot bar, AI KPI cards and charts, quick prompts, an AI financial manager drawer, and a **daily executive briefing**.
- **Voice:** the executive mobile app speaks replies aloud through native text-to-speech.
</details>

<details>
<summary><b>Financial management</b></summary>

- **Fund requests:** staff and senior staff requisitions, per-request chat, approval policies with multi-step approvals, disputes and an **emergency override** path.
- **Disbursements:** assignment, recording, recipient confirmation and payment verification, with receipts and payment evidence.
- **Accountability:** staff must account for funds with evidence; overdue cases trigger follow-ups, tracked against SLAs.
- **Budgets** with lines and cost allocations, **recurring commitments** with auto-pay policies, **treasury**, **cash-flow forecasting** and financial analytics.
- **Accounting workspace** and a **report studio** with exports, including salary and withdrawal tracking.
- **Intercompany:** automatic debit and credit notes between subsidiaries, a reconciliation matrix and settlement.
</details>

<details>
<summary><b>Wallet system and payouts</b></summary>

- **Double-entry ledger** in integer kobo: every movement is a journal with balanced entries.
- One central funding pool split into **funded budget envelopes** per subsidiary, release proposals, credit lots and **staff wallets**.
- Staff withdraw only approved funds to verified banks; withdrawal plans, transaction challenges and approval credentials protect each step.
- **Vendor payments** after bank verification and 3-way matching; **project fund returns**; offline staff payroll with bank verification.
- Live balance checks against the provider, a reconciliation issues queue, and a background worker that runs payouts safely.
</details>

<details>
<summary><b>Financial institution integration</b></summary>

- Monnify transfers for staff withdrawals, payroll and vendor payments, plus **bank account verification** and a bank directory.
- Every payout uses an **idempotency key**, so a retry can never pay twice.
- Webhooks verified with **HMAC-SHA512** and timing-safe comparison, including transfer validation.
- Automatic **reconciliation**, balance observations, and a manager-approved **retry flow** for failed payroll transfers.
- Transfer fees come from a separate funded reserve.
</details>

<details>
<summary><b>Payroll</b></summary>

- Payroll periods and batches, items and allocations, deductions and adjustments, **staff loans**, and salary change proposals.
- Prepare, sign off (including from the executive mobile app), release and record, paying **exact net pay** and blocking duplicate salary payments.
- Payslips, "my payments" for staff, payday reminders and weekly deduction summaries.
</details>

<details>
<summary><b>Procurement and vendors</b></summary>

- Vendor registry with bank verification, vendor invoices, **goods-received notes** and **3-way matching** before payment.
- Vendor approval, matching verification and direct vendor payouts.
</details>

<details>
<summary><b>HR</b></summary>

- Staff directory and dossiers, self-service registration and onboarding, invitations, profile update requests and department management.
- **Recruitment:** vacancies and applicants. **Performance:** KPIs, review cycles, evaluations, staff goals and improvement plans.
- **Employee relations:** disciplinary cases and grievances. **Leave**, holidays and HR request tickets.
- Employment and compensation agreements, document templates and employee documents, training courses and assignments.
- **Digital staff ID cards** with level-based designs, on web and mobile.
- HR reports and configuration.
</details>

<details>
<summary><b>Biometric and location-based attendance</b></summary>

- **Face recognition:** staff enrol their face; kiosks recognise them in the browser with **MediaPipe**. HR manages a face registry.
- **QR stations**, mobile QR scanning and **geofenced clock-in**, which checks the staff member is within a set radius of the station.
- Kiosk sessions and access control, a downloadable kiosk launcher, work schedules and attendance policies.
- **Automatic lateness deductions**, timesheets, monthly attendance views, daily digests and an executive attendance radar.
</details>

<details>
<summary><b>Project management system (about 39,000 lines)</b></summary>

- **Methodologies:** separate Scrum, Kanban, Waterfall and Hybrid workspaces, a Jira-style board and issue panel, and methodology reports.
- **Planning:** portfolios, goals, milestones, sprints and cycles, work items, dependencies, timelines and **recursive sub-project roll-ups**.
- **Governance:** RAID log, risks, decisions, approvals, change requests and status updates.
- **Delivery:** releases, test cases, issue templates, intake forms, SLA rules and **automation rules**.
- **People:** teams, workload rebalancing, timesheets, staff handovers and a secure **handover vault** for credentials.
- **Collaboration:** **Slack-style team chat channels**, comments, subscriptions, inbox triage, saved views, labels, a command palette and an activity log.
- **Access:** custom admin profiles with **17 permission categories**, scoped per subsidiary.
</details>

<details>
<summary><b>Product and innovation management</b></summary>

- Product portfolios, memberships, OKRs (goals and key results).
- Discovery: idea and opportunity pipeline, customer feedback insights and research records.
- Delivery: features, roadmaps, **versioned PRDs**, design artefacts, experiments, releases and launch checklists.
- Governance: metrics snapshots, budgets, risks, decision log, approvals and comments.
- A **brainstorming canvas** with objects, connectors and snapshots, plus a staff innovation portal.
</details>

<details>
<summary><b>Operations management</b></summary>

- Sites and service definitions, **work orders**, dispatch assignments, work logs and approval decisions.
- SOP documents, inspections, incidents, shift handovers and assets.
- **Stock** and stock movements, **fleet** vehicles and logs, reconciliation runs and exceptions.
- Operations automation rules, analytics and an **AI operations brief**.
</details>

<details>
<summary><b>Communication and notifications</b></summary>

- In-app staff-to-admin chat with push toasts, request chat and company announcements.
- **Notification bridge** to **WhatsApp, Slack and email**, with webhooks for incoming messages.
- Mobile push notifications, a notification centre and a **notification policy matrix** controlling who hears about what.
- Scheduled jobs: morning digest, attendance digest, payday reminders and funding alerts, with a delivery outbox.
</details>

<details>
<summary><b>Control centre, security and platform</b></summary>

- **Enterprise control centre:** admin onboarding, custom admin builder, AI access control, fund approval policy, wallet approval security, staff app modules and notification matrix.
- **Authentication:** password, magic link, password reset, email verification, session management and **device biometrics** on mobile.
- Strict **3-role model** (Super Admin, Group MD, Staff) enforced in the API; organisation scoping across subsidiaries; rate limiting and a security audit trail.
- **Mobile release management:** version checks, forced upgrades and app download gating.
- File storage and uploads, full audit events, settings and multi-subsidiary theming.
- Next.js, TypeScript, Fastify, Prisma, PostgreSQL, Redis and BullMQ, Sentry and Pino. Docker on a VPS behind Traefik; GitHub Actions runs type checks, tests and builds.
</details>

<details>
<summary><b>Mobile apps (Flutter)</b></summary>

- **Staff app:** registration and onboarding, biometric sign-in, wallet and withdrawals, fund requests with chat, attendance scanning and monthly records, HR hub and directory, digital ID card, projects, operations, innovation and admin chat.
- **Executive AI app:** AI chat with streaming replies and action cards, a voice screen, executive dashboard, payroll sign-off, disbursements console, wallet funding, vendor registry, accountability console with SLA gauge, intercompany notes, emergency overrides, staff management, attendance radar and treasury charts.
</details>

---

## 2. Commerce, logistics and AI platform for a food business

➡️ **[Read the full case study](https://github.com/Henry-Adeleke/commerce-logistics-platform-case-study)**

**The problem:** a farm-produce business needed to sell online and in store, run warehouses and suppliers, deliver to customers' doors, and keep payments, stock and driver pay in balance.

**What I built:** a full commerce operation on one API: customer storefront, a back office with 100+ screens, point of sale, a driver app, automatic dispatch, several payment channels and a set of AI features for customers and managers.

```mermaid
flowchart LR
    C[Customer storefront<br/>React] --> API
    A[Back office<br/>React, 100+ screens] --> API
    P[Point of sale] --> API
    D[Driver app] --> API
    API[Express API<br/>702 endpoints] --> DB[(PostgreSQL<br/>Supabase, 73 tables)]
    API <--> S[Socket.io<br/>live tracking, chat]
    API --> PAY[Paystack · Monnify<br/>Moniepoint POS]
    API --> AI[Gemini · n8n<br/>AI services]
    API --> R[OSRM routing]
```

<details>
<summary><b>Customer storefront</b></summary>

- Landing page, onboarding, product catalogue and detail, cart, checkout and order confirmation.
- Order history and detail, **live order tracking**, returns, wishlist, saved addresses and a **customer wallet**.
- Google sign-in, email verification, **payment recovery** for failed checkouts, and customer support chat.
- Issue reporting with refund, replacement or no-action outcomes, activity timeline and SMS updates.
- **Public document verification:** anyone can check that an invoice, receipt, order, POS slip or waybill is genuine.
</details>

<details>
<summary><b>Back office: sales, customers and products</b></summary>

- **Sales hub**, orders, order detail, invoices, refunds and returns, with dispute resolution.
- **Customers:** list and detail, customer intelligence, **loyalty points**, broadcasts, messages and conversations.
- **Products:** catalogue with SKU generation, categories and sub-categories, brands, units, warranties, reviews, **barcode** generation, bulk export and catalogue sync.
- Coupons, multi-currency, tax and invoice settings.
</details>

<details>
<summary><b>Back office: inventory, warehouses and purchasing</b></summary>

- **Stock:** stock in and out, adjustments, transfers, **debulking**, **batch management**, stock valuation, alerts and lost items.
- **Warehouses** and physical stores.
- **Suppliers:** records, balances and payments.
- **Purchasing:** purchase orders, purchase payments, purchase returns and a purchase schedule calendar.
- Product demand telemetry and demand views.
</details>

<details>
<summary><b>Point of sale</b></summary>

- In-store POS with sessions, sales, held orders and staff profiles.
- **Moniepoint POS terminals** integrated through signed webhooks.
</details>

<details>
<summary><b>Dispatch, fleet and delivery</b></summary>

- **Delivery zones** with their own batch radius and order limits.
- **Automatic dispatch** batches nearby orders and assigns drivers, using **database row locks** so a driver can't be over-filled; staff are alerted when no driver is free.
- Driver dispatch console, auto-assign telemetry, **fleet command**, active deliveries and a live **delivery map**.
- Real road routes via **OSRM** with a straight-line fallback, and navigation links for drivers.
- **Driver app:** onboarding and registration, login, workflow, live location, notifications, feedback and statements.
</details>

<details>
<summary><b>Payments, wallets and finance</b></summary>

- **Paystack** checkout and refunds; **customer wallets** and **driver wallets** with dashboards.
- **Driver commissions** and **scheduled payouts** through Monnify, following company rules on thresholds and timing.
- Bank accounts, money transfers, income and transactions, and **webhook reconciliation**.
- Reports: finance, sales, inventory, purchases, suppliers and customers.
</details>

<details>
<summary><b>Staff and administration</b></summary>

- Staff records, **roles and permissions**, schedules, holidays, attendance and **payroll**.
- Team onboarding, manager settings, a calendar, email, internal chat and a system audit log.
- **Mobile app release management** for the customer and driver apps.
</details>

<details>
<summary><b>AI features</b></summary>

- **Cooking and shopping assistant:** suggests meals and recipes, follows **dietary and allergy rules** and substitutions, and **adds ingredients to the cart** through an n8n workflow. Managers configure rules, meals, meal associations and recipe stock gaps.
- **Visual product scan**, personalised recommendations, frequently-bought-together and **semantic search**.
- **Dynamic pricing, fraud checks, demand forecasting** and inventory alerts for managers.
- **Order-aware support chatbot** for customers and drivers, using live order details.
- AI user context and memory, admin AI conversations and an **AI audit trail**.
- Every AI feature has a fallback, so the shop keeps running if the AI service is down.
</details>

<details>
<summary><b>Quality and security</b></summary>

- JWT authentication with refresh tokens, role-based access, rate limiting, Helmet and Zod validation.
- Audit logs for admin and AI actions; archive-only deletes so records are never lost.
- Swagger API documentation, architecture map, database reference, API specifications, a master testing manual and test checklists.
- Separate deployments for the storefront, back office and API behind Nginx.
</details>

---

## 3. Government revenue collection platform

**The problem:** state revenue was collected manually across fragmented channels, with heavy leakage and little visibility.

**What I did:** designed the platform from a blank page as founding product manager, then led product and platform as Head of Product.

- **₦6B+ (about $4M) processed** across **4M+ transactions** in one state.
- Grew a network from zero to **7,000+ agents and merchants** through incentive design and field training.
- **45% better revenue capture accuracy** through product controls, instrumentation and leakage detection.
- Bank-grade integrations with **Access Bank, Keystone Bank, GTBank, Monnify and Paystack**.
- Extended to a **second state (18 LGAs, 16 revenue modules)** on the same product core, without a rebuild.
- Covered enumeration, billing, collection, reconciliation and enforcement.

---

## Tech stack

| Area | Tools |
| --- | --- |
| Languages | TypeScript, JavaScript, Python, Dart, SQL |
| Web and mobile | React, Next.js, Vite, Tailwind CSS, Flutter |
| Back end | Node.js, Express, Fastify, REST, Socket.io, Zod |
| Data | PostgreSQL, Prisma, Supabase, Redis, BullMQ |
| DevOps | Docker, Nginx, Traefik, GitHub Actions, Cloudflare, Sentry |
| AI | AI agents and tool calling, n8n, Claude, OpenAI and Gemini APIs, MediaPipe |
| Payments | Monnify, Paystack, Moniepoint, wallets, ledgers, reconciliation |
| Messaging | WhatsApp, Slack, email, SMS, push notifications |
| Product | Discovery, PRDs, roadmaps, OKRs, Jira, Linear, Notion, Figma, Mixpanel |

---

## How I work

Every system above runs in production, with real money and real users. The engineering choices that keep it safe (double-entry ledgers, idempotent payouts, signed webhooks, database locks, signed AI delegation, CI checks) are decisions I made and can explain line by line.

- **Plan first:** written specification, data model and test checklist before code.
- **I lead engineering through AI coding agents:** I write the specifications and architecture, set the rules, and review, test and own every change.
- **Safety where money moves:** idempotency, signed webhooks, double-entry ledgers, audit trails and human approval.
- **Real users first:** field research with agents, staff and customers shapes what gets built.
- **Document as I build:** every platform ships with architecture, API and testing documentation.
