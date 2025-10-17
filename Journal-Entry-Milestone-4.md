<html>
<body>
<!--StartFragment--><html><head></head><body><p>A>
<hr>
<h1>🧩 <strong>Deliverable 5 – Technical Summary and Reflection</strong></h1>
<h3>Milestone 4 – Nested Virtualization &amp; Templates</h3>
<p><strong>Course:</strong> SYS-350 Virtualization<br>
<strong>Student:</strong> Morgan Rees<br>
<strong>Date:</strong> October 2025</p>
<hr>
<h2>⚙️ Part 1 – Nested Virtualization</h2>
<h3><strong>Objective</strong></h3>
<p>Create three nested ESXi 8 hosts inside the primary physical hypervisor (<strong>superX</strong>) and integrate them into the <strong>SYS350 Datacenter</strong> to simulate multi-hypervisor management through vCenter.</p>
<hr>
<h3><strong>Key Technical Steps</strong></h3>
<ol>
<li>
<p><strong>DNS Configuration on AD-DS</strong></p>
<ul>
<li>
<p>Added <strong>A + PTR records</strong> in <code inline="">shire.local</code> for:</p>
<pre><code>nested1  → 10.0.17.20  
nested2  → 10.0.17.30  
nested3  → 10.0.17.40
</code></pre>
</li>
<li>
<p>Verified name resolution with <code inline="">nslookup nested1.shire.local</code> inside MGMT-01.</p>
</li>
<li>
<p>✅ Screenshot Deliverable 1 – Forward Lookup Zone showing nested1-3.</p>
</li>
</ul>
</li>
<li>
<p><strong>ESXi Autostart Configuration</strong></p>
<ul>
<li>
<p>On <strong>superX</strong>: Host → Manage → System → Autostart.</p>
</li>
<li>
<p>Enabled autostart and set boot order:</p>
<ol>
<li>
<p>pfSense</p>
</li>
<li>
<p>MGMT-01</p>
</li>
<li>
<p>AD</p>
</li>
<li>
<p>vCenter</p>
</li>
</ol>
</li>
<li>
<p>This ensures routing, DNS, and authentication are online before vCenter boots.</p>
</li>
</ul>
</li>
<li>
<p><strong>Nested ESXi Deployment</strong></p>
<ul>
<li>
<p>Imported <code inline="">Nested_ESXi8.0_IA_Appliance_Template_v2.ova</code> from superX datastore using the “silly workaround”:</p>
<ol>
<li>
<p>Uploaded OVA to superX via browser.</p>
</li>
<li>
<p>Downloaded to MGMT-01 from vCenter Datastore Browser (after allowing pop-ups).</p>
</li>
<li>
<p>Deployed OVF template locally from MGMT-01.</p>
</li>
</ol>
</li>
<li>
<p>Named and provisioned VMs: <code inline="">nested1</code>, <code inline="">nested2</code>, <code inline="">nested3</code>.</p>
</li>
<li>
<p>Set each to <strong>Thin Provisioned</strong>, network = <code inline="">350-Internal</code>.</p>
</li>
</ul>
</li>
<li>
<p><strong>vSwitch Security Adjustments</strong></p>
<ul>
<li>
<p>Enabled the following on vSwitch <code inline="">350-Internal</code>:</p>
<ul>
<li>
<p>Promiscuous Mode → Accept</p>
</li>
<li>
<p>MAC Address Changes → Accept</p>
</li>
<li>
<p>Forged Transmits → Accept</p>
</li>
</ul>
</li>
<li>
<p>Required for nested ESXi hosts to bridge virtual NICs internally.</p>
</li>
</ul>
</li>
<li>
<p><strong>Adding Nested Hosts to vCenter</strong></p>
<ul>
<li>
<p>Used <code inline="">Add Host</code> wizard → added <code inline="">nested1-3</code> by IP and root credentials.</p>
</li>
<li>
<p>✅ Deliverable 2 – Screenshot showing four hypervisors (superX + nested1-3) in SYS350 Datacenter.</p>
</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>Challenges &amp; Troubleshooting</strong></h3>
<ul>
<li>
<p><strong>OVA download blocked:</strong> Firefox blocked vCenter pop-ups → fixed by allowing <code inline="">https://vcenter.morgan.local</code> in Preferences.</p>
</li>
<li>
<p><strong>Initial deployment failed:</strong> Resolved by bypassing SSL certificate warning on superX.</p>
</li>
<li>
<p><strong>vSwitch network loop:</strong> learned Promiscuous Mode is mandatory for nested traffic.</p>
</li>
</ul>
<hr>
<h2>🧰 Part 2 – Templates and Clones</h2>
<h3><strong>Objective</strong></h3>
<p>Build reusable VM templates for <strong>Ubuntu 22.04</strong> and <strong>Rocky Linux 8</strong>, including <strong>customization specifications</strong> for automated cloning and IP configuration.</p>
<hr>
<h3><strong>Key Technical Steps</strong></h3>
<ol>
<li>
<p><strong>DHCP Configuration (pfSense)</strong></p>
<ul>
<li>
<p>Enabled DHCP on interface <code inline="">350-Internal</code>.</p>
</li>
<li>
<p>Range: <code inline="">10.0.17.100–10.0.17.200</code>.</p>
</li>
<li>
<p>Verified on MGMT-01:</p>
<pre><code class="language-bash">ip a → ens35 received 10.0.17.100 (dhcp)
</code></pre>
</li>
<li>
<p>✅ DHCP working before template deployment.</p>
</li>
</ul>
</li>
<li>
<p><strong>Ubuntu Template Creation</strong></p>
<ul>
<li>
<p>Deployed Ubuntu 22.04 VM → Network = 350-Internal (DHCP).</p>
</li>
<li>
<p>Installed updates &amp; tools:</p>
<pre><code class="language-bash">sudo apt update &amp;&amp; sudo apt upgrade -y  
sudo apt install open-vm-tools open-vm-tools-desktop perl -y
</code></pre>
</li>
<li>
<p>Rebooted → verified <code inline="">vmtoolsd active</code>.</p>
</li>
<li>
<p>Disconnected ISO and took snapshot <strong>Base</strong>.</p>
</li>
<li>
<p>Converted to Template → ✅ Ubuntu Template.</p>
</li>
</ul>
</li>
<li>
<p><strong>Ubuntu Customization Specification</strong></p>
<ul>
<li>
<p>Created <strong>Ubuntu Specification</strong> (vCenter → Policies and Profiles).</p>
</li>
<li>
<p>Settings:</p>
<ul>
<li>
<p>Guest OS = Linux</p>
</li>
<li>
<p>Time Zone = Eastern US</p>
</li>
<li>
<p>Network = DHCP</p>
</li>
<li>
<p>DNS = 10.0.17.4</p>
</li>
<li>
<p>Domain = shire.local</p>
</li>
</ul>
</li>
<li>
<p>✅ Deliverable 3 – Screenshot of successful Ubuntu clone task.</p>
</li>
</ul>
</li>
<li>
<p><strong>Rocky 8 Template Creation</strong></p>
<ul>
<li>
<p>Installed Rocky 8 ISO → user <code inline="">deployer</code>.</p>
</li>
<li>
<p>Installed VMware Tools:</p>
<pre><code class="language-bash">sudo dnf install open-vm-tools perl -y  
sudo systemctl enable --now vmtoolsd
</code></pre>
</li>
<li>
<p>Powered off → Converted to Template.</p>
</li>
</ul>
</li>
<li>
<p><strong>Rocky8 Customization Specification</strong></p>
<ul>
<li>
<p>Created <strong>Rocky8-Specification</strong> with:</p>
<ul>
<li>
<p>Prompt for hostname and IP during clone.</p>
</li>
<li>
<p>DNS = 10.0.17.4.</p>
</li>
</ul>
</li>
<li>
<p>During deployment, entered static IP <code inline="">10.0.17.110</code>.</p>
</li>
<li>
<p>Verified inside VM:</p>
<pre><code class="language-bash">ip a → ens33 shows inet 10.0.17.110/24
</code></pre>
</li>
<li>
<p>✅ Deliverable 4 – Screenshots of cloning task + verified IP.</p>
</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>Challenges &amp; Troubleshooting</strong></h3>

Issue | Cause | Resolution
-- | -- | --
Missing network customization screen | vCenter did not prompt for IP | Edited Rocky8-Specification → enabled “Prompt for IP address when deploying.”
Download errors (OVA) | Firefox pop-up blocker | Allowed pop-ups for vCenter site.
vmtoolsd inactive | Package not installed by default on Rocky | Installed open-vm-tools perl manually and enabled service.


<hr>
<p><strong>/strong></p></body></html><!--EndFragment-->
</body>
</html>