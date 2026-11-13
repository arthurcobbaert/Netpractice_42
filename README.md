*This project has been created as part of the 42 curriculum by acobbaer.*

# NetPractice

## Description

NetPractice is a hands-on introduction to computer networking. It is not a
coding project. Instead, you get 10 small **simulated networks** in your web
browser, and each one is broken. Your job is to make each network work by
filling in the right values:

- the **IP address** of each interface,
- the **subnet mask** of each interface,
- the **routes** (where to send packets that leave the local network).

Each level has one or more goals, such as *"machine A must talk to machine B"*
or *"host C must reach the Internet"*. When every goal is met, the level is
solved and the next one unlocks.

The goal of the project is to understand how **TCP/IP addressing** works: how
devices find each other, why some devices can talk directly while others need
a router, and how traffic gets out to the Internet.

This repository contains the 10 configuration files (`level1.json` to
`level10.json`) exported from the training interface, one per solved level.

## Instructions

### 1. Run the training interface

1. Download the archive attached to the project page on the intra.
2. Extract it into any folder.
3. In that folder, run:

   ```bash
   ./run.sh
   ```

   This starts a small local web server and opens your browser at
   `http://localhost:49242`.

   If `run.sh` does not work, start the server yourself and open the page by hand:

   ```bash
   python3 -m http.server 49242
   # then open http://localhost:49242 in your browser
   ```

4. Enter your **42 login** in the *Training* tab and click **Start**. This is
   important: your levels are generated from your login. The *Evaluation* tab
   generates a random set of levels instead, which is what is used during the
   defense.

### 2. Solve a level

- Change the fields that are **not greyed out** (IP, mask, route destination,
  gateway).
- Click **Check again** to test your configuration.
- Read the **logs** at the bottom of the page. They show the path each packet
  takes and where it fails (wrong mask, no matching route, and so on).

**Method I use for each level:**

1. Look at the **goals** at the top.
2. For each link (cable or switch), find which **network** it belongs to.
3. Give each interface on that link an IP in that network, with the **same
   mask**, avoiding the network and broadcast addresses.
4. Add **routes** on hosts and routers so packets can go **and come back**.
5. Click **Check again** and read the logs to see where packets stop.

### 3. Export your configuration

When a level is solved, **before** clicking the button to go to the next level,
click **Get my config**. The browser downloads a file named `levelN.json`
(`level1.json` to `level10.json`).

### 4. Submission requirements

- All **10 exported configuration files** (one per level) must be placed at the
  **root of the repository**, with their original names:

  ```
  level1.json  level2.json  level3.json  level4.json  level5.json
  level6.json  level7.json  level8.json  level9.json  level10.json
  README.md
  ```

- The files must be exported with **your login** entered in the interface.
- During the defense, you must solve **3 random levels** in a limited time.
  No external tools are allowed, except a simple calculator such as `bc`.

## Resources

### Networking concepts studied

This project made me study the following concepts. Each one is explained
simply below:

- **TCP/IP** and **TCP/IP addressing** (IPv4 addresses)
- **Subnet masks** and CIDR notation (`/24`, `/30`, …)
- **Network and broadcast addresses**, subnetting
- **Switches**
- **Routers** and routing tables
- **Routes, the default route and the default gateway**
- **Private and public addresses**, and reaching the Internet
- **OSI layers** and the TCP/IP model

#### TCP/IP

**TCP/IP** is the family of protocols the Internet runs on. The name comes from
its two most important protocols:

- **IP (Internet Protocol)** gives every interface an **address** and moves
  **packets** from one network to another, hop by hop, through routers. IP only
  does its best: it does not check that a packet arrived.
- **TCP (Transmission Control Protocol)** runs on top of IP, on the two end
  machines. It opens a connection, numbers the data, resends what got lost and
  puts everything back in order. Its simpler sibling, **UDP**, sends data
  without these checks.

A simple picture: IP is the **postal address and the delivery trucks**, and
TCP is **registered mail**, where every letter is tracked and confirmed.

The TCP/IP model has 4 layers. Each layer wraps the data in its own header
before passing it down (this is called **encapsulation**):

| TCP/IP layer | What it does                                 | Examples        |
|--------------|----------------------------------------------|-----------------|
| Application  | The program's own data                       | HTTP, DNS, SSH  |
| Transport    | End-to-end delivery between programs (ports) | TCP, UDP        |
| Internet     | Addressing and routing between networks      | **IP**          |
| Link         | Sending frames on one local network          | Ethernet, Wi-Fi |

**NetPractice is all about the Internet layer**, which is **TCP/IP
addressing**: choosing IP addresses and masks so that devices are in the right
networks, and setting routes so that packets can travel between networks and
come back.

#### TCP/IP addressing: the IP address

An **IPv4 address** identifies an interface on a network. It is 32 bits long,
written as 4 numbers from 0 to 255 separated by dots:

```
192.168.1.10
```

Each of the 4 numbers is called an **octet** (8 bits). An address has two
parts: the **network part** (which network the device is in) and the **host
part** (which device inside that network). The subnet mask decides where the
split is.

#### Subnet masks

The mask tells you which part of the IP address is the **network** and which
part is the **host**.

```
IP:    192.168.1.10
Mask:  255.255.255.0      (also written /24)
       └─ network ─┘└ host ┘
Network: 192.168.1.0
```

The mask is a row of 1s followed by 0s. `/24` means "the first 24 bits are 1s",
so `/24` = `255.255.255.0`. This short form is called **CIDR notation**.

Common masks:

| CIDR | Mask              | Addresses in the block | Usable hosts |
|------|-------------------|------------------------|--------------|
| /24  | 255.255.255.0     | 256                    | 254          |
| /25  | 255.255.255.128   | 128                    | 126          |
| /26  | 255.255.255.192   | 64                     | 62           |
| /27  | 255.255.255.224   | 32                     | 30           |
| /28  | 255.255.255.240   | 16                     | 14           |
| /29  | 255.255.255.248   | 8                      | 6            |
| /30  | 255.255.255.252   | 4                      | 2            |

**Quick trick:** block size = `256 - last non-255 number of the mask`.
For `255.255.255.240` the block size is `256 - 240 = 16`, so the networks start
at `.0`, `.16`, `.32`, `.48` and so on.

#### Network and broadcast addresses

In every network, two addresses are reserved and **cannot be given to a device**:

- the **first** one is the **network address** (it names the network),
- the **last** one is the **broadcast address** (it means "everyone in this
  network").

Example for `192.168.1.64/26` (block of 64):

| Address        | Role               |
|----------------|--------------------|
| 192.168.1.64   | network address    |
| 192.168.1.65   | first usable host  |
| …              | …                  |
| 192.168.1.126  | last usable host   |
| 192.168.1.127  | broadcast address  |

This is why a `/30` has 4 addresses but only **2 usable** ones, which is perfect
for a link between two routers.

**Same network or not?** Two devices can talk **directly** only if they are in
the **same network**: same network part of the address, using the same mask.

```
A: 10.0.0.5  /24  → network 10.0.0.0
B: 10.0.0.77 /24  → network 10.0.0.0   ✅ same network, they can talk directly
C: 10.0.1.5  /24  → network 10.0.1.0   ❌ different network, needs a router
```

**Overlapping networks:** two different networks connected to the same router
must **not overlap**. For example, `192.168.1.0/24` and `192.168.1.128/25`
overlap, because the second one is inside the first. Split the address space
into separate blocks instead (for example `/25` + `/26` + `/26`).

#### Switches

A **switch** connects devices of the **same network** together. It has no IP
address and does not look at IP addresses at all: it just forwards traffic
between its ports (it works with MAC addresses, at layer 2). Everything plugged
into one switch must be in **one network**.

#### Routers

A **router** connects **different networks**. It has several interfaces, and
**each interface is in a different network**, with its own IP and mask.

When a router receives a packet, it:

1. checks if the destination is in the network of one of its own interfaces.
   If so, it sends it out of that interface directly;
2. otherwise, looks in its **routing table** for a matching route;
3. if nothing matches, it drops the packet.

#### Routes and default gateways

A **route** says *"to reach network X, send the packet to gateway Y"*:

```
10.0.2.0/24  =>  10.0.1.254
```

The **gateway** must be the IP of a router interface that is **in the same
network as you**: the next hop you can reach directly.

The **default route** (`default` or `0.0.0.0/0`) matches **every**
destination. It is used when no more specific route matches. On a computer,
the default route points to the router of the local network: this router is
the **default gateway**, the "exit door" of the network.

**Important:** traffic must work **both ways**. If A can reach B but B has no
route back to A, the goal fails. Always check the return path.

#### Private addresses and the Internet

The Internet box in NetPractice behaves like a router you cannot fully control.
To reach the Internet, your network needs a route towards it, **and** the
Internet needs a route back to your network.

Some ranges are **private** (RFC 1918) and are never routed on the Internet:

- `10.0.0.0/8`
- `172.16.0.0/12` (`172.16.x.x` to `172.31.x.x`)
- `192.168.0.0/16`

So a network that must be reached from the Internet needs **public** addresses.

#### OSI layers

The **OSI model** is a reference model that splits networking into 7 layers. It
is more detailed than the 4-layer TCP/IP model, but describes the same thing.
NetPractice is mostly about layers 2 and 3:

| OSI layer      | TCP/IP layer | Role                              | In NetPractice                  |
|----------------|--------------|-----------------------------------|---------------------------------|
| 7 Application  | Application  | Data for the user's program       | not used                        |
| 6 Presentation | Application  | Format, encryption                | not used                        |
| 5 Session      | Application  | Opening and closing conversations | not used                        |
| 4 Transport    | Transport    | TCP/UDP, ports                    | not used                        |
| 3 Network      | Internet     | IP addresses, routing             | **IPs, masks, routers, routes** |
| 2 Data link    | Link         | Frames on a local network (MAC)   | **switches**                    |
| 1 Physical     | Link         | Cables, signals                   | the lines between devices       |

A **switch** works at layer 2: it only connects devices inside one network. A
**router** works at layer 3: it reads the destination IP and moves packets
between networks.

### References

- [RFC 791: Internet Protocol (IPv4)](https://datatracker.ietf.org/doc/html/rfc791)
- [RFC 950: Internet Standard Subnetting Procedure](https://datatracker.ietf.org/doc/html/rfc950)
- [RFC 1918: Address Allocation for Private Internets](https://datatracker.ietf.org/doc/html/rfc1918)
- [RFC 4632: Classless Inter-domain Routing (CIDR)](https://datatracker.ietf.org/doc/html/rfc4632)
- [Cisco: IP Addressing and Subnetting for New Users](https://www.cisco.com/c/en/us/support/docs/ip/routing-information-protocol-rip/13788-3.html)
- [Wikipedia: Internet protocol suite (TCP/IP)](https://en.wikipedia.org/wiki/Internet_protocol_suite)
- [Wikipedia: Subnetwork](https://en.wikipedia.org/wiki/Subnetwork)
- [Wikipedia: OSI model](https://en.wikipedia.org/wiki/OSI_model)
- [Wikipedia: Default gateway](https://en.wikipedia.org/wiki/Default_gateway)
- [Professor Messer: CompTIA Network+ course (IP addressing and subnetting videos)](https://www.professormesser.com/network-plus/n10-009/n10-009-video/n10-009-training-course/)

### How AI was used

I used Claude (Anthropic) as a **tutor**, not to solve the levels for me:

- **Learning the concepts:** I asked it to explain subnet masks, network and
  broadcast addresses, how routers decide where to send a packet, and why a
  route needs to work in both directions. I then checked my understanding by
  solving levels myself.
- **Debugging my reasoning:** when a level failed, I shared what I had entered
  and the logs, and asked it to explain *why* the packet stopped where it did,
  rather than give me the answer.
- **Extra practice:** it generated additional practice exercises, in the
  NetPractice format, so I could train on more cases than the 10 levels.
- **README:** it helped me draft and structure this README. I reviewed every
  explanation and rewrote parts in my own words.

The 10 configuration files in this repository were solved by me in the
training interface, with my login.
