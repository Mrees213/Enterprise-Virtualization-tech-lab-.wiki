<html>
<body>
<!--StartFragment--><html><head></head><body><p>Perfect — here’s a <strong>ready-to-submit Tech Journal write-up</strong> for your Champlain College <strong>SYS-350 Milestone 5.2 – More Automation with pyVmomi</strong> assignment.<br>
It follows your program’s standard deliverable format: overview → code summary → demo results → reflection.<br>
You can copy this directly into your GitHub Wiki, PDF, or Markdown submission folder (<code inline="">tech_journal/milestone5_2.md</code>).</p>
<hr>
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
</li>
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