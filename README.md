# Project 3: Dual-ISP SD-WAN with Health Check and Failover

A FortiGate with two ISP uplinks in one SD-WAN zone. A ping health check probes both links against 8.8.8.8 and 1.1.1.1, ISP1 is preferred, and traffic moves to ISP2 when ISP1 fails its SLA, then moves back when it recovers. Built and verified in GNS3. The failure is injected **behind** ISP1, so the FortiGate's own link to ISP1 stays up and only the health check can detect it.

## Design decisions

**A simulated Internet router instead of the GNS3 NAT cloud.** A third IOSv router (`INTERNET`) sits behind both ISPs and owns two loopbacks, 8.8.8.8 and 1.1.1.1, which the health check probes. A NAT cloud gives one real path out, so a fault on a single ISP path cannot be created. With `INTERNET`, I can break one path and leave the other intact.

**Failure injected behind the ISP, not on the FortiGate link.** I shut `ISP1 Gi0/1` (the link to `INTERNET`). The FortiGate's port1 stays up, so link state alone would never trigger a failover. This is the case SD-WAN health checks exist for.

**Active/Backup using SD-WAN rule mode `sla`.** `priority-members 1 2` prefers ISP1 and uses ISP2 only when ISP1 fails the SLA. Load balancing is not configured in this build.

**One SD-WAN zone and one default route.** port1 and port2 are members of zone `WAN`. A single static default route points at the zone, and the firewall policy uses the zone as destination.

**Least privilege kept from Project 1.** One allow policy (HTTP, HTTPS, DNS, PING from LAN) and an explicit `Deny-All` with `logtraffic all`.

## Lab environment

| Component | Image / version | Note |
| --- | --- | --- |
| GNS3 | 2.2.61 | |
| FortiGate | FortiGate-VM64-KVM v7.0.13, build 0566 | VM, 3 interfaces used |
| ISP1, ISP2, INTERNET | Cisco IOSv 15.6 | Routers |
| Client | VPCS | PC1 192.168.10.100 (static) |

## Topology

![Topology](screenshots/topology.png)

```
PC1 -- FGT --+-- ISP1 --+-- INTERNET
             +-- ISP2 --+
```

## IP addressing

| Link | Network | Addresses |
| --- | --- | --- |
| LAN | 192.168.10.0/24 | FGT port3 .1, PC1 .100 |
| FGT - ISP1 | 10.1.1.0/30 | FGT port1 .2, ISP1 Gi0/0 .1 |
| FGT - ISP2 | 10.2.2.0/30 | FGT port2 .2, ISP2 Gi0/0 .1 |
| ISP1 - INTERNET | 10.11.0.0/30 | ISP1 Gi0/1 .1, INTERNET Gi0/0 .2 |
| ISP2 - INTERNET | 10.12.0.0/30 | ISP2 Gi0/1 .1, INTERNET Gi0/1 .2 |
| INTERNET loopbacks | 8.8.8.8/32, 1.1.1.1/32 | Health check targets |

## SD-WAN settings

| Item | Value |
| --- | --- |
| Zone / members | `WAN`: port1 (ISP1, member 1), port2 (ISP2, member 2) |
| Health check `Internet_HC` | ping to 8.8.8.8 and 1.1.1.1, interval 1000 ms, failtime 3, recoverytime 5 |
| SLA | latency < 200 ms, jitter < 50 ms, packet loss < 5% |
| Rule `LAN_Internet` | mode `sla`, source LAN-subnet, `priority-members 1 2` |

## Firewall policies

| # | Name | From | To | Services | NAT |
| --- | --- | --- | --- | --- | --- |
| 1 | LAN-to-Internet | port3 | WAN (zone) | HTTP, HTTPS, DNS, PING | Yes |
| 2 | Deny-All | any | any | ALL | No |

## Verification

**1. Baseline** (`1-baseline-health.png`, `1-baseline-session.png`)
- `diagnose sys sdwan health-check`: both members `alive`, 0% loss, about 3 ms latency.
- `diagnose sys session list`: PC1 sessions use policy 1, `sdwan_mbr_seq=1`, source-NAT to 10.1.1.2 via gateway 10.1.1.1 (ISP1).
- The FortiGate also holds local probe sessions to 8.8.8.8 from both 10.1.1.2 and 10.2.2.2, so both links are monitored all the time.

**2. Failure** (`2-failover-pc1.png`, `2-failover-health.png`, `2-failover-session.png`)
- Continuous `ping 8.8.8.8 -t` from PC1, then `shutdown` on `ISP1 Gi0/1`.
- Measured outage on PC1: 3 failed pings (`icmp_seq` 28 to 30), about 3 seconds at VPCS's roughly 1 s ping interval. ISP1 answered those three with ICMP host unreachable, because it lost its default route when `Gi0/1` went down. Replies resumed at `icmp_seq` 31 through ISP2 with no change on PC1.
- After the failure, `diagnose sys sdwan health-check` shows port1 as `state(dead)` with `packet-loss(100.000%)` and `sla_map=0x0`, while port2 stays `alive` with 0% loss and `sla_map=0x1`.
- New PC1 sessions use `dev=5->4`, gateway 10.2.2.1, source-NAT to 10.2.2.2, `sdwan_mbr_seq=2`, and receive replies.

**3. Recovery** (`3-recovery-health-early.png`, `3-recovery-health.png`, `3-recovery-session.png`)
- `no shutdown` on `ISP1 Gi0/1`.
- Shortly after, port1 is `alive` again but still shows `packet-loss(74.000%)` and `sla_map=0x0`. The SLA measurement still contains the outage, so port1 does not meet the SLA yet.
- Once the loss cleared, both members show `packet-loss(0.000%)` and `sla_map=0x1` again.
- New PC1 sessions are back on port1: `dev=5->3`, gateway 10.1.1.1, source-NAT to 10.1.1.2, `sdwan_mbr_seq=1`, with replies.

## Troubleshooting notes

**`edit "Internet-HC"` failed with `char(-) is reserved`.** This FortiOS build rejects a hyphen in the health-check name. Because the `edit` failed, every following line of the pasted block ran in the wrong context and returned `Unknown action 0`. Renamed to `Internet_HC`.

**Commands returned `Unknown action 0` and the prompt showed `FGT (2) #`.** A large pasted block had stopped halfway and left the CLI inside `edit 2`. `diagnose` commands do not run in that context. Fixed with `next` and `end`, then pasted in smaller blocks.

**Factory-default health checks removed.** The FortiGate ships with checks such as `Default_Gmail` and `Default_AWS` that probe public hostnames. This lab has no DNS, so I deleted them and kept one check against the two loopbacks.

## Limitations and what I would do differently

- The health check is ping only. A production build would add an HTTP probe and tune thresholds per application.
- Active/Backup only. No load balancing, and no per-application steering.
- The INTERNET router is simulated, so the latency numbers (about 3 ms) are not realistic. This lab proves the failover logic, not real-world link quality.
- Failover time is measured with VPCS pings at about 1 s granularity, so it is accurate to roughly one second.
- Shutting `ISP1 Gi0/1` removes ISP1's default route, so ISP1 answers with ICMP host unreachable instead of silently dropping traffic. A silent black hole (for example an ACL dropping ICMP toward INTERNET) would be a harder test of the health check and might take longer to detect.
- One FortiGate, one switchless LAN, no HA. FortiOS 7.0 is past end of support (see the note in Project 1), a lab constraint and not a recommendation.
- The policy matches services, not applications or users. No security profiles are applied.

## Repository layout

```
FW-config.conf               FortiGate configuration, sanitized
ISP1-config.txt              ISP1 router
ISP2-config.txt              ISP2 router
INTERNET-config.txt          Simulated Internet router
topology.png                 Topology diagram
1-baseline-*.png             Baseline health check and session
2-failover-*.png             Failover evidence
3-recovery-*.png             Recovery evidence
README.md                    This document
.gitignore                   GNS3 runtime and editor artefacts
```
