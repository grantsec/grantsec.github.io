---
title: Networking Listing
---

ProjectX lab hosts on `project-x-nat` (`10.0.0.0/24`).

| Hostname | IP Address | Function |
| --- | --- | --- |
| `project-x-dc` | `10.0.0.5` | Domain Controller. DNS, DHCP, and identity. |
| `project-x-corp-svr` | `10.0.0.8` | Corporate server. |
| `project-x-sec-box` | `10.0.0.10` | Security server. |
| `project-x-win-client` | `10.0.0.100` or DHCP | Windows workstation. |
| `project-x-linux-client` | `10.0.0.101` or DHCP | Linux workstation. |
| `project-x-sec-work` | `10.0.0.103` or DHCP | Security playground. |
| `project-x-attacker` | DHCP | Attacker. |

The static boxes keep the same addresses every boot. The workstations and the attacker can take a DHCP lease from the domain controller, so I wrote both the planned address and DHCP where that applies.

| Hostname | Operating system | Role in the lab |
| --- | --- | --- |
| `project-x-dc` | Windows Server 2025 | Active Directory, DNS, and DHCP |
| `project-x-corp-svr` | Ubuntu Server 22.04 | Corporate server and MailHog |
| `project-x-sec-box` | Ubuntu Desktop 22.04 | Wazuh manager and dashboard |
| `project-x-win-client` | Windows 11 Enterprise | Employee workstation |
| `project-x-linux-client` | Ubuntu Desktop 22.04 | Developer workstation |
| `project-x-sec-work` | Security Onion | Network sensor |
| `project-x-attacker` | Kali Linux | Attack box |

Usable addresses run from `10.0.0.1` to `10.0.0.254`. The DHCP pool is `10.0.0.100` through `10.0.0.200`.

![ProjectX network topology](network-topology.png)

The picture of these hosts is the [network topology](topology.html). The build notes are in [Setup Security Environment](setup-security-environment.html).
