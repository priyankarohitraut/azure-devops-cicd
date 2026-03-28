# CI/CD Pipeline with Azure DevOps and Azure Repos

A YAML-based Azure DevOps pipeline that builds, tests, and pushes a Dockerized Python Flask app to Azure Container Registry.

## Architecture

```
Azure Repos (Push to main) → Azure Pipeline → Install Deps → Run Tests → Docker Build → Push to ACR
```

## Tech Stack

- **App:** Python Flask
- **CI/CD:** Azure DevOps Pipelines (YAML)
- **Source Control:** Azure Repos (Git)
- **Container Registry:** Azure Container Registry (ACR)
- **Containerization:** Docker

## Project Structure

```
├── app.py                  # Flask application
├── test_app.py             # Pytest tests
├── requirements.txt        # Python dependencies
├── Dockerfile              # Container image definition
├── azure-pipelines.yml     # Azure DevOps pipeline config
├── .gitignore
└── README.md
```

## Pipeline Stages

| Stage | What It Does |
|-------|-------------|
| **Build & Test** | Installs Python deps, runs pytest |
| **Docker Build & Push** | Builds Docker image, pushes to ACR |

## Setup in Azure DevOps

### 1. Create Azure DevOps Project
- Go to dev.azure.com → New Project
- Initialize Azure Repos with this code

### 2. Create Azure Container Registry
```bash
az acr create --name priyankadevops --resource-group myResourceGroup --sku Basic
```

### 3. Create Service Connection
- Project Settings → Service Connections → Docker Registry
- Connect to your ACR (name it `acr-connection`)

### 4. Create Pipeline
- Pipelines → New Pipeline → Azure Repos Git
- Select this repo → choose "Existing YAML file"
- Point to `azure-pipelines.yml`

### 5. Branch Policies
- Repos → Branches → main → Branch Policies
- Enable "Require PR reviews" (minimum 1 reviewer)
- Enable "Build validation" (link the pipeline)

## Key Concepts

- **YAML Pipeline** — version-controlled pipeline config (not classic UI)
- **Multi-stage** — Build/Test and Dockerize run as separate stages
- **Branch policies** — PRs required before merge to main
- **Auto-trigger** — pipeline runs on every commit to main
- **ACR** — private Docker registry on Azure
- **Rollback** — revert to previous commit to deploy older version
