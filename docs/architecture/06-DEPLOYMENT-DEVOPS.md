# Deployment & DevOps Strategy

## Overview

This document outlines the deployment strategy, CI/CD pipeline, infrastructure as code (IaC), monitoring, and operational procedures for the KidsQuiz platform.

---

## Environment Strategy

### Environments

**1. Development (Dev)**

- **Purpose**: Active development and feature testing
- **Branch**: `develop`
- **URL**: `https://dev.kidsquiz.com`
- **Database**: Separate Cosmos DB instance (dev data)
- **Auto-deploy**: Yes (on push to develop branch)
- **Cost Optimization**: Lower SKUs, auto-shutdown during off-hours

**2. Staging (QA/Pre-Production)**

- **Purpose**: Pre-release testing, QA validation
- **Branch**: `release/*` or `main` (pre-prod slot)
- **URL**: `https://staging.kidsquiz.com`
- **Database**: Separate Cosmos DB (production-like data)
- **Auto-deploy**: No (manual approval required)
- **Cost**: Production-equivalent SKUs

**3. Production (Prod)**

- **Purpose**: Live user-facing environment
- **Branch**: `main`
- **URL**: `https://kidsquiz.com`
- **Database**: Production Cosmos DB
- **Auto-deploy**: No (manual approval + smoke tests)
- **High Availability**: Multi-region, auto-scaling

### Environment Configuration

**Managed via**:

- Azure App Configuration (for feature flags, settings)
- Azure Key Vault (for secrets)
- Environment-specific `appsettings.{Environment}.json` files

**Environment Variables**:

```yaml
# Common across all environments
APP_NAME: kidsquiz
API_VERSION: v1
LOG_LEVEL: Information

# Environment-specific (via Key Vault references)
COSMOS_DB_CONNECTION_STRING: '@Microsoft.KeyVault(SecretUri=...)'
REDIS_CONNECTION_STRING: '@Microsoft.KeyVault(SecretUri=...)'
AZURE_AD_B2C_CLIENT_ID: '@Microsoft.KeyVault(SecretUri=...)'
AZURE_AD_B2C_CLIENT_SECRET: '@Microsoft.KeyVault(SecretUri=...)'
```

---

## Infrastructure as Code (IaC)

### Tool: Azure Bicep

**Why Bicep over Terraform**:

- Native Azure support (first-party)
- Simpler syntax than ARM templates
- Tight VS Code integration
- Strong type checking

### Repository Structure

```
infrastructure/
├── bicep/
│   ├── main.bicep               # Main orchestrator
│   ├── modules/
│   │   ├── app-service.bicep    # App Service module
│   │   ├── cosmos-db.bicep      # Cosmos DB module
│   │   ├── redis.bicep          # Redis cache module
│   │   ├── storage.bicep        # Blob storage module
│   │   ├── static-web-app.bicep # Static Web App module
│   │   ├── key-vault.bicep      # Key Vault module
│   │   └── monitoring.bicep     # Application Insights
│   ├── parameters/
│   │   ├── dev.parameters.json
│   │   ├── staging.parameters.json
│   │   └── prod.parameters.json
│   └── README.md
└── scripts/
    ├── deploy.sh                # Deployment script
    ├── teardown.sh              # Cleanup script
    └── validate.sh              # Pre-deployment validation
```

### Main Bicep Template

```bicep
// main.bicep
targetScope = 'resourceGroup'

@description('Environment name (dev, staging, prod)')
param environment string

@description('Location for all resources')
param location string = resourceGroup().location

@description('Unique suffix for resource names')
param uniqueSuffix string = uniqueString(resourceGroup().id)

// Variables
var appName = 'kidsquiz'
var resourcePrefix = '${appName}-${environment}'

// Key Vault (must be deployed first)
module keyVault 'modules/key-vault.bicep' = {
  name: '${resourcePrefix}-keyvault-deployment'
  params: {
    name: '${resourcePrefix}-kv-${uniqueSuffix}'
    location: location
    environment: environment
  }
}

// Cosmos DB
module cosmosDb 'modules/cosmos-db.bicep' = {
  name: '${resourcePrefix}-cosmosdb-deployment'
  params: {
    accountName: '${resourcePrefix}-cosmos'
    location: location
    environment: environment
    databaseName: 'kidsquiz-db'
    containers: [
      { name: 'users', partitionKey: '/userId' }
      { name: 'quizzes', partitionKey: '/subjectId' }
      { name: 'quizAttempts', partitionKey: '/userId' }
      { name: 'leaderboards', partitionKey: '/period' }
      { name: 'achievements', partitionKey: '/category' }
      { name: 'dailyChallenges', partitionKey: '/date' }
    ]
  }
}

// Redis Cache
module redis 'modules/redis.bicep' = {
  name: '${resourcePrefix}-redis-deployment'
  params: {
    name: '${resourcePrefix}-redis'
    location: location
    environment: environment
    sku: environment == 'prod' ? 'Standard' : 'Basic'
    capacity: environment == 'prod' ? 2 : 1
  }
}

// Blob Storage
module storage 'modules/storage.bicep' = {
  name: '${resourcePrefix}-storage-deployment'
  params: {
    name: '${appName}${environment}storage${uniqueSuffix}'
    location: location
    containers: ['flags', 'icons', 'avatars', 'backgrounds']
  }
}

// App Service (API)
module appService 'modules/app-service.bicep' = {
  name: '${resourcePrefix}-appservice-deployment'
  params: {
    name: '${resourcePrefix}-api'
    location: location
    environment: environment
    sku: environment == 'prod' ? 'P1V3' : 'B2'
    alwaysOn: environment == 'prod'
    keyVaultName: keyVault.outputs.keyVaultName
  }
}

// Static Web App (Frontend)
module staticWebApp 'modules/static-web-app.bicep' = {
  name: '${resourcePrefix}-staticwebapp-deployment'
  params: {
    name: '${resourcePrefix}-frontend'
    location: location
    sku: environment == 'prod' ? 'Standard' : 'Free'
    repositoryUrl: 'https://github.com/yourusername/kidsquiz'
    branch: environment == 'prod' ? 'main' : 'develop'
  }
}

// Application Insights
module monitoring 'modules/monitoring.bicep' = {
  name: '${resourcePrefix}-monitoring-deployment'
  params: {
    name: '${resourcePrefix}-insights'
    location: location
  }
}

// Outputs
output apiUrl string = appService.outputs.appServiceUrl
output frontendUrl string = staticWebApp.outputs.staticWebAppUrl
output cosmosDbEndpoint string = cosmosDb.outputs.cosmosDbEndpoint
```

### Deployment Script

```bash
#!/bin/bash
# scripts/deploy.sh

set -e  # Exit on error

ENVIRONMENT=$1
RESOURCE_GROUP="rg-kidsquiz-${ENVIRONMENT}"
LOCATION="eastus"

if [ -z "$ENVIRONMENT" ]; then
  echo "Usage: ./deploy.sh [dev|staging|prod]"
  exit 1
fi

echo "🚀 Deploying KidsQuiz infrastructure to ${ENVIRONMENT}..."

# Create resource group if it doesn't exist
az group create \
  --name "$RESOURCE_GROUP" \
  --location "$LOCATION"

# Validate Bicep template
echo "✅ Validating Bicep template..."
az deployment group validate \
  --resource-group "$RESOURCE_GROUP" \
  --template-file bicep/main.bicep \
  --parameters bicep/parameters/${ENVIRONMENT}.parameters.json

# Deploy infrastructure
echo "🔧 Deploying infrastructure..."
az deployment group create \
  --resource-group "$RESOURCE_GROUP" \
  --template-file bicep/main.bicep \
  --parameters bicep/parameters/${ENVIRONMENT}.parameters.json \
  --mode Incremental \
  --verbose

echo "✅ Deployment complete!"
```

---

## CI/CD Pipeline

### Tool: GitHub Actions

**Why GitHub Actions**:

- Native GitHub integration
- Free for public repos, generous for private
- Azure deployment actions available
- Integrated with Azure Static Web Apps

### Workflow Structure

```
.github/
├── workflows/
│   ├── ci-frontend.yml          # Frontend CI
│   ├── ci-backend.yml           # Backend CI
│   ├── cd-deploy-dev.yml        # Deploy to Dev
│   ├── cd-deploy-staging.yml    # Deploy to Staging
│   ├── cd-deploy-prod.yml       # Deploy to Production
│   └── infrastructure.yml       # IaC deployment
└── actions/
    ├── setup-node/              # Custom action: Setup Node.js
    ├── setup-dotnet/            # Custom action: Setup .NET
    └── run-tests/               # Custom action: Run tests
```

### Frontend CI Pipeline

```yaml
# .github/workflows/ci-frontend.yml
name: Frontend CI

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
    build-and-test:
        runs-on: ubuntu-latest

        steps:
            - name: Checkout code
              uses: actions/checkout@v4

            - name: Setup Node.js
              uses: actions/setup-node@v4
              with:
                  node-version: '20'
                  cache: 'npm'
                  cache-dependency-path: src/frontend/package-lock.json

            - name: Install dependencies
              working-directory: src/frontend
              run: npm ci

            - name: Lint code
              working-directory: src/frontend
              run: npm run lint

            - name: Type check
              working-directory: src/frontend
              run: npm run type-check

            - name: Run unit tests
              working-directory: src/frontend
              run: npm run test:unit -- --coverage

            - name: Build app
              working-directory: src/frontend
              run: npm run build
              env:
                  VITE_API_URL: https://api-dev.kidsquiz.com

            - name: Upload build artifacts
              uses: actions/upload-artifact@v4
              with:
                  name: frontend-build
                  path: src/frontend/dist
                  retention-days: 7

            - name: Upload coverage reports
              uses: codecov/codecov-action@v3
              with:
                  directory: src/frontend/coverage
```

### Backend CI Pipeline

```yaml
# .github/workflows/ci-backend.yml
name: Backend CI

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
            - name: Checkout code
              uses: actions/checkout@v4

            - name: Setup .NET
              uses: actions/setup-dotnet@v4
              with:
                  dotnet-version: '8.0.x'

            - name: Restore dependencies
              working-directory: src/backend
              run: dotnet restore

            - name: Build solution
              working-directory: src/backend
              run: dotnet build --no-restore --configuration Release

            - name: Run unit tests
              working-directory: src/backend
              run: |
                  dotnet test \
                    --no-build \
                    --configuration Release \
                    --logger "trx;LogFileName=test-results.trx" \
                    --collect:"XPlat Code Coverage" \
                    -- DataCollectionRunSettings.DataCollectors.DataCollector.Configuration.Format=opencover

            - name: Publish test results
              uses: EnricoMi/publish-unit-test-result-action@v2
              if: always()
              with:
                  files: '**/test-results.trx'

            - name: Upload coverage reports
              uses: codecov/codecov-action@v3
              with:
                  directory: src/backend/**/coverage

            - name: Publish API
              working-directory: src/backend/KidsQuiz.Api
              run: dotnet publish --configuration Release --output ./publish

            - name: Upload publish artifacts
              uses: actions/upload-artifact@v4
              with:
                  name: backend-publish
                  path: src/backend/KidsQuiz.Api/publish
                  retention-days: 7
```

### Deploy to Production

```yaml
# .github/workflows/cd-deploy-prod.yml
name: Deploy to Production

on:
    workflow_dispatch: # Manual trigger only
    push:
        branches: [main]
        paths:
            - 'src/**'

jobs:
    deploy-infrastructure:
        runs-on: ubuntu-latest
        environment: production # Requires approval

        steps:
            - name: Checkout code
              uses: actions/checkout@v4

            - name: Azure Login
              uses: azure/login@v1
              with:
                  creds: ${{ secrets.AZURE_CREDENTIALS_PROD }}

            - name: Deploy Bicep template
              uses: azure/arm-deploy@v1
              with:
                  resourceGroupName: rg-kidsquiz-prod
                  template: infrastructure/bicep/main.bicep
                  parameters: infrastructure/bicep/parameters/prod.parameters.json

    deploy-backend:
        needs: deploy-infrastructure
        runs-on: ubuntu-latest
        environment: production

        steps:
            - name: Checkout code
              uses: actions/checkout@v4

            - name: Download backend artifacts
              uses: actions/download-artifact@v4
              with:
                  name: backend-publish
                  path: ./publish

            - name: Azure Login
              uses: azure/login@v1
              with:
                  creds: ${{ secrets.AZURE_CREDENTIALS_PROD }}

            - name: Deploy to Azure App Service
              uses: azure/webapps-deploy@v2
              with:
                  app-name: kidsquiz-prod-api
                  package: ./publish

            - name: Run smoke tests
              run: |
                  curl -f https://api.kidsquiz.com/health || exit 1

    deploy-frontend:
        needs: deploy-infrastructure
        runs-on: ubuntu-latest
        environment: production

        steps:
            - name: Checkout code
              uses: actions/checkout@v4

            - name: Setup Node.js
              uses: actions/setup-node@v4
              with:
                  node-version: '20'

            - name: Build frontend
              working-directory: src/frontend
              run: |
                  npm ci
                  npm run build
              env:
                  VITE_API_URL: https://api.kidsquiz.com
                  VITE_AZURE_B2C_TENANT: kidsquizprod.onmicrosoft.com

            - name: Deploy to Azure Static Web Apps
              uses: Azure/static-web-apps-deploy@v1
              with:
                  azure_static_web_apps_api_token: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN_PROD }}
                  repo_token: ${{ secrets.GITHUB_TOKEN }}
                  action: 'upload'
                  app_location: 'src/frontend'
                  output_location: 'dist'

    post-deployment:
        needs: [deploy-backend, deploy-frontend]
        runs-on: ubuntu-latest

        steps:
            - name: Run E2E tests
              run: |
                  # Run Playwright tests against production
                  npm run test:e2e -- --config=playwright.prod.config.ts

            - name: Notify team
              uses: slackapi/slack-github-action@v1
              with:
                  payload: |
                      {
                        "text": "✅ KidsQuiz deployed to production successfully!"
                      }
              env:
                  SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

---

## Deployment Strategy

### Blue-Green Deployment (Production)

**Concept**: Two identical production environments (Blue and Green). One serves live traffic, the other is idle. Deploy to idle, test, then switch traffic.

**Azure Implementation**: Use deployment slots in Azure App Service

```bash
# Deploy to staging slot (Green)
az webapp deployment slot create \
  --name kidsquiz-prod-api \
  --resource-group rg-kidsquiz-prod \
  --slot staging

# Deploy code to staging slot
az webapp deploy \
  --name kidsquiz-prod-api \
  --resource-group rg-kidsquiz-prod \
  --slot staging \
  --src-path ./publish.zip

# Test staging slot
curl https://kidsquiz-prod-api-staging.azurewebsites.net/health

# Swap slots (Green becomes Blue, instant switch)
az webapp deployment slot swap \
  --name kidsquiz-prod-api \
  --resource-group rg-kidsquiz-prod \
  --slot staging
```

**Benefits**:

- Zero downtime
- Instant rollback (swap back)
- Test in production-like environment before go-live

### Rolling Deployment (Multi-Instance)

**For scaled-out App Service** (multiple instances):

- Deploy to one instance at a time
- Azure handles this automatically with App Service deployment

### Canary Deployment (Phase 3)

**Concept**: Deploy to small % of users, monitor, gradually increase

**Azure Implementation**: Azure Traffic Manager or Application Gateway

```yaml
# Route 10% to new version, 90% to stable
Traffic Split:
    - Version: v2.0 (new)
      Weight: 10%
    - Version: v1.9 (stable)
      Weight: 90%

# Gradually increase after monitoring
# Day 1: 10% / 90%
# Day 2: 25% / 75%
# Day 3: 50% / 50%
# Day 4: 100% / 0% (full rollout)
```

---

## Database Migrations

### Strategy: Code-First with Manual Review

**Tools**:

- Entity Framework Core migrations (if using EF Core)
- Custom migration scripts for Cosmos DB (schema-less, but indexes/containers)

### Migration Process

```csharp
// Example: Adding a new container
public class CreateAchievementsContainer : IMigration
{
    public async Task UpAsync(CosmosClient client)
    {
        var database = client.GetDatabase("kidsquiz-db");
        await database.CreateContainerIfNotExistsAsync(
            id: "achievements",
            partitionKeyPath: "/category",
            throughput: 1000
        );
    }

    public async Task DownAsync(CosmosClient client)
    {
        var database = client.GetDatabase("kidsquiz-db");
        await database.GetContainer("achievements").DeleteContainerAsync();
    }
}
```

**Migration Workflow**:

1. Developer creates migration script
2. Test in Dev environment
3. Review in PR (must be approved by 2+ devs)
4. Run in Staging (manual approval)
5. Run in Production (during maintenance window or via blue-green)

**Rollback Plan**:

- All migrations have `DownAsync` method
- Backup database before migrations
- Test rollback in Staging first

---

## Monitoring & Alerting

### Application Insights Dashboards

**1. Performance Dashboard**

- Page load times (P50, P95, P99)
- API response times
- Database query duration
- Redis latency
- Error rates

**2. User Behavior Dashboard**

- Daily Active Users (DAU)
- Quiz starts vs completions
- Popular subjects/quizzes
- Average session duration
- Conversion funnels

**3. Infrastructure Dashboard**

- CPU and memory usage
- Network throughput
- Disk I/O
- RU/s consumption (Cosmos DB)
- Redis memory usage

### Alerts

```yaml
Alerts:
    - Name: High Error Rate
      Condition: Error rate > 1% for 5 minutes
      Severity: High
      Action: PagerDuty + Email

    - Name: Slow API Response
      Condition: P95 response time > 1 second for 10 minutes
      Severity: Medium
      Action: Email

    - Name: High RU/s Consumption
      Condition: Cosmos DB RU/s > 80% for 5 minutes
      Severity: Medium
      Action: Email + Auto-scale trigger

    - Name: App Service CPU
      Condition: CPU > 80% for 15 minutes
      Severity: Medium
      Action: Email + Auto-scale trigger

    - Name: Redis Memory
      Condition: Memory usage > 90%
      Severity: High
      Action: PagerDuty + Email

    - Name: Zero Traffic
      Condition: No requests for 5 minutes
      Severity: Critical
      Action: PagerDuty + Email + SMS
```

### Log Aggregation

**Application Insights**:

- Structured logging (use `ILogger<T>`)
- Custom events for business metrics
- Correlation IDs for request tracing

**Example**:

```csharp
_logger.LogInformation(
    "Quiz attempt completed. UserId: {UserId}, QuizId: {QuizId}, Score: {Score}",
    userId, quizId, score
);

_telemetryClient.TrackEvent("QuizCompleted", new Dictionary<string, string>
{
    { "UserId", userId },
    { "QuizId", quizId },
    { "Score", score.ToString() },
    { "Subject", subject }
});
```

**Querying Logs** (Kusto Query Language):

```kql
// Find all failed quiz attempts in last 24 hours
traces
| where timestamp > ago(24h)
| where message contains "Quiz attempt failed"
| project timestamp, userId = customDimensions.UserId, quizId = customDimensions.QuizId
| order by timestamp desc
```

---

## Backup & Disaster Recovery

### Backup Strategy

**Cosmos DB**:

- Continuous backup (30-day retention) enabled by default
- Periodic backup every 4 hours
- Restore via Azure Portal or CLI

```bash
# Restore Cosmos DB to a specific point in time
az cosmosdb restore \
  --target-database-account-name kidsquiz-prod-cosmos-restored \
  --account-name kidsquiz-prod-cosmos \
  --restore-timestamp "2026-02-03T12:00:00Z" \
  --location eastus
```

**Blob Storage**:

- Geo-redundant storage (GRS) for critical assets
- Soft delete enabled (14-day retention)
- Versioning enabled for accidental overwrites

**Redis**:

- RDB snapshots every 6 hours
- AOF (Append-Only File) for recent data
- Export snapshots to Blob Storage

**Code & Configuration**:

- Git repository (single source of truth)
- Secrets in Key Vault (backed up automatically)

### Disaster Recovery Plan

**RTO (Recovery Time Objective)**: 1 hour  
**RPO (Recovery Point Objective)**: 15 minutes

**Scenarios**:

**1. Azure Region Failure**:

- Cosmos DB: Automatic failover to secondary region
- App Service: Deploy to secondary region (manual or automated)
- Static Web App: Azure CDN serves from nearest healthy region
- ETA: 30-60 minutes

**2. Database Corruption**:

- Restore from latest Cosmos DB backup
- Verify data integrity
- ETA: 30 minutes

**3. Accidental Deletion**:

- Restore from soft delete (Blob Storage)
- Restore from Cosmos DB backup
- ETA: 15-30 minutes

**4. Security Breach**:

- Isolate affected services (disable compromised accounts)
- Rotate all secrets in Key Vault
- Restore to known-good state
- Investigate root cause
- ETA: 2-4 hours

### Regular DR Drills

- **Frequency**: Quarterly
- **Scope**: Full restoration from backups in DR environment
- **Documentation**: Update runbooks based on learnings

---

## Operational Runbooks

### Deployment Checklist

**Pre-Deployment**:

- [ ] All tests passing (unit, integration, E2E)
- [ ] Code review approved (2+ reviewers)
- [ ] Changelog updated
- [ ] Database migrations reviewed and tested
- [ ] Secrets rotated (if needed)
- [ ] Staging deployment successful
- [ ] Performance benchmarks met

**Deployment**:

- [ ] Announce maintenance window (if needed)
- [ ] Enable blue-green slot
- [ ] Deploy to staging slot
- [ ] Run smoke tests
- [ ] Monitor metrics for 10 minutes
- [ ] Swap slots (go-live)
- [ ] Verify production health
- [ ] Monitor metrics for 30 minutes

**Post-Deployment**:

- [ ] Announce deployment complete
- [ ] Update status page
- [ ] Monitor for anomalies (1 hour)
- [ ] Document any issues

### Rollback Procedure

**If issues detected**:

1. Immediately swap back to previous slot (< 1 minute)
2. Verify rollback successful
3. Investigate root cause
4. Fix issue, redeploy to staging

### Scaling Procedures

**Horizontal Scaling** (add more instances):

```bash
az appservice plan update \
  --name kidsquiz-prod-plan \
  --resource-group rg-kidsquiz-prod \
  --number-of-workers 5
```

**Vertical Scaling** (bigger instances):

```bash
az appservice plan update \
  --name kidsquiz-prod-plan \
  --resource-group rg-kidsquiz-prod \
  --sku P2V3
```

**Auto-Scaling Rule**:

```yaml
Rules:
    - Metric: CPU Percentage
      Condition: Average > 70% for 10 minutes
      Action: Increase instance count by 1 (max 10)

    - Metric: CPU Percentage
      Condition: Average < 30% for 15 minutes
      Action: Decrease instance count by 1 (min 2)
```

---

## Cost Management

### Cost Optimization Strategies

1. **Right-Sizing**: Use appropriate SKUs for each environment
2. **Auto-Scaling**: Scale down during off-peak hours
3. **Reserved Instances**: 1-3 year reservations for 30-70% savings (production)
4. **Dev/Test Pricing**: Use dev/test subscriptions (if applicable)
5. **Cosmos DB**: Use autoscale RU/s (only pay for what you use)
6. **Blob Storage**: Move infrequently accessed blobs to Cool tier
7. **Monitoring**: Set budget alerts in Azure Cost Management

### Budget Alerts

```yaml
Budgets:
    - Name: Monthly Production Budget
      Amount: $600
      Alerts:
          - Threshold: 80% ($480)
            Action: Email to team
          - Threshold: 90% ($540)
            Action: Email to managers
          - Threshold: 100% ($600)
            Action: Email to managers + PagerDuty
```

---

**Document Version**: 1.0  
**Last Updated**: 2026-02-03  
**Status**: Detailed Draft - Pending DevOps Review

**Next Steps**:

1. Set up GitHub repository
2. Configure Azure subscriptions (dev, staging, prod)
3. Create service principals for GitHub Actions
4. Write Bicep templates
5. Set up CI/CD pipelines
6. Test deployment to Dev environment
