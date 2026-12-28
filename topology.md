---
title: Network Topology
---

Feel free to name your homelab whatever. We will use ProjectX since that is what we used throughout the duration of this core section. ProjectX runs on one NAT network, `project-x-nat`, at `10.0.0.0/24`.

![ProjectX network topology](network-topology.png)

This is the lab as I built it. I used VirtualBox as a type 2 hypervisor to simulate various different VMs.

The course layout is the same idea, drawn as roles instead of hostnames. Directory services sit at the top. The corporate server and the security server sit on either side of the hypervisor. The three workstations sit at the bottom.

![ProjectX lab layout](images/lab-layout.png)

The attacker sits outside that layout. From the Kali box, the first hop is the corporate server.

![Attacker sitting outside the ProjectX lab](images/attacker-lab.png)

The dashed line on my diagram is the attack path. It starts at `project-x-attacker`, hits `project-x-corp-svr`, then moves through the workstations to `project-x-dc`. The hostnames and addresses match the [networking listing](network.html).

![Attack path through the lab](images/attack-path.png)

Usable addresses on this network run from `10.0.0.1` to `10.0.0.254`. DHCP hands out `10.0.0.100` through `10.0.0.200`, which is why a few workstations show as DHCP on the diagram.
