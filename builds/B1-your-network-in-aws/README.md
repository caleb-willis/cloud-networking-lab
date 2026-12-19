# B1 · My network in AWS: console vs. the server itself

**Dates:** built Dec 18, 2026 · rebuilt solo from memory Dec 19, 2026 · **Region:** US East (Ohio) · **Cost:** about 1–2¢ per run, covered by AWS Free plan credits

## What I did
I launched one small Ubuntu server (EC2) in AWS's default network (VPC), found its network details in the AWS console, then logged into the server and checked that the server reported the same thing. Then I terminated it.

## Setup
| Setting | Choice | Why |
|---|---|---|
| Budget alert | $5/month email alarm | Set before building anything so costs can't surprise me |
| Image | Ubuntu Server 26.04 LTS | Same Linux I practice on locally |
| Instance type | t3.micro (Free tier eligible, $0.0104/hr) | Smallest size that works |
| Network | Default VPC, auto-assign public IP | Lets me reach it from the internet |
| Security group | SSH (port 22) only | No web traffic needed |
| Connect | EC2 Instance Connect (browser) | AWS issues a temporary key |

![Budget alert](01b-budget-list-cropped.png)
![Network settings](03-network-settings.png)

## Console vs. server: did they match?
```
                 CONSOLE                 SERVER (ip addr / ip route)
MAC              0a:ff:f7:5e:9d:bd       link/ether 0a:ff:f7:5e:9d:bd     ✅ match
Private IP       172.31.36.45            inet 172.31.36.45/20             ✅ match
Public IP        3.15.205.60             (not on the server)
Gateway          —                       default via 172.31.32.1          (subnet start + 1)
```
![MAC and IPs in the console](05b-eni-mac-cropped.png)
![ip addr and ip route on the server](06b-terminal-ip-addr-route-cropped.png)

## What surprised me
I predicted `ip addr` would show both IPs. It only showed the **private** one. The public IP isn't on the server at all: AWS holds it at the edge of the VPC and forwards traffic to the private IP. It works like an office phone system, where the main number rings at the front desk and gets transferred to an extension.

## Troubleshooting ticket I worked
> "I'm at home trying to connect to my server at 172.31.36.45 and it times out. It shows Running."

**Diagnosis:** 172.31.x.x is the private IP, and it only works inside the VPC. Every default VPC uses that range, so the internet has no way to know which one you mean. From outside, use the public IP.
**My routine:** Is it running? → Where is the customer? → Which IP did they use?

## Cleanup + cost (FinOps)
- Terminated the instance the same session. Its storage volume was deleted with it, and the public IP went back to AWS.
- Ran about 1 hr 16 min at $0.0104/hr ≈ 1–2¢, paid from Free plan credits.

![Terminated](07-terminated.png)

## Day 2: rebuilt it solo, from memory
The next day I rebuilt the whole thing without a guide. I wrote three predictions before logging in:

| Prediction | Result |
|---|---|
| The public IP won't show on the server | ✅ Right: only the private IP was there |
| The gateway will be "the subnet" | Half right: it's the subnet's router, at the subnet's start + 1 |
| The MAC on the server won't match the console | ❌ Wrong: it matched |

The miss taught me the most. I'd mixed up two different MACs. A network card's own MAC is like a serial number and never changes, so the console and the server show the same one. The MAC that changes at every hop is the one a message is *addressed to* as it gets passed router to router.

```
                 CONSOLE                 SERVER
MAC              0a:ff:fb:2c:41:f5       link/ether 0a:ff:fb:2c:41:f5     ✅ match
Private IP       172.31.35.161           inet 172.31.35.161/20            ✅ match
Public IP        77.113.31.237           (not on the server)              ✅ as predicted
Subnet           172.31.32.0/20          default via 172.31.32.1          (gateway)
```

A new instance means a new private IP and MAC, but it's the same subnet and the same gateway.

**Reading the subnet's range off my own screen:**
- Fence start: the number before the `/` in the subnet's CIDR → `172.31.32.0`
- Fence end: the number after `brd` in `ip addr` → `172.31.47.255`
- Any address between them is local (handed over directly). Anything outside goes through the gateway.

**Ticket #2:** *"My server can reach other servers in its subnet, but not the internet."*
Local traffic works, so the subnet is fine. Only traffic leaving the subnet fails, so the first line to check is `default via`, the route to the gateway.

## What I'd tighten next time
- SSH was open to `0.0.0.0/0` (the whole internet). AWS itself flagged this. Next build: limit it to my IP or AWS's Instance Connect range.
- ~~Name the instance at launch~~ Done on day 2 (`b1-network`).
