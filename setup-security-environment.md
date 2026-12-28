---
title: Setup Security Environment Homelab
---

I wanted a small network at home that I could break and fix without asking anyone. Everything sits on one NAT network, `project-x-nat`, at `10.0.0.0/24`.

The picture is the [network topology](topology.html). The host list is the [networking listing](network.html).

## What I built

`project-x-dc` is the domain controller. I put DNS, DHCP, and Active Directory on it for `corp.project-x-dc.com`. When a machine on this network needs a name or a login, it asks this box.

`project-x-corp-svr` is the corporate server. I kept it off the desktops on purpose. In a small office the file server is not someone's everyday PC, so I did the same thing here.

Two workstations join the domain. `project-x-win-client` is the Windows desktop I use when I want to click around like a normal employee. `project-x-linux-client` is the Ubuntu desktop.

![Ubuntu installer](ubuntu-install.png)

## Why I set it up this way

The domain controller handles logins. Day-to-day work happens on the workstations. Splitting those jobs made the lab easier to talk about later, because I could point at a machine and say what it was for.

## Security server

`project-x-sec-box` is its own Ubuntu machine at `10.0.0.10`. I did not want the monitoring tools living on the corporate server they are supposed to watch, so they got their own dedicated server.

## What's Running In The Lab

Wazuh is the SIEM and the log store. I put an agent on the simulated workstation machines listed in networking table, and the dashboard is where I go when I want to see what they reported.

Security Onion watches traffic on the lab network. Wazuh tells me what happened on a machine. Security Onion provides more context into network packets that traverse across the internet.

MailHog runs on the corporate server and catches mail the lab sends. It is a local inbox I can open in a browser. I would not put it on the internet.
