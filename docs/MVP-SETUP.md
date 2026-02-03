# MVP Setup & Development Workflow

**Status**: Ready to implement  
**Budget**: $150/month Azure credits  
**Timeline**: 8-10 weeks  
**Target**: Single South African school for Phase 1

---

## 🎯 Overview

This guide provides step-by-step instructions to set up the KidsQuiz MVP from scratch, provision Azure resources within budget constraints, and establish a streamlined development workflow.

---

## 📋 Prerequisites Checklist

### Required Tools

- [ ] **.NET 10 SDK** ([Download](https://dotnet.microsoft.com/download/dotnet/10.0))
- [ ] **Node.js 20+** with npm ([Download](https://nodejs.org/))
- [ ] **Azure CLI** ([Install](https://docs.microsoft.com/cli/azure/install-azure-cli))
- [ ] **Git** ([Download](https://git-scm.com/))
- [ ] **VS Code** ([Download](https://code.visualstudio.com/)) with extensions:
    - C# Dev Kit
    - Azure Tools
    - Bicep
    - ESLint
    - Prettier
    - Tailwind CSS IntelliSense

### Azure Subscription

- [ ] Azure subscription with ~$150/month credits
- [ ] Contributor or Owner role
- [ ] Verified email for Azure AD B2C

### GitHub Account

- [ ] GitHub account (free or paid)
- [ ] Personal access token (PAT) for Actions

---

## 🚀 Phase 1: Initial Setup (Week 1, Day 1-2)

### Step 1: Create GitHub Repository

```bash
# Create new repository on GitHub (public, free)
# Name: kidsquiz
# Description: School-based learning platform for kids (Grades 4-6)
# License: Creative Commons BY-NC-SA 4.0
# Add README, .gitignore (.NET, Node)

# Clone locally
git clone https://github.com/yourusername/kidsquiz.git
cd kidsquiz

# Copy planning docs to repo
# (All docs in this conversation should be committed)
```

### Step 2: Initialize Project Structure

```bash
# Create directory structure
mkdir -p src/frontend src/backend infrastructure .github/workflows

# Copy essential files
cp path/to/planning/docs ./docs -r
cp path/to/.gitignore ./.gitignore
cp path/to/LICENSE.md ./LICENSE.md
cp path/to/README.md ./README.md

# Initial commit
git add .
git commit -m "chore: initial project setup with comprehensive planning docs"
git push origin main

# Create develop branch
git checkout -b develop
git push origin develop
```

### Step 3: Set Up Branch Protection (GitHub UI)

1. Go to **Settings > Branches**
2. Add rule for `main`:
    - Require pull request before merging
    - Require approvals: 1
    - Require status checks to pass
    - Include administrators
3. Add rule for `develop`:
    - Require status checks to pass

---

## ☁️ Phase 2: Azure Resource Provisioning (Week 1, Day 2-3)

### Step 1: Login to Azure

```powershell
# Login
az login

# Set subscription (if multiple)
az account list --output table
az account set --subscription "Your Subscription Name"

# Verify
az account show
```

### Step 2: Create Resource Group

```powershell
# Variables
$resourceGroup = "rg-kidsquiz-dev"
$location = "southafricanorth"  # SA North preferred, fallback: uksouth

# Create resource group
az group create `
  --name $resourceGroup `
  --location $location `
  --tags Environment=Development Project=KidsQuiz
```

### Step 3: Deploy Core Services (Budget-Optimized)

#### A. Cosmos DB (Minimal Tier)

```powershell
# Cosmos DB Account
az cosmosdb create `
  --name "cosmos-kidsquiz-dev" `
  --resource-group $resourceGroup `
  --default-consistency-level "Session" `
  --locations regionName=$location failoverPriority=0 isZoneRedundant=False `
  --enable-automatic-failover false `
  --enable-free-tier false

# Set autoscale to minimum (400 RU/s)
az cosmosdb sql database create `
  --account-name "cosmos-kidsquiz-dev" `
  --resource-group $resourceGroup `
  --name "KidsQuizDB" `
  --max-throughput 1000  # Autoscale 400-1000 RU/s

# Create containers (Users, Quizzes, QuizAttempts, Leaderboards, Achievements, DailyChallenges)
# See infrastructure/bicep/cosmos-db.bicep for full script
```

**Cost**: ~$25/month (400 RU/s autoscale)

#### B. App Service (Budget Tier)

```powershell
# App Service Plan (B1 tier - budget-friendly)
az appservice plan create `
  --name "plan-kidsquiz-dev" `
  --resource-group $resourceGroup `
  --location $location `
  --sku B1 `  # Basic tier: $13/month
  --is-linux

# App Service (API)
az webapp create `
  --name "app-kidsquiz-api-dev" `
  --resource-group $resourceGroup `
  --plan "plan-kidsquiz-dev" `
  --runtime "DOTNETCORE:10.0"
```

**Cost**: ~$13/month (B1 tier)

#### C. Static Web App (Free Tier)

```powershell
# Static Web App for frontend
az staticwebapp create `
  --name "stapp-kidsquiz-dev" `
  --resource-group $resourceGroup `
  --location $location `
  --source https://github.com/yourusername/kidsquiz `
  --branch develop `
  --app-location "src/frontend" `
  --api-location "api" `  # If using Azure Functions
  --output-location "dist" `
  --sku Free
```

**Cost**: Free tier (no cost!)

#### D. Blob Storage (Minimal Tier)

```powershell
# Storage Account
az storage account create `
  --name "stkidsquizdev" `  # Must be globally unique, lowercase, no hyphens
  --resource-group $resourceGroup `
  --location $location `
  --sku Standard_LRS `  # Locally redundant
  --kind StorageV2 `
  --access-tier Hot

# Container for assets
az storage container create `
  --name "assets" `
  --account-name "stkidsquizdev" `
  --public-access blob  # Public read for images
```

**Cost**: ~$2/month (minimal storage)

#### E. Azure AD B2C (Free Tier)

```powershell
# Note: Azure AD B2C must be created via Portal (complex setup)
# Follow: https://docs.microsoft.com/en-us/azure/active-directory-b2c/tutorial-create-tenant

# Name: kidsquiz
# Domain: kidsquiz.onmicrosoft.com
# Location: South Africa North (or nearest available)
```

**Setup Steps** (Azure Portal):

1. Create Azure AD B2C tenant
2. Link to subscription
3. Register application (Web)
4. Configure identity providers:
    - Google (OAuth 2.0)
    - Microsoft Account
5. Create user flows:
    - Sign up and sign in (B2C_1_SignUpSignIn)
    - Profile editing (B2C_1_ProfileEdit)
6. Custom attributes: gradeLevel, avatarUrl, parentEmail (optional), schoolDomain

**Cost**: Free tier (up to 50,000 MAU)

#### F. Application Insights

```powershell
# Application Insights
az monitor app-insights component create `
  --app "appi-kidsquiz-dev" `
  --location $location `
  --resource-group $resourceGroup `
  --application-type web
```

**Cost**: ~$10/month (low volume)

### Step 4: Configure Secrets (Azure Key Vault)

```powershell
# Key Vault
az keyvault create `
  --name "kv-kidsquiz-dev" `
  --resource-group $resourceGroup `
  --location $location `
  --sku standard

# Add secrets
az keyvault secret set --vault-name "kv-kidsquiz-dev" --name "CosmosDbConnectionString" --value "..."
az keyvault secret set --vault-name "kv-kidsquiz-dev" --name "AzureAdB2C--ClientSecret" --value "..."
az keyvault secret set --vault-name "kv-kidsquiz-dev" --name "ApplicationInsights--ConnectionString" --value "..."

# Grant App Service access (Managed Identity)
# Enable system-assigned identity on App Service
az webapp identity assign --name "app-kidsquiz-api-dev" --resource-group $resourceGroup

# Get principal ID
$principalId = az webapp identity show --name "app-kidsquiz-api-dev" --resource-group $resourceGroup --query principalId --output tsv

# Grant Key Vault access
az keyvault set-policy `
  --name "kv-kidsquiz-dev" `
  --object-id $principalId `
  --secret-permissions get list
```

**Cost**: Free tier for Key Vault (low usage)

### Total Monthly Cost Estimate

| Service              | Tier                       | Monthly Cost      |
| -------------------- | -------------------------- | ----------------- |
| Cosmos DB            | 400-1000 RU/s autoscale    | $25               |
| App Service          | B1 (Basic)                 | $13               |
| Static Web App       | Free                       | $0                |
| Blob Storage         | Standard LRS, Hot          | $2                |
| Azure AD B2C         | Free (< 50K MAU)           | $0                |
| Application Insights | Pay-as-you-go (low volume) | $10               |
| Key Vault            | Standard                   | $1                |
| **TOTAL**            |                            | **~$51/month** ✅ |

**Well under the $150 budget!** 🎉

---

## 💻 Phase 3: Backend Setup (Week 2)

### Step 1: Initialize .NET Solution

```powershell
cd src/backend

# Create solution
dotnet new sln -n KidsQuiz

# Create projects
dotnet new webapi -n KidsQuiz.Api -o KidsQuiz.Api --framework net10.0
dotnet new classlib -n KidsQuiz.Core -o KidsQuiz.Core --framework net10.0
dotnet new classlib -n KidsQuiz.Infrastructure -o KidsQuiz.Infrastructure --framework net10.0
dotnet new xunit -n KidsQuiz.Tests -o KidsQuiz.Tests --framework net10.0

# Add to solution
dotnet sln add KidsQuiz.Api/KidsQuiz.Api.csproj
dotnet sln add KidsQuiz.Core/KidsQuiz.Core.csproj
dotnet sln add KidsQuiz.Infrastructure/KidsQuiz.Infrastructure.csproj
dotnet sln add KidsQuiz.Tests/KidsQuiz.Tests.csproj

# Add project references
cd KidsQuiz.Api
dotnet add reference ../KidsQuiz.Core/KidsQuiz.Core.csproj
dotnet add reference ../KidsQuiz.Infrastructure/KidsQuiz.Infrastructure.csproj

cd ../KidsQuiz.Infrastructure
dotnet add reference ../KidsQuiz.Core/KidsQuiz.Core.csproj

cd ../KidsQuiz.Tests
dotnet add reference ../KidsQuiz.Api/KidsQuiz.Api.csproj
dotnet add reference ../KidsQuiz.Core/KidsQuiz.Core.csproj
dotnet add reference ../KidsQuiz.Infrastructure/KidsQuiz.Infrastructure.csproj
```

### Step 2: Install NuGet Packages

```powershell
# API project
cd KidsQuiz.Api
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
dotnet add package Microsoft.Identity.Web
dotnet add package Azure.Identity
dotnet add package Azure.Security.KeyVault.Secrets
dotnet add package Microsoft.ApplicationInsights.AspNetCore

# Infrastructure project
cd ../KidsQuiz.Infrastructure
dotnet add package Microsoft.Azure.Cosmos
dotnet add package StackExchange.Redis
dotnet add package Azure.Storage.Blobs

# Test project
cd ../KidsQuiz.Tests
dotnet add package Moq
dotnet add package FluentAssertions
dotnet add package Microsoft.AspNetCore.Mvc.Testing
```

### Step 3: Configure appsettings.json

```json
// KidsQuiz.Api/appsettings.Development.json
{
    "AzureAdB2C": {
        "Instance": "https://kidsquiz.b2clogin.com",
        "Domain": "kidsquiz.onmicrosoft.com",
        "ClientId": "YOUR_CLIENT_ID",
        "SignUpSignInPolicyId": "B2C_1_SignUpSignIn"
    },
    "CosmosDb": {
        "EndpointUri": "https://cosmos-kidsquiz-dev.documents.azure.com:443/",
        "DatabaseName": "KidsQuizDB"
    },
    "BlobStorage": {
        "ConnectionString": "@Microsoft.KeyVault(SecretUri=https://kv-kidsquiz-dev.vault.azure.net/secrets/BlobStorageConnectionString/)"
    },
    "Redis": {
        "ConnectionString": "localhost:6379" // Local dev, optional
    },
    "ApplicationInsights": {
        "ConnectionString": "@Microsoft.KeyVault(SecretUri=https://kv-kidsquiz-dev.vault.azure.net/secrets/ApplicationInsights--ConnectionString/)"
    }
}
```

### Step 4: Run Locally

```powershell
cd KidsQuiz.Api
dotnet run
# API should be running on https://localhost:5001
```

---

## 🎨 Phase 4: Frontend Setup (Week 3)

### Step 1: Initialize React + Vite Project

```powershell
cd src/frontend

# Create Vite project
npm create vite@latest . -- --template react-ts

# Install dependencies
npm install

# Install additional packages
npm install @tanstack/react-query zustand react-router-dom
npm install @azure/msal-browser @azure/msal-react
npm install axios
npm install framer-motion
npm install tailwindcss postcss autoprefixer
npm install react-i18next i18next

# Dev dependencies
npm install -D @types/node
npm install -D eslint @typescript-eslint/parser @typescript-eslint/eslint-plugin
npm install -D prettier eslint-config-prettier
npm install -D @testing-library/react @testing-library/jest-dom vitest
```

### Step 2: Configure Tailwind CSS

```powershell
npx tailwindcss init -p
```

```javascript
// tailwind.config.js
/** @type {import('tailwindcss').Config} */
export default {
    content: ['./index.html', './src/**/*.{js,ts,jsx,tsx}'],
    theme: {
        extend: {
            colors: {
                math: '#3B82F6',
                language: '#A855F7',
                geography: '#10B981',
                science: '#F59E0B',
            },
        },
    },
    plugins: [],
};
```

### Step 3: Configure Environment Variables

```bash
# .env.development
VITE_API_BASE_URL=https://localhost:5001/api
VITE_AZURE_AD_B2C_AUTHORITY=https://kidsquiz.b2clogin.com/kidsquiz.onmicrosoft.com/B2C_1_SignUpSignIn
VITE_AZURE_AD_B2C_CLIENT_ID=YOUR_CLIENT_ID
VITE_AZURE_AD_B2C_REDIRECT_URI=http://localhost:5173/auth/callback
```

### Step 4: Run Locally

```powershell
npm run dev
# Frontend should be running on http://localhost:5173
```

---

## 🔄 Phase 5: CI/CD Setup (Week 1, Day 4-5)

### Step 1: Configure GitHub Actions Secrets

Go to **GitHub Repository > Settings > Secrets and variables > Actions**

Add secrets:

- `AZURE_CREDENTIALS`: Service principal JSON
- `AZURE_SUBSCRIPTION_ID`: Your subscription ID
- `AZURE_RESOURCE_GROUP`: `rg-kidsquiz-dev`
- `AZURE_WEBAPP_NAME`: `app-kidsquiz-api-dev`
- `AZURE_STATIC_WEB_APP_TOKEN`: From Static Web App deployment token

### Step 2: Create Workflow Files

```yaml
# .github/workflows/backend-ci-cd.yml
name: Backend CI/CD

on:
    push:
        branches: [develop, main]
        paths:
            - 'src/backend/**'
    pull_request:
        branches: [develop, main]
        paths:
            - 'src/backend/**'

jobs:
    build-and-test:
        runs-on: ubuntu-latest
        steps:
            - uses: actions/checkout@v4

            - name: Setup .NET 10
              uses: actions/setup-dotnet@v4
              with:
                  dotnet-version: '10.0.x'

            - name: Restore dependencies
              run: dotnet restore
              working-directory: src/backend

            - name: Build
              run: dotnet build --no-restore
              working-directory: src/backend

            - name: Test
              run: dotnet test --no-build --verbosity normal
              working-directory: src/backend

    deploy:
        if: github.ref == 'refs/heads/develop' || github.ref == 'refs/heads/main'
        needs: build-and-test
        runs-on: ubuntu-latest
        steps:
            - uses: actions/checkout@v4

            - name: Setup .NET 10
              uses: actions/setup-dotnet@v4
              with:
                  dotnet-version: '10.0.x'

            - name: Publish
              run: dotnet publish -c Release -o ./publish
              working-directory: src/backend/KidsQuiz.Api

            - name: Deploy to Azure Web App
              uses: azure/webapps-deploy@v2
              with:
                  app-name: ${{ secrets.AZURE_WEBAPP_NAME }}
                  publish-profile: ${{ secrets.AZURE_WEBAPP_PUBLISH_PROFILE }}
                  package: src/backend/KidsQuiz.Api/publish
```

```yaml
# .github/workflows/frontend-ci-cd.yml
name: Frontend CI/CD

on:
    push:
        branches: [develop, main]
        paths:
            - 'src/frontend/**'
    pull_request:
        branches: [develop, main]
        paths:
            - 'src/frontend/**'

jobs:
    build-and-deploy:
        runs-on: ubuntu-latest
        steps:
            - uses: actions/checkout@v4
              with:
                  submodules: true

            - name: Setup Node.js
              uses: actions/setup-node@v4
              with:
                  node-version: '20'
                  cache: 'npm'
                  cache-dependency-path: src/frontend/package-lock.json

            - name: Install dependencies
              run: npm ci
              working-directory: src/frontend

            - name: Build
              run: npm run build
              working-directory: src/frontend
              env:
                  VITE_API_BASE_URL: ${{ secrets.API_BASE_URL }}
                  VITE_AZURE_AD_B2C_CLIENT_ID: ${{ secrets.AZURE_AD_B2C_CLIENT_ID }}

            - name: Deploy to Azure Static Web App
              uses: Azure/static-web-apps-deploy@v1
              with:
                  azure_static_web_apps_api_token: ${{ secrets.AZURE_STATIC_WEB_APP_TOKEN }}
                  repo_token: ${{ secrets.GITHUB_TOKEN }}
                  action: 'upload'
                  app_location: 'src/frontend'
                  output_location: 'dist'
```

---

## 🔧 Development Workflow

### Daily Development Cycle

```bash
# 1. Start your day: Pull latest changes
git checkout develop
git pull origin develop

# 2. Create feature branch
git checkout -b feature/quiz-taking-ui

# 3. Make changes, test locally
# Backend: dotnet run (in src/backend/KidsQuiz.Api)
# Frontend: npm run dev (in src/frontend)

# 4. Commit frequently (conventional commits)
git add .
git commit -m "feat(quiz): add quiz taking UI components"

# 5. Push to remote
git push origin feature/quiz-taking-ui

# 6. Create Pull Request on GitHub
# - Title: "feat(quiz): Add quiz taking UI"
# - Description: What/Why/How
# - Link to issue (if exists)
# - Request 1-2 reviewers

# 7. Address review comments, push updates
git add .
git commit -m "fix: address review comments"
git push

# 8. After approval: Squash and merge to develop
# (via GitHub UI)

# 9. Delete feature branch
git branch -d feature/quiz-taking-ui
git push origin --delete feature/quiz-taking-ui
```

### Testing Locally

```bash
# Backend tests
cd src/backend
dotnet test

# Frontend tests
cd src/frontend
npm test

# E2E tests (Playwright)
npm run test:e2e

# Linting
dotnet format  # Backend
npm run lint   # Frontend
```

### Debugging

**Backend (VS Code)**:

1. Open `src/backend/KidsQuiz.Api`
2. Press F5 (launch.json configured)
3. Set breakpoints in code
4. Test with REST Client or Postman

**Frontend (VS Code + Browser DevTools)**:

1. Run `npm run dev`
2. Open Chrome DevTools (F12)
3. Use React DevTools extension
4. Network tab for API calls

---

## 📊 Monitoring & Cost Management

### Daily Checks

```powershell
# Check resource costs
az consumption usage list `
  --start-date 2026-02-01 `
  --end-date 2026-02-03 `
  --query "[?contains(instanceName, 'kidsquiz')]" `
  --output table

# Check Cosmos DB RU/s usage
az cosmosdb sql database throughput show `
  --account-name "cosmos-kidsquiz-dev" `
  --resource-group $resourceGroup `
  --name "KidsQuizDB"

# Check App Service metrics
az monitor metrics list `
  --resource "/subscriptions/YOUR_SUB_ID/resourceGroups/rg-kidsquiz-dev/providers/Microsoft.Web/sites/app-kidsquiz-api-dev" `
  --metric "CpuPercentage" `
  --start-time 2026-02-03T00:00:00Z `
  --end-time 2026-02-03T23:59:59Z
```

### Weekly Reviews

- Review Application Insights dashboard
- Check error rates and slow queries
- Optimize Cosmos DB queries if high RU/s consumption
- Review and adjust budgets if needed

---

## 🚀 Deployment Checklist

### Before Each Release

- [ ] All tests passing (backend + frontend)
- [ ] Code reviewed and approved
- [ ] Documentation updated
- [ ] Environment variables configured
- [ ] Secrets in Key Vault
- [ ] Database migrations tested
- [ ] Performance tested (load times < 2s)
- [ ] Accessibility checked (WCAG 2.1 AA)
- [ ] Mobile tested (iOS Safari, Android Chrome)
- [ ] Security scan passed (no secrets in code)

### Deployment to Production

```bash
# Merge develop to main (via GitHub PR)
git checkout main
git pull origin main
git merge develop
git push origin main

# Tag release
git tag -a v0.1.0 -m "MVP Release"
git push origin v0.1.0

# GitHub Actions will auto-deploy to production
# Monitor Application Insights for errors
```

---

## 🆘 Troubleshooting

### Common Issues

**Issue**: Cosmos DB connection timeout
**Solution**: Check firewall rules, ensure App Service IP is whitelisted

**Issue**: Azure AD B2C authentication fails
**Solution**: Verify redirect URIs match exactly, check client ID

**Issue**: Static Web App build fails
**Solution**: Check Node version (must be 20+), verify build command

**Issue**: High Cosmos DB RU/s usage
**Solution**: Add indexes, optimize queries, use partition keys

---

## 📚 Additional Resources

- [Azure Cost Management](https://portal.azure.com/#blade/Microsoft_Azure_CostManagement/Menu/overview)
- [Application Insights Dashboard](https://portal.azure.com/#blade/HubsExtension/BrowseResource/resourceType/microsoft.insights%2Fcomponents)
- [Azure AD B2C Documentation](https://docs.microsoft.com/en-us/azure/active-directory-b2c/)
- [Cosmos DB Best Practices](https://docs.microsoft.com/en-us/azure/cosmos-db/best-practice-guide)

---

**Last Updated**: 2026-02-03  
**Version**: 1.0  
**Status**: Ready for MVP implementation

**Next Step**: Begin Week 2 backend development following the [10-week roadmap](./NEXT-STEPS.md).
