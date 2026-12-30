DNS Traffic Analysis Report
Project Overview
This project analyzes DNS traffic using Wireshark to understand DNS queries and responses.
Environment
	•	Operating System: Kali Linux
	•	Tool: Wireshark 4.6.10
	•	Virtualization: VirtualBox
DNS Query Analysis
Field	Value
Domain	example.com
Query Type	A
Source IP	10.0.2.15
DNS Server	192.168.1.1
DNS Response Analysis
Field	Value
Answer IP	104.20.23.154
Reply Code	NOERROR (0)
Transaction ID	0x389d
Findings
	1.	The Kali Linux machine generated a DNS A record query.
	2.	The query was sent to the configured DNS server.
	3.	The DNS response returned an IPv4 address.
	4.	The response code was NOERROR, indicating successful DNS resolution.
Security Notes
A successful DNS response does not guarantee that a domain is safe.
Further investigation is required to determine whether a domain or its resolved IP address is associated with malicious activity.
Conclusion
This exercise demonstrated how to capture and analyze DNS queries and responses using Wireshark.
