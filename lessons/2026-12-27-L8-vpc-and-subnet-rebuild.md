# VPCs and subnets: rebuild + reading addresses

**Date:** Sunday, December 27, 2026  **Topics:** VPC vs subnet, CIDR, subnet errors, deleting safely

---

## 1. VPC, subnet, server

A VPC is my own private network inside AWS. I split it into smaller networks called subnets. When I launch a server, I put it in one of those subnets.

```
b2-vpc              10.0.0.0/16
├── b2-subnet-1     10.0.1.0/24   us-east-2a
└── b2-subnet-2     10.0.2.0/24   us-east-2b
```

## 2. Why a VPC and its subnets have different CIDRs

The VPC's CIDR is the full range of addresses I can use. Each subnet's CIDR is a smaller piece of that range, which leaves room for more subnets.

| | First address | Last address |
|---|---|---|
| VPC `10.0.0.0/16` | 10.0.0.0 | 10.0.255.255 |
| Subnet 1 `10.0.1.0/24` | 10.0.1.0 | 10.0.1.255 |
| Subnet 2 `10.0.2.0/24` | 10.0.2.0 | 10.0.2.255 |

**What size can they be?** I choose, from /16 (biggest) to /28 (smallest). A subnet can't be bigger than its VPC. /16 for the VPC and /24 for subnets is common because it's easy to read.

## 3. How to pick a CIDR for a subnet

The subnet's address has to fit inside the VPC's address. If the VPC is a /16, I keep its first two numbers the same, give each subnet its own third number, and end it with `.0/24`.

**Example:** the VPC is `10.0.0.0/16`, so one subnet inside it can be `10.0.1.0/24`.

## 4. How to read a server's address

The first part matches the VPC, the next part tells me the subnet, and what's left is the server's own number. The CIDR sizes tell me where each part stops.

**Example:** with a /16 VPC and /24 subnets, `10.0.2.40` is in the 10.0 VPC, in subnet 2, and the server is number 40.

## 5. How many addresses can I use?

AWS keeps 5 addresses in every subnet, no matter how big it is. I take the total for that size and subtract 5.

**Example:** a /24 has 256 addresses, so I can use 251. The console showed 251 for both of my subnets.

## 6. Errors and what they mean

**"CIDR Address overlaps with existing Subnet CIDR"**

- **Meaning:** the range I typed includes addresses another subnet in the same VPC already has. Two subnets can't share addresses.
- **Fix:** look at the subnet list and pick a range nobody is using.
- I caused this one on purpose by trying to use `10.0.2.0/24` twice.

**Ticket: "AWS won't let me create my third subnet"**

- **Customer's setup:** VPC `10.0.0.0/16`, and they typed `10.1.3.0/24`.
- **What was wrong:** the VPC only covers addresses that start with 10.0. Theirs starts with 10.1, so it's outside the VPC.
- **Fix:** `10.0.3.0/24`.

**"I deleted it but it's still there"**

- **Meaning:** AWS pages don't always update by themselves, so I could be looking at an old list.
- **Fix:** check the "Last updated" time and click the refresh arrow before deciding something went wrong.

## 7. Habits

- **Count before and after.** I started with 1 VPC and 3 subnets, and ended with 1 VPC and 3 subnets. If the number is higher at the end, I forgot to delete something.
- **Check State before building on something.** "Pending" means AWS is still making it. "Available" means it's ready.
- **Check the name before deleting.** Deleting a VPC in the console also deletes its subnets. Deleting a subnet removes only that subnet. A server still running inside has to be terminated first.
- **Cost:** $0. VPCs and subnets are free, and I launched no servers.
