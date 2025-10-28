<html>
<body>
<!--StartFragment--><html><head></head><body><
<h1>🧭 Milestone 5.2 – More Automation with pyVmomi</h1>
<p><strong>Course:</strong> SYS-350 Enterprise Virtualization<br>
<strong>Author:</strong> Morgan Rees<br>
<strong>Date:</strong> October 2025</p>
<hr>
<h2>📘 Overview</h2>
<p>This milestone extended the previous week’s read-only pyVmomi queries into <strong>active automation</strong> capable of performing management operations directly against my vSphere environment.<br>
The goal was to create a <strong>menu-driven Python program</strong> that connects to vCenter, filters a set of VMs, and performs at least <strong>six different actions</strong> programmatically.</p>
<p>All development and testing occurred inside my nested-ESXi lab on the <em>superX</em> host, managed by <code inline="">mgmt01.vsphere.local</code>.</p>
<hr>
<h2>⚙️ Implementation Summary</h2>
<h3>Language &amp; Libraries</h3>
<ul>
<li>
<p><strong>Python 3.10</strong></p>
</li>
<li>
<p><strong>pyVmomi</strong> (official VMware vSphere API bindings)</p>
</li>
<li>
<p>Optional support: <code inline="">python-dotenv</code> (for environment variables)</p>
</li>This the code for the milestone: #!/usr/bin/env python3
"""
Milestone 5.2 – More Automation with pyVmomi
Single-file, menu-driven tool with 6 actions against a filtered VM set.

Actions implemented:
  1) Power ON/OFF (counts as one action)
  2) Create Snapshot (no memory, quiesce if possible)
  3) Revert to Latest Snapshot (by newest createTime)
  4) Reconfigure vCPU / Memory (supports hot-add if enabled)
  5) Change Network (standard portgroup or distributed portgroup)
  6) Execute Guest Command (requires VMware Tools + guest creds)

Dependencies:
  pip install pyvmomi
  # optional (if you want .env): pip install python-dotenv

Environment (optional):
  VCENTER_HOST, VCENTER_USER, VCENTER_PASS
If these are unset, the script will prompt interactively.

Usage:
  python milestone52.py
"""

import os
import sys
import ssl
import time
import getpass
from datetime import datetime
from typing import List, Optional, Tuple

# Optional .env loading (safe no-op if package isn't installed)
try:
    from dotenv import load_dotenv
    load_dotenv()
except Exception:
    pass

from pyVim.connect import SmartConnect, Disconnect
from pyVmomi import vim


# ---------------------- Core Utilities ----------------------

def connect_vcenter(host: str, user: str, pwd: str):
    """
    Connect to vCenter using an SSL context that ignores certificate validation
    (appropriate for lab use). Returns a ServiceInstance.
    """
    ctx = ssl.create_default_context()
    ctx.check_hostname = False
    ctx.verify_mode = ssl.CERT_NONE
    return SmartConnect(host=host, user=user, pwd=pwd, sslContext=ctx)

def wait_for_task(task: vim.Task, timeout: int = 600) -> Tuple[bool, str]:
    """
    Wait for a vSphere async Task to finish, or until timeout.
    Returns (ok, message).
    """
    start = time.time()
    while True:
        state = task.info.state
        if state == 'success':
            return True, "success"
        if state == 'error':
            fault = getattr(task.info, "error", None)
            msg = getattr(fault, "msg", None) or getattr(fault, "localizedMessage", None) or repr(fault)
            return False, f"error: {msg}"
        if time.time() - start > timeout:
            return False, f"timeout after {timeout}s (state={state})"
        time.sleep(1)

def get_all_vms(content) -> List[vim.VirtualMachine]:
    """Return all VirtualMachine objects in inventory."""
    view = content.viewManager.CreateContainerView(content.rootFolder, [vim.VirtualMachine], True)
    try:
        return list(view.view)
    finally:
        view.Destroy()

def get_all_networks(content) -> Tuple[List[vim.Network], List[vim.dvs.DistributedVirtualPortgroup]]:
    """Return (standard networks, distributed portgroups)."""
    v1 = content.viewManager.CreateContainerView(content.rootFolder, [vim.Network], True)
    v2 = content.viewManager.CreateContainerView(content.rootFolder, [vim.dvs.DistributedVirtualPortgroup], True)
    try:
        return list(v1.view), list(v2.view)
    finally:
        v1.Destroy()
        v2.Destroy()

def filter_vms(vms: List[vim.VirtualMachine],
               name_substring: Optional[str] = None,
               powered_on: Optional[bool] = None) -> List[vim.VirtualMachine]:
    """Filter VMs by name substring and/or power state."""
    out = vms
    if name_substring:
        needle = name_substring.lower()
        out = [vm for vm in out if needle in (vm.name or "").lower()]
    if powered_on is not None:
        out = [vm for vm in out if (vm.runtime.powerState == 'poweredOn') == powered_on]
    return out

def pick_primary_nic(devices) -> Optional[vim.vm.device.VirtualEthernetCard]:
    """Return the first vNIC found, else None."""
    for dev in devices:
        if isinstance(dev, vim.vm.device.VirtualEthernetCard):
            return dev
    return None

def find_network_objects_by_name(content, target_name: str):
    """
    Return a tuple (std_network, dv_portgroup) for the first exact-name match
    among standard portgroups and dvPortgroups.
    """
    std_networks, dv_portgroups = get_all_networks(content)
    std = next((n for n in std_networks if n.name == target_name), None)
    dvp = next((pg for pg in dv_portgroups if pg.name == target_name), None)
    return std, dvp


# ---------------------- Actions (6) ----------------------

def action_power_toggle(vms: List[vim.VirtualMachine], turn_on: bool) -> None:
    """Power ON or OFF each VM in the filtered list (counts as one action)."""
    label = "Power ON" if turn_on else "Power OFF"
    print(f"\n[{label}] Operating on {len(vms)} VM(s)")
    for vm in vms:
        try:
            desired = 'poweredOn' if turn_on else 'poweredOff'
            if vm.runtime.powerState == desired:
                print(f" - {vm.name}: already {desired}")
                continue
            task = vm.PowerOnVM_Task() if turn_on else vm.PowerOffVM_Task()
            ok, msg = wait_for_task(task, timeout=300)
            print(f" - {vm.name}: {msg}")
        except Exception as e:
            print(f" - {vm.name}: exception: {e}")

def action_create_snapshot(vms: List[vim.VirtualMachine], snap_prefix: str = "milestone52") -> None:
    """Create a quiesced snapshot (no memory) on each VM."""
    ts = datetime.now().strftime("%Y%m%d-%H%M%S")
    print(f"\n[Create Snapshot] Prefix={snap_prefix}, timestamp={ts}")
    for vm in vms:
        try:
            name = f"{snap_prefix}-{ts}"
            task = vm.CreateSnapshot_Task(
                name=name,
                description="Milestone 5.2 snapshot",
                memory=False,
                quiesce=True
            )
            ok, msg = wait_for_task(task, timeout=900)
            print(f" - {vm.name}: {msg}")
        except Exception as e:
            print(f" - {vm.name}: exception: {e}")

def _latest_snapshot_tree_node(vm: vim.VirtualMachine) -> Optional[vim.vm.SnapshotTree]:
    """Return the newest snapshot tree node by createTime, or None if none exist."""
    if not vm.snapshot or not vm.snapshot.rootSnapshotList:
        return None

    def walk(nodes):
        all_nodes = []
        for n in nodes:
            all_nodes.append(n)
            if n.childSnapshotList:
                all_nodes.extend(walk(n.childSnapshotList))
        return all_nodes

    nodes = walk(vm.snapshot.rootSnapshotList)
    return max(nodes, key=lambda n: n.createTime) if nodes else None

def action_revert_latest_snapshot(vms: List[vim.VirtualMachine]) -> None:
    """Revert each VM to its latest (newest by time) snapshot."""
    print("\n[Revert to Latest Snapshot]")
    for vm in vms:
        try:
            node = _latest_snapshot_tree_node(vm)
            if not node or not node.snapshot:
                print(f" - {vm.name}: no snapshots found")
                continue
            task = node.snapshot.RevertToSnapshot_Task()
            ok, msg = wait_for_task(task, timeout=900)
            print(f" - {vm.name}: {msg}")
        except Exception as e:
            print(f" - {vm.name}: exception: {e}")

def action_reconfigure_cpu_mem(vms: List[vim.VirtualMachine],
                               new_cpus: int, new_mem_mb: int,
                               allow_hotadd: bool = False) -> None:
    """
    Change vCPU and Memory (MB). If hot-add not allowed/enabled, power off before and power on after.
    """
    print(f"\n[Reconfigure CPU/MEM] -> CPUs={new_cpus}, MemMB={new_mem_mb}, HotAdd={allow_hotadd}")
    for vm in vms:
        try:
            originally_on = (vm.runtime.powerState == 'poweredOn')
            needs_power_cycle = True
            if allow_hotadd:
                try:
                    cfg = vm.config or None
                    cpu_hot = getattr(cfg, "cpuHotAddEnabled", False)
                    mem_hot = getattr(cfg, "memoryHotAddEnabled", False)
                    needs_power_cycle = not (cpu_hot and mem_hot and originally_on)
                except Exception:
                    needs_power_cycle = True

            if needs_power_cycle and originally_on:
                off_task = vm.PowerOffVM_Task()
                ok, msg = wait_for_task(off_task, timeout=300)
                print(f" - {vm.name}: power off -> {msg}")

            spec = vim.vm.ConfigSpec()
            spec.numCPUs = int(new_cpus)
            spec.memoryMB = int(new_mem_mb)
            task = vm.ReconfigVM_Task(spec)
            ok, msg = wait_for_task(task, timeout=600)
            print(f" - {vm.name}: reconfig -> {msg}")

            if needs_power_cycle and originally_on:
                on_task = vm.PowerOnVM_Task()
                ok, msg = wait_for_task(on_task, timeout=300)
                print(f" - {vm.name}: power on -> {msg}")

        except Exception as e:
            print(f" - {vm.name}: exception: {e}")

def action_change_network(content, vms: List[vim.VirtualMachine], target_network_name: str) -> None:
    """
    Change the primary vNIC backing to the specified standard portgroup or dvPortgroup.
    """
    print(f"\n[Change Network] -> {target_network_name}")
    std, dvpg = find_network_objects_by_name(content, target_network_name)
    if not std and not dvpg:
        print(f" ! No network or dvPortgroup found named '{target_network_name}'. Aborting.")
        return

    for vm in vms:
        try:
            if not vm.config or not vm.config.hardware:
                print(f" - {vm.name}: no hardware config available")
                continue

            nic = pick_primary_nic(vm.config.hardware.device)
            if not nic:
                print(f" - {vm.name}: no vNIC found")
                continue

            devspec = vim.vm.device.VirtualDeviceSpec()
            devspec.operation = vim.vm.device.VirtualDeviceSpec.Operation.edit
            devspec.device = nic

            if dvpg:
                # Distributed portgroup backing
                dvs = dvpg.config.distributedVirtualSwitch
                backing = vim.vm.device.VirtualEthernetCard.DistributedVirtualPortBackingInfo()
                backing.port = vim.dvs.PortConnection()
                backing.port.portgroupKey = dvpg.key
                backing.port.switchUuid = dvs.uuid
                devspec.device.backing = backing
            else:
                # Standard portgroup backing
                backing = vim.vm.device.VirtualEthernetCard.NetworkBackingInfo()
                backing.network = std
                backing.deviceName = std.name
                devspec.device.backing = backing

            spec = vim.vm.ConfigSpec(deviceChange=[devspec])
            task = vm.ReconfigVM_Task(spec)
            ok, msg = wait_for_task(task, timeout=600)
            print(f" - {vm.name}: {msg}")

        except Exception as e:
            print(f" - {vm.name}: exception: {e}")

def action_guest_run_command(content, vms: List[vim.VirtualMachine],
                             guest_user: str, guest_pass: str,
                             program_path: str, arguments: str = "") -> None:
    """
    Execute a program inside the guest OS via VMware Tools.

    Notes:
      - stdout/stderr isn't returned by the API directly; if you need output,
        use arguments like: program_path="/bin/sh", arguments="-lc 'id > /tmp/out'"
        and then retrieve or inspect the file by other means.
    """
    print(f"\n[Guest Command] {program_path} {arguments}")
    gom = content.guestOperationsManager
    pm = gom.processManager
    auth = vim.NamePasswordAuthentication(username=guest_user, password=guest_pass, interactiveSession=False)

    for vm in vms:
        try:
            tools_ok = (
                vm.guest
                and (
                    vm.guest.toolsRunningStatus == 'guestToolsRunning'
                    or vm.guest.toolsStatus in ('toolsOk', 'toolsOld')
                )
            )
            if not tools_ok:
                status = vm.guest.toolsStatus if vm.guest else "unknown"
                print(f" - {vm.name}: VMware Tools not running (status={status}). Skipping.")
                continue

            spec = vim.vm.guest.ProcessManager.ProgramSpec(programPath=program_path, arguments=arguments or "")
            pid = pm.StartProgramInGuest(vm, auth, spec)

            # Briefly poll for exit code (many commands finish fast)
            time.sleep(1.5)
            procs = pm.ListProcessesInGuest(vm, auth, [pid])
            pinfo = procs[0] if procs else None
            exit_code = getattr(pinfo, "exitCode", None)
            print(f" - {vm.name}: started pid={pid}, exitCode={exit_code}")

        except Exception as e:
            print(f" - {vm.name}: exception: {e}")


# ---------------------- CLI / Menu ----------------------

def prompt_credentials() -> Tuple[str, str, str]:
    """
    Get vCenter credentials from env (Option A) or interactive prompts.
    """
    host = os.getenv("VCENTER_HOST") or input("vCenter host/IP: ").strip()
    user = os.getenv("VCENTER_USER") or input("vCenter user: ").strip()
    pwd = os.getenv("VCENTER_PASS") or getpass.getpass("vCenter password: ")
    return host, user, pwd

def print_vm_table(vms: List[vim.VirtualMachine]):
    print("\nCurrent Filter Results:")
    print(f"{'Name':40} {'Power':12} {'CPU':>3} {'MemMB':>7} {'Tools':>12}")
    print("-" * 80)
    for vm in vms:
        try:
            name = vm.name or ""
            power = vm.runtime.powerState
            cpu = vm.config.hardware.numCPU if (vm.config and vm.config.hardware) else "-"
            mem = vm.config.hardware.memoryMB if (vm.config and vm.config.hardware) else "-"
            tools = vm.guest.toolsStatus if vm.guest else "unknown"
            print(f"{name:40} {power:12} {str(cpu):>3} {str(mem):>7} {str(tools):>12}")
        except Exception:
            print(f"{(vm.name or '<?>'):40} {'<err>':12} {'-':>3} {'-':>7} {'-':>12}")
    print("-" * 80)
    print(f"Total: {len(vms)} VM(s)\n")

def main():
    print("Milestone 5.2 – pyVmomi Automation\n")

    # 1) Connect (env first; fall back to prompts)
    try:
        host, user, pwd = prompt_credentials()
        si = connect_vcenter(host, user, pwd)
        print(f"Connected to {host} as {user}")
        content = si.RetrieveContent()
    except Exception as e:
        print(f"Failed to connect: {e}")
        sys.exit(1)

    # 2) Fetch inventory & prepare filters
    all_vms = get_all_vms(content)
    current = all_vms[:]

    name_filter = ""
    power_filter: Optional[bool] = None  # None any, True on, False off

    while True:
        try:
            print("\n=== Main Menu ===")
            print("1) Set filters")
            print("2) Show filtered VMs")
            print("3) Actions")
            print("4) Refresh inventory")
            print("5) Exit")
            choice = input("Select> ").strip()

            if choice == "1":
                name_filter = input("Name contains (blank = any): ").strip()
                pf = input("Power filter [on/off/any]: ").strip().lower()
                if pf in ("on", "off"):
                    power_filter = (pf == "on")
                else:
                    power_filter = None

                current = filter_vms(all_vms, name_filter or None, power_filter)
                print_vm_table(current)

            elif choice == "2":
                print_vm_table(current)

            elif choice == "3":
                if not current:
                    print("No VMs in current filter. Set filters first.")
                    continue

                print("\n--- Actions ---")
                print("1) Power ON all filtered")
                print("2) Power OFF all filtered")
                print("3) Create Snapshot on filtered")
                print("4) Revert to Latest Snapshot on filtered")
                print("5) Reconfigure CPU/MEM on filtered")
                print("6) Change Network on filtered")
                print("7) Execute Guest Command on filtered")
                sub = input("Select action> ").strip()

                if sub == "1":
                    action_power_toggle(current, True)

                elif sub == "2":
                    action_power_toggle(current, False)

                elif sub == "3":
                    pref = input("Snapshot name prefix [milestone52]: ").strip() or "milestone52"
                    action_create_snapshot(current, pref)

                elif sub == "4":
                    action_revert_latest_snapshot(current)

                elif sub == "5":
                    try:
                        cpus = int(input("New vCPU count: ").strip())
                        mem  = int(input("New memory (MB): ").strip())
                    except ValueError:
                        print("Invalid CPU or Memory value.")
                        continue
                    hot  = input("Allow hot-add if enabled? [y/N]: ").strip().lower().startswith("y")
                    action_reconfigure_cpu_mem(current, cpus, mem, allow_hotadd=hot)

                elif sub == "6":
                    netname = input("Target network/portgroup name: ").strip()
                    if not netname:
                        print("Network name required.")
                    else:
                        action_change_network(content, current, netname)

                elif sub == "7":
                    guser = input("Guest username: ").strip()
                    gpass = getpass.getpass("Guest password: ")
                    prog  = input("Program path (e.g., /usr/bin/id or C:\\Windows\\System32\\whoami.exe): ").strip()
                    args  = input("Arguments (optional): ").strip()
                    if not guser or not gpass or not prog:
                        print("Guest username, password, and program are required.")
                    else:
                        action_guest_run_command(content, current, guser, gpass, prog, args)

                else:
                    print("Invalid action selection.")

            elif choice == "4":
                all_vms = get_all_vms(content)
                current = filter_vms(all_vms, name_filter or None, power_filter)
                print("Inventory refreshed.")
                print_vm_table(current)

            elif choice == "5":
                print("Goodbye.")
                break

            else:
                print("Invalid selection.")

        except KeyboardInterrupt:
            print("\nInterrupted. Returning to main menu.")
        except Exception as e:
            print(f"Error: {e}")

    try:
        Disconnect(si)
    except Exception:
        pass


if __name__ == "__main__":
    main()

</ul>
<h3>Connection Handling</h3>
<pre><code class="language-python">si = SmartConnect(host=VCENTER_HOST, user=VCENTER_USER, pwd=VCENTER_PASS, sslContext=ctx)
content = si.RetrieveContent()
</code></pre>
<p>An SSL context disables certificate checks for lab use.<br>
If environment variables aren’t present, the script prompts interactively.</p>
<h3>Filtering Logic</h3>
<p>VMs are collected through a container view:</p>
<pre><code class="language-python">view = content.viewManager.CreateContainerView(content.rootFolder, [vim.VirtualMachine], True)
</code></pre>
<p>They are filtered by name substring and power state before actions are applied.<br>
A console table preview confirms the target set before execution.</p>
<hr>
<h2>🧩 Six Automated Actions Implemented</h2>

# | Action | Description
-- | -- | --
1 | Power On / Power Off | Toggles VM power state using vm.PowerOnVM_Task() and vm.PowerOffVM_Task(). Counts as one action.
2 | Create Snapshot | Generates timestamped, quiesced snapshots (vm.CreateSnapshot_Task) for each filtered VM.
3 | Revert Latest Snapshot | Traverses the snapshot tree to find the newest createTime and executes RevertToSnapshot_Task.
4 | Reconfigure CPU / Memory | Builds a vim.vm.ConfigSpec to change vCPU and RAM. If hot-add isn’t enabled, the script powers off the VM, applies changes, and restarts it.
5 | Change Network | Identifies the primary vNIC and swaps its backing between standard and distributed portgroups.
6 | Execute Guest Command | Uses guestOperationsManager.processManager.StartProgramInGuest() to run commands inside the guest OS (via VMware Tools).


<hr>
<h2>✅ Conclusion</h2>
<p>Milestone 5.2 demonstrated how pyVmomi can transition from read-only queries to full administrative automation.<br>
Through this project I successfully implemented six functional actions and resolved real-world infrastructure issues in my nested environment.<br>
The exercise reinforced vSphere’s object-oriented API structure and the importance of task monitoring and error analysis for reliable automation.</p>
<hr>
<p><em>(End of Tech Journal Entry)</em></p></body></html><!--EndFragment-->
</body>
</html>