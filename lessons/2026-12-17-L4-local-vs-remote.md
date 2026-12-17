# L4 · Local vs remote: how computers find each other

**Date:** 2026-12-17
**Book:** CompTIA Network+ All-in-One (N10-009), pp. 41–52

## Local vs remote

An IP address has two parts, like a phone number:

```
192.168.252 . 2
└────┬────┘   └┬┘
 area code   the device
(the network) (which one on it)
```

With /24, the area code is the first 3 numbers.

- **Same area code = local.** Deliver it directly.
- **Different area code = remote.** Hand it to the default gateway.
- The area code has to match **exactly**. 192.168.25 and 192.168.252 are different networks.

## Default gateway

- The gateway is the door out of my network, like the phone company for a long-distance call.
- "Default" means it's used automatically for any remote address.
- The gateway is always local (same area code), because a computer can only hand things directly to devices on its own network.

## Frames: who gets it next vs. where it's going

```
FRAME (envelope)
├── TO line (MAC) = who I hand it to RIGHT NOW → must be on the switch's seating chart
└── Inside (IP)   = final destination
```

Sending to Google (remote): TO = the **router's** MAC. Google's IP rides inside.

## ARP

ARP finds a MAC when you only know the IP (name → face).

1. **Ask everyone:** "Who has 192.168.252.1?" (TO = ff:ff:ff:ff:ff:ff, the broadcast address)
2. **Only the owner answers** with its MAC.
3. **Save it** in the ARP table so there's no need to ask again.

## Lab (Ubuntu VM via Multipass)

### `ip route`: where is my door?

```
default via 192.168.252.1 dev eth0 proto dhcp src 192.168.252.2 metric 100
192.168.252.0/24 dev eth0 proto kernel scope link src 192.168.252.2 metric 100
192.168.252.1 dev eth0 proto dhcp scope link src 192.168.252.2 metric 100
```

- `default via 192.168.252.1` = my default gateway (my Mac)
- `192.168.252.0/24 ... scope link` = my own network, delivered directly

### `ping -c 3 192.168.252.1`: is the door answering?

```
3 packets transmitted, 3 received, 0% packet loss
```

`-c 3` sends 3 pings and stops. `0% packet loss` means the gateway answered.

### `ip neigh`: what's the door's MAC? (the ARP table)

```
192.168.252.1 dev eth0 lladdr 3e:06:30:74:c9:64 DELAY
```

`lladdr` = link-layer (Layer 2) address = MAC.

| Device | IP | MAC |
|---|---|---|
| My VM | 192.168.252.2 | 52:54:00:9e:0b:ec |
| Gateway (my Mac) | 192.168.252.1 | 3e:06:30:74:c9:64 |

## Door check

```
"Can I get out of my network?"
├── 1. ip route   → where is my door?      (default via)
├── 2. ping       → is the door answering? (0% packet loss)
└── 3. ip neigh   → what's the door's MAC? (lladdr)
```

## AWS link

Every subnet in an AWS VPC has a router at its **.1** address. On an EC2 instance, `ip route` shows `default via <subnet>.1`.
