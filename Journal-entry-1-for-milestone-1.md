
---

## Milestone 1 – ESXi and Basic Networking

### Overview

For Milestone 1, I was assigned my own SuperMicro server located in Freeman’s mini data center. My objective was to install ESXi 8.x, configure networking, create datastores, and deploy a pfSense firewall and a management VM. This journal documents each step, the configuration decisions I made, and my reflections on the process.

---

### Part 1: Installation of ESXi on My SuperMicro Server

**Steps Taken:**

* Accessed the server’s console via the iKVM interface provided through IPMI.
* Booted from the ESXi 8.x installer USB I created using **RUFUS** with the official ESXi ISO.
* Selected the smaller drive for installation (my Super had one main drive).
* Accepted the default install settings, set a root password, and completed installation.
* After the first reboot, I used the Direct Console UI to view the DHCP-assigned management IP address.
* Configured static IP and DNS based on my assignment.

**Reflection:**
This step was my introduction to working directly with a remote physical server and iKVM. It took patience to coordinate server access with classmates. Having the IPMI interface up in one tab and course instructions in another helped me avoid mistakes.

---

### Part 2: Configuration of Data Stores

**Steps Taken:**

* Logged into my ESXi host via the vSphere web interface.
* Added and renamed my datastore to **datastore1-superX** (I only had one physical drive).
* Created an **ISOs** directory in the datastore.
* Uploaded **Xubuntu** and **pfSense** ISO files from Cyber-Share X to my datastore.

**Reflection:**
Even though my system only had one drive, organizing files into folders early saved time later. The vSphere web client felt intuitive after a few minutes of use.

---

### Part 3: Creating an Internal Virtual Network

**Steps Taken:**

* Navigated to the **Networking** section in vSphere.
* Created a new **vSwitch** and associated **port group** for my internal LAN.
* Assigned the virtual switch to the internal subnet provided in the assignment.

**Reflection:**
Creating the virtual network felt similar to labs we had done in class, but now I was configuring it on a real server. Mapping the network diagram to actual settings helped me visualize traffic flow between VMs.

---

### Part 4: Configuring the Firewall and Management Systems

**Steps Taken:**

* Created a new VM for **pfSense** with two NICs (one on Freeman/CYBER, one on my internal LAN).
* Installed pfSense from the ISO and configured basic firewall rules.
* Created a **Management VM** on the internal LAN and confirmed it received an IP address in **10.0.17.0/24**.
* Verified external connectivity by pinging an internet host from my management VM.

**Reflection:**
This was the most challenging section. Getting the pfSense VM’s NICs aligned to the correct port groups required trial and error. Once working, though, it was rewarding to see the firewall and management VM communicating externally. It was also differnt beause I had struggle with intendeation. 

---

### Network Diagram
<img width="1024" height="1024" alt="ChatGPT Image Sep 18, 2025, 12_38_58 PM" src="https://github.com/user-attachments/assets/05ba0bed-85c4-4e11-9e02-20a27023b4a1" />

![alt](url)
---



### Tips and Lessons Learned

* **Be patient with iKVM**: It can lag or lose focus. Always double-check which window is active before typing.
* **Organize ISOs early**: Uploading and labeling ISOs before creating VMs saves time later.
* **Draw your network first**: Having a diagram in front of you makes it easier to assign NICs correctly.
* **Document credentials**: Keep root/admin credentials in a secure location while testing.

---

### Reflection Summary

This milestone pushed me to be more self-reliant. The instructions gave me a strong start, but I had to troubleshoot and research solutions when unexpected issues popped up—especially around the pfSense VM and NIC assignments. I also learned how powerful it is to manage a physical server remotely with ESXi, and how networking concepts from class translate to enterprise-grade tools.

---

#