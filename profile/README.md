<div align="center">

# MercatoIQ

**European Football Performance & Financial Intelligence Platform**  
*Course 420-514-MV — Collecte et traitement de données (Cégep Marie-Victorin)*

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![NestJS](https://img.shields.io/badge/NestJS-10-E0234E?style=flat-square&logo=nestjs&logoColor=white)](https://nestjs.com/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![MongoDB](https://img.shields.io/badge/MongoDB-7-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Redis](https://img.shields.io/badge/Redis-7-DC382D?style=flat-square&logo=redis&logoColor=white)](https://redis.io/)

</div>

---

## Repositories

| Repository | Role | Stack |
| :--- | :--- | :--- |
| **[`MercatoIQ`](https://github.com/420-514-MV-Collecte-MercatoIQ/MercatoIQ)** | Root monorepo, Docker Compose, Python Medallion ETL (Bronze → Silver → Gold + U23 ML) & central Issue Tracker | Python, Pandas, NumPy, Scikit-Learn, Docker |
| **[`MercatoIQ-backend`](https://github.com/420-514-MV-Collecte-MercatoIQ/MercatoIQ-backend)** | REST API (`/api/v1`), Silver CRUD, Gold analytical endpoints, JWT/RBAC security, Redis cache & Swagger (`/api/docs`) | NestJS 10, TypeScript, Mongoose, Redis |
| **[`MercatoIQ-frontend`](https://github.com/420-514-MV-Collecte-MercatoIQ/MercatoIQ-frontend)** | Bilingual (EN/FR) dual-theme analytics dashboard, Top-5 League & UCL visualizations, CRUD management & Admin console | React 19, TypeScript, Vite, Tailwind v4, Recharts |

## Quick Start

```bash
git clone --recursive https://github.com/420-514-MV-Collecte-MercatoIQ/MercatoIQ.git
cd MercatoIQ
cp .env.example .env && docker compose up -d
```

## Team

`@amineelghazi` · `@Haroune07` · `@ddryad` · `@Sirmator`