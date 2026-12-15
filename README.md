<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:1D4ED8,100:06B6D4&height=210&section=header&text=Identity%20Vault&fontSize=54&fontColor=FFFFFF&fontAlignY=38&desc=Blockchain-Backed%20Digital%20Identity%20%26%20KYC%20Verification%20Platform&descAlignY=62&descSize=16" alt="Identity Vault Banner" width="100%" />

  <p>
    <a href="https://identity-vault-beta.vercel.app/"><img src="https://img.shields.io/badge/Live_App-identity--vault--beta.vercel.app-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Live App" /></a>
    <a href="https://identity-vault-4r14.onrender.com"><img src="https://img.shields.io/badge/Backend_API-Render_Docker-46E3B7?style=for-the-badge&logo=render&logoColor=black" alt="Render Backend" /></a>
    <img src="https://img.shields.io/badge/Spring_Boot-3.2.4_(Java_21)-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot" />
    <img src="https://img.shields.io/badge/React-19_%2B_Vite_8-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
    <img src="https://img.shields.io/badge/Database-Supabase_PostgreSQL-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
  </p>

  <p align="center">
    A production-deployed, cryptographically verifiable digital identity platform unifying user onboarding, automated KYC document verification, Google OAuth2 &amp; OTP authentication, QR credential scanning, and immutable blockchain-style audit logging.
  </p>
</div>

---

## 🌐 Live Deployment

| Service | Platform | Live URL |
| :--- | :--- | :--- |
| **🖥️ Web Application (Frontend)** | Vercel (React 19 + Vite PWA) | https://identity-vault-beta.vercel.app/ |
| **⚙️ REST API & Auth Server (Backend)** | Render (Docker + Spring Boot 3) | https://identity-vault-4r14.onrender.com |
| **🗄️ Database & Object Storage** | Supabase (PostgreSQL + S3 Buckets) | Cloud Managed |

> [!TIP]
> The backend runs on Render's free tier, so the very first request after 15 minutes of inactivity may take **30–50 seconds** to wake up. Subsequent requests are instant.

---

## ✨ Core Capabilities

| Module | What It Does |
| :--- | :--- |
| **🔐 Auth, Google OAuth2 & Email OTP** | Stateless JWT (`BCrypt`), Google OAuth2 SSO, and 6-digit OTP verification & password reset delivered via **Brevo HTTPS API** (with Gmail SMTP fallback for local dev). |
| **🪪 W3C-Style DID & Blockchain Ledger** | Assigns unique Decentralized Identifiers (`BID-2024-...`) and chains every verification & approval event into a tamper-evident hash-linked ledger. |
| **👥 Multi-Role Dashboards (RBAC)** | Tailored portals for **Users** (upload IDs, track status, export QR pass), **Verifiers** (live KYC queue, QR scan verification), and **Admins** (KPI analytics, audit logs, user control). |
| **📄 Encrypted Document Vault & PDFs** | Direct document uploads to **Supabase Storage**, built-in preview modal, and downloadable **jsPDF / OpenPDF** verification certificates. |
| **📱 Installable PWA Experience** | Responsive Tailwind CSS v4 dark/light UI, interactive Recharts 3 analytics, and offline-ready PWA manifest. |

---

## 🏗 System Architecture

```mermaid
flowchart LR
    Client["🖥️ React 19 + Vite PWA<br/>identity-vault-beta.vercel.app"] -->|HTTPS REST + Bearer JWT| Security["🛡️ Spring Security 6<br/>JWT Filter & Google OAuth2"]

    subgraph Backend ["⚙️ Spring Boot 3.2.4 (Render Docker)"]
        Security --> Controllers["REST Controllers"]
        Controllers --> Services["Identity, Blockchain<br/>& PDF Services"]
        Services --> Mail["📧 Brevo HTTPS API<br/>/ Gmail SMTP"]
    end

    Services -->|JPA / HikariCP| DB[("🗄️ Supabase PostgreSQL")]
    Services -->|REST Storage API| Bucket[("📦 Supabase Storage")]
```

---

## 🔄 Verification Workflow

```mermaid
sequenceDiagram
    actor U as User
    participant FE as Vercel Frontend
    participant BE as Render Backend
    participant DB as Supabase DB & Storage
    actor V as Admin / Verifier

    U->>FE: Sign up / Google OAuth2 / Email OTP
    FE->>BE: Authenticate & issue JWT
    U->>FE: Upload KYC Documents
    FE->>BE: Multipart Upload
    BE->>DB: Store file in Bucket + Save metadata
    V->>FE: Review pending queue / Scan QR
    V->>BE: Approve or Reject KYC
    BE->>DB: Append immutable hash block
    BE-->>U: Send approval/rejection email via Brevo
```

---

## 🛠 Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, TypeScript, Vite 8, Tailwind CSS 4, Recharts 3, Lucide React, `qrcode.react`, `html5-qrcode`, `jspdf`, `vite-plugin-pwa` |
| **Backend** | Java 21, Spring Boot 3.2.4, Spring Security 6, Spring Data JPA, Hibernate 6, OAuth2 Client, OpenPDF |
| **Database & Storage** | PostgreSQL (Supabase Pooler) + Supabase Storage Buckets |
| **Email & Auth** | Brevo Transactional Email API (HTTPS), Gmail SMTP, JWT, Google OAuth2 |
| **DevOps & Hosting** | Docker (Multi-stage Maven + Temurin 21 JRE), Vercel, Render, GitHub |

---

## 🔐 Role-Based Access Control (RBAC)

| Capability | `USER` | `VERIFIER` | `ADMIN` |
| :--- | :---: | :---: | :---: |
| Register / Login / Google OAuth2 / Email OTP | ✅ | ✅ | ✅ |
| Upload Identity Documents & View Own Profile | ✅ | ✅ | ✅ |
| Generate & Share QR Verification Pass | ✅ | ✅ | ✅ |
| Scan QR & Approve / Reject Pending KYC | ❌ | ✅ | ✅ |
| View Platform Analytics, Audit Logs & Manage Users | ❌ | ❌ | ✅ |

---

## 📁 Project Structure

```text
Identity-Vault/
├── src/                        # React 19 + TypeScript frontend
│   ├── components/             # Layout, Charts, Reusable UI primitives
│   ├── screens/                # Auth, User, Verifier & Admin portals
│   ├── service/                # API client & env-aware URL resolver
│   └── context/                # Global dialog & UI state
├── backend/                    # Spring Boot 3.2.4 (Java 21) API
│   ├── src/main/java/          # Controllers, Services, Models, Security & Blockchain
│   ├── src/main/resources/     # application.properties.example (env-driven)
│   ├── Dockerfile              # Multi-stage Maven + Temurin 21 JRE image
│   └── pom.xml
├── vercel.json                 # Vercel SPA routing & build config
└── .env.example                # Frontend environment template
```

---

## 🚀 Local Development Setup

<details>
<summary><strong>Click to expand local setup commands (Java 21 + Node.js 20+)</strong></summary>

### 1. Clone the Repository
```bash
git clone https://github.com/sathishr-ai/Identity-Vault.git
cd Identity-Vault
```

### 2. Start the Backend (`http://localhost:8080`)
```bash
cd backend
cp src/main/resources/application.properties.example src/main/resources/application.properties
# Add your Supabase DB, JWT, Google OAuth2, and Mail/Brevo credentials
mvn spring-boot:run
```

### 3. Start the Frontend (`http://localhost:8443`)
```bash
# From the project root
cp .env.example .env
npm install
npm run dev
```

</details>

---

<div align="center">
  <p>Built with ❤️ by <a href="https://github.com/sathishr-ai"><strong>Sathish R</strong></a></p>
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:1D4ED8,100:06B6D4&height=100&section=footer" alt="Footer" width="100%" />
</div>
