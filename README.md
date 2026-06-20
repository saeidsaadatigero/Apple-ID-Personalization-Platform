<div align="center">

# 🍎 Apple ID Personalization Platform

**Backend & DevOps of an Automated Apple ID E-commerce System**

[![Django](https://img.shields.io/badge/Django-6.0.3-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![DRF](https://img.shields.io/badge/Django%20REST%20Framework-3.15-ff1709?style=for-the-badge&logo=django&logoColor=white)](https://www.django-rest-framework.org/)
[![Celery](https://img.shields.io/badge/Celery-5.3.6-a9cc54?style=for-the-badge&logo=celery&logoColor=white)](https://docs.celeryq.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-7.2-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![Playwright](https://img.shields.io/badge/Playwright-1.60-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)](https://playwright.dev/)
[![Docker](https://img.shields.io/badge/Docker-24-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Nginx](https://img.shields.io/badge/Nginx-1.24-009639?style=for-the-badge&logo=nginx&logoColor=white)](https://nginx.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

**Scalable Django backend + DevOps infrastructure for purchasing and AI-powered personalization of Apple ID accounts**

[🇬🇧 English](README.md) | [🇮🇷 فارسی](README.fa.md)

</div>

---

## 📋 Table of Contents

- [🎯 Overview](#-overview)
- [✨ My Contributions](#-my-contributions)
- [🏗️ Architecture](#️-architecture)
- [🔄 Workflow](#-workflow)
- [🛠️ Tech Stack](#️-tech-stack)
- [📊 API Endpoints](#-api-endpoints)
- [🤖 Bot Automation](#-bot-automation)
- [💰 Pricing & VAT](#-pricing--vat)
- [📈 Admin Dashboard](#-admin-dashboard)
- [🔒 Security](#-security)
- [🚀 Deployment](#-deployment)
- [📁 Project Structure](#-project-structure)
- [👨‍💻 Developer](#-developer)

---

## 🎯 Overview

**Apple ID Personalization Platform** is a robust, production-ready system for automated purchase and customization of Apple ID accounts.

The platform integrates with Plati.ru marketplace, Zarinpal payment gateway, and uses Playwright-based intelligent bots to deliver fully personalized accounts at scale.

**I was responsible for the entire Backend development and DevOps infrastructure** of this project.

---

## ✨ My Contributions (Backend & DevOps)

### Backend Development
- Designed and implemented complete modular Django architecture
- Developed RESTful APIs with Django REST Framework
- Built asynchronous task system using Celery + Redis
- Implemented integrations with Zarinpal, Plati.ru, FarazSMS, and Arvan AI
- Developed complex business logic (pricing, VAT, order processing)
- Designed secure OTP + JWT authentication system
- Built real-time progress tracking and comprehensive logging

### DevOps & Infrastructure
- Designed and implemented full Docker + Docker Compose setup
- Configured production-ready Nginx + Gunicorn deployment
- Set up CI/CD pipeline with GitLab CI
- Optimized database performance and Redis caching strategy
- Implemented secure secret management and logging system
- Prepared deployment documentation and server hardening

---

## 🏗️ Architecture

```mermaid
flowchart TD
    subgraph Frontend
        A[Next.js Customer UI]
        B[Next.js Support UI]
    end

    subgraph "Django Backend (My Work)"
        C[Django REST Framework API]
        D[Users & OTP Auth]
        E[Products & Pricing]
        F[Orders & Delivery]
        G[Customization Engine]
        H[Core Logs & Analytics]
    end

    subgraph Infrastructure
        I[(PostgreSQL)]
        J[Redis]
        K[Celery Workers]
        L[Nginx + Gunicorn]
    end

    subgraph External
        M[Zarinpal]
        N[Plati.ru]
        O[FarazSMS]
        P[Arvan AI]
        Q[Bridge Proxy]
    end

    A & B --> L --> C
    C --> D & E & F & G & H
    C <--> I & J
    K --> M & N & O & P & Q
```

---

## 🔄 Workflow

### Purchase Flow
```mermaid
flowchart LR
    Customer --> Browse --> Pay[Zarinpal] --> Celery --> Plati[Buy Account] --> Deliver --> SMS
```

### Personalization Flow
```mermaid
flowchart LR
    Buy[Buy Apple ID] --> Personalize[Customization] --> PayExtra[Extra Fee] --> Bot[Playwright Bot] --> Complete[Personalized Account]
```

---

## 🛠️ Tech Stack

### Backend
| Technology              | Version    | Purpose |
|------------------------|------------|---------|
| **Django**             | 6.0.3      | Web Framework |
| **DRF**                | 3.15+      | REST API |
| **SimpleJWT**          | 5.3+       | Authentication |
| **Celery**             | 5.3+       | Async Tasks |
| **PostgreSQL**         | 16+        | Database |
| **Redis**              | 7.2+       | Cache & Broker |
| **drf-spectacular**    | 0.27+      | API Documentation |

### DevOps & Automation
| Technology       | Version   | Purpose |
|------------------|-----------|---------|
| **Docker**       | Latest    | Containerization |
| **Nginx**        | 1.24+     | Reverse Proxy |
| **Gunicorn**     | Latest    | WSGI Server |
| **Playwright**   | 1.60+     | Browser Automation |
| **GitLab CI/CD** | -         | Deployment Pipeline |

---

## 📊 API Endpoints

### Authentication
- `POST /api/users/request-otp/`
- `POST /api/users/verify-otp/`
- `POST /api/users/logout/`
- `POST /api/token/refresh/`

### Products & Orders
- `GET /api/products/`
- `POST /api/products/{id}/purchase/`
- `GET /api/orders/history/`

### Customization
- `POST /api/customization/create/`
- `POST /api/customization/{id}/start/`
- `GET /api/customization/{id}/progress/`

---

## 🤖 Bot Automation

**Key Features:**
- Headless Chrome with strong anti-detection
- Human-like behavior and random delays
- Smart security question brute-force (6 combinations)
- Automatic Apple-compliant password generation
- Real-time progress tracking
- Robust error recovery & retry mechanism

**Bot States:**  
`START → LOGIN → SECURITY_QUESTIONS → PROFILE_UPDATE → SECURITY_UPDATE → PASSWORD_UPDATE → VERIFY → COMPLETE`

---

## 💰 Pricing & VAT

```python
Base (USD) + Margin (USD) = Subtotal
Subtotal × Tether Rate (IRR) = Price (IRR)
Price (IRR) × 1.10 = Final Price (incl. VAT)
```

**Example:**  
Base: $2.00 | Margin: $1.00 | Rate: 176,650 IRR → **Final: 582,945 IRR**

---

## 📈 Admin Dashboard
- Real-time financial metrics (Revenue, Profit, VAT)
- Order management & manual intervention
- Excel export with charts
- Success rate & performance analytics

---

## 🔒 Security
- JWT Authentication (15min access + 7day refresh)
- Token blacklisting
- SMS OTP verification
- Environment-based secrets
- Rate limiting & CORS
- Isolated bot sessions

---

## 🚀 Deployment

**Production Stack (Designed & Implemented by Me):**
- Ubuntu 24.04 LTS
- Docker + Docker Compose
- Nginx + Gunicorn
- PostgreSQL + Redis
- GitLab CI/CD Pipeline

**Minimum Server Requirements:**
- 2 CPU Cores
- 4 GB RAM
- 50 GB SSD

---

## 📁 Project Structure

```bash
appleid-personalization/
├── backend/              # Django Backend (My Work)
│   ├── apps/             # users, products, orders, customization, core_logs
│   ├── config/
│   ├── integrations/     # Third-party services
│   └── manage.py
├── bot/                  # Automation Engine
├── deploy/               # Nginx, Gunicorn, Docker configs (My Work)
├── docs/
├── .gitlab-ci.yml
├── docker-compose.yml
├── README.md
└── LICENSE
```

---

## 👨‍💻 Developer

**Saeid Saadatigero**

- **GitHub:** [@saeidsaadatigero](https://github.com/saeidsaadatigero)
- **Email:** saeidsaadatigero@gmail.com
- **LinkedIn:** [Saeid Saadatigero](https://linkedin.com/in/saeidsaadatigero)

**Role:** Backend Developer & DevOps Engineer

---

<div align="center">

**Made with ❤️**

⭐ If you find this project useful, please give it a star!

</div>
