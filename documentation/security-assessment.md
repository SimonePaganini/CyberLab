# Baseline Security Assessment

[Return to project overview](../README.md)

## Findings and remediation priorities

The assessment focused on observable configuration exposures, not confirmed CVEs. Priorities below are qualitative judgments for this lab, not CVSS scores.

| Finding | Evidence | Risk rationale | Priority |
| --- | --- | --- | --- |
| Inactive host firewall | `sudo ufw status verbose` returned inactive | No UFW inbound policy was being enforced | High |
| SSH password authentication enabled | `sshd -T` | Allows password-based remote authentication attempts | High |
| Root SSH login not fully disabled | `permitrootlogin prohibit-password` | Root key-based login could be permitted if otherwise authorized | Medium |
| Six authentication attempts | `maxauthtries 6` | More attempts permitted per connection | Medium |
| Apache version and OS exposed | `curl -I` returned `Apache/2.4.66 (Ubuntu)` | Facilitates casual service fingerprinting | Low |
| Apache page signature enabled | `ServerSignature On` | May expose server information in generated pages | Low |

## Treatment decisions

Retain SSH and HTTP because both are required for the lab. Restrict SSH to the Kali source address, allow HTTP within the lab subnet, and deny other unsolicited inbound traffic by default. Require public-key SSH authentication, disable direct root access, and reduce authentication attempts. Reduce Apache banner disclosure while preserving HTTP service.

TRACE was already disabled and empty SSH passwords were already prohibited; these controls were retained rather than presented as new fixes.

## Residual risk

HTTP remains unencrypted. Software versions may still be inferred by other methods. Patch status, UDP services, and exploitability were not comprehensively assessed. The isolated topology reduces exposure but does not make the server inherently secure. See [system hardening](system-hardening.md).
