# B2 · Custom VPC with two subnets

I built my own private network in AWS instead of using the default one: a VPC, split into two subnets in two different Availability Zones. I practiced it first, then rebuilt it on my own from a checklist on December 28, 2026.

## What I built

```
b2-vpc   10.0.0.0/16   (us-east-2, Ohio)
├── b2-subnet-1   10.0.1.0/24   us-east-2a
└── b2-subnet-2   10.0.2.0/24   us-east-2b
```

| Piece | Range | Addresses | Usable in AWS |
| --- | --- | --- | --- |
| `b2-vpc` | 10.0.0.0 to 10.0.255.255 | 65,536 | n/a (you use them through subnets) |
| `b2-subnet-1` | 10.0.1.0 to 10.0.1.255 | 256 | 251 |
| `b2-subnet-2` | 10.0.2.0 to 10.0.2.255 | 256 | 251 |

A VPC is the whole network. A subnet is a smaller piece of it, so every subnet range has to fit inside the VPC range.

## How I built it

The screenshots are from my practice run. The solo rebuild used the same names and ranges.

**1. Created the VPC.** I chose "VPC only" and typed the range myself: 10.0.0.0/16 covers every address that starts with 10.0.

![Create VPC form with b2-vpc and 10.0.0.0/16](images/01-create-vpc-form.png)

**2. Created two subnets in two zones.** The resource map shows both of them inside the VPC.

![Resource map with b2-vpc, two subnets and one route table](images/02-resource-map.png)

**3. Checked the address count.** The last two rows are `b2-subnet-1` and `b2-subnet-2`. Each has 251 available addresses.

![Subnet list showing 251 available addresses in each new subnet](images/03-subnet-list.png)

## What I predicted and what happened

| I predicted | What I saw |
| --- | --- |
| My account starts with 1 VPC and 2 subnets | 1 VPC, but 3 subnets. The default VPC in Ohio has one subnet in each of the 3 zones |
| 251 usable addresses in a /24 | 251. A /24 has 256 addresses and AWS keeps 5 in every subnet |
| Two subnets can't use the same range | Correct, AWS refused it |

## Breaking it on purpose

I tried to create a third subnet with a range that was already taken. AWS blocked it before I could create it:

> CIDR Address overlaps with existing Subnet CIDR: 10.0.2.0/24.

![Overlap error when reusing 10.0.2.0/24](images/04-overlap-error.png)

**Fix:** use the next free range, 10.0.3.0/24.

## Practice tickets

**"My VPC is 10.0.0.0/16 and my new subnet 10.1.3.0/24 won't create."**
The second number is wrong. 10.1.3.0/24 is outside the VPC, which only covers addresses that start with 10.0. Typing 10.0.3.0/24 fixes it.

**"My server is at 10.0.1.25. It opens from a coworker's server in the same VPC, but not from my laptop at home."**
10.0.1.25 is a private address, so it only works from inside its own network. Distance doesn't matter: a phone right outside the data center couldn't reach it either, because it isn't on that network. To be reached from the internet, the server would also need a public address. I'll build the full path from the internet to a server in B3.

## What got in the way

I wanted to check the subnets from the command line, but CloudShell wouldn't open: "Your account verification is in progress." I followed the fix in the error message (delete the environment and reopen it), got the same error, and opened a case with AWS Support. I'll add the command-line check when it's resolved.

## Cost, reliability, security

- **Cost:** $0. VPCs and subnets are free. I didn't create a NAT gateway, which bills by the hour.
- **Reliability:** the subnets are in two Availability Zones, so servers can be split between them. If one zone goes down, the servers in the other keep running.
- **Security:** I worked as an IAM user with MFA instead of the root user. This VPC has no internet gateway (the piece that connects a VPC to the internet), so nothing in it can be reached from the internet.

## Clean up

I deleted `b2-vpc`, which also deleted its two subnets. Then I refreshed both lists to confirm I was back to 1 VPC and 3 subnets.

![VPC deleted, only the default VPC left](images/05-deleted.png)

## Next

B3: add an internet gateway so one subnet has a path to the internet, then launch a server I can reach.
