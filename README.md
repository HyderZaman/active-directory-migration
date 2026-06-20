# 🏢 Active Directory Migration — Windows Server 2019 to 2022

<div align="center">

![Windows Server](https://img.shields.io/badge/Windows_Server-2022-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-Migration-00A4EF?style=for-the-badge&logo=microsoft&logoColor=white)
![DNS](https://img.shields.io/badge/DNS-Migration-green?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

**Production Active Directory + DNS migration from Windows Server 2019 to Windows Server 2022 with zero downtime**

[Overview](#-overview) • [Prerequisites](#-prerequisites) • [Migration Steps](#-migration-steps) • [FSMO Transfer](#-fsmo-role-transfer) • [Troubleshooting](#-troubleshooting)

</div>

---

## 📋 Overview

Live Active Directory migration performed at **HMC Hashim Medical City Hospital** — migrating domain controller from Windows Server 2019 to Windows Server 2022 with:

- **535 user accounts** migrated
- **Zero downtime** — users never lost connectivity
- **DNS forwarding** configured for internet resolution
- **FSMO roles** transferred successfully
- Full AD replication verified before decommissioning old DC

**Environment:**
```
Domain:       hmchyd.org
Old DC:       HMC-DC   (Windows Server 2019) → 172.16.0.251
New DC:       HMC-DC2  (Windows Server 2022) → 172.16.1.52
Hypervisor:   Proxmox VE
Users:        535
```

---

## ✅ Prerequisites

Before starting migration:

```
☐ New Windows Server 2022 VM created on Proxmox
☐ Static IP assigned to new server (172.16.1.52)
☐ New server can ping old DC (172.16.0.251)
☐ Admin credentials for domain available
☐ Backup of old DC taken (Proxmox snapshot)
☐ Minimum specs: 4 vCPU, 8GB RAM, 80GB disk
```

**Take Proxmox snapshot of old DC before starting:**
```
Proxmox → HMC-DC VM → Snapshots → Take Snapshot
Name: "pre-migration-backup"
```

---

## 🚀 Migration Steps

### Step 1 — Verify Old DC Health

On **OLD DC (172.16.0.251):**

```powershell
# Check FSMO roles
netdom query fsmo

# Check domain functional level
Get-ADDomain | Select-Object DomainMode, ForestMode

# Check existing DCs
netdom query dc

# Check AD health
dcdiag /test:dns
dcdiag /test:connectivity

# Count users
Get-ADUser -Filter * | Measure-Object
```

Expected output:
```
Schema master:        HMC-DC.hmchyd.org
Domain naming master: HMC-DC.hmchyd.org
PDC:                  HMC-DC.hmchyd.org
RID pool manager:     HMC-DC.hmchyd.org
Infrastructure master: HMC-DC.hmchyd.org
Domain Mode:          Windows2016Domain
```

### Step 2 — Fix DNS on Old DC

**Critical:** Old DC must point DNS to itself, not external servers:

```powershell
# Fix DNS - point to itself
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" `
  -ServerAddresses 172.16.0.251, 127.0.0.1

# Verify
Get-DnsClientServerAddress

# Register DC in DNS
ipconfig /registerdns

# Restart services
Restart-Service DNS
Restart-Service Netlogon

# Verify DC registered
nslookup HMC-DC.hmchyd.org

# Run health check again
dcdiag /test:dns
```

All tests must pass before proceeding.

### Step 3 — Configure New Server 2022

On **NEW Server (172.16.1.52):**

```powershell
# Set DNS to point to OLD DC
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" `
  -ServerAddresses 172.16.0.251

# Verify connectivity to old DC
ping 172.16.0.251
nslookup hmchyd.org

# Join domain
Add-Computer -DomainName "hmchyd.org" `
  -Credential (Get-Credential) -Restart
```

After restart, verify domain joined:

```powershell
(Get-WmiObject Win32_ComputerSystem).Domain
# Should return: hmchyd.org
```

### Step 4 — Install AD DS + DNS Roles

On **NEW Server:**

```powershell
# Install AD DS
Install-WindowsFeature -Name AD-Domain-Services `
  -IncludeAllSubFeature `
  -IncludeManagementTools

# Install DNS
Install-WindowsFeature -Name DNS `
  -IncludeManagementTools

# Verify installation
Get-WindowsFeature | Where-Object {
  $_.InstallState -eq "Installed" -and
  ($_.Name -eq "AD-Domain-Services" -or $_.Name -eq "DNS")
}
```

### Step 5 — Promote to Additional Domain Controller

On **NEW Server:**

```powershell
# Import AD DS module
Import-Module ADDSDeployment

# Promote to additional DC
Install-ADDSDomainController `
  -DomainName "hmchyd.org" `
  -InstallDns:$true `
  -Credential (Get-Credential) `
  -CriticalReplicationOnly:$false `
  -Force:$true
```

Enter `hmchyd\Administrator` credentials when prompted.
Set a strong DSRM password when asked — **save this somewhere safe!**

Server will restart automatically. This takes **5-15 minutes.**

### Step 6 — Verify Replication

On **OLD DC** after new server restarts:

```powershell
# Verify both DCs visible
Get-ADDomainController -Filter * | Select-Object Name, IPv4Address, IsGlobalCatalog

# Check replication status
repadmin /showrepl
repadmin /replsummary

# Verify all users replicated
Get-ADUser -Filter * | Measure-Object

# Check replication health
dcdiag /test:replications
```

Expected output:
```
Name            IPv4Address    IsGlobalCatalog
----            -----------    ---------------
HMC-DC          172.16.0.251   True
HMC-DC2         172.16.1.52    True

Replication Summary:
Source: HMC-DC      0 failures ✅
Dest:   HMC-DC2     0 failures ✅
```

### Step 7 — Rename New Server

```powershell
# On NEW server - rename to proper name
Rename-Computer -NewName "HMC-DC2" `
  -DomainCredential (Get-Credential) -Restart

# After restart verify
hostname
# Should return: HMC-DC2
```

### Step 8 — Configure DNS Forwarders on Both DCs

On **BOTH DCs:**

```powershell
# Remove any wrong forwarders
Remove-DnsServerForwarder -IPAddress 172.16.0.251 -Force -ErrorAction SilentlyContinue

# Add internet forwarders
Set-DnsServerForwarder -IPAddress 8.8.8.8, 8.8.4.4, 1.1.1.1

# Verify
Get-DnsServerForwarder

# Test internet resolution
Resolve-DnsName google.com
Resolve-DnsName facebook.com
```

---

## 👑 FSMO Role Transfer

Transfer all 5 FSMO roles from old DC to new DC:

On **NEW DC (HMC-DC2):**

```powershell
# Transfer all FSMO roles to new DC
Move-ADDirectoryServerOperationMasterRole `
  -Identity "HMC-DC2" `
  -OperationMasterRole `
  PDCEmulator, RIDMaster, InfrastructureMaster, SchemaMaster, DomainNamingMaster `
  -Force

# Verify roles transferred
netdom query fsmo
```

Expected output:
```
Schema master:         HMC-DC2.hmchyd.org ✅
Domain naming master:  HMC-DC2.hmchyd.org ✅
PDC:                   HMC-DC2.hmchyd.org ✅
RID pool manager:      HMC-DC2.hmchyd.org ✅
Infrastructure master: HMC-DC2.hmchyd.org ✅
```

---

## 🔄 IP Address Swap

After FSMO transfer — swap IPs so new DC takes old DC's IP:

**On NEW DC (currently 172.16.1.52):**

```powershell
# Remove current IP
Remove-NetIPAddress -IPAddress 172.16.1.52 -Confirm:$false

# Add old DC IP
New-NetIPAddress -InterfaceAlias "Ethernet" `
  -IPAddress 172.16.0.251 `
  -PrefixLength 24 `
  -DefaultGateway 172.16.0.1

# Update DNS to point to itself
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" `
  -ServerAddresses 172.16.0.251, 127.0.0.1

# Register new IP in DNS
ipconfig /registerdns
Restart-Service DNS
Restart-Service Netlogon
```

**On OLD DC — change IP to avoid conflict:**

```powershell
# Change old DC to temporary IP
Remove-NetIPAddress -IPAddress 172.16.0.251 -Confirm:$false
New-NetIPAddress -InterfaceAlias "Ethernet" `
  -IPAddress 172.16.0.252 `
  -PrefixLength 24 `
  -DefaultGateway 172.16.0.1
```

---

## 🗑️ Demote Old DC

After verifying everything works on new DC:

On **OLD DC:**

```powershell
# Demote old DC
Uninstall-ADDSDomainController `
  -LastDomainControllerInDomain:$false `
  -RemoveDnsDelegation:$false `
  -Credential (Get-Credential) `
  -Force:$true
```

Server will restart as a regular member server. Can then be decommissioned.

---

## 🔍 Verification Checklist

After migration complete:

```powershell
# On new DC - run full verification
dcdiag /test:dns
dcdiag /test:connectivity
dcdiag /test:replications
repadmin /showrepl
netdom query fsmo
Get-ADUser -Filter * | Measure-Object
Resolve-DnsName google.com
Resolve-DnsName hmchyd.org
```

**Client side verification:**
```cmd
# On any client PC
ipconfig /flushdns
nslookup hmchyd.org
nslookup google.com
gpupdate /force
```

---

## 🔧 Troubleshooting

### DNS not resolving internet
```powershell
# Check forwarders
Get-DnsServerForwarder

# Fix forwarders
Set-DnsServerForwarder -IPAddress 8.8.8.8, 8.8.4.4, 1.1.1.1
```

### Replication failing
```powershell
# Check replication errors
repadmin /showrepl
repadmin /replsummary

# Force sync
repadmin /syncall /AdeP

# Check firewall
netsh advfirewall show allprofiles
```

### LDAP connectivity error
```powershell
# Fix DNS on DC - point to itself
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" `
  -ServerAddresses 127.0.0.1, 172.16.0.251
ipconfig /registerdns
Restart-Service DNS
Restart-Service Netlogon
```

### ADDSDeployment module not found
```powershell
# Install AD DS first
Install-WindowsFeature -Name AD-Domain-Services `
  -IncludeAllSubFeature -IncludeManagementTools

# Then import
Import-Module ADDSDeployment
```

### Event 4013 DNS Warning
```
Cause: DNS starts before AD DS completes sync
Fix: Normal on startup - resolves automatically
     Or restart Netlogon: Restart-Service Netlogon
```

---

## 📊 Migration Results

| Metric | Result |
|--------|--------|
| Users migrated | 535 ✅ |
| Downtime | Zero ✅ |
| DNS resolution | Internal + Internet ✅ |
| FSMO roles | Transferred ✅ |
| Replication | 0 failures ✅ |
| Migration time | ~2 hours |

---

## 🔗 References

- [Microsoft AD DS Installation Guide](https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services)
- [FSMO Role Transfer](https://docs.microsoft.com/en-us/troubleshoot/windows-server/identity/transfer-or-seize-fsmo-roles-in-ad-ds)
- [Repadmin Reference](https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/cc770963(v=ws.11))

---

<div align="center">
Made by <a href="https://github.com/HyderZaman">Hyder Zaman</a> — Senior Network & Infrastructure Engineer | Active Directory | Windows Server | Proxmox
</div>
