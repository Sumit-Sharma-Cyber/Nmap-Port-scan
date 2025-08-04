🛡 Task 1: Scan Your Local Network for Open Ports

🔍 Objective  
The goal of this task was to scan my local network using Nmap and identify any open ports. This helps understand which services are exposed and may pose potential security risks.

🛠 Tools Used  
- Nmap (Network Mapper): Used for performing a TCP SYN scan.  
- (Optional) Wireshark (not used in this task).

📡 Steps Followed  
1. Installed Nmap on my Windows machine from https://nmap.org  
2. Identified local IP range using ipconfig → range: 10.57.249.0/24  
3. Ran: `nmap -sS 10.57.249.0/24` in Command Prompt  
4. Nmap scanned the range and reported active devices with open ports  
5. Saved the output in `nmap_scan_results.txt`

🧾 Output Summary  
Host found: 10.57.249.105  
Open ports:

Port | Protocol | Service  
-----|----------|--------  
21   | TCP      | FTP  
80   | TCP      | HTTP  
135  | TCP      | Microsoft RPC  
445  | TCP      | Microsoft-DS  
903  | TCP      | ISS Console Mgr  
3306 | TCP      | MySQL  
6646 | TCP      | Unknown  

🔐 Security Analysis  
- FTP and HTTP are unencrypted → should be disabled or replaced  
- MySQL should not be exposed publicly  
- SMB (445) commonly targeted → secure with firewall  
- Unknown port (6646) → investigate  

📘 Key Learnings  
- Used Nmap to scan subnet  
- Interpreted open ports and services  
- Understood basic risks from exposed services  

🗂 Files Included  
- `nmap_scan_results.txt` (scan output)  
- `README.txt` (this file)

👨‍💻 Developer  
Sumit Sharma  
Cybersecurity Intern  
GitHub: https://github.com/Sumit-Sharma-Cyber

📚 Interview Prep

1. What is an open port?  
→ A port on a host that's accepting incoming connections.

2. How does Nmap perform a TCP SYN scan?  
→ Sends SYN packets and analyzes responses.

3. What risks are associated with open ports?  
→ They expose services that may be vulnerable.

4. Difference between TCP and UDP scanning?  
→ TCP is connection-based; UDP is connectionless.

5. How to secure open ports?  
→ Close unused ports, use firewalls, IDS/IPS.

6. What is a firewall's role regarding ports?  
→ A firewall monitors and controls network traffic; it can block or allow ports to protect systems from unauthorized access.

7. What is a port scan and why do attackers perform it?  
→ A port scan probes a system for open ports to identify running services. Attackers use it to find vulnerable points of entry.

8. How does Wireshark complement port scanning?  
→ Wireshark captures and analyzes packets, helping to understand what data is being sent to/from open ports during a scan.

✅ Task Completed.
