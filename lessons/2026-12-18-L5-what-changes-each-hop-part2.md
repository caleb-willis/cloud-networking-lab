# L5 (part 2) · What changes at each hop

**Date:** Fri Dec 18, 2026

## New word
- **Hop** = one hand-off. Every time the message passes from one device to the next, that's one hop.

## The rule
At every hop the gateway/router opens the envelope, reads the IP inside, throws the old envelope away, and puts the letter in a **new envelope** addressed to the next device.

```
Envelope (any hop)
├── OUTSIDE (TO line) → always a MAC → changes every hop (who I hand it to right now)
└── INSIDE            → always an IP → never changes (the final destination)
```

## My path, with real values
```
 MY VM                       MY GATEWAY (my Mac)          THE INTERNET          GOOGLE
 IP  192.168.252.2     ───▶  IP  192.168.252.1     ───▶   next router   ─ ─ ▶   8.8.8.8
 MAC 52:54:00:9e:0b:ec       MAC 3e:06:30:74:c9:64
        ──── Hop 1 ────▶              ──── Hop 2 ────▶
```

| Hop | TO line (MAC) | Inside (IP) |
|---|---|---|
| 1 (VM → gateway) | `3e:06:30:74:c9:64` | `8.8.8.8` |
| 2 (gateway → next router) | next router's MAC | `8.8.8.8` |

Down the columns: the **MAC changes**, the **IP stays**.

## Don't mix these up: two different kinds of "changes"
| | IP | MAC |
|---|---|---|
| Moving a **device** to a new network (home → Starbucks) | changes (new network, new address) | stays (the card's serial number) |
| One **message** traveling to Google | stays (final destination) | changes every hop (new hand-off) |

## Where to find each value on my VM
| I want... | Command | Label |
|---|---|---|
| My IP | `ip addr` | `inet` |
| My MAC | `ip addr` | `link/ether` |
| My gateway | `ip route` | `default via` |
| Gateway's MAC | `ip neigh` | `lladdr` |

(`brd 192.168.252.255` in `ip addr` is NOT the gateway. It's the send-to-everyone address, covered in L6.)

## Write down
- Hop = one hand-off
- Outside (TO line) = MAC → changes at every hop
- Inside = IP → never changes (the final destination)
- Moving a DEVICE: IP changes, MAC stays · One MESSAGE traveling: IP stays, MAC changes
