
---

## Milestone 7.2 – Hyper-V Automation

**Tech Journal & Reflection – Morgan Rees**

### 1. Goal and Environment

The goal of Milestone 7.2 was to recreate the functionality of Milestone 5, but this time using **PowerShell and Hyper-V** instead of VMware and pyvmomi. I needed:

* Two **read-only functions** to gather information about my VMs.
* Six **automation functions** to perform actions like restoring snapshots, cloning VMs, and interacting with the guest OS.

Environment:

* **Host OS:** Windows 10 / Windows Server Hyper-V host
* **Hypervisor:** Microsoft Hyper-V
* **Guest OS used for testing:** Windows 10 “WinBase/Baseline” VM and a clone called `DemoClone`
* **Storage:** Local SSD; VHDX files in
  `C:\Users\Public\Documents\Hyper-V\Virtual Hard Disks\Baseline\Virtual Hard Disks\`

All of my PowerShell code lives in a single script file:

```text
C:\Users\Administrator\HyperVAutomation.ps1
```

To load the functions, I had to **dot-source** the script:

```powershell
cd C:\Users\Administrator
. .\HyperVAutomation.ps1
```

Once I remembered to dot-source instead of just running `.\HyperVAutomation.ps1` like a normal script, all of the functions became available globally in my session (this bit tripped me up at first).

---

### 2. Script Structure and Functions Implemented

At the top of the script I import the Hyper-V module and define some global defaults:

```powershell
Import-Module Hyper-V

$Global:DefaultTemplateVHD = "C:\Users\Public\Documents\Hyper-V\Virtual Hard Disks\Baseline\Virtual Hard Disks\Baseline.vhdx"
$Global:DefaultVMSwitch    = "HyperV1-LAN"      # matches my Hyper-V virtual switch
```

> Note: figuring out the **correct** $Global:DefaultTemplateVHD path was a whole mini-adventure; more on that in the issues section.

I then implemented eight functions:

#### Read-only / Information Functions

1. **Get-VMOverview**

   * Purpose: Give a **summary view** of VMs: Name, Power State, CPU usage, assigned memory, and IP addresses (via Integration Services).

   * Core logic:

     ```powershell
     function Get-VMOverview {
         [CmdletBinding()]
         param([string]$Name = '*')

         Get-VM -Name $Name | Select-Object `
             Name,
             State,
             @{Name='CPUUsagePercent'; Expression = { $_.CPUUsage } },
             @{Name='MemoryAssignedMB'; Expression = { [math]::Round($_.MemoryAssigned / 1MB, 0) } },
             @{Name='IPAddresses'; Expression = {
                 $ips = Get-VMNetworkAdapter -VMName $_.Name -ErrorAction SilentlyContinue |
                        Select-Object -ExpandProperty IPAddresses -ErrorAction SilentlyContinue

                 if (-not $ips) { return '' }
                 ($ips | Where-Object { $_ -and $_ -notlike 'fe80::*' }) -join ', '
             }}
     }
     ```

   * Test examples:

     ```powershell
     Get-VMOverview
     Get-VMOverview -Name 'Win*'
     ```

2. **Get-VMDetails**

   * Purpose: Provide a **detailed view** of a single VM. I chose the following fields:

     * Name, State
     * CPU count
     * Startup memory (MB) and assigned memory (MB)
     * Dynamic Memory enabled flag
     * vSwitch name
     * MAC address
     * VHD path
     * Checkpoint count
     * IP addresses

   * Core logic:

     ```powershell
     function Get-VMDetails {
         [CmdletBinding()]
         param(
             [Parameter(Mandatory)]
             [string]$Name
         )

         $vm      = Get-VM -Name $Name -ErrorAction Stop
         $adapter = Get-VMNetworkAdapter -VMName $Name -ErrorAction SilentlyContinue
         $disk    = Get-VMHardDiskDrive -VMName $Name -ErrorAction SilentlyContinue | Select-Object -First 1
         $snaps   = Get-VMSnapshot -VMName $Name -ErrorAction SilentlyContinue

         [pscustomobject]@{
             Name             = $vm.Name
             State            = $vm.State
             CPUCount         = $vm.ProcessorCount
             StartupMemoryMB  = [math]::Round($vm.MemoryStartup / 1MB, 0)
             DynamicMemory    = $vm.DynamicMemoryEnabled
             AssignedMemoryMB = [math]::Round($vm.MemoryAssigned / 1MB, 0)
             VMSwitch         = $adapter.SwitchName
             MACAddress       = $adapter.MacAddress
             VHDPath          = $disk.Path
             CheckpointCount  = ($snaps | Measure-Object).Count
             IPAddresses      = ($adapter.IPAddresses -join ', ')
         }
     }
     ```

   * Test examples:

     ```powershell
     Get-VMDetails -Name 'Baseline'
     ```

---

#### Automation Functions

3. **Restore-VMToLatestCheckpoint**

   * Purpose: Restore one or more VMs to their **most recent Hyper-V checkpoint**.
   * Uses `Get-VMSnapshot`, sorts by `CreationTime`, and calls `Restore-VMSnapshot`.
   * Supports `-WhatIf` via `SupportsShouldProcess`.
   * Example:

     ```powershell
     Restore-VMToLatestCheckpoint -Name 'WinClones'
     ```

4. **New-VMFromImage**

   * Purpose: Create a **full clone** of a VM by:

     1. Copying a “template” VHDX to a new VHDX file.
     2. Creating a new VM attached to that disk.
     3. Optionally connecting it to a vSwitch and setting CPU & memory.

   * Key parameters:

     ```powershell
     function New-VMFromImage {
         [CmdletBinding()]
         param(
             [Parameter(Mandatory)]
             [string]$TemplateVHDPath,

             [Parameter(Mandatory)]
             [string]$NewVMName,

             # must be a FOLDER, not a file
             [string]$DestinationVHDPath = "C:\Users\Public\Documents\Hyper-V\Virtual Hard Disks\Baseline\Virtual Hard Disks",

             [int]$MemoryStartupMB = 2048,
             [int]$CPUCount        = 2,

             [string]$VMSwitchName = $Global:DefaultVMSwitch,

             [ValidateSet(1,2)]
             [int]$Generation = 2
         )

         if (-not (Test-Path $TemplateVHDPath)) {
             throw "Template VHDX not found at '$TemplateVHDPath'."
         }

         if (-not (Test-Path $DestinationVHDPath)) {
             New-Item -Path $DestinationVHDPath -ItemType Directory | Out-Null
         }

         $newVHDPath = Join-Path $DestinationVHDPath "$NewVMName.vhdx"

         Write-Host "Copying template VHDX to '$newVHDPath'..."
         Copy-Item -Path $TemplateVHDPath -Destination $newVHDPath -Force

         # Build parameter set
         $vmParams = @{
             Name               = $NewVMName
             Generation         = $Generation
             MemoryStartupBytes = ($MemoryStartupMB * 1MB)
             VHDPath            = $newVHDPath
         }

         if ($VMSwitchName) {
             $switch = Get-VMSwitch -Name $VMSwitchName -ErrorAction SilentlyContinue
             if ($switch) {
                 $vmParams['SwitchName'] = $VMSwitchName
             }
             else {
                 Write-Warning "Virtual switch '$VMSwitchName' not found. VM will be created with NO network connection."
             }
         }

         try {
             Write-Host "Creating new VM '$NewVMName'..."
             $vm = New-VM @vmParams -ErrorAction Stop

             Set-VMProcessor -VMName $NewVMName -Count $CPUCount -ErrorAction Stop

             Write-Host "VM '$NewVMName' created successfully."
         }
         catch {
             Write-Error "Failed to create VM '$NewVMName': $_"
         }
     }
     ```

   * Test example:

     ```powershell
     New-VMFromImage -TemplateVHDPath $Global:DefaultTemplateVHD -NewVMName 'DemoClone'
     ```

5. **Set-VMPerformance**

   * Purpose: Change **startup memory** and/or **vCPU count** of a VM.

     ```powershell
     function Set-VMPerformance {
         [CmdletBinding(SupportsShouldProcess)]
         param(
             [Parameter(Mandatory)]
             [string]$Name,

             [int]$MemoryStartupMB,
             [int]$CPUCount
         )

         if ($PSCmdlet.ShouldProcess($Name, "Adjust CPU/Memory")) {

             if ($PSBoundParameters.ContainsKey('MemoryStartupMB')) {
                 Write-Host "Setting startup memory for '$Name' to $MemoryStartupMB MB..."
                 Set-VM -Name $Name -MemoryStartupBytes ($MemoryStartupMB * 1MB)
             }

             if ($PSBoundParameters.ContainsKey('CPUCount')) {
                 Write-Host "Setting CPU count for '$Name' to $CPUCount..."
                 Set-VMProcessor -VMName $Name -Count $CPUCount
             }
         }
     }
     ```

   * Example:

     ```powershell
     Set-VMPerformance -Name 'DemoClone' -MemoryStartupMB 4096 -CPUCount 4
     ```

6. **Remove-VMAndDisks**

   * Purpose: Stop a VM, remove it, and then **delete its VHDX files from disk**.
   * Uses `ConfirmImpact='High'` plus `SupportsShouldProcess`, and I tested it first with `-WhatIf`.

     ```powershell
     Remove-VMAndDisks -Name 'DemoClone' -WhatIf
     Remove-VMAndDisks -Name 'DemoClone'
     ```

7. **Copy-FileToVM** (PowerShell Direct)

   * Purpose: Copy a file from the host into the guest using a **PowerShell Direct** session.

   * Important requirements:

     * The VM must be **running**.
     * The credentials must be valid for a local admin account inside the VM.
     * The source file must actually exist (`Test-Path` check catches this).

     ```powershell
     function Copy-FileToVM {
         [CmdletBinding()]
         param(
             [Parameter(Mandatory)]
             [string]$VMName,

             [Parameter(Mandatory)]
             [string]$SourcePath,

             [Parameter(Mandatory)]
             [string]$DestinationPath,

             [Parameter(Mandatory)]
             [pscredential]$Credential
         )

         if (-not (Test-Path $SourcePath)) {
             throw "Source file '$SourcePath' does not exist."
         }

         Write-Host "Creating PowerShell Direct session to '$VMName'..."
         $session = New-PSSession -VMName $VMName -Credential $Credential

         try {
             Write-Host "Copying '$SourcePath' to '$DestinationPath' in VM '$VMName'..."
             Copy-Item -Path $SourcePath -Destination $DestinationPath -ToSession $session
             Write-Host "File copy completed."
         }
         finally {
             if ($session) { Remove-PSSession $session }
         }
     }
     ```

   * Example (with a small test file):

     ```powershell
     New-Item -Path 'C:\temp\test.txt' -ItemType File -Force | Out-Null
     $cred = Get-Credential
     Copy-FileToVM -VMName 'DemoClone' -SourcePath 'C:\temp\test.txt' -DestinationPath 'C:\temp\' -Credential $cred
     ```

8. **Invoke-VMCommand** (PowerShell Direct)

   * Purpose: Run an arbitrary PowerShell command inside the guest via PowerShell Direct.

     ```powershell
     function Invoke-VMCommand {
         [CmdletBinding()]
         param(
             [Parameter(Mandatory)]
             [string]$VMName,

             [Parameter(Mandatory)]
             [string]$ScriptBlockText,

             [Parameter(Mandatory)]
             [pscredential]$Credential
         )

         Write-Host "Creating PowerShell Direct session to '$VMName'..."
         $session = New-PSSession -VMName $VMName -Credential $Credential

         try {
             Write-Host "Executing command in VM '$VMName'..."
             Invoke-Command -Session $session -ScriptBlock ([ScriptBlock]::Create($ScriptBlockText))
         }
         finally {
             if ($session) { Remove-PSSession $session }
         }
     }
     ```

   * Example – testing connectivity from inside the VM:

     ```powershell
     $cred = Get-Credential
     Invoke-VMCommand -VMName 'DemoClone' `
                      -Credential $cred `
                      -ScriptBlockText 'Test-NetConnection 1.1.1.1 -InformationLevel Detailed'
     ```

---

### 3. Problems Encountered and How I Debugged Them

I hit several issues along the way. This section is basically my “pain log.”

#### 3.1 Script Wouldn’t Load / Functions Not Recognized

At first, when I tried:

```powershell
.\HyperVAutomation.ps1
Get-VMOverview
```

I got:

> `Get-VMOverview : The term 'Get-VMOverview' is not recognized...`

I realized I was just **executing the script**, not importing the functions. The fix was to **dot-source**:

```powershell
. .\HyperVAutomation.ps1
```

After that, `Get-VMOverview` and the other functions showed up when I ran `Get-Command Get-VMOverview`.

---

#### 3.2 “Missing closing '}'” Parser Errors

While I was building the script, PowerShell complained about missing closing braces and unexpected tokens (especially around `$MemoryStartupMB` and the New-VMFromImage function). This was just me copy-pasting and editing functions and accidentally deleting backticks or braces.

Fix:

* Went through the script in VS Code and used proper indentation.
* Verified each `function { … }` block had a matching closing `}`.
* Ran smaller chunks interactively until all parsing errors disappeared.

---

#### 3.3 Template Path / VHDX vs AVHDX Confusion

The nastiest problem was:

```text
Template VHDX not found at 'C:\Users\Public\Documents\Hyper-V\Virtual Hard Disks\Baseline\Virtual Hard Disks\Baseline_7CF14E37-63FC-4849-A942-C87B93648841.avhdx'
```

What was going on:

* Hyper-V had created **checkpoint differencing disks** with the `.avhdx` extension under:
  `C:\Users\Public\Documents\Hyper-V\Virtual Hard Disks\Baseline\Virtual Hard Disks\`
* I tried to use the exact path shown in the VM’s “virtual hard disk” GUI field as my **template**.
* After restoring checkpoints, the active disk/path changed, and some of the old `.avhdx` files were no longer where I thought they were. `Test-Path` was returning `False`.

The underlying lesson: for a **template image**, I should be using a stable **base VHDX** (like `Baseline.vhdx`), not one of the dynamically changing checkpoint differencing disks.

Fix:

* Opened the folder in File Explorer and verified:

  * `Baseline.vhdx` (main VHD)
  * `Baseline_8DB6...avhdx` (checkpoint file)
* Reset `$Global:DefaultTemplateVHD` to the **real** base VHDX:

  ```powershell
  $Global:DefaultTemplateVHD = "C:\Users\Public\Documents\Hyper-V\Virtual Hard Disks\Baseline\Virtual Hard Disks\Baseline.vhdx"
  Test-Path $Global:DefaultTemplateVHD   # confirmed it returned True
  ```

Once that was corrected, New-VMFromImage stopped throwing the “Template VHDX not found” error.

---

#### 3.4 DestinationVHDPath Misunderstanding

At one point I accidentally set `DestinationVHDPath` to a **full file path** instead of a folder:

```powershell
[string]$DestinationVHDPath = "C:\Users\Public\Documents\Hyper-V\Virtual Hard Disks\winbase\Virtual Hard Disks\winbase.vhdx"
```

That broke my logic when I called:

```powershell
$newVHDPath = Join-Path $DestinationVHDPath "$NewVMName.vhdx"
```

Now I had a path that looked like:

```text
C:\...\winbase.vhdx\DemoClone.vhdx
```

Which obviously doesn’t exist.

Fix:

* I changed `DestinationVHDPath` back to being just the **folder**:

  ```powershell
  [string]$DestinationVHDPath = "C:\Users\Public\Documents\Hyper-V\Virtual Hard Disks\Baseline\Virtual Hard Disks"
  ```

* And let `$newVHDPath` append `DemoClone.vhdx` properly.

---

#### 3.5 Virtual Switch / Set-VMProcessor Errors

When I first ran New-VMFromImage I saw:

* `Hyper-V was unable to find a virtual switch with name 'HyperV1-LAN'`
* `Hyper-V was unable to find a virtual machine with name 'DemoClone'` when `Set-VMProcessor` ran.

Basically:

* The switch name I used didn’t exist yet, so `New-VM` failed.
* Because `New-VM` failed, the VM never got created, and `Set-VMProcessor` ran against a VM name that wasn’t there.

Fix:

* I used:

  ```powershell
  Get-VMSwitch | Select-Object Name
  ```

  to confirm the actual switch name on my host and updated `$Global:DefaultVMSwitch`.

* I also wrapped the New-VM + Set-VMProcessor calls in a `try/catch`, and built a hashtable of parameters that only adds `SwitchName` if the switch is real.

After that, `DemoClone` started being created correctly, and Set-VMProcessor succeeded.

---

#### 3.6 File Copy Errors: Source File Missing & VM Not Running

For `Copy-FileToVM` I got two types of errors during testing:

1. **Source file missing**

   When I ran:

   ```powershell
   Copy-FileToVM -VMName 'DemoClone' -SourcePath 'C:\temp\test.txt' ...
   ```

   Without actually having a `C:\temp\test.txt`, the function threw:

   > `Source file 'C:\temp\test.txt' does not exist.`

   That’s actually expected because I built that explicit `throw` to catch typos. The fix was simple:

   ```powershell
   New-Item -Path 'C:\temp\test.txt' -ItemType File -Force | Out-Null
   ```

2. **PowerShell Direct session issues**

   I also hit:

   * `New-PSSession : The virtual machine 'DemoClone' is not in running state.`
   * `An error has occurred which Windows PowerShell cannot handle. A remote session might have ended.`
   * Followed by Copy-Item complaining that `-ToSession` was null.

   This was because I tried to open the PowerShell Direct session while the VM was **stopped** or in a weird transient state.

   Fix:

   * Make sure `DemoClone` is **powered on** and booted into Windows.
   * Then run:

     ```powershell
     Start-VM -Name 'DemoClone'
     $cred = Get-Credential
     Copy-FileToVM -VMName 'DemoClone' -SourcePath 'C:\temp\test.txt' -DestinationPath 'C:\temp\' -Credential $cred
     ```

---

#### 3.7 Invoke-VMCommand Remote Session Errors

`Invoke-VMCommand` had similar behavior to `Copy-FileToVM`: if the VM wasn’t running or the session failed to open, I got remote runspace errors. Again, the fix was to:

* Make sure the VM is **running**.
* Use valid local admin credentials.
* Then re-run the function.

---

### 4. What I Learned / Reflection

1. **Automation vs Manual Management**

   In Milestone 7.1 and earlier labs, I did almost everything in **Hyper-V Manager** by hand. Milestone 7.2 really hammered home how powerful it is to wrap those actions in functions:

   * `Get-VMOverview` and `Get-VMDetails` give me quick status without clicking through multiple GUI tabs.
   * I can reset a lab VM back to a known checkpoint and even rebuild full clones from a base VHDX with a single command.
   * Once the functions exist, I can chain them and operate on **groups of VMs** using pipelines and name filters.

2. **Understanding Hyper-V Storage (VHDX vs AVHDX)**

   The template path drama forced me to really understand:

   * `.vhdx` is the main virtual disk.
   * `.avhdx` is typically a **differencing disk** created by checkpoints.
   * Restoring checkpoints can change which disk is “active.”

   If I try to use an `.avhdx` as my “golden image,” everything becomes brittle and the path breaks whenever checkpoints change. Using a stable base VHDX (or exporting a clean template) is a much better practice.

3. **Importance of Error Handling and `-WhatIf`**

   For destructive actions like `Remove-VMAndDisks`, it’s incredibly easy to nuke the wrong VM or delete the wrong disk. Using:

   * `SupportsShouldProcess`
   * `ConfirmImpact = 'High'`
   * `-WhatIf`

   gave me a safety net so I could demonstrate the function **without** immediately deleting anything. It also makes the script feel more “production-grade” rather than just homework.

4. **PowerShell Direct Gotchas**

   I learned that:

   * PowerShell Direct is awesome because it doesn’t require network connectivity, but…
   * It has hard requirements:

     * VM must be **running**.
     * You need valid guest OS credentials.
   * If those conditions aren’t met, the errors aren’t always super friendly (`remote runspace`, `session might have ended`, etc.), so defensive checks and clear error messages in your own functions help.

5. **Debugging Mindset**

   A lot of my time was spent chasing down relatively small but important details:

   * Using `Test-Path` and `Get-Item` to confirm VHD paths instead of trusting what I thought I saw in the GUI.
   * Using `Get-VMSwitch` to verify real names rather than guessing.
   * Breaking things into smaller steps and testing each function individually.

   That’s basically the same mindset you need when dealing with real production automation: don’t just trust your assumptions, actually verify.

---

### 5. Next Steps / Possible Improvements

If I had more time, I’d like to:

* Add more **parameter validation** and friendlier error messages (e.g., check VM state before trying PowerShell Direct and tell the user “start this VM first”).
* Add a function to **list and manage Integration Services / LIS status** so I can quickly see which VMs are capable of reporting IP info or accepting PowerShell Direct.
* Expand the `Invoke-VMCommand` function into a wrapper for common tasks like:

  * Resetting a local admin password.
  * Running `sfc /scannow` or `DISM` checks inside a VM.
  * Doing quick connectivity tests (pings, `Test-NetConnection`).

Overall, this milestone forced me to glue together a lot of separate pieces: Hyper-V storage, switches, checkpoints, and PowerShell scripting. I definitely ran into some frustrating errors with template paths and PowerShell Direct, but by the end I had a single script that defines eight reusable functions—and that’s something I can build on for future labs or even a small home lab automation toolkit. 


Link for video here: https://1drv.ms/v/c/ae23bdef29d7353b/IQDH1UT5QCTtTJ33XEzw4teRAR9uWC89oXi5yWcN-M9Q3LE?e=ousO2F