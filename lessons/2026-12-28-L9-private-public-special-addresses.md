# Private, public and special IP addresses

**Date:** Monday, December 28, 2026  **Topics:** private vs public, loopback, link-local, block sizes

---

## 1. Private vs public addresses

A private address only works inside its own network, so any network can reuse it. A public address can be reached from anywhere on the internet, so only one exists in the world.

It's like phones at a company. Lots of companies can have an extension 12, but a full phone number belongs to one place.

Example: my server and another company's server can both be 10.0.1.5, and it's not a problem. Each one only works inside its own network.

## 2. How to tell which one I'm looking at

I look at the first two numbers and ignore the last two.

| 1st number | 2nd number | Kind |
| --- | --- | --- |
| 10 | anything | private |
| 192 | 168 | private |
| 172 | 16 to 31 | private |
| anything else | | public (except the special ones below) |

Example: 172.20.5.10 is private because 20 is between 16 and 31. 172.50.5.10 is public because 50 is past 31.

I checked it with Python in my Ubuntu VM. `False` means it's not private:

```
python3 -c "import ipaddress; print(ipaddress.ip_address('172.50.5.10').is_private)"
False
```

## 3. Loopback: 127.0.0.1

This always means "this same machine." Traffic sent there never leaves the computer, so it works even with no internet.

```
ping -c 2 127.0.0.1
2 packets transmitted, 2 received, 0% packet loss
```

**What it's for:** finding out which side a problem is on. If a website won't load, I log in to its server and run `curl http://127.0.0.1`.

- It loads there: the site is running, so I check the path between the customer and the server.
- It doesn't load there: the problem is on the server.

## 4. Link-local: 169.254.x.x

A computer normally gets its address from the network. If the network never answers, the computer gives itself one that starts with 169.254. It can only talk to devices on the same local network, so it has no internet.

Example: a laptop shows 169.254.88.12 and the internet is out. The thing to find out is why the network didn't give it an address.

## 5. Ticket: "It opens for my coworker but not for me"

**Customer's setup:** a server at 10.0.1.25. It opens from a coworker's server in the same VPC, but not from the customer's laptop at home.

**What was wrong:** 10.0.1.25 is private, so it only works from inside its own network. Distance doesn't matter. Someone parked outside the data center couldn't reach it either, because being in the area doesn't make you part of the network.

**What it needs:** a public address, plus a path from the internet to the server. I'll build that in B3.

## 6. How big is each block?

The number after the slash tells me how many addresses a block holds. A /24 holds 256, and each +1 cuts that in half.

```
/24   256
/25   128
/26    64
/27    32
/28    16
```

Block 1 starts at the network's first address. Each block after it starts one block size higher.

Example: 10.0.7.0/24 cut into /26s starts at 10.0.7.0, 10.0.7.64, 10.0.7.128 and 10.0.7.192.

## Today's build

I rebuilt my custom VPC on my own from a checklist: [B2 · Custom VPC with two subnets](../builds/B2-custom-vpc/README.md)
