# Azure Key Vault: Examples and Usage

This guide provides pragmatic, production-ready examples and instructions for using Azure Key Vault across local development, CI/CD, and runtime environments. It covers setup, SDK usage, identity/auth, common integrations, security best practices, troubleshooting, monitoring, and infrastructure-as-code (IaC) examples.

---

## 1) Concepts at a glance
- **Key Vault**: Secure store for secrets, keys (RSA/ECC), and certificates.
- **Data planes**: `Secrets`, `Keys`, `Certificates` (separate clients and permissions per plane).
- **Authentication**: Prefer **Managed Identity** in Azure; use `DefaultAzureCredential` for dev/CI.
- **Authorization**: Use **RBAC** (data-plane roles) or **Access Policies**. Prefer RBAC for new designs.
- **Networking**: Public endpoints with FW rules, Private Endpoints, or service endpoints.
- **Soft-delete + purge protection**: Always on in new subscriptions; prevents accidental loss.

---

## 2) Quickstart

### 2.1 Create a Key Vault (CLI)
```bash
# Variables
RG="my-rg"
LOCATION="eastus"
KV_NAME="my-kv-$RANDOM"

az group create -n "$RG" -l "$LOCATION"
az keyvault create -n "$KV_NAME" -g "$RG" -l "$LOCATION" \
  --enable-rbac-authorization true \
  --retention-days 90

# Optional: set a secret
az keyvault secret set --vault-name "$KV_NAME" --name "app--db-conn" --value "Server=tcp:..."

# Get the secret value
az keyvault secret show --vault-name "$KV_NAME" --name "app--db-conn" --query value -o tsv
```

### 2.2 Assign data-plane access (RBAC)
```bash
# Assign Reader for Secrets to a principal (user, SP, or managed identity)
PRINCIPAL_ID="<objectId>" # az ad signed-in-user show --query id -o tsv
az role assignment create \
  --assignee-object-id "$PRINCIPAL_ID" \
  --assignee-principal-type User \
  --role "Key Vault Secrets User" \
  --scope "/subscriptions/<subId>/resourceGroups/$RG/providers/Microsoft.KeyVault/vaults/$KV_NAME"
```

> Common roles: `Key Vault Secrets User`, `Key Vault Secrets Officer`, `Key Vault Crypto User`, `Key Vault Certificates Officer`.

---

## 3) SDK usage

### 3.1 .NET (C#)
```csharp
using Azure.Identity;
using Azure.Security.KeyVault.Secrets;

var kvUri = new Uri(Environment.GetEnvironmentVariable("KEY_VAULT_URI"));
var credential = new DefaultAzureCredential();
var client = new SecretClient(vaultUri: kvUri, credential: credential);

KeyVaultSecret secret = await client.GetSecretAsync("app--db-conn");
string connectionString = secret.Value;
```

- Add packages:
  - `Azure.Identity`
  - `Azure.Security.KeyVault.Secrets` (plus `Keys`, `Certificates` as needed)

### 3.2 Node.js (TypeScript/JavaScript)
```bash
npm install @azure/identity @azure/keyvault-secrets
```
```ts
import { DefaultAzureCredential } from "@azure/identity";
import { SecretClient } from "@azure/keyvault-secrets";

const kvUri = process.env.KEY_VAULT_URI!; // e.g. https://my-kv.vault.azure.net
const credential = new DefaultAzureCredential();
const client = new SecretClient(kvUri, credential);

const secret = await client.getSecret("app--db-conn");
const connectionString = secret.value;
```

### 3.3 Python
```bash
pip install azure-identity azure-keyvault-secrets
```
```python
import os
from azure.identity import DefaultAzureCredential
from azure.keyvault.secrets import SecretClient

kv_uri = os.environ["KEY_VAULT_URI"]
credential = DefaultAzureCredential()
client = SecretClient(vault_url=kv_uri, credential=credential)

secret = client.get_secret("app--db-conn")
connection_string = secret.value
```

### 3.4 Java
```xml
<!-- pom.xml -->
<dependency>
  <groupId>com.azure</groupId>
  <artifactId>azure-identity</artifactId>
  <version>1.13.2</version>
</dependency>
<dependency>
  <groupId>com.azure</groupId>
  <artifactId>azure-security-keyvault-secrets</artifactId>
  <version>4.8.4</version>
</dependency>
```
```java
import com.azure.identity.DefaultAzureCredentialBuilder;
import com.azure.security.keyvault.secrets.SecretClient;
import com.azure.security.keyvault.secrets.SecretClientBuilder;

String kvUri = System.getenv("KEY_VAULT_URI");
SecretClient client = new SecretClientBuilder()
  .vaultUrl(kvUri)
  .credential(new DefaultAzureCredentialBuilder().build())
  .buildClient();

String connectionString = client.getSecret("app--db-conn").getValue();
```

> Replace `Secrets` client with `Keys` or `Certificates` when needed.

---

## 4) Authentication and identity
- **Local dev**: `DefaultAzureCredential` tries environment creds, Azure CLI, Visual Studio/Code, Managed Identity, etc.
- **CI/CD**: Use **OIDC workload identity federation** with `DefaultAzureCredential` or `azure/login` action in GitHub Actions; avoid long-lived client secrets.
- **Azure runtime**: Use **System Assigned Managed Identity** (preferred) or **User Assigned Managed Identity**. Grant RBAC roles on the vault scope.

Environment variables commonly used by SDKs:
- `AZURE_TENANT_ID`, `AZURE_CLIENT_ID`, `AZURE_CLIENT_SECRET` (service principals)
- `AZURE_FEDERATED_TOKEN_FILE` (OIDC federation)
- `IDENTITY_ENDPOINT`, `IMDS_ENDPOINT` (managed identities; automatically set by platform)
- `KEY_VAULT_URI` (your vault’s URI)

---

## 5) CI/CD integration examples

### 5.1 GitHub Actions (OIDC to Azure, retrieve secret)
```yaml
name: ci
on: [push]
permissions:
  id-token: write
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Azure login (OIDC)
        uses: azure/login@v2
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - name: Read secret from Key Vault
        uses: azure/cli@v2
        with:
          inlineScript: |
            DB_CONN=$(az keyvault secret show \
              --vault-name "$KV_NAME" \
              --name "app--db-conn" \
              --query value -o tsv)
            echo "DB_CONN=$DB_CONN" >> $GITHUB_ENV
```

### 5.2 Azure DevOps (Managed Service Connection)
```yaml
steps:
  - task: AzureCLI@2
    inputs:
      azureSubscription: $(AZURE_SERVICE_CONNECTION)
      scriptType: bash
      scriptLocation: inlineScript
      inlineScript: |
        DB_CONN=$(az keyvault secret show \
          --vault-name $(KV_NAME) \
          --name "app--db-conn" \
          --query value -o tsv)
        echo "##vso[task.setvariable variable=DB_CONN;issecret=true]$DB_CONN"
```

---

## 6) Azure App Service / Functions integration
- Enable **Managed Identity** on the app.
- Grant `Key Vault Secrets User` role to the app’s identity on the vault.
- Set `KEY_VAULT_URI` in app settings (optional; you can hardcode the URI).
- Use SDK code with `DefaultAzureCredential` (works with managed identity on App Service/Functions).

App Setting reference syntax (alternative to SDK):
- `@Microsoft.KeyVault(SecretUri=https://<vault>.vault.azure.net/secrets/<name>/<version>)`

---

## 7) Security and networking best practices
- Prefer **RBAC** over access policies for new deployments; keep least-privilege.
- Use **Managed Identity** for apps; avoid embedding secrets.
- Turn on **Private Endpoints** for production; combine with NSGs/Udrs where applicable.
- Restrict public access when possible; use FW rules if public required.
- Enable **Purge Protection** and respect **soft-delete** retention.
- Use **Key rotation** and **Secret versioning**; automate rotation with Event Grid + Functions/Automation.
- Back up keys/certs with HSM requirements using **Managed HSM**.
- Enable **Diagnostic settings** to Log Analytics / Event Hub / Storage.
- Implement **dual control** for critical operations with role separation.

---

## 8) Troubleshooting
- 403 errors: verify data-plane RBAC on the vault scope for the exact principal; confirm the correct `tenantId`.
- 401 errors: inspect which credential `DefaultAzureCredential` selected (enable `AZURE_LOG_LEVEL=3`).
- DNS issues from private endpoints: verify private DNS zone `privatelink.vaultcore.azure.net` linked to VNets.
- Throttling (429): use SDK retries and exponential backoff; avoid hot loops.
- Secret not found: check name casing, vault URI, and that you’re in the correct tenant/subscription.

---

## 9) Monitoring and audit
- Enable **Diagnostic settings** for `AuditEvent` to Log Analytics.
- Create alerts for: unauthorized attempts, soft-delete purge, and high 429s.
- Query examples (Log Analytics / Kusto):
```kusto
AzureDiagnostics
| where Category == "AuditEvent"
| where OperationName has_any ("SecretGet", "SecretSet", "KeySign", "KeyGet")
| summarize Count=count() by OperationName, bin(TimeGenerated, 1h)
```

---

## 10) Infrastructure as Code (IaC)

### 10.1 Bicep
```bicep
param name string
param location string = resourceGroup().location
param enableRbac bool = true

resource kv 'Microsoft.KeyVault/vaults@2023-02-01' = {
  name: name
  location: location
  properties: {
    enableRbacAuthorization: enableRbac
    tenantId: subscription().tenantId
    sku: { family: 'A'; name: 'standard' }
    softDeleteRetentionInDays: 90
    enablePurgeProtection: true
    publicNetworkAccess: 'Enabled'
    networkAcls: {
      bypass: 'AzureServices'
      defaultAction: 'Deny'
      ipRules: []
      virtualNetworkRules: []
    }
  }
}
```

### 10.2 Terraform (azurerm)
```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = ">= 3.110.0"
    }
  }
}

provider "azurerm" { features {} }

resource "azurerm_key_vault" "kv" {
  name                       = var.name
  location                   = azurerm_resource_group.rg.location
  resource_group_name        = azurerm_resource_group.rg.name
  tenant_id                  = data.azurerm_client_config.current.tenant_id
  sku_name                   = "standard"
  purge_protection_enabled   = true
  soft_delete_retention_days = 90
  public_network_access_enabled = true
  network_acls {
    bypass         = "AzureServices"
    default_action = "Deny"
  }
  enabled_for_disk_encryption = false
  enable_rbac_authorization   = true
}
```

---

## 11) Naming and secret organization
- Use consistent prefixes: `app--<component>--<secret>` (e.g., `app--db-conn`).
- Keep secrets small and scoped to one consumer; avoid bundling JSON blobs.
- Document rotation procedures per secret and owner responsibility.

---

## 12) References
- Key Vault product docs: https://learn.microsoft.com/azure/key-vault/
- SDK samples: https://github.com/Azure/azure-sdk-for-js/tree/main/sdk/keyvault
- Managed identity: https://learn.microsoft.com/azure/active-directory/managed-identities-azure-resources/overview
- Azure RBAC for Key Vault: https://learn.microsoft.com/azure/key-vault/general/rbac-guide
- App Service Key Vault references: https://learn.microsoft.com/azure/app-service/app-service-key-vault-references
