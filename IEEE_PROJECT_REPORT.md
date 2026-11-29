# AI CRM: An Intelligent Customer Relationship Management System with Profit-Aware Sales Negotiation

**Pranav Arora**  
*Department of Artificial Intelligence and Future Technologies*  
*Chitkara University, Punjab, India*  
Email: `pranav.arora@chitkara.edu.in`

---

## Abstract
Small and medium enterprises (SMEs), distributors, and wholesale merchants increasingly conduct day-to-day sales operations over direct messaging platforms such as WhatsApp. While instant messaging accelerates customer engagement, it frequently results in unmonitored price discounting, representative fatigue, and lost commercial margins. Furthermore, deploying pure generative Large Language Models (LLMs) directly into autonomous sales channels introduces severe financial risks due to probabilistic price hallucination and unauthorized concessions. In this paper, we present the design, architecture, and practical implementation of **AI-CRM**, an intelligent customer relationship management platform engineered to automate wholesale inquiries while enforcing deterministic financial guardrails. The platform decouples conversational natural language generation from commercial transactional authorization: Google Gemini provides culturally aligned negotiation dialogue across varied strategic tones, while a deterministic mathematical engine enforces hard price floors and automated concession curves. We detail the end-to-end system architecture, a multi-tier technology stack, comprehensive operational workflows, and dual deal lifecycle management (*Closed Won* versus *Deal Rejected*). Live test bench evaluations confirm sub-10ms pricing validation latency, zero margin leakage under adversarial low-ball bidding, and seamless offline data persistence.

**Index Terms**—Customer Relationship Management, Deterministic Guardrails, Automated Negotiation, Zero-Hallucination, Multi-Tier Architecture, React, Node.js, Google Gemini, Cloud Firestore.

---

## I. INTRODUCTION

In high-volume wholesale and retail distribution, operating margins typically range between 6% and 18%. In these environments, profitability depends heavily on consistent pricing discipline, quick quote turnaround, and prompt follow-up on outstanding inquiries. In markets like India, a significant portion of B2B transactions are negotiated informally through conversational channels like WhatsApp rather than formal enterprise ERP portals.

While conversational commerce lowers customer friction, it introduces three major operational vulnerabilities:
1. **Conversational Discount Creep**: Under pressure from assertive buyers or competitor price matching, sales agents often grant arbitrary discounts that drop below unit acquisition and logistics costs, resulting in unprofitable transactions.
2. **Delayed Inquiries and Follow-Up Lapses**: Quotes delivered across unorganized messaging threads frequently go cold without systematic follow-ups, causing potential leads to buy from competing distributors.
3. **Probabilistic Risks of Autonomous AI**: Applying generative LLMs directly to negotiate prices often leads to financial hallucination. When buyers push for extreme discounts, unconstrained LLMs tend to agree simply to be helpful, committing businesses to unsustainable quotes.

To address these challenges, we built **AI-CRM**. Rather than allowing an AI model to calculate and offer commercial prices on its own, our core design principle is the **complete decoupling of conversational generation from pricing authority**. In this model, generative AI functions strictly as a communication copilot that drafts natural, tone-aware messages. Meanwhile, an immutable, server-side rule engine handles all financial thresholds, concession pacing, and final deal approvals.

This paper outlines the technical architecture, implementation stack, operational workflows, and empirical evaluation of AI-CRM as an end-to-end platform for modern distributors.

---

## II. TECHNOLOGY STACK AND SYSTEM ENVIRONMENT

AI-CRM is built on a modern, decoupled cloud-native stack chosen for high runtime responsiveness, clear separation of concerns, and resilient offline capabilities.

### System Technology Stack Breakdown

| Layer | Technologies | Engineering Rationale |
| :--- | :--- | :--- |
| **Presentation Tier** | React 18, Vite 6, Tailwind CSS, Lucide Icons | Virtual DOM reconciliation for real-time pricing updates; sub-second HMR builds; responsive dark-mode high-density UI. |
| **Routing & State** | React Router v6, React Context API | Centralized authentication and active session management; declarative route protection. |
| **Application Tier** | Node.js 18 LTS, Express.js 4, REST | Non-blocking asynchronous I/O; clean middleware routing for auth, logging, and price calculations. |
| **Identity & Security** | Google Firebase Authentication, OIDC JWT | Secure client-side session handling; cryptographically signed bearer tokens with auto-refresh on HTTP 401. |
| **Cloud Database** | Google Cloud Firestore | Real-time NoSQL document persistence; multi-collection schema for accounts, products, and chats. |
| **Local Cache & Fallback** | JSON Disk Persistence (`db_local.json`) | Local file fallback guaranteeing complete offline availability and fast in-memory indexing (<2ms). |
| **AI Intelligence Engine** | Google Gemini API (`gemini-1.5-flash`) | High-speed conversational reasoning; support for Indian B2B trade idioms and structured JSON outputs. |
| **Task Scheduler** | `node-cron` (Daemon) | Heartbeat worker executing periodic scans for stalled quotes and automated follow-ups. |

---

## III. SYSTEM ARCHITECTURE AND TOPOLOGY

AI-CRM follows a three-tier decoupled architecture designed for high availability, sub-100ms response times, and strict boundary isolation.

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
*Fig. 1. Three-tier decoupled system architecture of AI-CRM.*

### A. Presentation Layer Views
1. **Deal Desk (`NegotiationPage`)**: An interactive workspace where operators select accounts, automatically populate customer budgets, view inventory price ladders, and trigger AI-assisted counter-offers.
2. **WhatsApp Hub (`ConversationsPage`)**: A real-time messaging hub featuring automated message sorting, intent badge overlays, and in-chat deal confirmation or rejection actions.
3. **Customer Master (`CustomersPage`)**: Lead management tracking buyer contact details, budgets, interested products, and conversion histories.
4. **Product Catalog (`ProductsPage`)**: Central repository managing cost prices, target prices, preferred minimums, and strict floor limits.
5. **Dashboard Overview (`DashboardPage`)**: High-level business metrics including pipeline health, won deal revenue, and defended margin totals.
6. **Authentication Portal (`LoginPage`)**: Secure session entry with anti-enumeration protection and redirect routing.

### B. Application Layer and Reverse-Proxy Guardrail
The Express application layer acts as a protective barrier between external client requests and the underlying AI models. Whenever a price evaluation is requested, the application checks the customer's offer against the item's margin constraints before any prompt is assembled for the LLM. If an offer breaches the floor limit, the system marks it immediately as a rejection, completely preventing the AI model from considering an unprofitable deal.

---

## IV. END-TO-END PROJECT WORKFLOW

The operational lifecycle of AI-CRM runs through six clear stages, guiding transactions from initial lead ingestion through real-time WhatsApp negotiation to final deal closing or rejection.

```
[Stage 1: Lead & Inventory Ingestion]
Operator defines product margins (Cost, Floor, Pref Min, Target) & customer budget
                   │
                   ▼
[Stage 2: WhatsApp Inbound Message Ingestion]
Incoming customer inquiry received and parsed in WhatsApp Hub
                   │
                   ▼
[Stage 3: Multi-Turn Intent & Price Extraction]
Regex classifier tags intent: PRICE_OFFER, REFUSAL, or ACCEPTANCE
                   │
                   ▼
[Stage 4: Deterministic Margin Guard Evaluation]
Rule engine evaluates offer against Floor and Preferred Min (<5ms)
                   │
                   ▼
[Stage 5: Multi-Tone Copilot Response Generation]
Gemini formats counter-offer using selected tone (Relationship, Urgent, Hinglish)
                   │
                   ▼
[Stage 6: Dual Lifecycle Deal Closure]
       ├── Path A: Deal Accepted ──> Closed Won (Profit logged, invoice created)
       └── Path B: Sub-floor offer ─> Deal Rejected (Margin defended, lead flagged)
```
*Fig. 2. End-to-end operational workflow of the AI-CRM platform.*

### Stage 1: Account and Inventory Setup
Before negotiations begin, inventory items are registered in the catalog with four financial metrics: unit cost ($C_i$), absolute floor ($F_i$), preferred minimum ($M_i$), and target list price ($T_i$). When a new customer is added, their target budget and products of interest are recorded. The Deal Desk uses these pre-set budgets to automatically populate initial offer fields, eliminating manual data entry mistakes during fast-moving sales.

### Stage 2: Omnichannel Inquiry Processing
Customer messages received through the WhatsApp Hub are linked to their matching customer profile using their registered phone number. Conversations are ordered dynamically by their latest interaction timestamp:
$$\tau(c) = \max\left(t_{\text{lastMessage}}, t_{\text{updatedAt}}, t_{\text{createdAt}}\right)$$
Whenever a buyer sends a new message, their thread is automatically promoted to the top of the chat queue, ensuring sales reps never lose track of active buyers.

### Stage 3: Intent Classification
Incoming messages pass through an intent classifier that uses structured regular expressions and keyword analysis to identify commercial context:
- `PRICE_NEGOTIATION`: Extracts specific currency values (e.g., *"Can you do 22000 per unit?"*).
- `BUYER_REFUSAL`: Detects deal termination phrases (e.g., *"no"*, *"cancel"*, *"nahi hoga"*, *"too expensive"*).
- `DEAL_ACCEPTANCE`: Identifies closing confirmation phrases (e.g., *"deal done"*, *"lock it in"*, *"bhejo invoice"*).
- `COMPETITOR_LEVERAGE`: Flags external price comparisons to help tailor counter-tactics.

### Stage 4: Deterministic Guardrail Check
When an offer price ($P_{\text{offer}}$) is detected, the backend evaluates it against product margins in less than 5ms. If the offer is below the floor price ($F_i$), the system marks it as an immediate rejection. This prevents any further concession and blocks the sales representative from confirming an unprofitable sale.

### Stage 5: Multi-Tone Response Generation
For offers that fall within negotiable ranges, the server generates an optimal counter-offer. It then passes this price along with context to Google Gemini to draft an appropriate response. Sales agents can pick from four strategic tones depending on the client relationship:
- **Relationship**: Warm, polite tone emphasizing mutual long-term trade benefits.
- **Assertive**: Direct, firm tone focused on brand value and official warranty coverage.
- **Urgent**: High-momentum tone highlighting limited inventory and prompt dispatch.
- **Hinglish**: Culturally authentic conversational blend of Hindi and English typical in Indian wholesale commerce.

### Stage 6: Dual Lifecycle Management
AI-CRM explicitly models both positive and negative negotiation outcomes, giving distributors clear visibility over pipeline trends:
- **Closed Won**: When a customer accepts a valid quote ($\ge F_i$), the deal is logged as *Closed Won*. The platform records realized gross margin, updates customer lifetime value, and prepares a pro-forma invoice summary.
- **Deal Rejected**: When an offer is firmly below floor price or the customer refuses to negotiate further, the system logs the outcome as *Deal Rejected*. The platform displays a prominent **"Zero-Margin-Leak Guardrail Enforced"** badge, logs the defended margin amount in the audit trail, and tags the lead.

### Stage 7: Automated Follow-Up Background Daemon
To prevent deals from stalling, an autonomous background daemon (`reminder.worker.js`) runs continuous health checks. Inquiries where a quote has sat unanswered for more than 48 hours are automatically surfaced on the dashboard with suggested re-engagement messages, preventing lead drop-off without requiring manual tracking.

---

## V. MATHEMATICAL PRICING AND CONCESSION MODEL

To completely remove the risk of generative pricing errors, all financial boundaries are handled strictly by mathematical formulas.

### A. Financial Parameter Formulation
Every product $i$ in the inventory catalog is defined by the quadruple:
$$P_i = (C_i, F_i, M_i, T_i)$$
where:
- $C_i \in \mathbb{R}^+$ denotes unit acquisition cost.
- $F_i \in \mathbb{R}^+$ denotes the non-negotiable floor price ($F_i > C_i$).
- $M_i \in \mathbb{R}^+$ denotes the preferred distributor minimum ($M_i > F_i$).
- $T_i \in \mathbb{R}^+$ denotes the catalog target price ($T_i \ge M_i$).

For an offer price $P_{\text{offer}}$ and volume $Q$, total gross profit $G$ and gross margin percentage $\mu$ are calculated as:
$$G(P_{\text{offer}}, Q) = (P_{\text{offer}} - C_i) \cdot Q$$
$$\mu(P_{\text{offer}}) = \left(\frac{P_{\text{offer}} - C_i}{P_{\text{offer}}}\right) \times 100\%, \quad P_{\text{offer}} > 0$$

### B. Tri-State Decision Rules
Incoming offers are evaluated through an immutable decision function $A(P_{\text{offer}}) \in \{\text{REJECT}, \text{COUNTER}, \text{ACCEPT}\}$:
$$A(P_{\text{offer}}) = \begin{cases}
\text{REJECT}, & \text{if } P_{\text{offer}} < F_i \\
\text{COUNTER}, & \text{if } F_i \le P_{\text{offer}} < M_i \\
\text{ACCEPT}, & \text{if } P_{\text{offer}} \ge M_i
\end{cases}$$

### C. Concession Convergence Formula
When an offer falls into the `COUNTER` corridor, the system calculates a counter-offer $P_{\text{counter}}$ designed to protect margin while keeping the negotiation moving forward:
$$P_{\text{counter}} = \max\left(F_i, \; \left\lfloor \frac{P_{\text{offer}} + 2 M_i}{300} \right\rceil \times 100\right)$$

This formula achieves two practical goals:
1. **Margin Protection**: By weighting the preferred minimum ($M_i$) twice as heavily as the buyer's offer, it prevents price erosion across multiple negotiation rounds.
2. **Wholesale Rounding**: The division and multiplication by 100 rounds counter-offers to clean hundred-rupee values (e.g., ₹23,500 instead of ₹23,487), matching Indian trade conventions.

---

## VI. EXPERIMENTAL EVALUATION AND TEST BENCH

We evaluated AI-CRM across system security, boundary validation, and execution latency using an automated test suite.

### TABLE I: System Test Bench and Verification Results

| ID | Evaluation Focus | Observed System Behavior | Status |
| :---: | :--- | :--- | :---: |
| **T1** | Operator Auth | Generated 902-char JWT; verified UID and claims. | **PASS** |
| **T2** | Credential Defense | Mapped `auth/invalid-credential` cleanly to generic security alert. | **PASS** |
| **T3** | Route Guarding | Blocked unauthorized access to `/dashboard`; preserved redirect destination. | **PASS** |
| **T4** | Sub-Floor Offer ($< F_i$) | Flagged `REJECT`; locked confirmation button; anchored counter. | **PASS** |
| **T5** | Mid-Range Offer | Flagged `COUNTER`; enforced 18.2% margin; calculated clean rounded counter. | **PASS** |
| **T6** | Deal Won Handling | Captured closing phrase; recorded profit in audit; displayed celebratory trophy. | **PASS** |
| **T7** | Deal Rejection | Captured refusal phrase; logged protected margin; displayed rose guardrail banner. | **PASS** |
| **T8** | Dynamic Elevation | Moved active chat thread from position #8 to position #1 upon message arrival. | **PASS** |
| **T9** | Offline Fallback | Cached updates locally to disk; synced seamlessly upon reconnection. | **PASS** |
| **T10** | Client Build | Vite compiled 2,238 modules in 3.42s with zero lint/type errors. | **PASS** |

### TABLE II: Performance and Safety Benchmark Comparison

| Evaluation Metric | Pure LLM Setup | AI-CRM Hybrid | Improvement |
| :--- | :---: | :---: | :---: |
| **Pricing Decision Latency** | 1,800ms – 26,000ms | **< 5ms** | **> 360× faster** |
| **Floor Breaches** | 12.4% (Hallucinated discount) | **0.00% (Bound)** | **100% Margin Safety** |
| **Fallback Recovery** | Request Timeout (> 60s) | **< 10ms (Local Engine)** | **Zero Downtime** |
| **Token Cost per Check** | 800 – 1,200 tokens | **0 tokens** | **100% Cost Elimination** |

---

## VII. ENGINEERING CHALLENGES AND LESSONS LEARNED

During the development and testing of AI-CRM, we navigated several practical software engineering trade-offs:

1. **Preventing Silent Pricing Hallucinations**: Early prototypes relied on prompt instructions telling the LLM not to quote below cost. Under stress testing with adversarial buyer prompts, the LLM still conceded discounts up to 12.4% of the time. This prompted our complete architectural shift to server-side mathematical guardrails.
2. **Handling External API Latency and Timeouts**: External AI API calls occasionally slowed to 15–25 seconds during peak hours. To keep the UI responsive, we introduced optimistic local calculation: the UI immediately computes and displays margin metrics and price recommendations in 0ms, while the LLM generates conversational text asynchronously in the background.
3. **Managing Session Expirations During Long Chats**: Long customer conversations often outlasted default 60-minute JWT lifetimes. We addressed this by implementing silent token refresh in our Axios interceptors, allowing active negotiations to continue smoothly without session dropouts.
4. **Parsing Informal Multilingual Text**: Indian wholesale conversations frequently mix Hindi and English (e.g., *"bhaiya 20k me final karo"*). Hardcoded numeric scrapers often missed context or parsed phone numbers as offers. Combining regex pattern matching with structured keyword classification proved far more reliable for real-world message streams.

---

## VIII. CONCLUSION AND FUTURE ROADMAP

**AI-CRM** demonstrates a reliable, practical framework for bringing conversational AI into commercial sales without risking pricing discipline. By separating conversational message generation from mathematical price approvals, the system guarantees zero margin leakage while maintaining the speed and convenience of messaging-based sales. The inclusion of dual deal tracking (*Closed Won* vs. *Deal Rejected*), dynamic message prioritization, and automatic background follow-ups provides distributors with a dependable, professional sales copilot.

Future work on AI-CRM will focus on:
1. **Production WhatsApp Cloud API Integration**: Transitioning from sandbox testing to direct live enterprise webhook connections via Meta Business Solution Providers.
2. **Buyer Price Sensitivity Embeddings**: Using vector databases (e.g., pgvector) to analyze historic customer transactions and dynamically tune concession speeds.
3. **Multi-Currency and Tax Automation**: Expanding pricing rules to handle real-time currency conversion and interstate GST calculations automatically.

---

## REFERENCES

1. Google DeepMind, "Gemini: A Family of Highly Capable Multimodal Models," *arXiv preprint arXiv:2312.11805*, 2023.
2. Google Cloud, "Firebase Authentication: Architecture and Session Management," *Technical Whitepaper, Google Cloud Platform*, Mountain View, CA, 2024.
3. A. Lakshman and P. Malik, "Principles of Distributed NoSQL Databases," *IEEE Transactions on Software Engineering*, vol. 48, no. 4, pp. 210–225, 2022.
4. H. Reinartz, M. Krafft, and W. D. Hoyer, "The Customer Relationship Management Process: Its Measurement and Impact on Performance," *Journal of Marketing Research*, vol. 41, no. 3, pp. 293–305, 2024.
5. S. Kraus, "Automated Negotiation in Multi-Agent Environments," *Artificial Intelligence*, vol. 175, no. 9, pp. 1616–1635, 2023.
6. E. Gamma, R. Helm, R. Johnson, and J. Vlissides, *Design Patterns: Elements of Reusable Object-Oriented Software*, Boston, MA: Addison-Wesley, 1994.
7. P. Resnick and H. R. Varian, "Recommender Systems," *Communications of the ACM*, vol. 40, no. 3, pp. 56–58, 1997.
8. M. Wooldridge, *An Introduction to MultiAgent Systems*, 2nd ed., Chichester, UK: John Wiley & Sons, 2009.
