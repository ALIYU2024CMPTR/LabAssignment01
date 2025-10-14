# Lab Assignment: scanme.nmap.org

## Objective
Conduct reconnaissance on `scanme.nmap.org` using Nmap to identify active hosts, open ports, running services, and operating system details.

## Host Discovery
The target responded to a ping scan (`-sn`), confirming it is online and reachable.
The host discovery scan confirmed that scanme.nmap.org is online and responsive. Nmap's ping sweep successfully received replies, indicating that the target is reachable and ready for further scanning.
## Port Scan
A full TCP port scan (`-p-`) revealed the following:
nmap -p- scanme.nmap.org -oN ~/LabAssignment/evidence/full_port_service_scan.nmap

Starting Nmap 7.95 ( https://nmap.org ) at 2025-10-14 03:48 EDT
Warning: 45.33.32.156 giving up on port because retransmission cap hit (10).
These ports indicate active services running on the host.

## Service Detection
Using `-sV`, Nmap identified:
nmap -sV scanme.nmap.org -oN ~/LabAssignment/evidence/service_scan.txt

Starting Nmap 7.95 ( https://nmap.org ) at 2025-10-14 03:43 EDT
Warning: 45.33.32.156 giving up on port because retransmission cap hit (10).

These results help determine the software stack and potential vulnerabilities.

## OS Fingerprinting
Nmap’s OS detection (`-O`) suggests:
nmap -O scanme.nmap.org -oN ~/LabAssignment/evidence/os_fingerprint.txt

Starting Nmap 7.95 ( https://nmap.org ) at 2025-10-14 03:46 EDT
Warning: 45.33.32.156 giving up on port because retransmission cap hit (10).
## Tools Used
- Nmap 7.95
- CherryTree for documentation

## Notes
All scan outputs were saved in `~/LabAssignment/evidence/`. CherryTree notes include command history, summaries, and screenshots.


