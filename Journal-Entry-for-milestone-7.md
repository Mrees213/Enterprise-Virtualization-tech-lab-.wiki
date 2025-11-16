
---

# **Tech Journal – Milestone 7: Hyper-V Linked Clones & Automation**

### **Name:** Morgan

### **Course:** SYS-350

### **Date:**11/16/2025

---

## **1. Goal of the Milestone**

This milestone was about understanding how Hyper-V handles parent/child disks, and manually building a *linked clone* workflow before automating the entire process with PowerShell.

A linked clone uses a **read-only parent VHDX** and a **differencing child disk** to create extremely fast VM deployments without duplicating the full OS image. The child disk only stores changes, so the footprint stays small.

This milestone walked through:

1. Creating a base VM (Ubuntu or Windows)
2. Preparing it for cloning
3. Taking a checkpoint (optional for VMware-style behavior)
4. Setting the parent VHDX to **read-only**
5. Creating **differencing disks** manually
6. Creating a VM that boots off that differencing disk
7. Automating the whole process with PowerShell

---

## **2. What I Did**

### **2.1 Built and prepared the Base VM**

I created a baseline VM (“winbase” for Windows, Ubuntu for earlier testing).
Key tasks:

* Installed OS
* Applied updates
* Installed any dependencies needed in the lab
* Shut down the VM cleanly
* Marked its `.vhdx` file as **Read-only**

Hyper-V requires the parent VHDX to be read-only so differencing disks don’t accidentally modify the base image.

### **2.2 Identified the correct Base VHDX path**

This was trickier than expected.
Hyper-V does not always show the *real* VHD path in Settings if the VM was created/imported in a non-default location.

My actual base VHDX ended up in a nested directory:

```
C:\Users\Public\Documents\Hyper-V\Virtual hard disks\winbase\Virtual Hard Disks\winbase.vhdx
```

This path needed to be exact for differencing disks to work.

### **2.3 Created the Linked Clone Manually**

1. Chose a clone name, e.g. `WinClone01`
2. Created the difference disk with:

```
New-VHD -Path <child.vhdx> -ParentPath <base.vhdx> -Differencing
```

3. Created a VM attached to that child disk
4. Disabled Secure Boot for compatibility
5. Booted the clone and verified the OS worked and the small VHDX footprint was correct (a few MB).

When the child VHDX was accidentally marked read-only, Hyper-V threw:

> “Failed to change state”
> “object is in use”

Fix: remove Read-only from the **child**, only the **parent** VHDX should be read-only.

---

## **3. Automation with PowerShell**

After understanding the manual process, I wrote a **PowerShell automation script** (`WinBase2.ps1`) that:

1. Accepts `-NewVMName`
2. Builds the correct child disk path
3. Confirms the parent VHD exists
4. Deletes any stale clone VHDs or VMs
5. Creates the differencing disk
6. Creates the VM
7. Disables secure boot
8. Starts the VM

Example usage:

```powershell
.\WinBase2.ps1 -NewVMName WinClone01
```

This generates a fully working linked clone VM with a single command.

---

## **4. Problems Encountered & Fixes**

### **❌ Issue 1: Wrong BaseVHDPath**

Hyper-V showed a misleading internal VM path instead of the real VHDX location.
Fix: Manually inspect folder structure in File Explorer and use the true `.vhdx` location.

### **❌ Issue 2: “ResourceBusy / ObjectInUse” errors**

This meant Hyper-V had a handle open on the child disk name, often because:

* A VM using that name still existed
* A previous clone’s VHDX was open
* The VHD was mounted in Disk Management

Fixes:

* `Stop-VM -TurnOff`
* `Remove-VM -Force`
* `Dismount-VHD`
* Delete stale VHDX files

### **❌ Issue 3: MemoryStartupBytes too large for Int32**

`4GB` overflows a 32-bit integer.
Fix: change to `[Int64]`.

### **❌ Issue 4: Child disk accidentally set Read-only**

If the child disk is read-only, the clone VM cannot boot or change state.
Fix: Only the *parent* disk is read-only.

---

## **5. Comparison: Hyper-V + PowerShell vs vCenter + pyvmomi**

### **Hyper-V + PowerShell**

**Pros**

* Extremely scriptable
* Commands are easy to understand
* Fast to automate single-host workflows
* Linked clone creation becomes trivial once working

**Cons**

* Hyper-V Manager GUI does NOT support linked clones
* VHDX pathing is sensitive and error-prone
* Resource locking errors are cryptic

### **vCenter + pyvmomi**

**Pros**

* vCenter has a mature cloning engine
* pyvmomi allows API-level control over snapshots, templates, and cloning
* Better visibility into datastore layout

**Cons**

* API learning curve
* More overhead
* Requires vCenter infrastructure

### **Summary**

Hyper-V is easier for small, quick labs but less structured. VMware/vCenter is better for large, multi-host environments and production-style automation.

---

## **6. Final Thoughts / Reflection**

This milestone forced me to slow down and understand **exactly how differencing disks work**:

* Parent VHDX must be read-only
* Child VHDX must be writable
* Hyper-V must see a stable path
* File handles break everything

Once the correct base path and cleanup steps were in place, the automation script worked flawlessly. Now I can produce full Windows clones in seconds instead of minutes.

This was one of the more finicky milestones, but getting linked clones automated in PowerShell felt legitimately useful — something I could use in real-world lab environments.

---

