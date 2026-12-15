<div align="center">

  <img src="https://img.shields.io/badge/Live_App-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel" />
  <img src="https://img.shields.io/badge/Backend-Render_Docker-46E3B7?style=for-the-badge&logo=render&logoColor=black" alt="Render" />
  <img src="https://img.shields.io/badge/Spring_Boot-3.2.4_(Java_21)-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/React-19_%2B_Vite_8-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Database-Supabase_PostgreSQL-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />

  <br /><br />

  # 🛡️ Identity Vault
  ### Blockchain-Backed Digital Identity & Automated KYC Verification Platform

  <p align="center">
    A full-stack, cryptographically verifiable digital identity platform that unifies user onboarding, document KYC verification, Google OAuth2 &amp; OTP authentication, QR credential scanning, and immutable blockchain-style audit logging.
  </p>

  <p align="center">
    <a href="https://identity-vault-beta.vercel.app"><strong>🌐 Live Web App</strong></a>
    &nbsp;•&nbsp;
    <a href="https://identity-vault-4r14.onrender.com"><strong>⚡ Backend API</strong></a>
    &nbsp;•&nbsp;
    <a href="#-quick-start"><strong>🚀 Quick Start</strong></a>
    &nbsp;•&nbsp;
    <a href="#-cloud-deployment"><strong>☁️ Deployment</strong></a>
  </p>

</div>

---

## ✨ Key Features

| Area | Highlights |
| :--- | :--- |
| **🔐 Multi-Factor & OAuth2 Auth** | JWT stateless authentication (`BCrypt`), Google OAuth2 SSO, email OTP verification & password reset via **Brevo HTTPS API** (with SMTP fallback). |
| **🪪 Decentralized Identity (DID)** | Generates unique W3C-style Decentralized Identifiers (`BID-2024-...`) and hashes identity events onto an immutable, tamper-evident block chain. |
| **👥 Role-Based Portals** | Dedicated dashboards for **Users** (upload IDs, track status, share QR credentials), **Verifiers** (live review queue, QR scan verification), and **Admins** (KPI analytics, user governance, audit logs). |
| **📄 Document Vault & PDF Reports** | Encrypted cloud document uploads backed by **Supabase Storage**, interactive document viewer, and downloadable **jsPDF / OpenPDF** verification certificates. |
| **📱 Progressive Web App (PWA)** | Installable React + Vite PWA with responsive Tailwind CSS v4 UI, interactive Recharts analytics, and live QR code generation/scanning. |

---

## 🏗 System Architecture

```mermaid
flowchart LR
    Client["React 19 + Vite PWA<br/>(Vercel)"] -->|HTTPS REST + Bearer JWT| Security["Spring Security 6<br/>& OAuth2 / JWT Filter"]
    
    subgraph Backend ["Spring Boot 3.2.4 (Render Docker)"]
        Security --> Controllers["REST Controllers"]
        Controllers --> Services["Business, Blockchain<br/>& PDF Services"]
        Services --> Mail["Brevo HTTPS API<br/>/ Gmail SMTP"]
    end

    Services -->|JPA / HikariCP| DB[("Supabase PostgreSQL")]
    Services -->|REST Storage API| Bucket[("Supabase Storage Bucket")]
```

---

## 🛠 Tech Stack

<details open>
<summary><strong>Frontend, Backend &amp; Cloud Infrastructure</strong></summary>

- **Frontend:** React 19, TypeScript, Vite 8, Tailwind CSS 4, Recharts 3, Lucide Icons, `qrcode.react`, `html5-qrcode`, `jspdf`, `vite-plugin-pwa`
- **Backend:** Java 21, Spring Boot 3.2.4, Spring Security 6, Spring Data JPA / Hibernate 6, OAuth2 Client, OpenPDF
- **Database & Storage:** PostgreSQL (Supabase Pooler) + Supabase Storage Buckets
- **Email Delivery:** Brevo Transactional Email API (HTTPS) + Spring Mail SMTP fallback
- **Hosting:** Vercel (Frontend) + Render Docker (Backend)

</details>

---

## 📁 Project Structure

```text
Identity-Vault/
├── src/                        # React + TypeScript frontend
│   ├── components/             # Layout, Charts, UI primitives
│   ├── screens/                # Auth, User, Verifier & Admin portals
│   ├── service/                # API client & env-aware URL resolver
│   └── context/                # Global dialog & UI state
├── backend/                    # Spring Boot 3 (Java 21) API
│   ├── src/main/java/          # Controllers, Services, Models, Security & Blockchain
│   ├── src/main/resources/     # application.properties.example (env-driven)
│   ├── Dockerfile              # Multi-stage Maven + Temurin 21 JRE image
│   └── pom.xml
├── vercel.json                 # Vercel SPA routing & build config
└── .env.example                # Frontend environment template
```

---

## 🚀 Quick Start

### Prerequisites
- **Node.js 20+** and **npm**
- **Java 21** and **Maven 3.9+**

### 1. Clone the Repository
```bash
git clone https://github.com/sathishr-ai/Identity-Vault.git
cd Identity-Vault
```

### 2. Configure & Run the Backend
```bash
cd backend
cp src/main/resources/application.properties.example src/main/resources/application.properties
# Fill in your PostgreSQL/Supabase, JWT, Google OAuth2, and Mail/Brevo credentials
mvn spring-boot:run
```
The API starts on `http://localhost:8080`.

### 3. Configure & Run the Frontend
```bash
# From the project root
cp .env.example .env
npm install
npm run dev
```
The web app starts on `http://localhost:8443`.

---

## ☁️ Cloud Deployment

<details>
<summary><strong>Production Architecture (Vercel + Render + Supabase)</strong></summary>

1. **Backend (Render — Docker)**
   - Root Directory: `backend` | Runtime: `Docker`
   - Environment Variables: `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`, `SUPABASE_URL`, `SUPABASE_KEY`, `SUPABASE_BUCKET`, `JWT_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI`, `APP_FRONTEND_URL`, `BREVO_API_KEY`, `MAIL_USERNAME`.
2. **Frontend (Vercel — Vite)**
   - Root Directory: `.` | Build Command: `npm run build` | Output: `dist`
   - Environment Variable: `VITE_API_BASE_URL=https://<your-backend-url>`
3. **Google Cloud Console**
   - Add `https://<your-backend-url>/login/oauth2/code/google` to **Authorized redirect URIs**.

</details>

---

## 🔐 Role-Based Access Control (RBAC)

| Capability | `USER` | `VERIFIER` | `ADMIN` |
| :--- | :---: | :---: | :---: |
| Register / Login / Google OAuth2 / OTP | ✅ | ✅ | ✅ |
| Upload Identity Documents & View Own Profile | ✅ | ✅ | ✅ |
| Generate & Share QR Verification Pass | ✅ | ✅ | ✅ |
| Scan QR & Approve / Reject Pending KYC | ❌ | ✅ | ✅ |
| View Platform Analytics, Audit Logs & Manage Users | ❌ | ❌ | ✅ |

---

<div align="center">
  Built with ❤️ by <a href="https://github.com/sathishr-ai"><strong>Sathish R</strong></a>
</div>
