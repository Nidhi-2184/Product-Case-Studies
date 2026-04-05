# 📦 Product Case Studies – Indian & Global Products

A collection of structured product teardowns, feature analyses, and PM thinking applied to real products.

> Built by [Nidhi Singh](https://linkedin.com/in/nidhi-bhuker) · TPM @ VVDN Technologies

---

## 📂 Case Studies Index

| # | Product | Category | Focus Area |
|---|---------|----------|------------|
| 01 | [Zepto](#01-zepto--10-minute-grocery-delivery) | Q-Commerce | Retention & Engagement |
| 02 | [CRED](#02-cred--rewards-driven-fintech) | FinTech | Gamification & Monetisation |
| 03 | [Swiggy Instamart](#03-swiggy-instamart) | Q-Commerce | Dark Store Ops & UX |
| 04 | [Notion AI](#04-notion-ai) | Productivity | AI Feature Integration |
| 05 | [LinkedIn Jobs](#05-linkedin-jobs) | Career Tech | Search & Matching UX |

---

## 01. Zepto – 10-Minute Grocery Delivery

### 🎯 Product Overview
Zepto is a quick commerce platform delivering groceries in under 10 minutes via a network of dark stores across Indian metros.

### 👤 Target User
Urban millennials and Gen Z in Tier 1 cities who prioritise convenience over price.

### 🔍 Problem It Solves
Traditional grocery delivery (30-45 mins) doesn't meet impulse or urgent needs. Zepto collapses the delivery window to <10 mins.

### ⚙️ How It Works (Product Mechanics)
```
User opens app → Sees hyperlocal inventory (dark store within 2km)
→ Adds to cart → Order confirmed → Picker packs in ~3 mins
→ Rider delivers in ~7 mins → Total: <10 mins
```

### 💡 Key Product Decisions
| Decision | Why It Works |
|----------|-------------|
| Dark stores only (no retail) | Full inventory control, faster picking |
| Limited SKUs (~5000 vs 50000 in supermarket) | Faster decisions, higher inventory turns |
| No scheduled delivery | Forces urgency, simplifies ops |
| Subscription (ZeptoPass) | Locks in retention, reduces CAC |

### 📊 Metrics That Matter
- **North Star Metric:** Orders per active user per month
- **Key Metrics:** Delivery time p95, Fill rate, Reorder rate, CAC vs LTV

### 🚀 Feature I'd Build Next
**"Smart Reorder"** — ML-based weekly basket prediction based on past orders. One-tap reorder every Sunday. Reduces friction, increases frequency.

### ⚠️ Risks & Challenges
- Dark store unit economics in smaller cities
- Customer retention when novelty wears off
- Inventory wastage on perishables

---

## 02. CRED – Rewards-Driven FinTech

### 🎯 Product Overview
CRED is a members-only platform where users pay credit card bills and earn CRED coins redeemable for rewards, travel, and financial products.

### 👤 Target User
High-credit-score urban professionals (750+ CIBIL). Aspirational, brand-conscious, financially active.

### 🔍 Problem It Solves
Credit card bill payment is boring and painful. CRED makes it rewarding and sticky.

### 💡 Key Product Decisions
| Decision | Why It Works |
|----------|-------------|
| Members-only (750+ score) | Curates high-quality, low-risk user base |
| Coins > Cashback | Keeps users on platform vs leaving after reward |
| Premium brand partnerships | Aligns with user's aspirational identity |
| CRED Travel, CRED Pay | Expands monetisation beyond bill payment |

### 📊 Metrics That Matter
- **North Star:** Monthly Transacting Users (MTU)
- **Key:** Coin redemption rate, Cross-product adoption, Bill payment volume

### 🚀 Feature I'd Build Next
**"CRED Score Advisor"** — Personalised credit score improvement plan with actionable steps. Increases trust, drives financial product upsell.

---

## 03. Swiggy Instamart

### 🎯 Product Overview
Swiggy's quick commerce vertical offering 15-30 min grocery delivery, competing directly with Zepto and Blinkit.

### 🔍 Key Differentiator vs Zepto
Swiggy's advantage: **existing delivery network + brand trust + bundling with food orders.**

### 💡 Interesting Product Decisions
| Decision | Impact |
|----------|--------|
| Bundle grocery + food in one cart | Higher AOV, reduced delivery cost per order |
| Instamart inside Swiggy app | Zero new acquisition cost for grocery |
| Scheduled delivery option | Captures planned shoppers, not just impulse |

### 🚀 Feature I'd Build Next
**"Weekly Essentials Subscription"** — Fixed weekly basket auto-delivered Friday evening. Predictable demand for dark stores = better margins.

---

## 04. Notion AI

### 🎯 Product Overview
AI-native features embedded inside Notion — writing assistant, summariser, database filler, Q&A over workspace.

### 🔍 Problem It Solves
Knowledge workers spend too much time formatting, summarising, and finding information. Notion AI eliminates this friction.

### 💡 Key Product Decisions
| Decision | Why It Works |
|----------|-------------|
| AI embedded in editor (not separate) | Zero context switching |
| Q&A over your own workspace | Unique moat — your data, not generic |
| Per-member pricing ($10/mo) | High margin, scales with team growth |

### 📊 Metrics That Matter
- **North Star:** AI features used per active workspace/week
- **Key:** AI adoption rate, Time saved per user, Retention lift from AI users

### 🚀 Feature I'd Build Next
**"Project Autopilot"** — AI that reads your project pages and automatically drafts weekly status updates, flags stale tasks, and suggests next steps.

---

## 05. LinkedIn Jobs

### 🎯 Product Overview
LinkedIn's job search and matching engine — the world's largest professional hiring marketplace.

### 🔍 Problem It Solves
Job seekers struggle to find relevant roles. Recruiters struggle to find quality candidates. LinkedIn sits in the middle.

### 💡 Key Product Decisions
| Decision | Why It Works |
|----------|-------------|
| Easy Apply (1-click) | Removes friction → more applications → more data |
| Job Alerts | Passive candidates stay engaged |
| Skills Match % | Gives confidence to apply or not |
| Open to Work frame | Signals without cold-emailing recruiters |

### ⚠️ Problems I See
1. **Easy Apply creates noise** — recruiters get 500+ low-quality applications
2. **Skills match is inaccurate** — doesn't understand context
3. **No feedback loop** — candidates never know why they were rejected

### 🚀 Feature I'd Build Next
**"Application Quality Score"** — Before submitting, show the applicant a score (profile match %, competition level, hiring manager's stated priorities). Helps candidates self-select, reduces recruiter noise.

---

## 🧠 My Product Thinking Framework

For every case study I use this structure:

```
1. WHO    → Target user & their core job-to-be-done
2. WHAT   → Problem being solved
3. HOW    → Key product mechanics & decisions
4. WHY    → Moat / differentiation
5. METRIC → North Star + supporting metrics
6. NEXT   → Feature I'd build and why
```

---

## 📚 Resources I Use

- **Lenny's Newsletter** — Product strategy deep dives
- **a16z Blog** — Market & product trends
- **First Round Review** — Tactical PM advice
- **ProductHunt** — New product launches
- **Stratechery** — Business & tech strategy

---

*Built by [Nidhi Singh](https://linkedin.com/in/nidhi-bhuker) · TPM @ VVDN Technologies*  
*⭐ Star if useful | Open to contributions and discussions!*
