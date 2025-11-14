

---

# **📝 SYS-350 Milestone 6 – Hyper-V Tech Journal Entry**

**Student:** Morgan W. Rees
**Course:** SYS-350 – Enterprise Virtualization
**Milestone:** 6 – Hyper-V Implementation and Networking
**Date:** *11/14/2025*

---

## **1. Overview**

This milestone involved replacing ESXi on my superX host with Windows Server 2019 (Desktop Experience) and configuring Hyper-V as the primary hypervisor. After installation, I implemented two key virtual switches (HyperV1-WAN and LAN-Internal), installed Windows Admin Center, configured remote management, and deployed two VMs: pfSense (as a virtual firewall) and a Windows 11 workstation.

This lab required deep troubleshooting of Hyper-V networking, including resolving incorrect NIC bindings, DHCP leakage, Microsoft Switch Protocol locks, and virtual switch corruption.

---

## **2. Installing Windows Server 2019 + Hyper-V**

### **2.1 Installation Process**

* Created a bootable USB using **Rufus** with the Server 2019 Datacenter GUI ISO from the course X: drive.
* Used IPMI/iKVM to boot from USB and removed all ESXi partitions until the disk showed **unallocated space**.
* Installed Server 2019 Datacenter (Desktop Experience).
* Set the host’s static IP address according to my assignment:

  * **IP:** 192.168.3.233
  * **Subnet:** 255.255.255.0
  * **Gateway:** 192.168.3.1
  * **DNS:** 192.168.4.4 / 192.168.4.5
* Installed **Hyper-V role** through Server Manager (Roles & Features) and rebooted.

### **2.2 Network Configuration**

Upon reboot, I confirmed that the physical NICs on the SuperMicro re-numbered differently in Windows (Ethernet 5, Ethernet 8, etc.). Proper identification of the active physical NIC was critical.

Using:

```powershell
Get-NetAdapter | Select Name, Status, LinkSpeed, InterfaceDescription
```

I learned that:

* **Ethernet 5** = the actual live and connected NIC
* **Ethernet 8** = enabled but *not* connected
* All other NICs = unplugged

This identification was essential for correctly binding the WAN virtual switch.

---

## **3. Creating Hyper-V Virtual Switches**

### **3.1 Required Switches**

* **HyperV1-WAN** → External switch (WAN side)
* **LAN-Internal** → Internal switch (LAN side for VM isolation)

### **3.2 Issue Encountered**

The initial attempt to create and bind the WAN switch through GUI failed:

* The GUI claimed HyperV1-WAN was bound to Intel(R) I210 #2 (Ethernet 8)
* pfSense WAN could not reach the gateway (192.168.3.1)
* vEthernet showed DHCP leakage from 192.168.4.x, confirming wrong VLAN

The Hyper-V GUI locked the switch protocol, preventing editing or deletion.

### **3.3 Fixing the vSwitch binding (PowerShell solution)**

To break the lock and correctly bind the vSwitch:

```powershell
Remove-VMSwitch -Name "HyperV1-WAN" -Force
New-VMSwitch -Name "HyperV1-WAN" -NetAdapterName "Ethernet 5" -AllowManagementOS $true
```

Verification:

```powershell
Get-VMSwitch | Select Name, NetAdapterInterfaceDescription
```

Result:

```
HyperV1-WAN   Intel(R) I210 Gigabit Network Connection
```

This confirmed the WAN switch was finally bound to the correct, live NIC.

### **3.4 Re-assigning Host IP on vEthernet (HyperV1-WAN)**

After recreating the vSwitch, I assigned the host IP properly to the vEthernet adapter:

* **192.168.3.233**
* **255.255.255.0**
* **Gateway: 192.168.3.1**
* **DNS: 192.168.4.4 / 192.168.4.5**

Once applied, the host’s WAN connectivity was restored.

---

## **4. Installing Windows Admin Center (WAC)**

### Steps:

* Disabled IE ESC temporarily to download **Google Chrome**.
* Downloaded WAC via: [https://aka.ms/WACDownload](https://aka.ms/WACDownload)
* Installed WAC locally on the Hyper-V host.
* Opened:

  ```
  https://localhost:6516/
  ```
* Installed the **Virtual Machines** and **Virtual Switch** extensions.

This gave me modern browser-based management for Hyper-V, storage, and networking.

---

## **5. Deploying pfSense Firewall VM**

### pfSense Configuration:

* **Generation:** Gen 1
* **Boot:** pfSense ISO from X: drive
* **NIC 1:** HyperV1-WAN
* **NIC 2:** LAN-Internal
* **Secure Boot:** Disabled

### WAN IP:

* **192.168.3.31/24**
* **Gateway: 192.168.3.1**

### LAN IP:

* **10.0.5.1/24**
* DHCP enabled (10.0.5.10 → 10.0.5.200)

### Testing:

Once the HyperV1-WAN switch was correctly bound to Ethernet 5, pfSense could finally reach the WAN:

```
ping 192.168.3.1 ✔
ping 8.8.8.8 ✔
```

---

## **6. Deploying Windows 11 VM**

### VM Specs:

* **Gen 2**
* **2 vCPU**
* **4GB RAM**
* **Secure Boot disabled**
* **TPM enabled**
* **NIC:** LAN-Internal

The VM successfully pulled DHCP from pfSense:

* **10.0.5.x** IP
* **10.0.5.1** gateway

Connectivity test:

```
ping google.com ✔ (via pfSense)
```

This proved LAN → pfSense → WAN routing was fully functioning.

---

## **7. Major Challenges & Resolutions**

### **Challenge #1:** Incorrect NIC bound to WAN switch

**Fix:** Used PowerShell to delete and recreate HyperV1-WAN bound to Ethernet 5.

### **Challenge #2:** DHCP leakage from wrong VLAN

**Cause:** HyperV1-WAN was accidentally bound to Ethernet 8
**Fix:** Rebinding stopped the DHCP leak.

### **Challenge #3:** Switch locked by Microsoft Hyper-V Switch Protocol

**Fix:** Unbound protocol, stopped VMs, restarted VMMS, force-removed vSwitch with PowerShell.

### **Challenge #4:** pfSense WAN showing “Host is down”

**Fix:** Corrected WAN switch/NIC binding + static IP configuration.

---

## **8. What I Learned**

* SuperMicro hosts reorder NICs unpredictably in Windows Server.
* Hyper-V GUI can mislead you—PowerShell is the definitive way to confirm NIC bindings.
* A wrong vSwitch binding can cause:

  * DHCP leakage
  * Wrong gateway
  * pfSense WAN failure
  * Unidentified network issues
* pfSense is extremely sensitive to correct virtual switch assignment.
* The WAN firewall and internal networks only function when the **host’s virtual NIC** is configured perfectly.

---

## **9. Final Working Network Diagram**

```
[ Ethernet 5 (physical NIC) ]
          ↑
   HyperV1-WAN (External vSwitch)
          ↑
     pfSense WAN (192.168.3.31)
          ↓
     pfSense LAN (10.0.5.1)
          ↓
   LAN-Internal (Internal vSwitch)
          ↓
 Windows 11 VM (10.0.5.x → Internet)
```

Everything routes properly from Internal → WAN → Internet.

---

## **10. Conclusion**

This milestone took substantial troubleshooting due to NIC misidentification and Hyper-V switch protocol locks, but by leveraging PowerShell tools, identifying active adapters, and rebuilding the vSwitch correctly, I successfully implemented:

* A fully functional **Hyper-V hypervisor**
* **pfSense firewall** acting as gateway
* **LAN → WAN routing**
* A **Windows 11 client VM** with full internet access
* Windows Admin Center with VM & Switch extensions

This milestone deepened my understanding of Hyper-V networking, Windows Server NIC binding, and virtual firewalls.

---
