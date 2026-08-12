# 🚀 Multi-Stage Pipeline Practice & Defender Security Scanning Guide

This guide details the complete configuration and deployment steps for setting up a multi-stage Azure DevOps pipeline with Microsoft Defender security scanning, Azure Key Vault secret injection, and 3-stage environment deployment.

---

## 📋 Overview of Architectural Components

| Component | Dev Stage | QA Stage | Prod Stage |
| :--- | :--- | :--- | :--- |
| **Resource Group** | `rg-eshoponweb-dev` | `rg-eshoponweb-qa` | `rg-eshoponweb-prod` |
| **Azure Web App** | `app-eshoponweb-dev` | `app-eshoponweb-qa` | `app-eshoponweb-prod` |
| **Azure Key Vault** | `kv-eshoponweb-dev` | `kv-eshoponweb-qa` | `kv-eshoponweb-prod` |
| **Service Connection** | `sc-eshoponweb-dev` | `sc-eshoponweb-qa` | `sc-eshoponweb-prod` |
| **Environment in ADO** | `Development` | `QA` | `Production` |

---

## 🛠️ Step 1: Create Azure Resources & Key Vaults

Execute the following Azure CLI script to create the Resource Groups, Azure Key Vaults, and sample secrets for each stage:

```bash
# Set your preferred Azure region
LOCATION="centralus"

# 1. Create Resource Groups for Dev, QA, and Prod
az group create --name rg-eshoponweb-dev --location $LOCATION
az group create --name rg-eshoponweb-qa --location $LOCATION
az group create --name rg-eshoponweb-prod --location $LOCATION

# 2. Create Key Vaults in each Resource Group
az keyvault create --name kv-eshoponweb-dev --resource-group rg-eshoponweb-dev --location $LOCATION
az keyvault create --name kv-eshoponweb-qa --resource-group rg-eshoponweb-qa --location $LOCATION
az keyvault create --name kv-eshoponweb-prod --resource-group rg-eshoponweb-prod --location $LOCATION

# 3. Add Secrets to Key Vaults for Injection Practice
az keyvault secret set --vault-name kv-eshoponweb-dev --name "AppSecret" --value "DevSecretValue123"
az keyvault secret set --vault-name kv-eshoponweb-qa --name "AppSecret" --value "QaSecretValue456"
az keyvault secret set --vault-name kv-eshoponweb-prod --name "AppSecret" --value "ProdSecretValue789"
```

---

## 🔗 Step 2: Configure Azure DevOps Service Connections

You will create 3 Service Connections in Azure DevOps to grant access to each specific Resource Group:

1. Open your Azure DevOps project.
2. Go to **Project Settings** (bottom left) ➔ **Service connections**.
3. Click **New service connection** ➔ select **Azure Resource Manager** ➔ Click **Next**.
4. Choose **Service principal (automatic)** ➔ Click **Next**.
5. Configure three service connections:
   - **Dev Connection**:
     - Scope level: `Resource Group`
     - Resource Group: `rg-eshoponweb-dev`
     - Service connection name: `sc-eshoponweb-dev`
     - Check *Grant access permission to all pipelines*.
   - **QA Connection**:
     - Scope level: `Resource Group`
     - Resource Group: `rg-eshoponweb-qa`
     - Service connection name: `sc-eshoponweb-qa`
     - Check *Grant access permission to all pipelines*.
   - **Prod Connection**:
     - Scope level: `Resource Group`
     - Resource Group: `rg-eshoponweb-prod`
     - Service connection name: `sc-eshoponweb-prod`
     - Check *Grant access permission to all pipelines*.

---

## 🔑 Step 3: Integrate Azure Key Vault in ADO Library (Variable Groups)

To link Key Vault secrets into Azure DevOps Library variable groups:

1. In Azure DevOps, go to **Pipelines** ➔ **Library**.
2. Click **+ Variable group**.
3. Name the group (e.g., `VG-Dev-Secrets`).
4. Toggle **Link secrets from an Azure key vault as variables**.
5. Select the Azure subscription service connection (`sc-eshoponweb-dev`).
6. Select Key Vault name (`kv-eshoponweb-dev`).
7. Click **+ Add** under Variables to select secrets (`AppSecret`).
8. Click **Save**.
9. Repeat steps 2–8 for `VG-QA-Secrets` (`kv-eshoponweb-qa`) and `VG-Prod-Secrets` (`kv-eshoponweb-prod`).

---

## 🛡️ Step 4: Install Defender Security Scanning Extension

To perform static analysis code scanning in the pipeline:

1. Open **Azure DevOps Marketplace** ([marketplace.visualstudio.com](https://marketplace.visualstudio.com)).
2. Search for **Microsoft Security DevOps** extension (by Microsoft).
3. Click **Get it free** and select your Azure DevOps organization to install it.
4. In the `Build` stage of [.ado/eshoponweb-multistage-ci-cd.yml](file:///c:/Users/DELL/OneDrive/Desktop/poc/.ado/eshoponweb-multistage-ci-cd.yml), the task is defined as:

```yaml
- task: MicrosoftSecurityDevOps@1
  displayName: 'Defender Security Scan (Static Analysis)'
  inputs:
    categories: 'IaC,Secrets,Code'
    breakOnCryptoWarnings: false
  continueOnError: true
```

---

## 🔒 Step 5: Key Vault Secret Injection in Pipeline Stages

In the pipeline YAML [.ado/eshoponweb-multistage-ci-cd.yml](file:///c:/Users/DELL/OneDrive/Desktop/poc/.ado/eshoponweb-multistage-ci-cd.yml), each deployment stage uses the `AzureKeyVault@2` task to dynamically download and inject secrets before infrastructure and code deployment:

```yaml
- task: AzureKeyVault@2
  displayName: 'Inject Secrets from Dev Key Vault'
  inputs:
    azureSubscription: '$(azServiceConnectionDev)'
    KeyVaultName: '$(keyVaultDev)'
    SecretsFilter: '*'
    RunAsPreJob: false
```

---

## 🚀 Step 6: Create and Execute Pipeline

1. In Azure DevOps, go to **Pipelines** ➔ **New pipeline**.
2. Select **Azure Repos Git** ➔ select repository `eShopOnWeb`.
3. Select **Existing Azure Pipelines YAML file**.
4. Path: Select `/.ado/eshoponweb-multistage-ci-cd.yml`.
5. Update pipeline variables (e.g. `subscriptionId`) if necessary.
6. Click **Run**.

---

## 📊 Summary of Pipeline Execution Flow

```mermaid
graph TD
    A[Build & Defender Security Scan Stage] --> B[Dev Deployment Stage]
    B --> C[QA Deployment Stage]
    C --> D[Prod Deployment Stage]

    subgraph Build Stage
        A1[DotNet Restore & Build] --> A2[DotNet Unit Tests]
        A2 --> A3[Defender Static Code Scan]
        A3 --> A4[Publish Artifacts]
    end

    subgraph Dev Stage
        B1[Download Artifacts] --> B2[AzureKeyVault@2 Dev Secrets]
        B2 --> B3[Deploy Dev Bicep Infra]
        B3 --> B4[Deploy Dev WebApp Code]
    end

    subgraph QA Stage
        C1[Download Artifacts] --> C2[AzureKeyVault@2 QA Secrets]
        C2 --> C3[Deploy QA Bicep Infra]
        C3 --> C4[Deploy QA WebApp Code]
    end

    subgraph Prod Stage
        D1[Download Artifacts] --> D2[AzureKeyVault@2 Prod Secrets]
        D2 --> D3[Deploy Prod Bicep Infra]
        D3 --> D4[Deploy Prod WebApp Code]
    end
```
