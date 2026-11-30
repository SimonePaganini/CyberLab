# System Hardening

[Return to project overview](../README.md)

## UFW firewall (Ubuntu console)

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.56.10 to any port 22 proto tcp
sudo ufw allow from 192.168.56.0/24 to any port 80 proto tcp
sudo ufw enable
sudo ufw status verbose
```

The observed final status was active, with low-level logging and the two source-scoped allow rules. The policy limits exposure while keeping required services reachable. Source IP restrictions are not a substitute for authentication.

## OpenSSH

On Kali, a passphrase-protected ED25519 client key was generated using `ssh-keygen -t ed25519`. The Ubuntu host fingerprint was checked at its local console using `sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`, then compared with the fingerprint presented by the SSH client. The client public key was installed using `ssh-copy-id labadmin@192.168.56.20`. Public-key login was tested before password authentication was disabled.

The Ubuntu drop-in `/etc/ssh/sshd_config.d/00-hardening.conf` contained:

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
KbdInteractiveAuthentication no
MaxAuthTries 3
PermitEmptyPasswords no
```

The configuration was checked using `sudo sshd -t` and `sudo sshd -T`, then applied with `sudo systemctl restart ssh`. Service status confirmed it was running. A new key-based login succeeded and a password-only login was rejected.

## Apache HTTP Server

The enabled security configuration at `/etc/apache2/conf-enabled/security.conf` was inspected and the active directives were set to:

```apache
ServerTokens Prod
ServerSignature Off
TraceEnable Off
```

TRACE was already off. `sudo apache2ctl configtest` returned `Syntax OK` with a nonfatal ServerName warning. Apache was reloaded and its active status verified. From Kali, `curl -I http://192.168.56.20` returned HTTP 200 and `Server: Apache`. A request to `/nonexistent` returned a not-found page without the server signature.

Banner reduction is a defense-in-depth measure, not a vulnerability fix or replacement for security updates.
