# 🗂️ NTFS File Server Lab — Terraform on Azure

**Environment:** Windows · Azure CLI · Terraform v1.5+ · Windows Server 2022 · Windows 11  
**Cloud Provider:** Microsoft Azure  


---

## 📋 What This Lab Is

This lab builds a complete enterprise file access control environment from scratch using Terraform and PowerShell automation. Three VMs — a Domain Controller, a File Server, and a Windows 11 workstation — are provisioned in Azure, domain-joined, and configured with SMB shares and NTFS permissions that enforce role-based access at the filesystem level.

The goal was to understand how file access control actually works in a Windows enterprise environment — not just what the settings are, but how Active Directory groups, NTFS ACLs, and SMB shares interact to produce a permission model that matches real business requirements. Every access scenario was tested by logging in as each user and attempting to access each share.

This is also the first lab in a series. Lab 2 (Azure RBAC) builds directly on top of this infrastructure by reading these resources using Terraform data sources.

---

## 🏗️ Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│  Local Machine                                                       │
│  Terraform CLI · configure-lab.ps1                                   │
└────────────────────────┬─────────────────────────────────────────────┘
                         │ terraform apply + az vm run-command
                         ▼
┌──────────────────────────────────────────────────────────────────────┐
│  RG-FileServerLab — Azure Central US                                 │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │  VNet 10.0.0.0/16 · Subnet 10.0.1.0/24 · NSG (RDP your IP)     │  │
│  │                                                                │  │
│  │  ┌──────────────────┐      ┌──────────────────────────────┐    │  │
│  │  │  DC01            │─────▶│  FS01                        │    │  │
│  │  │  Windows Svr 2022│ auth │  Windows Svr 2022            │    │  │
│  │  │  AD DS · DNS     │      │  \\FS01\Finance  (GRP_Finance│    │  │
│  │  │  GPO · lab.local │      │  \\FS01\HR       (GRP_HR)    │    │  │
│  │  │  10.0.1.4 static │      │  \\FS01\Sales    (GRP_Sales) │    │  │
│  │  └──────────────────┘      │  \\FS01\IT       (GRP_IT)    │    │  │
│  │                            └──────────────────────────────┘    │  │
│  │                                                                │  │
│  │  ┌────────────────────────────────────────────────────────┐    │  │
│  │  │  CLIENT01 — Windows 11 (win11-24h2-pro)                │    │  │
│  │  │  Domain-joined · test users RDP in here to verify      │    │  │
│  │  └────────────────────────────────────────────────────────┘    │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  ┌──────────────────────────┐  ┌──────────────────────────────────┐  │
│  │  Azure Key Vault         │  │   Remote State                   │  │
│  │  vm-admin-password       │  │   RG-TerraformState              │  │
│  │  retrieved at runtime    │  │   ntfs-lab.terraform.tfstate     │  │
│  └──────────────────────────┘  └──────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

> `configure-lab.ps1` orchestrates all configuration by pushing scripts to VMs through the Azure agent using `az vm run-command`. This bypasses the NSG entirely — no WinRM, no additional ports needed — which is how automation works in real Azure environments where direct network access is restricted.

---

## 🧠 Concepts I Applied

**NTFS permissions** are the actual enforcement layer for file access on Windows. The share-level permission is set to `Everyone Full Control` on all shares — intentionally. Real security comes from NTFS, not the share boundary. The `(OI)(CI)` flags on each ACE mean Object Inherit and Container Inherit — files and subfolders inside each share automatically inherit the permissions without any additional configuration.

**NTFS permission levels used:**
- `F` — Full Control (GRP_IT on all shares, Administrators)
- `M` — Modify — read, write, create, delete (department groups on their own share)
- `R` — Read only (GRP_HR on Finance — cross-department reporting access)

**Security groups as the access layer** means permissions never need to change when people move between departments. The group membership changes; the ACLs stay the same. Add someone to `GRP_Finance` and they get Finance access. Remove them and it's gone.

**SMB shares** are how Windows exposes file system folders over a network. Every mapped drive in a corporate environment is an SMB share. The share name (`\\FS01\Finance`) is just the entry point — NTFS is what actually controls what you can do once you're in.

**`az vm run-command`** sends scripts through the Azure VM agent, which is pre-installed on all Azure VMs and operates independently of the NSG. This is why WinRM (port 5985) doesn't need to be open — the agent channel bypasses network rules entirely. This is the standard pattern for Azure automation in environments where direct access is locked down.

**Azure Key Vault with RBAC model** stores the VM admin password. The `enable_rbac_authorization = true` flag is critical — without it, role assignments on the vault are silently ignored and every secret operation returns 403 even when the role assignment shows as active in the portal.

**Remote Terraform state** in Azure Blob Storage means the state file is encrypted, backed up, and accessible from any machine. Lab 2 (RBAC) uses the same storage account with a different state key — both labs stay independent while sharing the infrastructure cost.

**The business scenario** behind the five test users maps to a real org chart. Sarah and Mike are Finance — read/write on Finance. Lisa is HR — read/write on HR, read-only on Finance for cross-department reporting. John is IT — full control everywhere. Tom is Sales — no access to Finance or HR because he doesn't need it. Testing each user validates that the permission model matches the business requirement, not just that the ACLs were set.

---

## 🛠️ What I Did

### Step 1 — Scaffolded the Project

```powershell
New-Item -ItemType Directory -Path "$HOME\ntfs-lab-terraform"
cd "$HOME\ntfs-lab-terraform"
New-Item -ItemType Directory -Path scripts
```

Project structure:
```
ntfs-lab-terraform/
├── backend.tf
├── versions.tf
├── variables.tf
├── main.tf
├── keyvault.tf
├── outputs.tf
├── terraform.tfvars.example
├── terraform.tfvars              ← never committed
├── .gitignore
├── configure-lab.ps1
└── scripts/
    ├── 00-promote-dc.ps1
    ├── 01-create-ad-users-groups.ps1
    ├── 02-configure-shares-and-permissions.ps1
    ├── 03-configure-rdp-gpo.ps1
    ├── 04-domain-join.ps1
    ├── 05-verify-ad.ps1
    ├── 05-verify-shares.ps1
    └── 06-add-rdp-users.ps1
```

---

### Step 2 — Remote State Setup

Created a dedicated resource group and storage account for Terraform state before running `terraform init`. This ensures the state file is never stored locally where it could be lost.

```bash
az group create --name RG-TerraformState --location "Central US"

az storage account create \
  --name tfstatentfslab \
  --resource-group RG-TerraformState \
  --sku Standard_LRS \
  --encryption-services blob

az storage container create --name tfstate --account-name tfstatentfslab
```

Updated `backend.tf` with the storage account name before running `terraform init`.

---

### Step 3 — Terraform Configuration

**`backend.tf`** — points Terraform state to Azure Blob Storage:

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "RG-TerraformState"
    storage_account_name = "tfstatentfslab"
    container_name       = "tfstate"
    key                  = "ntfs-lab.terraform.tfstate"
  }
}
```

**`versions.tf`** — pins provider versions:

```hcl
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    azurerm = { source = "hashicorp/azurerm" version = "~> 3.0" }
    random  = { source = "hashicorp/random"  version = "~> 3.6" }
    time    = { source = "hashicorp/time"    version = "~> 0.11" }
  }
}
provider "azurerm" { features {} }
```

**`variables.tf`** — all inputs, `admin_password` marked sensitive:

```hcl
variable "location"            { type = string  default = "Central US" }
variable "resource_group_name" { type = string  default = "RG-FileServerLab" }
variable "rdp_source"          { type = string  default = "*" }
variable "admin_username"      { type = string  default = "azureadmin" }
variable "admin_password"      { type = string  sensitive = true }
variable "server_vm_size"      { type = string  default = "Standard_D2s_v3" }
variable "client_vm_size"      { type = string  default = "Standard_D2s_v3" }
```

**`main.tf`** — all networking and VMs. Key decisions:
- DC01 gets a **static private IP** (`10.0.1.4`) so FS01 and CLIENT01 can always find DNS
- `time_sleep` resources add 45-second pauses after VNet and NSG creation to prevent Azure consistency errors
- CLIENT01 gets a **CustomScriptExtension** enabling RDP at the OS level — Windows 11 ships with it disabled

```hcl
# DC01 — static IP so DNS never breaks
resource "azurerm_network_interface" "dc01" {
  ip_configuration {
    private_ip_address_allocation = "Static"
    private_ip_address            = "10.0.1.4"
  }
}

# Enable RDP on CLIENT01 (disabled by default on Windows 11)
resource "azurerm_virtual_machine_extension" "client01_enable_rdp" {
  settings = jsonencode({
    commandToExecute = "powershell -Command \"Set-ItemProperty -Path 'HKLM:\\System\\CurrentControlSet\\Control\\Terminal Server' -Name 'fDenyTSConnections' -Value 0; Enable-NetFirewallRule -DisplayGroup 'Remote Desktop'\""
  })
}
```

**`keyvault.tf`** — Key Vault with RBAC model, random suffix for global uniqueness:

```hcl
resource "azurerm_key_vault" "lab_kv" {
  enable_rbac_authorization  = true   # Required — without this, 403 on all secret ops
  soft_delete_retention_days = 7
  purge_protection_enabled   = false
}

resource "azurerm_role_assignment" "kv_deployer_access" {
  role_definition_name = "Key Vault Secrets Officer"
  principal_id         = data.azurerm_client_config.current.object_id
}

resource "azurerm_key_vault_secret" "admin_password" {
  depends_on = [azurerm_role_assignment.kv_deployer_access]
}
```

**`.gitignore`:**

```
terraform.tfvars
*.tfvars
!terraform.tfvars.example
terraform.tfstate
terraform.tfstate.backup
*.tfstate
.terraform/
.terraform.lock.hcl
```

---

### Step 4 — Set Variables and Deploy

```powershell
# Set password as environment variable — never in a file
$env:TF_VAR_admin_password = "YourStrongPassword!"

az login
terraform init
terraform plan    # Expect 12-15 resources
terraform apply
```

Copied `key_vault_name` from the output immediately after apply — required for the next step.

---

### Step 5 — Ran the Orchestration Script

```powershell
.\configure-lab.ps1 -KeyVaultName "kv-fslab-XXXXXXXX"
```

`configure-lab.ps1` orchestrated all seven configuration stages automatically:
1. Promoted DC01 to Domain Controller → waited for reboot
2. Created OUs, security groups, and users on DC01
3. Joined FS01 to `lab.local` → waited for reboot
4. Configured SMB shares and NTFS permissions on FS01
5. Joined CLIENT01 to `lab.local` → waited for reboot
6. Granted Domain Users RDP access on CLIENT01
7. Created RDP GPO on DC01
8. Ran automated `[PASS]/[FAIL]` verification on both DC01 and FS01

Total runtime approximately 35 minutes, fully unattended.

---

### Step 6 — Active Directory Structure

Domain: `lab.local` · NetBIOS: `LAB`

| Object | Type | Location |
|---|---|---|
| Lab Users | OU | DC=lab,DC=local |
| Lab Groups | OU | DC=lab,DC=local |
| Lab Computers | OU | DC=lab,DC=local |
| GRP_Finance | Security Group | OU=Lab Groups |
| GRP_HR | Security Group | OU=Lab Groups |
| GRP_Sales | Security Group | OU=Lab Groups |
| GRP_IT | Security Group | OU=Lab Groups |
| sarah.jones | User | OU=Lab Users → GRP_Finance |
| mike.brown | User | OU=Lab Users → GRP_Finance |
| lisa.white | User | OU=Lab Users → GRP_HR |
| tom.davis | User | OU=Lab Users → GRP_Sales |
| john.smith | User | OU=Lab Users → GRP_IT |

---

### Step 7 — NTFS Permission Model

Share-level: `Everyone Full Control` on all shares. NTFS enforces the actual access.

| Share | Group | NTFS Rights | Inheritance |
|---|---|---|---|
| Finance | GRP_Finance | Modify | OI + CI |
| Finance | GRP_HR | Read | OI + CI |
| Finance | GRP_IT | Full Control | OI + CI |
| HR | GRP_HR | Modify | OI + CI |
| HR | GRP_IT | Full Control | OI + CI |
| Sales | GRP_Sales | Modify | OI + CI |
| Sales | GRP_IT | Full Control | OI + CI |
| IT | GRP_IT | Full Control | OI + CI |

`(OI)(CI)` = Object Inherit + Container Inherit. Files and subfolders created inside any share automatically inherit these permissions.

---

### Step 8 — Access Testing Results

RDP into CLIENT01 using the public IP. All test user passwords: `P@ssw0rd123!`

| User | Share | Result | Reason |
|---|---|---|---|
| LAB\sarah.jones | \\FS01\Finance | ✅ Read + Write | GRP_Finance → Modify |
| LAB\sarah.jones | \\FS01\HR | ❌ Access Denied | No ACE on HR share |
| LAB\lisa.white | \\FS01\Finance | ✅ Read only | GRP_HR → Read on Finance |
| LAB\lisa.white | \\FS01\HR | ✅ Read + Write | GRP_HR → Modify |
| LAB\john.smith | \\FS01\IT | ✅ Full Control | GRP_IT → Full Control |
| LAB\tom.davis | \\FS01\Finance | ❌ Access Denied | GRP_Sales has no Finance ACE |

All six scenarios passed as expected.

---

## ⚠️ Errors Encountered & How I Fixed Them

### Error 1 — Windows 11 SKU Unavailable (win11-23h2-pro)

The `win11-23h2-pro` SKU was not available in Central US. Queried available Windows 11 images:

```bash
az vm image list \
  --publisher MicrosoftWindowsDesktop \
  --offer windows-11 \
  --location centralus \
  --all \
  --query "[].sku" \
  --output table
```

Used `win11-24h2-pro` instead. Updated the `source_image_reference` block in `main.tf`.

---

### Error 2 — NIC Creation Race Condition

With three NICs creating in parallel, the dynamic NICs for FS01 and CLIENT01 were sometimes grabbing DC01's intended static IP `10.0.1.4` before its NIC was created. Added `time_sleep` dependency:

```hcl
resource "time_sleep" "wait_after_dc01_nic" {
  create_duration = "30s"
  depends_on      = [azurerm_network_interface.dc01]
}

resource "azurerm_network_interface" "fs01" {
  depends_on = [time_sleep.wait_after_dc01_nic]
}
```

---

### Error 3 — AD Module Not Loaded via run-command

AD cmdlets like `New-ADUser` failed when pushed through `az vm run-command` even though the module was installed. Added explicit module import to every script that uses AD:

```powershell
Import-Module ActiveDirectory
```

This is required because the AD module auto-loads in an interactive RDP session but not in a non-interactive `run-command` execution context.

---

### Error 5 — DC01 Post-Reboot Timeout

After domain promotion, AD DS services needed more initialization time than the original 90-second wait before accepting remote cmdlet calls. Increased the wait in `configure-lab.ps1`:

```powershell
# Before
Start-Sleep -Seconds 90

# After
Start-Sleep -Seconds 300
```

---
## 💡 What I Took Away

The most important thing this lab made concrete is that NTFS and SMB are two completely separate permission layers — and understanding how they interact is what separates someone who can set up a file share from someone who can architect a secure one. Setting share-level permissions to `Everyone Full Control` sounds wrong until you understand that NTFS is doing all the real work underneath.

The `az vm run-command` pattern was the other significant insight. In real Azure environments, VMs are often not directly reachable over the network — the NSG blocks everything except the specific ports you need. Using the Azure agent as the execution channel means automation works regardless of network topology. That mental model applies directly to production environments where you can't just WinRM into things.

Running six users through six access scenarios and watching each one behave exactly as the permission model predicted was the most satisfying part. The permission model is not just a configuration — it's a direct translation of a business requirement into technical controls. Lisa can read Finance but not write to it because HR needs cross-department visibility for reporting but shouldn't be modifying payroll data. That mapping from business need to ACL is the actual skill.

---

## 🔍 Verification Commands

```powershell
# Verify AD structure on DC01
Get-ADOrganizationalUnit -Filter * | Select-Object Name
Get-ADGroup -Filter * | Select-Object Name
Get-ADUser -Filter {Enabled -eq $true} | Select-Object Name, SamAccountName

# Verify group memberships
Get-ADGroupMember -Identity "GRP_Finance" | Select-Object Name
Get-ADGroupMember -Identity "GRP_IT" | Select-Object Name

# Verify shares on FS01
Get-SmbShare | Select-Object Name, Path
Get-Acl "C:\Shares\Finance" | Format-List

# Check extension provisioning state
az vm extension show \
  --resource-group RG-FileServerLab \
  --vm-name CLIENT01 \
  --name enable-rdp \
  --query "provisioningState" \
  --output tsv
```

---

## 🧹 Teardown

```bash
terraform destroy
```
---

## 📎 Resources

- [NTFS Permissions Reference](https://learn.microsoft.com/en-us/windows-server/storage/file-server/ntfs-permissions-reference)
- [SMB File Sharing Overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview)
- [az vm run-command docs](https://learn.microsoft.com/en-us/cli/azure/vm/run-command)
- [Azure Key Vault RBAC](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide)
- [Terraform AzureRM Provider](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)
