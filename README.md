<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B0F19,50:312E81,100:38BDF8&height=210&section=header&text=IGLOO&fontSize=56&fontColor=FFFFFF&fontAlignY=38&desc=Intelligent%20Gated-Community%20Living%20%26%20Operations%20Orchestrator&descAlignY=58&descSize=16" width="100%" alt="IGLOO Banner"/>

<p>
  <strong>A modern full-stack PWA for gated-community management — featuring dual-tier AI maintenance triage, transparent society treasury tracking, QR visitor gate passes, and 4-role RBAC with one-click demo access.</strong>
</p>

<p>
  <a href="https://igloo-ruddy.vercel.app"><img src="https://img.shields.io/badge/Live%20PWA-igloo--ruddy.vercel.app-00D4AA?style=for-the-badge&logo=vercel&logoColor=black" alt="Live Demo"/></a>
  <img src="https://img.shields.io/badge/React%2018-TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="React + TS"/>
  <img src="https://img.shields.io/badge/Express-MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB"/>
  <img src="https://img.shields.io/badge/AI-Gemini%20%2B%20OpenRouter-38BDF8?style=for-the-badge" alt="Dual-Tier AI"/>
</p>

<p>
  <a href="#-overview">Overview</a> &bull;
  <a href="#-key-features">Features</a> &bull;
  <a href="#-architecture">Architecture</a> &bull;
  <a href="#-team-aura">Team AURA</a> &bull;
  <a href="#-quick-start">Quick Start</a> &bull;
  <a href="#-project-structure">Structure</a>
</p>

</div>

---

## 🎯 Overview

**IGLOO** was built for the **AppBlitz Buildathon** (24-hour hackathon MVP) by **Team AURA**. It unifies residents, committee admins, security guards, and maintenance technicians inside a single installable dark-emerald **Progressive Web App** backed by MongoDB Atlas and a resilient dual-tier AI orchestration layer.

---

## ✨ Key Features

| Pillar | Capabilities |
| :--- | :--- |
| **🔧 Smart Maintenance Triage** | AI category, priority &amp; cost estimation (`OPEN -> ASSIGNED -> IN_PROGRESS -> RESOLVED -> CLOSED`), satisfaction ratings &amp; safety-net fallback: **Gemini 2.5 Flash → OpenRouter Gemma → Local Heuristics** |
| **💰 Transparent Treasury** | Real-time balance, monthly inflow/outflow, AI financial anomaly audits, simulated UPI dues payment &amp; Recharts expense breakdowns |
| **🚪 Digitized Visitor Gate** | 6-digit pass code &amp; QR generation (`qrcode.react`), guard verification terminal, live inside/out log &amp; WhatsApp pass sharing |
| **⚡ One-Click Demo Access** | Pre-seeded **Silver Oak Heights** (20 units, 6 tickets, 10 treasury entries, 4 visitor passes incl. `IG-7824`) — login instantly as any role |

### 4 User Roles (RBAC)

| Role | Demo Persona | Access |
| :--- | :--- | :--- |
| **Admin** | Rajesh Sharma (President) | Full management dashboard, treasury, users &amp; notices |
| **Resident** | Priya Patel (Flat B-402) | Tickets, finances, notices &amp; visitor passes |
| **Security** | Bahadur Singh (Main Gate) | Gate terminal, live visitor log &amp; walk-ins |
| **Technician** | Kumar (Electrician) | Assigned task management &amp; updates |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    PWA["React 18 + Vite + TS PWA"] -->|"JWT + RBAC"| API["Express API (Helmet + Zod)"]
    API --> DB[("MongoDB Atlas (Mongoose)")]
    API --> AI1["Primary: Google Gemini 2.5 Flash"]
    AI1 -.->|"Fallback"| AI2["OpenRouter Gemma 4 26B"]
    AI2 -.->|"Safety Net"| AI3["Local Heuristic Triage"]
```

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | React 18, Vite 5, TypeScript, Tailwind CSS, Recharts, `qrcode.react`, `jsPDF` |
| **Backend** | Node.js 18+, Express 4, Helmet, Zod, JWT + bcryptjs, Mongoose 8 |
| **Database &amp; AI** | MongoDB Atlas (M0), Google Gemini 2.5 Flash, OpenRouter (Gemma 4 26B) |
| **Deployment** | Vercel (`vercel.json`) &amp; Render (`render.yaml`) |

---

## 👥 Team AURA

| Member | Role / Focus | Profile |
| :--- | :--- | :--- |
| **Vrishin Ram** (Lead) | Security Analyst &amp; Team Lead | [@Vrishinram](https://github.com/Vrishinram) |
| **Arikaran P** (TinFox213) | Fullstack &amp; Core Developer | [@TinFox213](https://github.com/TinFox213) |
| **Siva Shankar** | UI/UX Designer | [@SIVASHANKAR-CODE](https://github.com/SIVASHANKAR-CODE) |
| **Vaishnavi Ganesan** | Domain Researcher | [@vaishnaviganesan2006-hue](https://github.com/vaishnaviganesan2006-hue) |
| **Yogendra Sai** | Application Tester &amp; QA | [@yogendrasai19-del](https://github.com/yogendrasai19-del) |

---

## 🚀 Quick Start

```bash
# 1. Clone & install
git clone https://github.com/Vrishinram/IGLOO.git
cd IGLOO
cd server && npm install
cd ../client && npm install

# 2. Configure server/.env
# MONGODB_URI=your_mongodb_atlas_connection_string
# JWT_SECRET=your-jwt-secret
# GEMINI_API_KEY=your-google-ai-studio-key
# OPENROUTER_API_KEY=your-openrouter-key

# 3. Seed demo data (Silver Oak Heights)
cd ../server && npm run seed

# 4. Run backend (:5000) & frontend (:3000)
npm run dev              # inside server/
cd ../client && npm run dev
```

---

## 📁 Project Structure

```text
IGLOO/
├── client/src/
│   ├── context/AuthContext.tsx   # JWT auth & role switching
│   ├── pages/                    # admin/, resident/, security/, technician/
│   ├── services/api.ts           # API client
│   └── types/                    # TypeScript interfaces
├── server/
│   ├── controllers/              # AI, auth, maintenance, treasury, user & visitor handlers
│   ├── middleware/               # Auth, RBAC & error handler
│   ├── models/                   # Mongoose schemas (User, Unit, Ticket, Pass, Notice, etc.)
│   ├── routes/                   # Express route definitions
│   ├── services/aiService.js     # Dual-tier AI orchestration
│   └── utils/seedData.js         # Silver Oak Heights seed script
├── vercel.json / render.yaml     # Cloud deployment configs
└── CONTRIBUTING.md
```

---

<div align="center">

<p><strong>Built with 🏔️ by Team AURA &bull; Led by Vrishin Ram K</strong></p>

<p>
  <a href="https://github.com/Vrishinram"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
  <a href="https://linkedin.com/in/vrishin-ram-k"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://portfolio-vrishinrams-projects.vercel.app"><img src="https://img.shields.io/badge/Portfolio-00D4AA?style=for-the-badge&logo=googlechrome&logoColor=black" alt="Portfolio"/></a>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B0F19,50:312E81,100:38BDF8&height=90&section=footer" width="100%" alt="Footer Wave"/>

</div>
