
Network Traffic Analysis
Project Overview
A hands-on network traffic analysis project using Wireshark to capture and investigate DNS traffic in a Kali Linux environment.
Objectives
	•	Understand DNS query and response processes.
	•	Identify source and destination IP addresses.
	•	Analyze DNS response codes.
	•	Interpret network traffic using Wireshark.
Tools & Environment
	•	Kali Linux
	•	Wireshark 4.6.10
	•	VirtualBox
	•	Git & GitHub
Practical Analysis
A DNS lookup was performed for example.com.
The captured traffic was analyzed to identify:
	•	DNS query type: A
	•	Source IP: 10.0.2.15
	•	DNS server: 192.168.1.1
	•	Returned IP: 104.20.23.154
	•	Response code: NOERROR
Key Findings
The DNS server successfully resolved the requested domain and returned an IPv4 address.
A successful DNS response does not necessarily indicate that a domain is safe.
Repository Structure
Network-Traffic-Analysis/
├── capture/
│   └── network-analysis.pcapng
├── reports/
│   └── DNS-Analysis.md
├── .gitignore
└── README.md
Skills Demonstrated
	•	Network traffic analysis
	•	DNS protocol analysis
	•	Wireshark packet inspection
	•	Basic network troubleshooting
	•	Technical documentation
Author
Samar Alharbi