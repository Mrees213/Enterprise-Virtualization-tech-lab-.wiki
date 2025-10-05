# SYS-350 Milestone 2 – Active Directory & vCenter Deployment  
**Author:** Morgan Rees
**Date:** <submission date>  
**Course:** SYS-350 – Virtualization and Enterprise Systems  
**Instructor:** RT Gillen  

---

## Objective  
The purpose of Milestone 2 was to deploy and configure the foundational enterprise services used in later labs, including Active Directory (AD DS), DNS, and VMware vCenter Server (VCSA). This milestone focused on performing system preparation, service installation, DNS integration, and SSO domain joining. The overall goal was to produce a fully functional, domain-integrated vCenter environment for enterprise management.

---

## Step 1 – Uploading ISOs to Datastore  

**Goal:** Upload Windows Server 2019 and vCenter Server Appliance ISOs to the ESXi datastore.  

**Implementation Summary:**  
1. Accessed the ESXi web interface and navigated to **Storage → Datastore Browser**.  
2. Located the `ISOs` folder on `datastore2` (or `datastore1` if only one drive).  
3. Uploaded the following ISO files from the local path `X:\ISOs\S25\SYS480`:  
   - `Windows_Server_2019_Eval.iso`  
   - `VMware-VCSA-8.0.iso`  
4. Verified that both ISOs were successfully uploaded and visible in the datastore browser.

**Result:** ISOs ready for use during virtual machine creation.

---

## Step 2 – DC1-350 (Active Directory Domain Controller) Build  

**Goal:** Deploy a clean, sysprepped Windows Server 2019 image to serve as a base DC image and configure AD DS and DNS.  

**Implementation Summary:**  

### VM Creation  
- Created VM named `DC1-yourname`.  
- Specs: 2 vCPUs, 6GB RAM, 60GB thin-provisioned disk.  
- Network: `VMNetwork` (Freeman DHCP).  
- Mounted the Server 2019 ISO to the virtual CD/DVD drive.  
- Selected **Standard Desktop Experience** (not Datacenter Core).  

### Sysprep Process  
1. During installation, pressed **Ctrl+Shift+F3** to boot into Audit Mode.  
2. Opened PowerShell and executed `sconfig`.  
3. Installed all Windows Updates until none were left, then set Updates to **Manual**.  
4. Configured the time zone to **Eastern Standard Time (EST)**.  
5. Installed VMware Tools via ESXi → Actions → Guest OS → Install VMware Tools → Ran `setup64.exe`.  
6. Installed OpenSSH Server with:  
   ```
   Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
   Start-Service sshd
   Set-Service -Name sshd -StartupType Automatic
   ```  
7. Executed the provided sysprep script line by line to verify each command.  
8. Confirmed `C:\unattend.xml` existed and ran:  
   ```
   C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml
   ```  
9. Waited for sysprep to complete and powered off the VM.  

### Base Snapshot  
- Changed the network adapter to `350-Internal`.  
- Disconnected ISO (set CD-ROM to Host Device).  
- Created a snapshot named **Base**.

### AD Configuration  
1. Booted VM and set the Administrator password.  
2. Assigned a static IP configuration:  
   ```
   IP Address: 10.0.17.4
   Subnet Mask: 255.255.255.0
   Gateway: 10.0.17.2
   DNS: 10.0.17.2
   ```  
3. Hostname: `DC1-yourname`  
4. Installed **Active Directory Domain Services** and **DNS** roles with Management Tools.  
5. Promoted to a new forest: `yourname.local`.  
6. Created domain admin account `yourname-adm`. Added to **Domain Admins** and **Enterprise Admins**.  
7. Configured DNS A and PTR records for:  
   - `fw-01` → 10.0.17.2  
   - `mgmt-01` → 10.0.17.100  
   - `vcenter` → 10.0.17.3 (placeholder record for future use)  
   - Confirmed PTR record creation for DC1.  
8. Updated the `mgmt-01` DNS settings to use `10.0.17.4` as its DNS server.  

**Deliverable 1 Summary:**  
- SSH connection from `mgmt-01` to `yourname-adm@10.0.17.4` verified.  
- Confirmed user group memberships and DNS records via PowerShell.

---

## Step 3 – vCenter Installation  

**Goal:** Deploy and configure VMware vCenter Server Appliance (VCSA) and integrate it into the domain environment.  

**Implementation Summary:**  

### Pre-Installation Tasks  
- Verified `mgmt-01` DNS points to DC1 (10.0.17.4) and search domain is `yourname.local`.  
- Verified hostname resolution for `vcenter.yourname.local`.  
- Configured NTP synchronization on ESXi host:  
  - **Server:** `pool.ntp.org`  
  - **Service:** Started and set to start with host.  
- Confirmed all DNS A and PTR records for ESXi and vCenter existed.

### vCenter Deployment  
1. Mounted `VMware-VCSA-8.0.iso` on `mgmt-01`.  
2. Navigated to `vcsa-ui-installer\win32` and launched `installer.exe`.  
3. Stage 1: Deployed appliance to ESXi.  
   - Deployment type: Small  
   - Disk: Thin provisioned  
   - Datastore: `datastore2`  
   - Set root password and SSO credentials (documented securely).  
4. Stage 2: Configured appliance settings and initialized SSO domain `vsphere.local`.  
5. Waited for installation to complete (~40 minutes total).  

### Update & Verification  
- Accessed management interface at `https://vcenter.yourname.local:5480`.  
- Logged in as `root` and performed system updates.  
- Verified version shows as 8.x.  
- Created a **Datacenter** named `SYS350`.  
- Added ESXi host `superX` to datacenter.  

**Deliverable 2 Summary:**  
- Screenshot (not included here) confirmed vCenter version 8.x and running status.

---

## Step 4 – SSO Integration (Domain Join)  

**Goal:** Integrate vCenter with Active Directory and enable domain-based login for administrators.  

**Implementation Summary:**  

### Time Synchronization  
- Confirmed DC1 and vCenter both using NTP server `pool.ntp.org`.  
- On DC1:  
  ```
  w32tm /config /manualpeerlist:"pool.ntp.org" /syncfromflags:manual /reliable:yes /update
  net stop w32time && net start w32time
  w32tm /resync
  ```  
- On vCenter (`:5480`): verified NTP status under **Time → Time Synchronization Mode**.  

### Domain Join Process  
1. Logged into vCenter (`https://vcenter.yourname.local/ui`) using `administrator@vsphere.local`.  
2. Navigated to **Menu → Administration → Single Sign-On → Configuration → Active Directory Domain**.  
3. Clicked **Join AD Domain** and entered:  
   ```
   Domain: yourname.local
   Username: yourname-adm@yourname.local
   Password: <domain admin password>
   ```  
4. Joined successfully and rebooted vCenter via **:5480 → Summary → Reboot**.  
5. After reboot, confirmed domain join under **Active Directory Domain** tab.  

### Add Identity Source  
1. Verified `yourname.local` identity source appears under **Single Sign-On → Configuration → Identity Sources**.  
2. Set it as **Default Identity Source**.  

### Assign Domain Admin Rights  
1. Navigated to **Administration → Access Control → Global Permissions**.  
2. Added group:  
   - Domain: `yourname.local`  
   - Group: `Domain Admins`  
   - Role: Administrator  
   - Checked **Propagate to Children**.  
3. Saved configuration.  

### Test Domain Login  
- Logged out of vCenter.  
- Logged in as `yourname-adm@yourname.local`.  
- Verified account displayed in top-right corner of vCenter UI.

**Deliverable 3 Summary:**  
- Successful domain admin login confirmed.  

---

## Troubleshooting & Notes  

- Encountered “No healthy upstream” error after initial reboot.  
  **Fix:** Waited 15 minutes, then accessed `https://vcenter.yourname.local:5480`, verified services, restarted all with:  
  ```
  service-control --stop --all
  service-control --start --all
  ```  
  Verified DNS and NTP sync, issue resolved.  

- Noted that NTP drift greater than 5 minutes caused AD join failures. Ensured both vCenter and DC1 synced to the same NTP pool.  

- Confirmed that all vCenter services were running before attempting SSO integration.  

---

## Reflection  

This milestone required coordination across multiple components: ESXi, Active Directory, and vCenter Server. The most time-consuming steps were the sysprep and Windows updates during the DC1 build, as well as vCenter’s installation and post-install updates. A strong understanding of DNS, NTP, and identity management was necessary for successful integration. The experience highlighted how foundational system services (time, DNS, AD) directly affect enterprise virtualization environments.  

Future milestones will build on this base to implement cluster management, resource pools, and virtual networking using vCenter.  

---

## Deliverables Summary  

| Deliverable | Description | Verification |
|--------------|--------------|--------------|
| **1** | SSH session from `mgmt-01` to DC1 with domain account and DNS validation | Successful |
| **2** | vCenter summary showing version 8.x | Successful |
| **3** | vCenter login using `yourname-adm@yourname.local` | Successful |
| **4** | Tech Journal Documentation | Complete |

---

**End of Milestone 2 Report**
