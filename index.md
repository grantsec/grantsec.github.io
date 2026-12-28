---
title: My Cybersecurity Homelab
---

Write-ups from my cybersecurity homelab, a fully functional corporate and production based network.

Below are a few of the write-ups from this build out.

- [Network topology](topology.html)
- [Networking listing](network.html)
- [Setup Security Environment](setup-security-environment.html)
- [End-to-End Cyber Attack](end-to-end-cyber-attack.html)

## The lab

I built ProjectX so I could stand up a small company network at home, watch it, and then attack it. Everything sits on one NAT network, `project-x-nat`, at `10.0.0.0/24`. I used VirtualBox as the hypervisor.

The business side is a domain controller, a corporate server, and two workstations. The security side is a dedicated security server, a Security Onion sensor, and MailHog so lab mail never leaves the box.

![ProjectX lab layout](images/lab-layout.png)

`project-x-dc` at `10.0.0.5` runs DNS, DHCP, and Active Directory for `corp.project-x-dc.com`. `project-x-corp-svr` at `10.0.0.8` is the corporate server. `project-x-win-client` and `project-x-linux-client` are the employee desktops. `project-x-sec-box` at `10.0.0.10` holds Wazuh. `project-x-sec-work` is the Security Onion sensor. `project-x-attacker` is the Kali box I used for the attack write-up.

Usable addresses on this network run from `10.0.0.1` to `10.0.0.254`. DHCP hands out `10.0.0.100` through `10.0.0.200`, which is why a few workstations can show as DHCP.

![ProjectX network topology](network-topology.png)

The host list is on the [networking listing](network.html). The build notes are in [Setup Security Environment](setup-security-environment.html). After the lab was up, I ran the attack in [End-to-End Cyber Attack](end-to-end-cyber-attack.html).

![Attacker sitting outside the ProjectX lab](images/attacker-lab.png)

The dashed path on the topology is the attack. It starts at `project-x-attacker`, hits `project-x-corp-svr`, then moves through the workstations to `project-x-dc`.

![Attack path through the lab](images/attack-path.png)

## What the write-ups cover

The [topology](topology.html) is the picture of the lab. The [networking listing](network.html) is the same hosts as a table, with the operating system on each one.

[Setup Security Environment](setup-security-environment.html) is the build log: Active Directory, the workstations, Wazuh, Security Onion, and MailHog.

[End-to-End Cyber Attack](end-to-end-cyber-attack.html) walks that same lab from reconnaissance through persistence, then names what should have stopped it.
