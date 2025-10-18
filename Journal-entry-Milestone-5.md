
---

# **Milestone 5.1 – Automation with pyvmomi**

## **Environment**

* Host: `mgmt01` (Xubuntu 22.04)
* IP Address: `10.0.17.100`
* Python Version: `3.x`
* Virtual Environment: `~/venvs/pyvmomi`
* Installed Packages: `pyvmomi`, `python-dotenv`

## **Objective**

This milestone introduces basic automation using the `pyvmomi` library to interact with VMware vCenter through Python.
The goal is to replace manual vSphere client clicks with repeatable scripts that can log in, gather VM data, and present key metadata.

---

## **Setup Steps**

```bash
# System update and core dependencies
sudo apt update && sudo apt upgrade -y
sudo apt install -y python3 python3-venv python3-pip git

# Create and activate a virtual environment
python3 -m venv ~/venvs/pyvmomi
source ~/venvs/pyvmomi/bin/activate

# Install required Python libraries
pip install --upgrade pip
pip install pyvmomi python-dotenv
```

### **Git and VS Code**

```bash
# Clone course repository into home directory
cd ~
git clone git@github.com:<your-username>/<your-repo>.git
cd <your-repo>

# Open the repository in VS Code
code .
```

### **Environment Variables**

A `.env` file was created in the same directory as the Python scripts to store vCenter credentials:

```
VCENTER_HOST=vcenter.morgan.local
VCENTER_USER=administrator@vsphere.local
```

The password is never stored—`getpass()` securely prompts at runtime.

---

## **Interactive Login Demo**

`demo_interactive_login.py` establishes a manual session using `SmartConnect` and prints the `aboutInfo` object.
This verified network connectivity, authentication, and certificate handling.

```bash
source ~/venvs/pyvmomi/bin/activate
python3 demo_interactive_login.py
```

**Output:** Full Name, Version, Build, Vendor, User, and Source IP—confirming access to vCenter.

---

## **Main Automation Program**

File: `vsphere_auto.py`

### **Requirement 1 – Read Configuration from File**

The script loads `VCENTER_HOST` and `VCENTER_USER` from `.env` using `load_dotenv()` and prompts for a password interactively.
This keeps sensitive data out of the code and Git history.

### **Requirement 2 – Session Information**

`session_info()` retrieves `userName`, `ipAddress`, and the vCenter hostname.
These values verify the script’s connection source and identity before executing any queries.

### **Requirement 3 – VM Search**

`filter_vms_by_name()` allows the user to type a substring filter; pressing Enter returns all VMs.
This simulates a search function while showing how to loop through objects in the vSphere inventory.

### **Requirement 4 – VM Metadata Collection**

For each VM, `vm_metadata()` returns:

* Name
* Power State
* vCPU Count
* Memory (GB)
* IP Address (from VMware Tools)

The script prints results in a human-readable layout for both filtered and full lists.

### **Execution Command**

```bash
source ~/venvs/pyvmomi/bin/activate
python3 vsphere_auto.py
```

During execution, the program:

1. Loads `.env` values.
2. Prompts for a password.
3. Connects to vCenter and prints session data.
4. Accepts a VM name filter and prints metadata for each result.

---

## **Troubleshooting**

* **Missing `.env` File:** The program aborts with “ERROR: Set VCENTER_HOST and VCENTER_USER in .env.” Creating the file resolves this.
* **Certificate Warnings:** The script uses a non-validating SSL context for classroom use; production scripts should validate certs.
* **No IP Returned:** VMware Tools must be installed and running inside the guest VM.
* **Import Errors:** Activate the correct virtual environment (`source ~/venvs/pyvmomi/bin/activate`).

---

## **Reflection**

This lab showed how Python can replace manual vSphere client tasks through the `pyvmomi` SDK.
The main challenge was understanding how to navigate vSphere objects and handle SSL certificates.
After some trial and error, the program successfully connected to vCenter, listed VMs, and printed accurate metadata.
The key breakthrough was realizing that the `content.viewManager.CreateContainerView()` method efficiently retrieves all VMs without recursion.
Future improvements could include CSV export of VM data and argument flags for non-interactive automation.

---

**End of Milestone 5.1 Tech Journal**
