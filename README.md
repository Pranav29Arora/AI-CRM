# AI-CRM — Intelligent B2B Sales Intelligence & Profit-Aware Negotiation Platform

> **AI-CRM** is a cloud-native customer relationship management platform engineered for wholesale distributors and retail merchants. It automates high-velocity sales conversations on channels like WhatsApp while enforcing **deterministic, zero-hallucination pricing guardrails** that eliminate margin leakage on loss-making deals.

[![React 18](https://img.shields.io/badge/Frontend-React_18_%7C_Vite_6-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Node.js 18](https://img.shields.io/badge/Backend-Node.js_18_%7C_Express_4-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Firebase Auth](https://img.shields.io/badge/Identity-Firebase_Auth_v10-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com/)
[![Google Cloud Firestore](https://img.shields.io/badge/Database-Cloud_Firestore-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com/docs/firestore)
[![Google Gemini AI](https://img.shields.io/badge/AI_Copilot-Google_Gemini-4285F4?logo=google&logoColor=white)](https://deepmind.google/technologies/gemini/)
[![Tailwind CSS](https://img.shields.io/badge/Styling-Tailwind_CSS_v3.4-38B2AC?logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)

---

## 📑 Table of Contents
- [System Overview & Architectural Thesis](#system-overview--architectural-thesis)
- [Quick Start Guide](#quick-start-guide)
- [Demo Credentials](#demo-credentials)
- [Core Features & Verified Workflows](#core-features--verified-workflows)
  - [1. WhatsApp Hub Desk & Conversational Intelligence](#1-whatsapp-hub-desk--conversational-intelligence)
  - [2. Rule-Bound Deal Negotiation Desk](#2-rule-bound-deal-negotiation-desk)
  - [3. Dual Deal Lifecycle: Closed Won vs. Deal Rejected](#3-dual-deal-lifecycle-closed-won-vs-deal-rejected)
  - [4. Customer Master Records](#4-customer-master-records)
  - [5. Product Catalog & Pricing Ladder](#5-product-catalog--pricing-ladder)
  - [6. Executive Dashboard & Live Analytics](#6-executive-dashboard--live-analytics)
  - [7. SaaS Landing Page](#7-saas-landing-page)
- [Mathematical Pricing Safeguard Model](#mathematical-pricing-safeguard-model)
- [Technology Stack](#technology-stack)
- [REST API Reference](#rest-api-reference)
- [Academic IEEE Project Report](#academic-ieee-project-report)

---

## System Overview & Architectural Thesis

In wholesale distribution, operating margins typically range between 6% and 18%. Negotiating informal orders on instant messaging channels like WhatsApp often results in **margin leakage**, as sales representatives concede unapproved discounts under conversational pressure. 

Furthermore, deploying pure generative Large Language Models (LLMs) to negotiate commercial deals introduces severe financial risks: when pushed by aggressive buyers, unconstrained LLMs tend to agree simply to be helpful, hallucinating sub-cost quotes.

**AI-CRM solves this through strict architectural decoupling:**
- **Conversational Copilot (Google Gemini)**: Synthesizes persuasive, culturally authentic B2B dialogue across varied negotiation tones (*Relationship*, *Assertive*, *Urgent*, *Hinglish*).
- **Deterministic Transactional Authority (Backend Engine)**: Executes immutable mathematical rules in $<5\text{ms}$. Quotes are strictly prevented from breaching the wholesale cost floor, guaranteeing **100% margin preservation and zero financial hallucinations**.

```
+-----------------------------------------------------------------------------------+
|                        TIER 1: PRESENTATION LAYER (React 18 + Vite)               |
|  - SaaS Landing Page       - Deal Desk (NegotiationPage)   - WhatsApp Hub         |
|  - Customer Master Records - Product Catalog CRUD          - Margin Guard HUD     |
+-----------------------------------------------------------------------------------+
                                         │
                         (Cryptographic OIDC Bearer Tokens / HTTPS)
                                         ▼
+-----------------------------------------------------------------------------------+
|                    TIER 2: APPLICATION SERVICES (Node.js / Express)               |
|  - Security & Auth Interceptor        - Deterministic Margin Guardrail Engine     |
|  - Multi-Turn Intent Classifier       - Dual Deal Lifecycle Manager (Won/Reject)  |
|  - Background Reminder Heartbeat      - Local Disk JSON Storage Layer             |
+-----------------------------------------------------------------------------------+
                                         │
                         (Server-Side Cloud SDK / TLS REST Calls)
                                         ▼
+-----------------------------------------------------------------------------------+
|                     TIER 3: DATA PERSISTENCE AND AI INTELLIGENCE                  |
|  - Google Firebase Auth (JWT / OIDC)  - Google Cloud Firestore (NoSQL Sync)       |
|  - Google Gemini Generative AI        - Local Transactional Cache (db_local.json) |
+-----------------------------------------------------------------------------------+
```

---

## Quick Start Guide

### Prerequisites
- **Node.js**: v18.0.0 or higher
- **npm**: v9.0.0 or higher

### Running Locally

```bash
# 1. Clone the repository
git clone https://github.com/Pranav29Arora/AI-CRM.git
cd AI-CRM

# 2. Start the Backend API (Port 5001)
cd backend
npm install
npm run dev

# 3. In a new terminal tab, start the Frontend UI (Port 3000 / 5173)
cd ../frontend
npm install
npm run dev
```

- **Frontend Application**: [http://localhost:3000](http://localhost:3000)
- **Backend API Server**: [http://localhost:5001](http://localhost:5001)
- **API Health Check**: [http://localhost:5001/api/health](http://localhost:5001/api/health)

---

## Demo Credentials

You can sign up with any email or click the **"1-Click Auto-Fill Demo Credentials"** button on the Login page:

| Field | Value |
|---|---|
| **Email** | `demo@aicrm.com` (or `director@wholesale.com`) |
| **Password** | `demo123` |
| **Role** | Wholesale & Retail Director |
| **Company** | Apex Wholesale Enterprises |

*The authentication layer uses Google Firebase Authentication with cryptographic JWTs, automatic token renewal on HTTP 401, and declarative route protection.*

---

## Core Features & Verified Workflows

### 1. WhatsApp Hub Desk & Conversational Intelligence (`/conversations`)
- **Activity-Based Chronological Sorting**: Conversations automatically sort by latest interaction ($\tau(c)$). Threads elevate dynamically to `#1` on incoming or sent messages.
- **Real-Time Search & Filter Pills**: Instantly toggle between `All`, `Unread`, `🏆 Deals Won`, and `❌ Rejected`.
- **Multi-Turn Intent Classifier**:
  - `PRICE_NEGOTIATION`: Extracts exact offer amounts from conversational text.
  - `BUYER_REFUSAL`: Detects refusal phrases (*"no"*, *"cancel"*, *"nahi chahiye"*, *"won't buy"*) and triggers graceful auto-rejection.
  - `DEAL_ACCEPTANCE`: Recognizes closing phrases (*"deal done"*, *"lock it in"*, *"bhejo invoice"*) to finalize conversions.
  - `COMPETITOR_PRESSURE`, `SHIPPING_REQUEST`, and `PAYMENT_TERMS`.
- **Reverse Escalation Prevention**: Ensures AI counter-offers never exceed an earlier distributor quotation in the same thread.
- **WhatsApp Simulation Sandbox**: Inbound message simulator allowing evaluators to inject buyer inquiries with realistic delivery badges.

### 2. Rule-Bound Deal Negotiation Desk (`/negotiations`)
- **Auto-Fill from Customer Budget**: Selecting an account automatically populates the customer's recorded budget into the offer box, avoiding manual data entry mistakes.
- **Multi-Round Concession Strategy**:
  - **Round 1**: Anchors firmly at the exact target catalog rate ($T_i$) before conceding discounts.
  - **Round 2–3**: Concedes minimally within the authorized corridor, retaining $\ge 58\%$ of the surplus for the distributor.
  - **Round 4+**: Approves deal once customer has proven firm volume commitment.
- **4 AI Counter-Strategy Tones**:
  - 🤝 **Relationship**: Warm, partnership-focused B2B tone emphasizing repeat volume.
  - 🛡️ **Assertive**: Firm stance on quality, margin, and official factory warranty.
  - ⚡ **Urgent**: Focus on immediate warehouse dispatch and limited batch allocations.
  - 🇮🇳 **Hinglish**: Authentic Indian wholesale trade idiom (*"Namaste ji"*, GST input credit, trade guarantees).
- **Instant Local Evaluation**: Zero-delay local calculations compute margins and boundaries in 0ms while Gemini generates conversational replies asynchronously.

### 3. Dual Deal Lifecycle: Closed Won vs. Deal Rejected
Unlike legacy CRM tools that only record successful deals, AI-CRM maintains full dual-lifecycle auditing across all accounts:
- **🏆 Closed Won (`recordClosedWonDeal`)**:
  - Triggered on mutual agreement where $P_{\text{offer}} \ge F_i$.
  - Locks realized gross profit, records margin percentages, updates lead status, and issues pro-forma invoices.
  - Celebratory gold/emerald badge displayed in WhatsApp Hub, Customer Master, and Dashboard.
- **❌ Deal Rejected (`recordRejectedDeal`)**:
  - Triggered when an offer breaches the floor ($P_{\text{offer}} < F_i$) or when a buyer refuses terms.
  - Enforces the **Zero-Margin-Leak Guardrail**, preventing loss-making sales.
  - Logs the defended margin in the audit ledger, sets lead status to `Deal Rejected`, and displays the rose shield alert banner.
  - Direct **"Reject Deal"** button available in the chat workspace.

### 4. Customer Master Records (`/customers`)
- Complete lead directory with contact information, WhatsApp handles, credit limits, and budgets.
- Displays interested products, requested quantities, and historical negotiation round counts.
- Summary cards highlighting recent *Closed Won* deal details or *Deal Rejected (Margin Protected)* logs.
- Direct 1-click action triggers: **"Negotiate"**, **"WhatsApp"**, and **"Follow-up"**.

### 5. Product Catalog & Pricing Ladder (`/products`)
- Search by SKU or product title, filter by category.
- Full CRUD operations with server-side validation enforcing the financial invariant:
  $$\text{Cost Price } (C_i) < \text{Absolute Lower Limit } (F_i) \le \text{Preferred Minimum } (M_i) \le \text{Target Price } (T_i)$$
- Real-time interactive Pricing Ladder visualizer showing margin yields across all four pricing tiers.

### 6. Executive Dashboard & Live Analytics (`/dashboard`)
- 8 real-time KPI metrics: Total Accounts, Catalog Products, Active Leads, Pending Reminders, Realized Revenue, Realized Gross Profit, Completed Deals, Conversion Rate.
- Recharts visualizations: Revenue vs. Profit Area/Bar trends and Category inventory distribution.
- Upcoming follow-up task queue with 1-click completion toggles.

### 7. SaaS Landing Page (`/`)
- Modern dark-mode glassmorphic interface with interactive Pricing Guardrail simulator.
- Feature breakdowns, customer testimonials, interactive FAQ accordion, and immediate login entry.

---

## Mathematical Pricing Safeguard Model

Every inventory item $i$ is defined by the financial quadruple:
$$P_i = (C_i, F_i, M_i, T_i)$$

For an offer $P_{\text{offer}}$ and quantity $Q$:
- **Gross Profit**: $G(P_{\text{offer}}, Q) = (P_{\text{offer}} - C_i) \cdot Q$
- **Gross Margin**: $\mu(P_{\text{offer}}) = \left(\frac{P_{\text{offer}} - C_i}{P_{\text{offer}}}\right) \times 100\%$

### Tri-State Decision Function
$$A(P_{\text{offer}}) = \begin{cases}
\text{REJECT}, & \text{if } P_{\text{offer}} < F_i \quad \text{(Floor Violation: strictly blocked)} \\
\text{COUNTER}, & \text{if } F_i \le P_{\text{offer}} < M_i \quad \text{(Concession corridor: counter calculated)} \\
\text{ACCEPT}, & \text{if } P_{\text{offer}} \ge M_i \quad \text{(Viable commercial threshold: approved)}
\end{cases}$$

### Concession Formulation with Wholesale Rounding
When $A(P_{\text{offer}}) = \text{COUNTER}$:
$$P_{\text{counter}} = \max\left(F_i, \; \left\lfloor \frac{P_{\text{offer}} + 2 M_i}{300} \right\rceil \times 100\right)$$
- **Asymmetric Weighting**: Tethers two-thirds of the pricing anchor to $M_i$, preventing rapid discount collapse.
- **Wholesale Rounding**: Rounds counter-offers to clean hundred-rupee values (e.g., ₹23,500 instead of ₹23,487).

---

## Technology Stack

| Tier | Technologies | Purpose |
|---|---|---|
| **Frontend** | React 18, Vite 6, Tailwind CSS v3.4 | Ultra-responsive SPA with sub-second HMR builds and dark-mode data density |
| **Icons & Charts** | Lucide React, Recharts | High-density data dashboards and interactive financial visualizations |
| **Routing & State** | React Router v6, React Context API | Declarative route guards (`ProtectedRoute`, `PublicOnlyRoute`), persistent session stores |
| **Backend Runtime** | Node.js 18 LTS, Express.js 4 | Asynchronous non-blocking REST API with modular controllers and routers |
| **Authentication** | Google Firebase Auth v10 | Cryptographically signed OIDC JWTs with client-side 401 refresh interceptors |
| **Cloud Database** | Google Cloud Firestore | Distributed NoSQL multi-collection document synchronization |
| **Local Cache** | Local JSON Disk Storage (`db_local.json`) | Transactional local fallback guaranteeing 100% offline uptime and $<2\text{ms}$ queries |
| **AI Copilot** | Google Gemini API (`@google/generative-ai`) | Culturally authentic B2B negotiation dialogue, intent parsing, and structured JSON generation |
| **Task Daemon** | `node-cron` Heartbeat Worker | Autonomous background scanner for 48-hour follow-up quote reminders |

---

## REST API Reference

### Authentication (`/api/auth`)
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/login` | Authenticate user credentials and return Firebase session token |
| `POST` | `/api/auth/signup` | Register new distributor account |
| `GET` | `/api/auth/me` | Fetch authenticated user profile |
| `GET` | `/api/auth/demo-credentials` | Retrieve pre-seeded evaluation credentials |
| `POST` | `/api/auth/reset-data` | Re-seed mock database to clean demonstration state |

### Products (`/api/products`)
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/products` | Retrieve catalog items with cost, floor, preferred, and target prices |
| `POST` | `/api/products` | Create new SKU with boundary validation |
| `PUT` | `/api/products/:id` | Update product pricing or inventory levels |
| `DELETE` | `/api/products/:id` | Remove SKU from catalog |

### WhatsApp Hub (`/api/whatsapp`)
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/whatsapp/conversations` | Retrieve sorted customer threads (latest activity first) |
| `POST` | `/api/whatsapp/conversations/initiate` | Start new customer conversation thread |
| `POST` | `/api/whatsapp/conversations/:id/messages` | Send distributor message |
| `POST` | `/api/whatsapp/conversations/:id/buyer-message` | Process inbound buyer message with intent & offer extraction |
| `POST` | `/api/whatsapp/conversations/:id/generate-reply` | Generate tone-specific AI counter-offer copy |
| `POST` | `/api/whatsapp/conversations/:id/close-deal` | Finalize deal as **Closed Won** |
| `POST` | `/api/whatsapp/conversations/:id/reject-deal` | Enforce guardrail and mark deal as **Deal Rejected** |
| `POST` | `/api/whatsapp/simulate-incoming` | Inject simulated customer message into hub |

### Negotiation Engine (`/api/negotiations`)
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/negotiations/evaluate` | Deterministic margin evaluation + AI strategy generation |
| `GET` | `/api/negotiations` | Retrieve historic negotiation records |
| `POST` | `/api/negotiations` | Record negotiation round with tactic notes |
| `PUT` | `/api/negotiations/:id/approve` | Authorize viable deal |

---

## Academic IEEE Project Report

A comprehensive, publication-grade academic report detailing the system architecture, mathematical concession proofs, component workflows, and test bench evaluations is available directly in this repository:

- 📄 **LaTeX Source (IEEEtran Conference Format)**: [`AI_CRM_Project_Report.tex`](AI_CRM_Project_Report.tex)
- 📝 **Markdown Mirror**: [`IEEE_PROJECT_REPORT.md`](IEEE_PROJECT_REPORT.md)

*Authored by **Pranav Arora**, Department of Artificial Intelligence and Future Technologies, Chitkara University, Punjab, India.*

---

## License

This project is licensed under the MIT License. See [`LICENSE`](LICENSE) for details.
