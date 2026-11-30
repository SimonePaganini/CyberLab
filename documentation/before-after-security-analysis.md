# Before & After Security Analysis

[Return to project overview](../README.md) | [Final verification](final-verification.md)

## Scope and method

CyberLab compares the Ubuntu target (192.168.56.20) before and after defensive configuration changes, using the Kali assessment workstation (192.168.56.10) on an isolated VirtualBox internal network. The comparison combines full TCP SYN scans, effective configuration checks, functional tests and server-side logs.

## Comparative findings

| Control | Baseline | Hardened state | Security benefit |
| --- | --- | --- | --- |
| UFW | Inactive | Active; default deny inbound, allow outbound | Restricts unsolicited incoming connections |
| TCP scan from Kali | 2 open, 65,533 closed | 2 open, 65,533 filtered | Non-authorized ports no longer respond to the tested probes |
| SSH (22/TCP) | Reachable from Kali | Allowed from 192.168.56.10 | Source-based access restriction configured |
| HTTP (80/TCP) | Reachable from Kali | Allowed from 192.168.56.0/24 | Access scoped to lab subnet |
| SSH password authentication | Enabled | Disabled; password-only login rejected | Reduces exposure to password-based remote authentication attacks |
| SSH public-key authentication | Enabled | Successful ED25519 key login verified | Preserves authorized administrative access |
| Direct SSH root login | prohibit-password | no | Prevents direct root SSH login |
| SSH MaxAuthTries | 6 | 3 | Limits authentication attempts per connection |
| Apache Server header | Apache/2.4.66 (Ubuntu) | Apache | Reduces explicit version and OS disclosure |
| Apache server signature | On | Off; tested 404 body omitted signature | Reduces server details in generated error pages |

## Evidence and interpretation

The baseline full TCP scan completed in 41.29 seconds; the final scan completed in 106.14 seconds. Both reported only ports 22 and 80 open. The change from closed to filtered is consistent with the configured firewall dropping probes and the observed UFW BLOCK logs. It does not demonstrate that the underlying ports changed their listening state. Scan duration is not a security performance metric.

SSH remained usable with an authorized key after the service restart. A password-only connection returned `Permission denied (publickey)`. The effective SSH configuration also confirmed disabled root login, disabled keyboard-interactive authentication and three maximum authentication attempts. The key passphrase is distinct from the server account password.

Apache continued returning HTTP 200 after reloading its configuration. The tested Server header no longer contained the version or OS. Nmap still identified Apache but did not report its version in the final service scan. This reduces casual information disclosure; it does not prevent all fingerprinting or remediate software vulnerabilities.

SSH, firewall and Apache logs provided corroborating evidence of authentication, blocked probes and web requests. Both guests reported `Network is unreachable` when testing 8.8.8.8. This confirms the tested IPv4 destination was unreachable, not exhaustive network isolation.

## Residual risk and limitations

- Source restrictions were configured but not independently tested from a third host.
- HTTP remains unencrypted; TLS was outside scope.
- UDP exposure, IPv6 isolation, patch compliance and comprehensive vulnerability testing were not assessed by the final TCP scan.
- Reduced SSH authentication attempts do not constitute rate limiting across multiple connections.
- Snapshots preserve recovery points but are not independent backups.

## Conclusion

The implemented controls achieved the intended lab objectives: required services remained reachable from the authorized assessment workstation, password-only SSH access was rejected, other scanned TCP ports were filtered, and explicit Apache version disclosure was reduced. The findings demonstrate targeted defensive hardening and validation, not a guarantee of production security.

Related documentation: [reconnaissance](network-reconnaissance.md), [hardening](system-hardening.md), [log analysis](security-log-analysis.md), and [final verification](final-verification.md).
