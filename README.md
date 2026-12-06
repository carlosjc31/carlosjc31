<div align="center">

# José Carlos Carneiro

**Full Stack Developer · Infrastructure & Cloud (AWS · OCI · Cloudflare) · Automation & AI Agents**

Sorocaba/SP, Brazil 🇧🇷

Open to remote, hybrid or on-site opportunities

<a href="https://www.linkedin.com/in/jose-carlos-carneiro/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="mailto:carlosjc432@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>

</div>

---

## About me

I build systems end to end: from the code to the infrastructure they run on. After **18 years in industrial
process analysis**, I understand the business process before proposing the solution, and then I ship it: from the
database migration and the API to the Docker image, the edge network, the deploy and the backup.

Currently, I develop and operate internal platforms at **Grupo OC**, ship features through an issue-driven workflow
with code review, and build AI agents with the **Claude API (Anthropic)** for process automation, using Spec-Driven Development (SDD)
and written engineering rules to deliver
faster without lowering the bar.

## 🧭 Experience

- **Schaeffler Group**: 18 years in industrial process analysis (SAP, Lean): **−20% unplanned downtime**
- **ASSA ABLOY Group**: 4+ years as Systems Analyst; **built AI agents with the OpenAI API that removed 50% of repetitive manual tasks**, such as extracting ERP data for strategic decisions
- **Grupo OC**: full stack development (CRM, messaging platform, 21 sites), AI agents with the Claude API, server administration, production deploys and backups

## 🎓 Education

- **Fatec Itu**: Technologist in Systems Analysis and Development (ADS) (2023-2026)
- **Fatec Sorocaba**: Technologist in Metallurgical Processes (2016–2019)

## 💼 Professional work — Grupo OC

Private repositories, built in collaboration with [@grupooc](https://github.com/grupooc).

| Product | What I do | Stack |
|---|---|---|
| **OC Hub**: internal CRM/ERP for sales, orders and partners | Full stack features (order pipeline, kanban SLA, filters, notifications, document checklists), database migrations and security tests | Angular SSR · Node.js/Express · Directus · PostgreSQL · Docker Compose |
| **Server & edge infrastructure**: on-premises Linux server and VPS behind Cloudflare | Cloudflare Tunnel, DNS and edge caching rules, blue-green zero-downtime deploys behind Nginx, CI-built Docker images, automated backups | Cloudflare · Nginx · Docker · GitHub Actions · Linux |
| **LIA Service Desk**: multitenant SaaS for customer support over WhatsApp (Built to switch to the official Cloud API) | Contributor | Node.js · Java · Python · Docker |
| **OcZap**: customer mobile app connected to the LIA platform | Contributor | TypeScript |
| **Bot platform**: multitenant B2B chatbots, one backend serving many brands and sites | Author | Node.js · Docker |
| **Corporate sites & sales landing pages**: 21 sites in production | SEO and web performance: load time cut from 9s to 3s, with more traffic and better Google rankings | SvelteKit · TypeScript |

**How we work:** Spec-Driven Development (SDD) · issue-driven development on GitHub Projects · Conventional Commits · pull requests with review ·
automated tests (including XSS and access-control cases) · AI coding agents working under a written contract
(`CLAUDE.md` / `AGENTS.md`) · documented production runbooks.

## 📌 Featured projects

| Project | Highlights |
|---|---|
| **Conecta** _(private repository)_ | Multi-tenant live chat for websites: a ~2.6 KB embeddable widget and an agent dashboard in **React + Vite**, **Fastify + Socket.IO** backend in **TypeScript**, tenant isolation enforced by **PostgreSQL 18 row-level security** and proven by automated tests. Argon2id sessions, **TOTP two-factor auth** with recovery codes, append-only **audit log**, one-time password reset by e-mail, CSP/CSRF hardening; CI with **Playwright E2E**, gitleaks and a non-root Docker image |
| [**projeto-churn**](https://github.com/carlosjc31/projeto-churn) | Telecom churn prediction with an MLOps setup on **Azure** (Container Registry, App Service, managed MySQL), Docker, CI/CD and **FinOps** automation that shuts resources down after hours |
| [**smartroute-logistics**](https://github.com/carlosjc31/smartroute-logistics) | Freight dispatch with ML-based arrival time (ETA): **Java 21 / Spring Boot 3** with hexagonal architecture, Flyway and **Resilience4j** (falls back to a heuristic when the ML service is down), **Python / FastAPI** RandomForest service, **React 19 + TypeScript** dashboard. Tested with **Testcontainers**, shared contract tests, **Playwright E2E** and 80% coverage gates in **GitHub Actions** |
| [**agende-backend**](https://github.com/carlosjc31/agende-backend) · [**agende-frontend**](https://github.com/carlosjc31/agende-frontend) | Healthcare scheduling: **Spring Security + JWT**, role-based access, AES encryption at rest for patient data; mobile app in **React Native + Expo** |
| [**deploy-aws-agenda**](https://github.com/carlosjc31/deploy-aws-agenda) | Full stack Angular + Spring Boot app deployed on **AWS EC2** with Docker and Nginx |
| [**devops-app**](https://github.com/carlosjc31/devops-app) | CI/CD pipeline with GitHub Actions: tests, health check and Docker image tagged by commit SHA |

## 🛠️ Tech stack

**Languages & frameworks**

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![Svelte](https://img.shields.io/badge/SvelteKit-FF3E00?style=flat-square&logo=svelte&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

**Data**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Directus](https://img.shields.io/badge/Directus-263238?style=flat-square&logo=directus&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)

**Cloud & DevOps**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![OCI](https://img.shields.io/badge/OCI-C74634?style=flat-square&logo=oracle&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)


**AI & ML**

![Claude API](https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Spec-Driven Development](https://img.shields.io/badge/Spec--Driven_Development-555555?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-412991?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)

## 🏅 Certifications

[![AWS Certified Cloud Practitioner](https://img.shields.io/badge/AWS-Certified_Cloud_Practitioner-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)](https://www.credly.com/badges/6d9f8fca-82dc-4a02-9ed2-08a3d2789b0d)
[![OCI AI Foundations Associate](https://img.shields.io/badge/OCI_2025-AI_Foundations_Associate-C74634?style=for-the-badge&logo=oracle&logoColor=white)](https://catalog-education.oracle.com/ords/certview/sharebadge?id=394A58AD787A2C9F7F43B6ADA7C727084FC1EBFB5402395689D51CE13322790F)
[![OCI Foundations Associate](https://img.shields.io/badge/OCI_2025-Foundations_Associate-C74634?style=for-the-badge&logo=oracle&logoColor=white)](https://catalog-education.oracle.com/ords/certview/sharebadge?id=C9D15ADCE78C57E8510498DAA8AFF5697F0C0E94484A646924077227A63B3154)

## 🔭 Currently focused on

- **AI agents** with the Claude API and **MCP** servers for business process automation
- **Spec-Driven Development (SDD)**: specs that guide AI-assisted implementation, from requirement to pull request
- Retrieval-augmented generation (RAG) with LangChain
- Production observability and infrastructure as code
