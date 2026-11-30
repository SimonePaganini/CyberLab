# Final Security Verification

[Return to project overview](../README.md)

## Test results

| Test | Baseline | Final observation |
| --- | --- | --- |
| Full TCP SYN scan from Kali | 2 open; 65,533 closed | 2 open; 65,533 filtered |
| Service detection | SSH and Apache reachable | SSH and Apache reachable; Apache version not reported |
| UFW | Inactive | Active, default deny inbound, scoped exceptions |
| SSH public-key login | Supported | Successful after hardening |
| SSH password-only login | Enabled | Rejected: `Permission denied (publickey)` |
| SSH root login policy | prohibit-password | no (effective configuration) |
| SSH MaxAuthTries | 6 | 3 |
| HTTP header | Apache/2.4.66 (Ubuntu) | Apache; HTTP 200 |
| Apache signature | On | Off; tested 404 body omitted signature |
| External IPv4 connectivity | Isolated lab | Both guests returned `Network is unreachable` for 8.8.8.8 |

## Representative validation commands

From Kali:

```bash
sudo nmap -sS -n -p- 192.168.56.20
sudo nmap -sV -n -p 22,80 192.168.56.20
ssh -o PreferredAuthentications=publickey labadmin@192.168.56.20
ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no labadmin@192.168.56.20
curl -I http://192.168.56.20
curl http://192.168.56.20/nonexistent
```

On each guest, `ip route` and `ping -c 4 8.8.8.8` were used to check IPv4 isolation. The final full scan took 106.14 seconds; the final service scan took 6.61 seconds. The longer full scan is consistent with filtering and timeouts, not a security performance benchmark.

## Recovery snapshots

| Guest | Baseline | Final |
| --- | --- | --- |
| Ubuntu | 01-Ubuntu-Server-Baseline | 02-Ubuntu-Server-Hardened |
| Kali | 01-Kali-Linux-Baseline | 02-Kali-Linux-CyberLab-Completed |

Both final snapshots were created on November 30, 2026. They preserve recovery points but are not independent backups.

## Conclusion and limitations

The intended controls were configured and the required services remained accessible from Kali. Results apply to the observed IPv4 path and tested client. Restrictions from other source addresses, UDP exposure, IPv6 isolation, TLS, comprehensive vulnerability assessment and production readiness were not independently validated. See the [security assessment](security-assessment.md) for residual risks.
