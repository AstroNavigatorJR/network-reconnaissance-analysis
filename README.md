Network Reconnaissance Analysis

Overview:
This is a packet-level investigation of controlled Nmap network reconnaissance using Wireshark and TShark.
This project analyzes archived network captures demonstrating TCP ACK scanning, TCP SYN port scanning, and operating-system fingerprinting.

Objectives:
	-Identify scanning hosts, target systems, ports, and protocols.
	-Distinguish between TCP, ACK, and SYN scanning techniques.
	-Correlate network probes with target responses.
	-Investigate TCP/IP characteristics used in operating-system fingerprinting.
	-Validate packet distributions using TShark and command-line analysis.
	-Document verifiable findings, clearly state uncertainties and evidence limitations.

Tools:
	-Wireshark 5.0.0
	-TShark
	-Bash and Unix command-line utilities
	-Python (planned analysis extension)

Dataset:
Source: Wireshark Sample Captures, NMap-Captures.zip.
Original capture files and their README were created by the dataset contributor, not by the author of this analysis.
The investigation examines three captures: nmap_ACK_scan_on_port_80, nmap_standard_scan, and nmap_OS_scan_successful. More captures are available in the zip file that were not examined here. 

Key Findings:
The ACK scan examined possible traffic filtering. The standard Nmap scan contained 2,000 TCP SYN probes directed at 1,000 unique destination ports, with exactly two probes per port. This distribution was independently validated using TShark and command-line tools. The successful OS scan produced responses allowing the identification of open and closed TCP ports and the characterization of several TCP/IP stack behaviors.

Scope:
This project examines a controlled reconnaissance dataset demonstrating different techniques with related, yet distinct objectives. It does not represent a confirmed malicious intrusion, penetration test performed by the analyst, or production security investigation. 

Reproducing the Analysis:
See wireshark-filters.md for the packet filters and command-line analysis steps.

Documentation:
The full technical findings are recorded in investigation-report.md.

