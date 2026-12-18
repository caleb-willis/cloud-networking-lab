# L5 (part 1) · Why every message needs both a MAC and an IP

**Date:** Fri Dec 18, 2026
**Book:** CompTIA Network+ All-in-One (N10-009), pp. 52–56 ("Why Both a MAC Address and an IP Address Are Needed")

## The idea in one line
- **MAC** = who I hand it to *right now* (the TO line on the frame)
- **IP** = where it *finally* ends up (inside the frame)

## Why it takes both
```
Envelope (frame) leaving my VM for Google
├── TO line (MAC):  3e:06:30:74:c9:64   ← my gateway (who I hand it to right now)
└── Inside (IP):    8.8.8.8             ← Google (where it finally ends up)
```
- The **switch** only reads MACs. Its "seating chart" lists MAC → port, so the TO line must be a MAC.
- My VM can't learn a far-away MAC. The ARP shout ("Who has 192.168.252.1?") only reaches my own local network.
- So: MAC for the next hand, IP for the final destination.

## Reading my own output (label first, then the value after it)
```
ip route:  default via 192.168.252.1 dev eth0 ... src 192.168.252.2
                       └ gateway ──┘                  └ me ───────┘
ip neigh:  192.168.252.1 dev eth0 lladdr 3e:06:30:74:c9:64 REACHABLE
                                         └ gateway's MAC ─┘
```
| Label | Means |
|---|---|
| `src` | me (my IP) |
| `default via` | my gateway |
| `lladdr` | that device's MAC |

- `ip neigh` shows the **ARP table**: the saved IP → MAC pairs from ARP replies (like phone contacts).
- `ping` only tests whether replies come back.

## Preview (comes back in L6)
- The book's "street address" = the network part, like an area code (`192.168.252`). The "host ID" = the last number (`.2` me, `.1` gateway).
- Subnet mask = the rule for which part is the area code. `/24` = `255.255.255.0` = the first 3 numbers.

## Write down
- MAC = who I hand it to right now (TO line; the switch only reads MACs)
- IP = where it finally ends up (inside)
- Need both: I can't learn a far-away MAC, and the switch can't read IPs
- `ip neigh` = ARP table · `ping` = test only
