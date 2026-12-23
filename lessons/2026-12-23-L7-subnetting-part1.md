# L7 (part 1): Subnetting, how many addresses fit

**Date:** December 23, 2026
**Also today:** AWS account lockdown (first piece of build B3)

## Refresher: network part and device part

The "/" number tells me how long the area code (network part) is. Everything after it is the device part.

```
10.44 . 7.120   /16
└─┬─┘   └─┬─┘
  │       └── device part
  └────────── area code (first 2 numbers)
```

Finding the gateway's MAC address on a server I've never seen takes two commands:

1. `ip route`: the IP after `default via` is the gateway
2. `ip neigh`: find that IP's line, and the MAC is after `lladdr`

## What a subnet is

A subnet is a slice of a bigger network, with its own area code. Devices in the same subnet are local to each other.

```
VPC  10.0.0.0/16
├── subnet A  10.0.1.0/24    web servers
└── subnet B  10.0.2.0/24    databases
```

- Bigger "/" number = longer area code = smaller slice.
- Splitting a network lets me treat each slice differently, like keeping databases off the internet.

## Why each number stops at 255

Each number in an IP address is 8 bits. A bit is a switch, and each switch has a value:

```
128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 = 255
```

255 is what I get when all 8 switches are on. There's nothing left to turn on, so it can't go higher.

## How many addresses a network has

- An IPv4 address is 32 bits. **Host bits = 32 − the "/" number.** Those are the bits left for devices.
- One number = one address = one device.
- Count = highest number + 1, because 0 counts too.

| Network | Host bits | Lowest | Highest | Addresses |
| --- | --- | --- | --- | --- |
| /24 | 8 | 0 | 255 | 256 |
| /26 | 6 | 0 | 63 | 64 |

- Each +1 on the "/" cuts the addresses in half.
- Each -1 on the "/" doubles them. A /16 has 65,536.

## Addresses I can't give to a device

- **First address:** the network's own name (network address)
- **Last address:** reaches everyone in the subnet (broadcast address)
- **Usable = total − 2**

AWS keeps 5 in every subnet, the first 4 and the last 1, so **usable in AWS = total − 5**.

| Network | Total | Usable, normal network | Usable in AWS |
| --- | --- | --- | --- |
| /24 | 256 | 254 | 251 |
| /26 | 64 | 62 | 59 |

## Why it matters on the job

- Every server takes an address. When a subnet runs out, new servers won't launch.
- A VPC's or subnet's "/" can't be changed after it's created, so leave room to grow.
- If new servers won't launch in a subnet, check its available IPv4 addresses.

## Build lab: locking down an AWS account

**Goal:** stop using the root user for everyday work.

1. **Checked who I was signed in as.** No "IAM user" line in the account menu means root.
2. **Checked root's security.** MFA was on, and there were no root access keys.
3. **Created an admin group** with the AdministratorAccess policy, then a personal admin user inside that group.
4. **Turned on MFA** for the new user.
5. **Opened billing to IAM users.** Only root can flip this switch, on the Account page. The user's policy still has to allow it too.
6. **Signed in as the new user** and tested that the billing page loads.

### Reading CloudTrail

CloudTrail records who did what in AWS, and when. Event history keeps the last 90 days for free.

- **User name** = who did it
- **Resource name** = what it was done to
- Event names are action + thing: `CreateUser`, `DeleteUser`, `StopInstances`
- IAM actions are logged in N. Virginia (us-east-1)

**Practice ticket:** a login disappeared. Who deleted it, and when?

1. Searched Event history for `DeleteUser`
2. Found the row by its resource name
3. Read the user name and event time from that row

The log said "root." If several people share root, it can't show which person did it, so everyone needs their own login.

### Cost, reliability, security

- **Cost:** $0. Nothing was launched.
- **Reliability:** root still works as a backup if the admin user gets locked out.
- **Security:** MFA on both logins, no root access keys, and daily work no longer uses root.

## Next

Finish L7: count /24 through /28, and see a real subnet's available addresses in the AWS console.
