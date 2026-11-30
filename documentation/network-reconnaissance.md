# Network Reconnaissance

[Return to project overview](../README.md)

## Method

All commands were executed against the isolated, personally controlled lab. Host discovery established which systems were reachable; TCP SYN scans then characterized exposure, and service detection examined the two open ports.

| Command from Kali | Purpose |
| --- | --- |
| `sudo nmap -sn -n 192.168.56.0/24` | Discover hosts without DNS resolution |
| `sudo nmap -sS -n 192.168.56.20` | Scan the default TCP port selection |
| `sudo nmap -sS -n -p- 192.168.56.20` | Scan all 65,535 TCP ports |
| `sudo nmap -sV -n -p 22,80 192.168.56.20` | Identify exposed services |
| `sudo nmap -O -n 192.168.56.20` | Attempt OS fingerprinting |

## Observations

Host discovery identified two hosts: Kali (.10) and Ubuntu (.20). An initial scan without `-n` aborted with a DNS resolver assertion; disabling name resolution allowed discovery to complete. The baseline full TCP scan completed in 41.29 seconds: 22/tcp and 80/tcp were open and 65,533 ports were closed (reset).

Service detection identified OpenSSH and Apache HTTP Server. Apache reported version 2.4.66 and Ubuntu in its baseline HTTP header. OS fingerprinting returned no exact match, while service detection indicated Linux. An exact OS version must not be inferred from that fingerprint.

## Interpretation

An open port indicates a reachable listening service; a closed port responds but has no reachable listener; a filtered port cannot be classified as open or closed by the probe because a network control may prevent a response. These observations establish a baseline, not evidence of exploitation or a complete vulnerability inventory.

See [final verification](final-verification.md) for the repeated scan results.
