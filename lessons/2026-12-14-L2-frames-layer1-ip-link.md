# L2 (part 2): Frames, Layer 1, troubleshooting, `ip link` vs `ip addr`

**Date:** 2026-12-14
**Reading:** CompTIA Network+ All-in-One Exam Guide, 9th ed. (N10-009), pp. 14–26 (continued)

---

## Packet vs frame

```
packet = data   + IP address    (Layer 3, the mailing address)
frame  = packet + MAC address   (Layer 2, the name tag on the outer envelope)
```

The packet is the letter with the mailing address. Layer 2 puts it in an **outer envelope** with a name tag (the MAC), so the switch knows which desk gets it.

---

## Layer 1: Physical

The **road** the data travels on. It moves raw bits and doesn't read any addresses.

```
Layer 1 · Physical
├── Ethernet cable → pulses of electricity
├── Fiber cable    → flashes of light
└── Wi-Fi          → radio waves through the air
```

### Full OSI stack

```
7 Application  ← web request
6 Presentation ← translator
5 Session      ← switchboard
4 Transport    ← numbered pieces (the truck)
3 Network      ← IP address  → packet
2 Data Link    ← MAC address → frame, switch
1 Physical     ← cable, fiber, Wi-Fi (the road)
```

### Ethernet vs Wi-Fi

| | Ethernet | Wi-Fi |
|---|---|---|
| How bits travel | electricity through copper cable | radio waves through the air |
| Plugs into | a port on a switch/router | nothing (over the air to the router) |
| Speed / stability | faster, steadier | can slow down or drop (walls, distance, other people) |
| Move around? | no | yes |
| Layer 1 check | cable plugged in at both ends? | Wi-Fi on and connected? good signal? |

Both are Layer 1, and each one has its own NIC and MAC.

---

## Using OSI to troubleshoot: bottom-up

Every layer depends on the one below it. If the road is gone, nothing above it gets through.

```
Troubleshooting ladder: start at the bottom, climb up
3 Network    → Right IP address?
2 Data Link  → Does the NIC show up, with a MAC?
1 Physical   → Cable plugged in / Wi-Fi connected?   ← START HERE
```

At each rung: **is this layer OK?** If no, fix it there. If yes, climb one rung.

**Example ticket:** "My computer can't get to *any* website."
- Start at **Layer 1**: check that the Ethernet cable is plugged in, or that Wi-Fi is on and connected.
- Why: when *every* site fails, the problem is the computer's own connection (the road), not one website. The computer can still *create* the web request (Layer 7), but it has no way to *send* it.

---

## Lab: `ip link` vs `ip addr` (Ubuntu VM)

```
ip  ← Linux's network tool
├── ip link  → each NIC + its MAC address        (Layer 2)
└── ip addr  → each NIC + its MAC + IP address   (Layer 3)
```

### `ip link`, annotated

```
1: lo: <LOOPBACK,UP,LOWER_UP> ...
    link/loopback 00:00:00:00:00:00        ← loopback: the computer talking to itself (fake MAC)

2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> ... state UP
    link/ether 52:54:00:9e:0b:ec brd ff:ff:ff:ff:ff:ff
               │                     │
               │                     └── broadcast = "everyone on the local network"
               └── MY MAC (Layer 2)
```

- `LOWER_UP` / `state UP` = **Layer 1 is OK**, the road is connected. (Unplugged would show `DOWN`.)
- `lo` = loopback, a built-in fake NIC used to talk to itself.

### `ip addr`, side by side

```
ip link                               ip addr
2: eth0: ... state UP                 2: eth0: ... state UP
   link/ether 52:54:00:9e:0b:ec          link/ether 52:54:00:9e:0b:ec   ← same MAC (Layer 2)
                                         inet 192.168.252.2/24          ← IP (Layer 3)
```

- `inet 127.0.0.1` on `lo` = loopback IP, which every computer has.
- **One NIC carries both addresses**, because a frame needs the IP (packet) and the MAC.

### Finding the addresses: "find the label"

1. Inside the `eth0:` block, the value after **`link/ether`** is the **MAC**.
2. The value after **`inet`** (not `inet6`), dropping the `/24`, is the **IP**.

```
MAC = 52:54:00:9e:0b:ec   → Layer 2, Data Link
IP  = 192.168.252.2       → Layer 3, Network
```

### Move to a new network

```
link/ether 52:54:00:9e:0b:ec  → STAYS    (burned into the NIC)
inet 192.168.252.2            → CHANGES  (given by whatever network you join; "dynamic" = DHCP, L19)
```

---

## AWS link

An EC2 instance gets an **ENI (Elastic Network Interface)**, a **virtual NIC** with its own **MAC** and **private IP**, just like `eth0`. There are no cables in the cloud for you to manage, because **Layer 1 is AWS's job**.

```
My VM                      AWS EC2 instance
└── eth0 (NIC)             └── ENI (virtual NIC)
    ├── MAC                    ├── MAC
    └── IP                     └── private IP
```

---

## Key lines

- packet = data + IP (Layer 3). frame = packet + MAC (Layer 2).
- Layer 1 Physical = the road: cable (electricity), fiber (light), Wi-Fi (radio).
- Troubleshoot bottom-up: Layer 1 → 2 → 3. Fix the first layer that fails.
- MAC = name tag fixed to the NIC, only used locally. IP = mailing address, can change.
- `ip link` → MAC (`link/ether`). `ip addr` → MAC + IP (`inet`).
- `brd ff:ff:ff:ff:ff:ff` = broadcast. `LOWER_UP` = Layer 1 connected. `lo` = loopback.
- AWS: ENI = virtual NIC with its own MAC + private IP. Layer 1 is AWS's job.
