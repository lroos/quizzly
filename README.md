# KidsQuiz - School-Based Learning Platform 🎓

> A clean, ad-free educational quiz platform for intermediate phase students (Grades 4-6) to practice and compete within their school communities.

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4)](https://dotnet.microsoft.com/)
[![React](https://img.shields.io/badge/React-18-61DAFB)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6)](https://www.typescriptlang.org/)

**Inspired by early Facebook's school-based model**: Students compete within their school community, with invitation-only access and school vs school rankings. Running on donations (~$150/month Azure credits). 💚

---

## 📚 Documentation Index

This repository contains comprehensive planning documentation for the KidsQuiz platform. All documentation is located in the `docs/` directory and should be read before starting implementation.

### Planning Documents

1. **[Project Overview](docs/planning/00-PROJECT-OVERVIEW.md)** ⭐ START HERE
    - Vision statement and core principles
    - School-based model (domain validation, school vs school competition)
    - High-level features
    - Technology stack overview
    - Project phases and timeline

2. **[Coding Standards](docs/planning/07-CODING-STANDARDS.md)** 🔧 READ SECOND
    - Development conventions
    - Naming conventions
    - Code style guidelines
    - Git workflow

3. **[Decision Log](docs/planning/DECISION-LOG.md)** 📋 ALL DECISIONS MADE
    - All architectural decisions documented (.NET 10, school-based model, SA-first, budget constraints)
    - No open questions remaining ✅
    - Ready for implementation

### Architecture Documents

3. **[Azure Architecture](docs/architecture/01-AZURE-ARCHITECTURE.md)**
    - Azure services selection and rationale
    - Service configuration
    - Data flow diagrams
    - Cost estimates
    - High availability strategy

4. **[Data Architecture](docs/architecture/02-DATA-ARCHITECTURE.md)**
    - Database design (Cosmos DB)
    - Data models and schemas
    - Redis caching strategy
    - Query patterns
    - Data retention policies

5. **[Security & Authentication](docs/architecture/04-SECURITY-AUTHENTICATION.md)**
    - Azure AD B2C configuration
    - Authentication flows
    - Authorization strategy (RBAC)
    - Data protection and encryption
    - GDPR and COPPA compliance
    - Anti-cheat measures

6. **[UI/UX Design](docs/architecture/05-UI-UX-DESIGN.md)**
    - Design system (colors, typography, spacing)
    - Component library
    - Responsive design strategy
    - Key screen designs
    - Accessibility guidelines

7. **[Deployment & DevOps](docs/architecture/06-DEPLOYMENT-DEVOPS.md)**
    - Environment strategy (dev/staging/prod)
    - Infrastructure as Code (Bicep)
    - CI/CD pipeline (GitHub Actions)
    - Monitoring and alerting
    - Backup and disaster recovery

### Feature Documents

8. **[Feature Specifications](docs/features/03-FEATURE-SPECIFICATIONS.md)**
    - Detailed feature requirements
    - User stories
    - Acceptance criteria
    - API endpoints
    - Phase breakdown (MVP → Phase 2 → Phase 3)

---

## 🚀 Quick Start for MVP

**Budget**: $150/month Azure credits (donation-funded)  
**Timeline**: 8-10 weeks  
**Target**: Single South African school for Phase 1

### Prerequisites

- **Node.js**: v20+ (for frontend)
- **.NET SDK**: v10 LTS (latest, released Nov 2025)
- **Azure CLI**: Latest version
- **Git**: Latest version
- **VS Code**: Recommended IDE with C# Dev Kit, Azure Tools, Bicep extensions

### Complete Setup Guide

**👉 Follow the [MVP Setup & Development Workflow Guide](docs/MVP-SETUP.md) for step-by-step instructions including:**

- Azure resource provisioning (optimized for $150 budget)
- Backend setup (.NET 10)
- Frontend setup (React + Vite)
- CI/CD configuration (GitHub Actions)
- Daily development workflow

### Quick Local Setup

```bash
# Clone repository
git clone https://github.com/yourusername/kidsquiz.git
cd kidsquiz

# Backend
cd src/backend
dotnet restore
dotnet run --project KidsQuiz.Api

# Frontend (separate terminal)
cd src/frontend
npm install
npm run dev
```

_Note: Local development requires Azure resources to be provisioned first. See [MVP Setup Guide](docs/MVP-SETUP.md)._

---

## 🏫 School-Based Model

### How It Works

**Inspired by early Facebook**: Each school domain represents a community.

1. **School Domain Validation**: Users sign in with school email (e.g., `john@mountainhigh.edu.za`)
2. **Invitation-Only**: Schools onboarded gradually with approval
3. **Social Circle**: Kids compete only within their school community
4. **School vs School**: Inter-school rankings and competition
5. **Viral Growth**: Spreads organically within approved schools

### Session Management

After login, kid-friendly choice:

- **"Are you on a school computer?"** → Browser-session only (secure, signs out when tab closes)
- **"Are you on your home device?"** → Extended session (14 days, convenient)

Social sign-in makes re-login instant (already signed in to Google/Microsoft in browser).

### Privacy & Safety (POPIA Compliant)

- **South African Law**: Complies with POPIA (not US COPPA for Phase 1)
- **School-Managed**: Kids already have school IT-managed email accounts
- **Ages 9-12**: School domains validate grade levels
- **Display Names Only**: No real names on leaderboards
- **Future**: If expanding internationally, add GDPR/COPPA compliance

---

## 📖 How to Use This Documentation

### For New Team Members

1. Start with **[Project Overview](docs/planning/00-PROJECT-OVERVIEW.md)** to understand the vision
2. Read **[Coding Standards](docs/planning/07-CODING-STANDARDS.md)** to understand conventions
3. Review relevant architecture documents based on your role:
    - **Frontend Developers**: UI/UX Design, Feature Specifications
    - **Backend Developers**: Data Architecture, Security & Authentication
    - **DevOps Engineers**: Deployment & DevOps, Azure Architecture
    - **Full-Stack**: All documents
4. Reference **[Feature Specifications](docs/features/03-FEATURE-SPECIFICATIONS.md)** when implementing features

### For GitHub Copilot / AI Assistance

When using GitHub Copilot or AI coding assistants, refer to:

- **[Coding Standards](docs/planning/07-CODING-STANDARDS.md)** for project structure and naming conventions
- **[Data Architecture](docs/architecture/02-DATA-ARCHITECTURE.md)** for data models and API patterns
- **[.github/copilot-instructions.md](.github/copilot-instructions.md)** for AI-specific guidance

### For Implementation

Each feature should follow this workflow:

1. Read feature specification in **[Feature Specifications](docs/features/03-FEATURE-SPECIFICATIONS.md)**
2. Understand data requirements from **[Data Architecture](docs/architecture/02-DATA-ARCHITECTURE.md)**
3. Review security considerations in **[Security & Authentication](docs/architecture/04-SECURITY-AUTHENTICATION.md)**
4. Design UI based on **[UI/UX Design](docs/architecture/05-UI-UX-DESIGN.md)**
5. Follow coding standards from **[Coding Standards](docs/planning/07-CODING-STANDARDS.md)**
6. Deploy using instructions in **[Deployment & DevOps](docs/architecture/06-DEPLOYMENT-DEVOPS.md)**

---

## 🏗️ Project Structure

```
quiz/
├── .github/                       # GitHub Actions workflows
│   ├── workflows/                 # CI/CD pipelines
│   └── copilot-instructions.md    # Instructions for GitHub Copilot
├── docs/                          # 📚 ALL DOCUMENTATION (READ FIRST)
│   ├── planning/                  # Planning documents
│   │   ├── 00-PROJECT-OVERVIEW.md
│   │   └── 07-CODING-STANDARDS.md
│   ├── architecture/              # Architecture documents
│   │   ├── 01-AZURE-ARCHITECTURE.md
│   │   ├── 02-DATA-ARCHITECTURE.md
│   │   ├── 04-SECURITY-AUTHENTICATION.md
│   │   ├── 05-UI-UX-DESIGN.md
│   │   └── 06-DEPLOYMENT-DEVOPS.md
│   └── features/                  # Feature specifications
│       └── 03-FEATURE-SPECIFICATIONS.md
├── src/
│   ├── frontend/                  # React + TypeScript app
│   └── backend/                   # .NET 8 API
├── infrastructure/                # Infrastructure as Code (Bicep)
│   ├── bicep/
│   └── scripts/
└── README.md                      # This file
```

---

## 🎯 Project Goals

### Core Objectives

1. **Educational**: Help kids (grades 4-6) practice learned concepts
2. **Engaging**: Fun, gamified experience with leaderboards and achievements
3. **Clean**: Ad-free, distraction-free, focused on learning
4. **Accessible**: Responsive, mobile-friendly, touch-optimized
5. **Secure**: Age-appropriate security, COPPA compliant
6. **Maintainable**: Well-documented, follows best practices

### Success Metrics

- **Engagement**: High quiz completion rate, daily active users
- **Learning**: Measurable score improvements over time
- **Performance**: Page load < 2s, API response < 200ms
- **Reliability**: 99.9% uptime
- **Security**: Zero data breaches, successful auth implementation

---

## 🛠️ Technology Stack

### Frontend

- React 18 + TypeScript
- Vite (build tool)
- Tailwind CSS (styling)
- React Query (data fetching)
- Zustand (state management)
- react-i18next (internationalization-ready)

### Backend

- .NET 10 LTS (C#) - Latest, released Nov 2025
- ASP.NET Core Web API

### Azure Services (Budget-Optimized ~$51/month)

- Azure Static Web Apps (frontend hosting) - **Free**
- Azure App Service B1 (backend API) - **$13/month**
- Azure Cosmos DB (400 RU/s autoscale) - **$25/month**
- Azure Cache for Redis - **Evaluating** (may use app memory cache instead)
- Azure Blob Storage - **$2/month**
- Azure AD B2C (authentication) - **Free** (< 50K MAU)
- Application Insights (monitoring) - **$10/month**

### DevOps

- GitHub Actions (CI/CD)
- Azure Bicep (Infrastructure as Code)

**Total Monthly Cost**: ~$51/month (well under $150 budget) ✅

---

## 📅 Development Phases

### Phase 1: MVP (8-10 weeks)

- User authentication (social sign-in)
- Quiz taking experience (2 subjects)
- Leaderboards (daily/weekly/monthly)
- Basic statistics dashboard
- Deploy to Azure

### Phase 2: Enhanced Features (6-8 weeks)

- All 4 subjects (Math, Language, Geography, Science)
- All 5 game modes
- Achievement system
- Daily challenge
- Enhanced anti-cheat

### Phase 3: Community & Growth (TBD)

- Teacher/Parent dashboard
- Class/Group features
- Custom quiz creation
- Localization
- Accessibility enhancements

---

## 🤝 Contributing

### Getting Started

1. Read all documentation in `docs/` folder
2. Follow coding standards in **[Coding Standards](docs/planning/07-CODING-STANDARDS.md)**
3. Create a feature branch: `feature/your-feature-name`
4. Make changes, write tests
5. Submit PR with detailed description
6. Ensure all CI checks pass
7. Request review from 2+ team members

### Pull Request Guidelines

- Use conventional commit format
- Include tests for new features
- Update documentation if needed
- Add screenshots for UI changes
- Ensure no merge conflicts

---

## 📝 License

**Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)**

- ✅ **You can**: Use, modify, and share this project freely (with attribution)
- ✅ **You must**: Give credit, indicate changes, share alike under same license
- ❌ **You cannot**: Use for commercial purposes

This ensures the project stays open, educational, and donation-funded.

See [LICENSE.md](LICENSE.md) for full legal text.

---

## 📞 Contact

For questions or discussions, please open an issue or reach out to the project maintainers.

---

## ⚠️ Important Notes

- **Documentation is King**: Always refer to docs before coding
- **Security First**: Never commit secrets, always use Key Vault
- **Test Everything**: Unit tests, integration tests, E2E tests
- **Mobile-First**: Always test on mobile devices
- **Accessibility**: WCAG 2.1 AA compliance is a requirement
- **Performance**: Monitor Application Insights, optimize continuously

---

**Last Updated**: 2026-02-03  
**Status**: Planning Phase Complete ✅ | All Decisions Made ✅ | Ready for MVP Implementation 🚀  
**Budget**: $150/month Azure credits (donation-funded) | **Estimated Cost**: ~$51/month ✅
