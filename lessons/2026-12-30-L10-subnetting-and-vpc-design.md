# L10 · Subnetting practice and my first VPC design

**Date:** December 30, 2026
**Topics:** cutting a /24, public vs private subnets, two Availability Zones, route tables, security groups, key pairs, ping

---

## 1. Which number changes when I cut a /24

A /24 locks the first 3 numbers of an address. Every smaller subnet inside it keeps those same 3, so only the 4th number changes.

I do it in this order:

1. Copy the 3 locked numbers.
2. Put the block's starting number last.

Example: 10.0.9.0/24 cut into /26 subnets.

```
Block 1   10.0.9.0
Block 2   10.0.9.64
Block 3   10.0.9.128
Block 4   10.0.9.192
```

## 2. Which number goes up from one subnet to the next

I look at the "/" of the subnets I'm making.

| Subnet size | The number that goes up |
|---|---|
| /17 to /24 | 3rd |
| /25 to /32 | 4th |

Example: /24 subnets go 10.7.1.0, then 10.7.2.0. /26 subnets go 10.7.1.0, then 10.7.1.64.

## 3. Adding a server vs making a new subnet

Servers in the same /24 share the first 3 numbers, so only the 4th changes. A new /24 needs its own 3rd number that no other subnet uses.

- 10.9.1.10 and 10.9.1.11 are two servers in one subnet.
- 10.9.1.0/24 and 10.9.2.0/24 are two subnets.

## 4. Public vs private subnets

A public subnet has a route to the internet gateway. A private subnet doesn't. The name doesn't matter, the route does.

- **Public:** things customers need to reach, like a web server.
- **Private:** things that should stay hidden, like a database with customer information.

## 5. My VPC design for an online store

```
shop-vpc   10.40.0.0/16
│
├── us-east-2a
│   ├── shop-public-1    10.40.1.0/24    web server
│   └── shop-private-1   10.40.3.0/24    database
│
└── us-east-2b
    ├── shop-public-2    10.40.2.0/24    second web server
    └── shop-private-2   10.40.4.0/24    second database
```

**Why two zones:** each Availability Zone is a separate data center location. If everything sits in one zone and it goes down, the whole store goes down. A copy in a second zone keeps it running. This is called high availability.

## 6. Route tables

A route table is a list of directions for traffic leaving a subnet. Each route says where the traffic is going and which way to send it.

```
Destination      Target
10.0.0.0/16      local               stay inside the VPC
0.0.0.0/0        internet gateway    any other address goes out to the internet
```

I made a separate route table for the public subnet instead of changing the main one. New subnets use the main table automatically, so keeping the internet route out of it means they start private.

## 7. Route vs security group rule

These are easy to mix up, so I keep them side by side.

| | Route | Security group inbound rule |
|---|---|---|
| Belongs to | the subnet | the server |
| Decides | whether there is a path | what traffic gets in once it arrives |
| Example | 0.0.0.0/0 to the internet gateway | allow SSH from my IP only |

```
Internet → internet gateway → route → inbound rule → server
```

## 8. Key pairs

A key pair is how I log in to a cloud server without a password. The server holds the public key (the lock), and I keep the private key file (the key). I never share that file or upload it anywhere.

## 9. SSH works but ping times out

**The setup:** a server whose security group had one rule, SSH from my IP.

**What happened:** I could log in with SSH, but ping got 100% packet loss.

**What was wrong:** nothing was wrong with the server. Ping uses its own kind of traffic, called ICMP, and no rule allowed it.

**The fix:** I added an inbound rule for ICMP from my IP. The same ping went to 0% packet loss.

## Today's build

B3 · Public subnet, first run. I built a VPC, a subnet, an internet gateway and a route table, launched a server, logged in from my Mac, fixed the ping, then deleted all of it. The full write-up comes after I can build it on my own.
