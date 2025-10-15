<html>
<body>
<hr>
<h1>🧠 <strong>SYS-350 – Lab: Configuring pfSense, DMZ, and Web Server (web01-morgan)</strong></h1>
<h3><strong>Student:</strong> Morgan Rees</h3>
<h3><strong>Date:</strong> October 14, 2025</h3>
<h3><strong>Course:</strong> SYS-350 – Virtualization &amp; Systems Integration</h3>
<h3><strong>Instructor:</strong> <em>(Your instructor’s name)</em></h3>
<hr>
<h2>⚙️ <strong>Lab Objective</strong></h2>
<p>The goal of this lab was to:</p>
<ul>
<li>
<p>Configure a pfSense firewall with multiple network zones (WAN, LAN, DMZ, MGMT).</p>
</li>
<li>
<p>Assign proper IP addresses to each interface using Netplan on Ubuntu servers.</p>
</li>
<li>
<p>Verify routing and firewall connectivity between networks.</p>
</li>
<li>
<p>Install and test Apache2 web service on <code inline="">web01-morgan</code> hosted in the DMZ.</p>
</li>
<li>
<p>Validate secure and functional access from the MGMT network to the DMZ web server.</p>
</li>
</ul>
<hr>
<h2>🧩 <strong>Network Overview</strong></h2>

Zone | Network | Gateway | Example Host | Purpose
-- | -- | -- | -- | --
WAN | 192.168.3.0/24 | 192.168.3.31 | Internet uplink | External access
LAN | 10.0.17.0/24 | 10.0.17.2 | Internal clients | Internal management
DMZ (OPT1) | 10.0.16.0/24 | 10.0.16.1 | web01-morgan (10.0.16.10) | Public web zone
MGMT (OPT2) | 10.0.18.0/24 | 10.0.18.1 | mgmt-01 (10.0.18.10) | Admin network


<hr>
<h2>🧭 <strong>Troubleshooting Notes</strong></h2>
<ul>
<li>
<p>Fixed <code inline="">missing /prefixlength</code> Netplan error by adding <code inline="">/24</code> to static IP.</p>
</li>
<li>
<p>Corrected gateway syntax to modern <code inline="">routes:</code> format.</p>
</li>
<li>
<p>Verified pfSense rules on DMZ/MGMT to ensure traffic flow.</p>
</li>
<li>
<p>Ensured Apache bound to all interfaces (not just localhost).</p>
</li>
<li>
<p>Confirmed pfSense firewall status <strong>enabled</strong> and proper NAT configured.</p>
</li>
</ul>
<hr>
<h2>🧾 <strong>Deliverables</strong></h2>
<p
<hr>
<h2>🏁 <strong>Conclusion</strong></h2>
<p>This lab successfully established a multi-network environment using pfSense as a central routing and security device.<br>
<code inline="">web01-morgan</code> was configured in the DMZ with a static IP and reachable web service.<br>
<code inline="">mgmt-01</code> in the management network was able to access the web server through pfSense routing, confirming proper segmentation and controlled inter-zone connectivity.</p>
<p><strong>All objectives met — system functional and verified.</strong></p>
<hr>
<p>