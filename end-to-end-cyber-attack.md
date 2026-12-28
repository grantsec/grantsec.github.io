---
title: Conducting an End-to-End Cyber Attack
---

This is the attack I ran against the lab in [Setup Security Environment](setup-security-environment.html). The network picture is the [topology](topology.html).

I played the attacker as someone after money. The goal was to take something sensitive from the lab and leave a way back in.

## Reconnaissance

I treated the corporate server as a machine I could reach. I wanted the host, the service that looked useful, and a reason to try that service first.

What I actually found: the corporate server was up, and one service on it was the obvious place to start.

## Initial access

The foothold was on `project-x-corp-svr`. Once I was on that server, a second look turned up a path over to the Linux workstation.

I landed in a normal user account. The password was weak.

## Lateral movement and privilege escalation

From the Linux workstation I got to the Windows workstation, then the domain controller. Each hop used a credential or a trust that was already sitting in the lab.

The order was Linux workstation, Windows workstation, domain controller. The weak spot at each hop was a reused password or a local admin right.

## Data Exfiltration

On the domain controller I found a sensitive file and copied it off the box. That was the simulated goal from the start of the post.

It was a document on the domain controller.

## Persistence

After the file was taken, I left a way back in that did not depend on the first foothold. In my lab that was a new domain account and a scheduled task.

The new account could log in later, and the scheduled task brought a session back without using the original foothold.

## What should have stopped this

This lines up with the [setup post](setup-security-environment.html).

- The Wazuh alert on the workstation, or the Security Onion alert for that address, would have fired when the foothold turned into movement.
- Unique passwords, or a smaller admin group, would have broken the chain at the first hop.
