# CyberLab — Network Security & Linux System Hardening

An independent, hands-on cybersecurity home lab documenting network reconnaissance, baseline security assessment, Linux server hardening, and post-hardening validation in an isolated virtual environment.

**Project period:** November 2026  
**Scope:** Two personally controlled virtual machines on a private internal network.

## Technical Documentation

- [Lab Setup](documentation/lab-setup.md) — Virtual environment and network configuration.
- [Network Reconnaissance](documentation/network-reconnaissance.md) — Network discovery and service enumeration.
- [Security Assessment](documentation/security-assessment.md) — Baseline security findings and risk analysis.
- [System Hardening](documentation/system-hardening.md) — UFW, SSH and Apache security configuration.
- [Security Log Analysis](documentation/security-log-analysis.md) — Security event analysis and interpretation.
- [Final Verification](documentation/final-verification.md) — Post-hardening security validation.
- [Before & After Security Analysis](documentation/before-after-security-analysis.md) — Comparative security findings and mitigation effectiveness.

## Objectives

- Build an isolated virtual laboratory with static IPv4 addressing.
- Identify reachable hosts, exposed TCP ports, and network services.
- Assess baseline firewall, SSH, and Apache configurations.
- Apply targeted security controls and validate their effectiveness.
- Examine security logs and preserve baseline and final snapshots.

## Lab Environment

| Component | Role | Address |
| --- | --- | --- |
| Windows / Oracle VirtualBox | Virtualization host | Outside the internal lab subnet |
| Kali Linux | Assessment workstation | `192.168.56.10/24` |
| Ubuntu Server | Target server | `192.168.56.20/24` |
| CyberLab | VirtualBox internal network | `192.168.56.0/24` |

Tools: Nmap, curl, OpenSSH, UFW, Apache HTTP Server, systemctl, journalctl, and standard Linux networking utilities.

## Network Architecture

![CyberLab network architecture](diagrams/network-architecture.png)

The final lab uses a VirtualBox internal network and static IPv4 addresses without a configured default gateway. Both guests returned `Network is unreachable` when tested against `8.8.8.8`.

## Methodology

1. Configure the virtual machines and verify local connectivity.
2. Record the baseline configuration and preserve initial snapshots.
3. Perform host discovery, TCP port scanning, service enumeration, and OS detection.
4. Review firewall, SSH, and HTTP server settings.
5. Implement targeted hardening controls.
6. Repeat network and authentication tests and inspect security logs.
7. Preserve the final configurations with VirtualBox snapshots.

## Baseline Security Assessment

The full TCP SYN scan identified two open ports on Ubuntu: SSH (22/TCP) and HTTP (80/TCP). The remaining 65,533 TCP ports were reported closed. UFW was inactive, SSH password authentication was enabled, and Apache disclosed its version and operating system in its HTTP response header. Nmap OS fingerprinting did not produce an exact match; service detection indicated Linux.

These observations describe configuration exposures, not confirmed exploitable vulnerabilities.

## Security Hardening

### Firewall — UFW

- Default incoming policy: deny.
- Default outgoing policy: allow.
- SSH allowed from `192.168.56.10` only.
- HTTP allowed from `192.168.56.0/24`.
- Firewall logging enabled at low level.

### SSH — OpenSSH

Generated a passphrase-protected ED25519 client key, verified the server host-key fingerprint, and installed the public key on Ubuntu. Tested key-based login before disabling password-based access.

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
KbdInteractiveAuthentication no
MaxAuthTries 3
PermitEmptyPasswords no
```

Validated the configuration with `sshd -t`, inspected effective settings with `sshd -T`, restarted SSH, and tested both permitted key-based login and rejected password-only login.

### Web Server — Apache

```apache
ServerTokens Prod
ServerSignature Off
TraceEnable Off
```

The first two directives were changed to reduce information disclosure; TRACE was already disabled. Apache configuration syntax was validated and the service reloaded. Subsequent HTTP requests confirmed that the server remained reachable and that its version and OS were no longer disclosed in the tested Server header.

## Before & After Results

| Control / observation | Baseline | After hardening |
| --- | --- | --- |
| UFW | Inactive | Active |
| Full TCP scan from Kali | 2 open, 65,533 closed | 2 open, 65,533 filtered |
| SSH (22/TCP) | Open | Open from Kali |
| HTTP (80/TCP) | Open | Open from Kali |
| SSH password authentication | Enabled | Disabled; password-only test rejected |
| SSH public-key authentication | Enabled | Key-based login verified |
| Direct SSH root login | `prohibit-password` | `no` |
| SSH maximum authentication attempts | 6 | 3 |
| HTTP Server header | Apache/2.4.66 (Ubuntu) | Apache |
| Apache server-generated page signature | On | Off; tested 404 body omitted signature |

The final full TCP scan completed in 106.14 seconds. Filtering changed the observable response of non-authorized ports without disabling the two required services. This does not imply that filtering alone eliminates vulnerabilities.

## Security Log Analysis

Reviewed SSH service logs, UFW kernel logs, and Apache access logs. Observed successful public-key authentication, connection termination during a rejected authentication test, blocked TCP probes from the Kali address, and HTTP requests returning successful and not-found responses.

Representative commands:

```bash
sudo journalctl -u ssh -n 30 --no-pager
sudo journalctl -k -g 'UFW BLOCK' -n 15 --no-pager
sudo tail -n 15 /var/log/apache2/access.log
```

## Final Verification

- Full TCP SYN scan: `sudo nmap -sS -n -p- 192.168.56.20`
- Service detection: `sudo nmap -sV -n -p 22,80 192.168.56.20`
- HTTP header verification: `curl -I http://192.168.56.20`
- Successful public-key SSH login and rejected password-only login.
- Routing and external connectivity checks on both guests.
- Final snapshots: `02-Ubuntu-Server-Hardened` and `02-Kali-Linux-CyberLab-Completed`.

## Limitations

This laboratory is a controlled learning environment, not a production security audit. TCP scan results reflect the Kali source address; access restrictions from other hosts were not independently tested. UDP coverage, exploitation, comprehensive vulnerability assessment, IPv6 isolation testing, TLS deployment, and production monitoring are outside the demonstrated scope. Apache banner reduction limits casual information disclosure but does not replace patching. The connectivity tests confirm the tested IPv4 destination was unreachable, not every possible egress path. VirtualBox snapshots are recovery points, not independent backups.

## Skills Demonstrated

Network configuration and segmentation, TCP/IP fundamentals, Linux administration, Nmap-based reconnaissance, firewall policy, SSH key management, HTTP server configuration, security log interpretation, validation of security controls, virtualization, troubleshooting, and technical documentation.

## Repository Structure

```text
CyberLab/
├── README.md
├── diagrams/
│   └── network-architecture.png
├── documentation/
└── screenshots/
```

## Ethical Scope

All assessment activities were performed against personally controlled systems within the isolated CyberLab environment for educational purposes.
