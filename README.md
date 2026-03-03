# Python App → Docker → AKS via Azure DevOps CI/CD

## Project Structure
```
myapp/
├── app.py                  # Flask application
├── requirements.txt        # Python dependencies
├── Dockerfile              # Container definition
├── azure-pipelines.yml     # Azure DevOps CI/CD pipeline
└── k8s/
    └── deployment.yaml     # Kubernetes manifests (Deployment + Service)
```

---

## Prerequisites
- Azure CLI installed & logged in (`az login`)
- Azure Container Registry (ACR)
- Azure Kubernetes Service (AKS) cluster
- Azure DevOps organization & project

---

## Step 1 — Create Azure Resources

```bash
# Variables — change these
RESOURCE_GROUP="myapp-rg"
LOCATION="eastus"
ACR_NAME="myappacr"          # must be globally unique
AKS_NAME="myapp-aks"

# Create Resource Group
az group create --name $RESOURCE_GROUP --location $LOCATION

# Create ACR
az acr create --resource-group $RESOURCE_GROUP \
  --name $ACR_NAME --sku Basic

# Create AKS (attaches ACR automatically)
az aks create \
  --resource-group $RESOURCE_GROUP \
  --name $AKS_NAME \
  --node-count 2 \
  --attach-acr $ACR_NAME \
  --generate-ssh-keys
```

---

## Step 2 — Test Locally

```bash
# Build and run locally
docker build -t myapp:local .
docker run -p 5000:5000 myapp:local

# Test
curl http://localhost:5000/
curl http://localhost:5000/health
```

---

## Step 3 — Set Up Azure DevOps Pipeline

1. Push this repo to Azure DevOps (or GitHub connected to Azure DevOps)
2. Go to **Pipelines → New Pipeline** → select your repo → select "Existing Azure Pipelines YAML"
3. Point to `azure-pipelines.yml`
4. Add these **Pipeline Variables** (mark secrets as Secret):

| Variable | Value | Secret? |
|---|---|---|
| `ACR_NAME` | Your ACR name (e.g. `myappacr`) | No |
| `AKS_RESOURCE_GROUP` | Resource group name | No |
| `AKS_CLUSTER_NAME` | AKS cluster name | No |
| `ACR_SERVICE_CONNECTION` | Name of ACR service connection | No |
| `AZURE_SERVICE_CONNECTION` | Name of Azure RM service connection | No |

5. Create **Service Connections** in Project Settings:
   - **Docker Registry** → Azure Container Registry (name it to match `ACR_SERVICE_CONNECTION`)
   - **Azure Resource Manager** → Service Principal (name it to match `AZURE_SERVICE_CONNECTION`)

---

## Step 4 — Run the Pipeline

Push to `main` → pipeline triggers automatically:
1. **Build stage** — builds Docker image, pushes to ACR with build ID tag
2. **Deploy stage** — pulls credentials, applies K8s manifests, verifies rollout

---

## Step 5 — Get Your App's Public IP

```bash
az aks get-credentials --resource-group $RESOURCE_GROUP --name $AKS_NAME
kubectl get service myapp-service
# Copy the EXTERNAL-IP and open in browser
```

---

## Tips

- **Rollback**: `kubectl rollout undo deployment/myapp`
- **Scale**: `kubectl scale deployment myapp --replicas=4`
- **Logs**: `kubectl logs -l app=myapp --tail=100`
- Add **environment approvals** in Azure DevOps → Environments for manual gate before production deploys
