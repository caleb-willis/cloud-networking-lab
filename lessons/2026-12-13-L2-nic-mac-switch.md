# L2 (part 1): NIC, MAC address, switch

**Date:** 2026-12-13
**Reading:** CompTIA Network+ All-in-One Exam Guide, 9th ed. (N10-009), pp. 14–26

---

## Quick OSI recap (from L1)

```
7 Application   ← web page request
6 Presentation  ← the translator
5 Session       ← the switchboard
4 Transport     ← splits data into numbered pieces (the truck)
3 Network       ← IP address
```

---

## NIC (Network Interface Card)

- The **hardware that connects a device to a network**.
- A laptop with **Wi-Fi + Ethernet** has **2 NICs**, so it has **2 MAC addresses**.

## MAC address

- Burned into the NIC at the factory, **like a serial number**.
- It belongs to the **NIC**, not to the whole device.
- **Layer 2 = Data Link**.

Same laptop, two places:

```
Laptop at home      → IP: one address   MAC: aa:bb:cc:...
Laptop at Starbucks → IP: NEW address   MAC: aa:bb:cc:...  (same)
```

**The IP changes with the network you join. The MAC stays with the NIC.**

---

## Switch

- A box with **ports**. Devices plug into the ports.
- It keeps a **seating chart**: which MAC sits at which port.
- Analogy: a **receptionist** with a seating chart, delivering envelopes to the right desk.

**Lookup routine:**

```
Frame arrives
└── 1. Read the destination MAC on the frame
    └── 2. Find that MAC on the seating chart
        └── 3. Send the frame out that ONE port only
```

Example:

```
Switch seating chart
├── Port 1 → ...:7c
├── Port 2 → ...:e1
├── Port 3 → ...:19
└── Port 4 → ...:d4

Frame to ...:d4 → chart says Port 4 → out Port 4 only
```

---

## Key lines

- NIC = the hardware that connects a device to a network.
- MAC = the NIC's serial number. Layer 2 (Data Link). It doesn't change.
- IP = mailing address. Layer 3 (Network). It changes per network.
- Switch: reads the destination MAC on the frame → checks its chart → sends out only that port.
