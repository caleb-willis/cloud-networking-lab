# L8 · Creating subnets + my first VPC

**Date:** Friday, December 25, 2026
**Topics:** cutting a network into subnets, CIDR, VPC, Availability Zones

---

## 1. Cutting a network into equal blocks

**What it's for:** splitting one network into smaller pieces (subnets) and knowing where each one starts and ends.

"Cutting" means splitting a range into equal pieces. Every time the / number goes up by 1, each piece is chopped in half.

| Cut a /24 into | Pieces | Addresses in each |
|---|---|---|
| /25 | 2 | 128 |
| /26 | 4 | 64 |
| /27 | 8 | 32 |
| /28 | 16 | 16 |

**Rules**

- Starting numbers go up by the block size. The first block starts at 0.
- Just add the block size, never an extra 1. The 0 already counts as the first address.
- A block's last address is one before the next block starts.
- When the adding reaches 256, stop. The network is used up.
- To find where the 3rd or 4th block starts, list the starts from 0 and count along (0, 64, 128, 192). Don't multiply by the block number, because Block 1 starts at 0.
- Check: a block's first address is even and its last address is odd.

**Example: 192.168.252.0/24 cut into four /26s**

```
Block 1:  192.168.252.0    to  192.168.252.63
Block 2:  192.168.252.64   to  192.168.252.127
Block 3:  192.168.252.128  to  192.168.252.191
Block 4:  192.168.252.192  to  192.168.252.255
```

**Lab: checking my work on my Ubuntu VM**

```bash
python3 -c "import ipaddress; [print(s[0], 'to', s[-1]) for s in ipaddress.ip_network('192.168.252.0/24').subnets(new_prefix=26)]"
```

I worked out the ranges by hand first. All four matched.

---

## 2. How IP addresses count up

**When I use it:** picking ranges for subnets, so I know where one /24 ends and the next one starts.

**Rule:** the last number runs from 0 to 255. After 255, the third number goes up by 1 and the last number starts over at 0. It works like money: after $0.99 comes $1.00.

**Example:** after 10.0.1.255 comes 10.0.2.0

---

## 3. Prefix length and CIDR

**Prefix length (the / number):** tells me how big a range is. Up by 1 = half the addresses. A smaller number = a bigger range.

**CIDR:** the short way to write a range. First address, then / and the size.

```
10.0.1.0 to 10.0.1.255  =  10.0.1.0/24
```

**Sizes AWS allows for VPCs and subnets**

| Size | Addresses |
|---|---|
| /16 (biggest) | 65,536 |
| /24 | 256 |
| /28 (smallest) | 16 |

---

## 4. Locked vs left over

**When I use it:** reading any address that has a / number.

**Rule:** the locked part says which subnet. Everything left over says which server.

| Subnet size | Address | Subnet | Server |
|---|---|---|---|
| /24 locks 3 numbers | 10.0.1.25 | 10.0.1 | 25 |
| /16 locks 2 numbers | 10.0.1.25 | 10.0 | 1.25 |

---

## 5. What goes inside what in AWS

**What it's for:** knowing where to look when something is broken.

```
VPC (the whole network)
└── subnet (a section of it, in one Availability Zone)
    └── server / EC2 (a computer in that section)
```

**Why subnets matter:** they split a VPC into groups that follow different rules. A public subnet can be reached from the internet (websites). A private subnet can't (databases).

**Why they go in different zones:** so one location failing doesn't take the app down. This is called high availability. One subnet = one zone, so using two zones takes at least two subnets, with a server in each.

**AWS keeps 5 addresses in every subnet.** In 10.0.2.0/24:

| Address | Used for |
|---|---|
| 10.0.2.0 | Network address |
| 10.0.2.1 | Router (default gateway) |
| 10.0.2.2 | DNS |
| 10.0.2.3 | Reserved by AWS for future use |
| 10.0.2.255 | Broadcast address |

So a /24 has 256 − 5 = **251** usable addresses.

---

## 6. Build lab: custom VPC by hand

```
b2-vpc  10.0.0.0/16  (Ohio, us-east-2)
├── b2-subnet-1  10.0.1.0/24  us-east-2a  → 251 available
└── b2-subnet-2  10.0.2.0/24  us-east-2b  → 251 available
```

**What I did**

1. Created the VPC with "VPC only". The "VPC and more" option can also create a NAT gateway, which bills by the hour.
2. Created two /24 subnets in two different zones.
3. Confirmed 251 available addresses.
4. Deleted the VPC. Its subnets were deleted with it.

**Ticket: "CIDR conflicts with another subnet"**

- **Meaning:** the range I typed is already used by another subnet in the VPC.
- **Fix:** use the next free range. If 10.0.1.0/24 and 10.0.2.0/24 are taken, use 10.0.3.0/24.

**Habits**

- **Cost:** $0. VPCs and subnets are free, and I launched no servers.
- **Reliability:** two Availability Zones.
- **Security:** no internet access until I add it on purpose.
- **Before deleting anything:** check the name and the CIDR, and read the list in the pop-up before confirming.

---

## 7. AWS CLI (first look)

**What it's for:** checking or changing AWS by typing instead of clicking.

**Shape:** `aws` + service + action. Actions that start with `describe` only look, they don't change anything.

```bash
aws ec2 describe-subnets --query "Subnets[].[CidrBlock,AvailabilityZone,AvailableIpAddressCount]" --output table
```

Not run yet. CloudShell was blocked with "account verification is in progress", so I'll retry it in the next build.
