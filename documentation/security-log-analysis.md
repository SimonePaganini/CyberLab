# Security Log Analysis

[Return to project overview](../README.md)

## Evidence collection (Ubuntu)

```bash
sudo journalctl -u ssh -n 30 --no-pager
sudo journalctl -k -g 'UFW BLOCK' -n 15 --no-pager
sudo tail -n 15 /var/log/apache2/access.log
```

## SSH service logs

The journal recorded successful password authentication during initial key installation, successful public-key authentication for the lab account from 192.168.56.10, service restart events, and a connection closed during preauthentication after hardening. The latter is consistent with the rejected password-only client test; it is not evidence that an incorrect password was submitted or that a brute-force attack took place.

## Firewall logs

`[UFW BLOCK]` kernel records included source 192.168.56.10, destination 192.168.56.20, TCP SYN flags and multiple destination ports. These records are consistent with blocked probes from the controlled Nmap scan. The source, destination, protocol and destination port provide useful context for investigating traffic. Low-level logging may be rate-limited; log counts should not be equated to all blocked packets.

## Apache access logs

The access log recorded requests from Kali, including `HEAD /` and `GET /` with HTTP 200, `GET /nonexistent` with HTTP 404, and service-detection requests associated with Nmap. HTTP status codes distinguish successful requests from missing resources; a 404 alone does not establish malicious intent.

## Lessons and limitations

Correlating network observations with host-side records helps explain why a scan reports filtered ports and whether expected services remain usable. This was manual, retrospective log review, not centralized monitoring, alerting or incident response. Timestamps may use different local time zones between the guests; normalize them before detailed event correlation.
