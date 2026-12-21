# L6 · IP Addresses + IAM Build Lab — Dec 21, 2026

Network+ for Cloud · Lesson 6 · Build lab: AWS IAM (least privilege with tags)

---

## Refresher: commands that show MACs

| Command | Whose info? | Think of it as | MAC label |
|---|---|---|---|
| `ip addr` | **Me**, my own network card | My ID card | `link/ether` |
| `ip neigh` | **Others**, neighbors I've saved (ARP table) | My contacts list | `lladdr` |
| `ping` | Checks if someone answers. Shows no MAC | Calling a number | (none) |

- `ping` can **fill** the contacts list (it triggers ARP), but only `ip neigh` **shows** it.
- Gateway IP = the address after `default via` in `ip route`. My IP = after `src` in `ip route` (or after `inet` in `ip addr`).
- The `brd` address (ends in .255 on a /24) is the send-to-everyone address. It is **not** the gateway.

---

## C1 · What an IPv4 address is made of

```
        192   .   168   .   252   .    2
         │         │         │         │
      octet 1   octet 2   octet 3   octet 4
     11000000  10101000  11111100  00000010
      8 bits    8 bits    8 bits    8 bits
                     │
           4 × 8 = 32 bits total
```

- **IPv4** = IP version 4 = 4 octets separated by dots = 32 bits.
- Each octet = 8 bits = a number from **0 to 255**. All 8 bits on (`11111111`) = 255, so no octet can go higher.
- Example: `10.0.300.5` is not a valid IPv4 address because 300 doesn't fit in 8 bits.

---

## C2 · Network part vs host part

```
   Phone:   618   -   555-1234
             │           │
         area code    which phone

   IP:   [ network part ] . [ host part ]
              │                  │
         which network      which device
         (area code)        on that network
```

- **Network part** = which network the device is on. Every device on the same network shares it.
- **Host part** = which device on that network. "Host" = any device with an IP. Each host part is unique on its network.
- **Same network part = same network = local.** Different network part = remote, so it goes through the gateway.
- How many numbers count as the network part depends on the `/` number (C3).

---

## C3 · The "/" number = how long the area code is

`/N` = the first N bits (counting from the left) are the network part. The rest = host part.

```
/8    [ 10 ] . 5 . 20 . 7              area code = first 1 number
/16   [ 172 . 16 ] . 40 . 9            area code = first 2 numbers
/24   [ 192 . 168 . 252 ] . 2          area code = first 3 numbers
        └──── network part ────┘ └ host part
```

- Routine: **N ÷ 8 = how many numbers are the area code** (works cleanly for /8, /16, /24).
- Other `/` numbers (like /20) cut through the middle of a number. That's L7 (subnetting).

---

## C4 · Subnet mask = the "/" number written as 4 numbers

```
In a mask:  255 = "this number is area code"   (11111111, all bits on)
              0 = "this number is device"      (00000000, all bits off)

/8   = 255.0.0.0
/16  = 255.255.0.0
/24  = 255.255.255.0
       = 11111111.11111111.11111111.00000000
         └────── 24 ones ───────┘
```

- **The `/` number = how many 1s are in the mask.**
- Linux and AWS show the `/` form. Some tools and older docs show the mask form.

---

## Lab · Reading the inet lines in `ip addr`

```
1: lo   (loopback: the machine talking to itself)
    inet 127.0.0.1/8                 → area code = 1 number

2: eth0 (the real network card)
    inet <my IP>/<N> ... brd <send-to-everyone address>
         └─ my address  └─ length of the area code
```

How to read any `inet` line:
1. Number before `/` = **my IP**.
2. Number after `/` = **how long the area code is** (N ÷ 8 numbers for /8, /16, /24).
3. Split the IP: area code (network part) | device (host part).
4. `brd` = send-to-everyone address on this network. Not the gateway.

---

## Extra · TCP/IP and the IPv4 header

```
TCP/IP = the internet's set of rules
├── IP  = addressing (Layer 3)          ← L4–L6
├── TCP = reliable delivery (Layer 4)   ← L12 (ports in L11)
└── TCP/IP model = a 4-layer version of the OSI 7 layers
    OSI 7, 6, 5 → Application
    OSI 4       → Transport (TCP)
    OSI 3       → Internet (IP)
    OSI 2, 1    → Link
```

- **IPv4 header** = the label on every packet. It holds the **source IP** (sender) and **destination IP** (final stop), plus fields covered later (TTL and protocol in L12–L13).
- **Public IPs** must be unique worldwide. **Private IPs** can repeat in different networks (L9).

---

## Build lab · AWS IAM: least privilege with tags (NextWork project redo)

**IAM** (Identity and Access Management) = who can get in + what they can do.

```
AWS account = the office building
├── IAM user    = one person's badge (one login)
├── User group  = a department (everyone in it gets the same permissions)
├── Policy      = the rules (which actions on which resources)
└── Tags        = labels on resources (key + value, e.g. Env = development)
```

- **Least privilege:** give only the access the job needs.
- Attach policies to **groups**, put users in groups. Don't attach policies straight to users.
- **IAM is global** (not per region). EC2 lives in a region.
- `Name` is itself a tag. Tags are also how cloud bills get grouped by team or project (FinOps).

### Two different locks

| | Security group | IAM policy |
|---|---|---|
| Guards | Network traffic **into** the server | Who can **manage** the resource in AWS |
| Example | SSH / HTTP / HTTPS doors | Start, stop, delete from the console |
| Habit | No reason to connect → open no doors | Only the actions the job needs |

### Reading a policy statement

```
Statement = one rule
├── Effect     → Allow or Deny
├── Action     → service:action   (ec2:StopInstances · ec2:* = all EC2 actions)
├── Resource   → on what          ("*" = everything)
└── Condition  → only if ...      (optional)
```

- Read each statement as one sentence: Effect → Action → Resource → Condition.
- **Deny always beats Allow.**
- A policy limits the **user who holds it**. The Resource is what they act on.
- `"Version": "2012-10-17"` is the policy language version. It never changes.

The policy built in this lab:

```
Rule 1: Allow · ec2:*          · on any resource · ONLY IF tag Env = development
Rule 2: Allow · ec2:Describe*  · on everything   (look only)
Rule 3: Deny  · ec2:CreateTags + ec2:DeleteTags · on everything
```

**Why Rule 3:** access depends on a tag, so changing tags must be blocked. Otherwise a user could relabel a production server as `development` and get in. Using a small permission to gain a bigger one = **privilege escalation**.

### Test results (predict → act → compare)

| Test (as the restricted user) | Prediction | Result |
|---|---|---|
| Stop the `Env = production` instance | Error | ❌ Not authorized (`ec2:StopInstances`) |
| Stop the `Env = development` instance | It stops | ✅ Stopped |

### Reading an AWS access error

```
User: ...:user/<name>            ← WHO
is not authorized to perform:
  ec2:StopInstances              ← WHAT (action)
on resource: ...:instance/i-...  ← ON WHAT (resource)
because no identity-based policy allows the action   ← REASON
```

Same shape as a Linux error: `cat: shadow: Permission denied` → who → what → reason.

### Support ticket

> "Our intern can see the production server, but Reboot says 'not authorized'. Is her account broken?"

- Not broken. The policy is working as designed: view everything, manage only development.
- **Never widen permissions just to close a ticket.** Get approval from the manager first (least privilege).

### Extra: public IPs on stop

- Stopping an instance **releases its auto-assigned public IP**. It gets a new one on start. The private IP stays.
- Need a fixed public IP → **Elastic IP** (billed when it isn't attached to a running instance).

### Habits practiced

- **Cost:** smallest instance that works (t3.micro); terminated both instances at the end.
- **Security:** no inbound rules on security groups; no key pair when nobody needs to log in; new user must change password at first sign-in; deleted the unused login after testing.
- **Cleanup order:** 1) delete what costs money (instances) 2) delete what's a risk (unused logins).
- **AI on the job:** AI can draft policies; I read and verify what they allow.
