# Lab Setup and Network Architecture

[Return to project overview](../README.md)

## Purpose and scope

CyberLab was built in November 2026 to practice security assessment and defensive configuration on two personally controlled virtual machines. The final environment uses Oracle VirtualBox on Windows, with an internal network named `CyberLab` rather than a bridged or NAT connection.

![Logical topology](../diagrams/network-architecture.png)

| Guest | Interface | Static IPv4 | Role |
| --- | --- | --- | --- |
| Kali Linux | eth0 | 192.168.56.10/24 | Assessment workstation |
| Ubuntu Server | enp0s3 | 192.168.56.20/24 | SSH and HTTP target |

## Configuration and checks

The final network has no configured default IPv4 gateway. The initial Ubuntu listening-port inventory was recorded using `sudo ss -tulnp`. The internal network configuration was subsequently checked using `ip a` and `ip route`.

From Kali, `ping -c 4 192.168.56.20` returned four replies with zero packet loss after a restart. Both guests reported `Network is unreachable` when tested against `8.8.8.8`. This supports the intended IPv4 isolation but is not exhaustive egress testing.

## Recovery points

Baseline snapshots were retained for both guests. Final snapshots were created after orderly shutdowns. See [final verification](final-verification.md) for snapshot names.

## Troubleshooting

Kali experienced repeated freezes. Kernel logs included vmwgfx warnings about the virtual graphics environment. The graphics controller was changed from VMSVGA to VBoxSVGA with 3D acceleration disabled, 128 MB video memory, 3072 MB guest RAM and two virtual CPUs. Subsequent final scans completed successfully. This was a diagnostic workaround; a definitive root cause and long-term stability were not established.
