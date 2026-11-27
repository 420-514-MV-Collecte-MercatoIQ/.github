<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/420-514-MV-Collecte-MercatoIQ/.github/main/profile/logo-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/420-514-MV-Collecte-MercatoIQ/.github/main/profile/logo-light.svg">
  <img alt="MercatoIQ" src="https://raw.githubusercontent.com/420-514-MV-Collecte-MercatoIQ/.github/main/profile/logo-light.svg" width="56" height="56">
</picture>

# MercatoIQ

**European Football Performance & Financial Intelligence Platform**  
*Course 420-514-MV, Collecte et traitement de données (Cégep Marie-Victorin)*

[![Python](https://img.shields.io/badge/Python-3.11+-1E293B?style=flat-square&logo=python&logoColor=3776AB&labelColor=0F172A)](https://www.python.org/)
[![NestJS](https://img.shields.io/badge/NestJS-10-1E293B?style=flat-square&logo=nestjs&logoColor=E0234E&labelColor=0F172A)](https://nestjs.com/)
[![React](https://img.shields.io/badge/React-19-1E293B?style=flat-square&logo=react&logoColor=61DAFB&labelColor=0F172A)](https://react.dev/)
[![MongoDB](https://img.shields.io/badge/MongoDB-7-1E293B?style=flat-square&logo=mongodb&logoColor=47A248&labelColor=0F172A)](https://www.mongodb.com/)
[![Redis](https://img.shields.io/badge/Redis-7-1E293B?style=flat-square&logo=redis&logoColor=DC382D&labelColor=0F172A)](https://redis.io/)

</div>

## Repositories

| Repository | Role | Stack |
| :--- | :--- | :--- |
| **[`MercatoIQ`](https://github.com/420-514-MV-Collecte-MercatoIQ/MercatoIQ)** | Root monorepo, Docker Compose, Python Medallion ETL (Bronze, Silver, Gold + U23 ML) and central Issue Tracker | Python, Pandas, NumPy, Scikit-Learn, Docker |
| **[`MercatoIQ-backend`](https://github.com/420-514-MV-Collecte-MercatoIQ/MercatoIQ-backend)** | REST API (`/api/v1`), Silver CRUD, Gold analytical endpoints, JWT/RBAC security, Redis cache and Swagger (`/api/docs`) | NestJS 10, TypeScript, Mongoose, Redis |
| **[`MercatoIQ-frontend`](https://github.com/420-514-MV-Collecte-MercatoIQ/MercatoIQ-frontend)** | Bilingual (EN/FR) dual theme analytics dashboard, Top 5 League & UCL visualizations, CRUD management and Admin console | React 19, TypeScript, Vite, Tailwind v4, Recharts |

## Quick Start

```bash
git clone --recursive https://github.com/420-514-MV-Collecte-MercatoIQ/MercatoIQ.git
cd MercatoIQ
cp .env.example .env && docker compose up -d
```

## Team

`@amineelghazi` · `@Haroune07` · `@ddryad` · `@Sirmator`