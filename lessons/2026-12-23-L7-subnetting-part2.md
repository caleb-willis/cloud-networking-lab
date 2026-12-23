# L7 (part 2): Picking the right subnet size

**Date:** December 23, 2026
**Builds on:** [part 1](2026-12-23-L7-subnetting-part1.md)

## Which way the numbers move

Every IPv4 address has 32 bits, shared by the area code (network part) and the devices. When the area code takes more, the devices get less.

- "/" goes **up** → addresses go **down** (half each time)
- "/" goes **down** → addresses go **up** (double each time)

## Checking it on a real AWS subnet

My default VPC in Ohio has three /20 subnets. Before looking, I predicted a /20 would have more addresses than a /24, because the "/" number is smaller.

```
/24  →    256
/23  →    512
/22  →  1,024
/21  →  2,048
/20  →  4,096
```

4,096 total − 5 that AWS keeps = 4,091. The **Available IPv4 addresses** column on the Subnets page showed exactly **4091** for all three.

**Where to look:** VPC → Subnets → scroll right to *IPv4 CIDR* and *Available IPv4 addresses*.

**Available = total − 5 − whatever is already in use.** If new servers won't launch in a subnet, this column is the first place to check.

## Subnet size table

Two moves for each row: cut the row above in half, then subtract 5 for AWS.

| Subnet | Total addresses | Usable in AWS |
| --- | --- | --- |
| /24 | 256 | 251 |
| /25 | 128 | 123 |
| /26 | 64 | 59 |
| /27 | 32 | 27 |
| /28 | 16 | 11 |

/28 is the smallest subnet AWS allows.

## An address is not a server

- **Address = parking space.** It exists whether or not anything is using it.
- **Server = car.** Each one needs a space.

Usable addresses = how many spaces there are for servers. Databases and load balancers take spaces too.

## How to pick a size

**Pick the smallest subnet where the usable addresses cover everything I need.**

| They need | Pick | Why |
| --- | --- | --- |
| 100 servers, no growth | /25 (123 usable) | /26 only has 59, and /24 is more than they need |
| 130 servers | /24 (251 usable) | /25 only has 123, so 7 servers wouldn't fit |

Going by "closest number" can go wrong: 123 is the closest to 130, but it's too small. The size can't be changed later, so if they expect to grow, go bigger.

## Next

L8: splitting one network into smaller subnets.
