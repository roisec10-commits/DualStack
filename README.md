# DualStack — Challenge Summary

| Field      | Details                                      |
|------------|----------------------------------------------|
| Difficulty | Hard                                         |
| OS         | Linux                                        |
| Category   | Networking                                   |
| Tags       | IPv6, IpTables, SOCKS5, BGP, ICMP, Networking |

---

## Overview

DualStack is a Hard Linux machine that focuses entirely on networking concepts. Each stage requires the player to understand and abuse a different networking protocol or misconfiguration, from dual-stack enumeration all the way to covert data exfiltration over ICMP.

---

## Stage 1 — Initial Access

Standard `nmap` scan reveals only port `80` open. Visiting the webpage and inspecting the source reveals two hidden comments pointing to `/backup.tar.gz` and `/network_status.txt`.

The backup archive contains a `server.conf` file that casually contains SSH credentials. The `network_status.txt` file reveals the machine's IPv6 address. Armed with both, the player scans over IPv6 using `nmap -6` and connects via SSH.

---

## Stage 2 — Internal Web + SOCKS5

After landing as `netadmin` user, basic enumeration reveals a `network.cfg` file in the home directory hinting at a SOCKS5 proxy on port `1080`. Running `ss -tlnp` confirms port `8080` and `1080` are listening locally.

Direct access to port `8080` is blocked by an `iptables` rule targeting the user's UID. Routing traffic through the SOCKS5 proxy bypasses this restriction. The internal web server's `/robots.txt` reveals an `/exec` endpoint that accepts POST requests with a JSON body and executes system commands as `www-data`.

---

## Stage 3 — Privilege Escalation

Running `sudo -l` as `www-data` reveals that `tcpdump` can be executed as root with a wildcard, but only capturing traffic on port `179` — the BGP protocol port.

The player abuses `tcpdump`'s `-z` flag, which executes a script on every file rotation, combined with `-G 1` to trigger rotation after 1 second and `-W 1` to limit file count. A malicious script placed in `/tmp` gets executed as root.

---

## Stage 4 — Final Flag

Reading `root.txt` reveals a message:
> *"its not that easy, you need to \*sniff\* some more..."*

A root-owned service reads the real flag into memory, deletes it from disk, XOR-encrypts it, and sends it repeatedly inside ICMP packets to the loopback interface using `nping`. The player captures the traffic with `tcpdump`, extracts the hex payload, and XOR-decodes it to recover the flag.