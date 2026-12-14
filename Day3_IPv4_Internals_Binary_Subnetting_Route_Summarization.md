# Day 3 — IPv4 Internals, Binary Subnetting & Route Summarization

## A Complete Beginner-to-God-Tier Deep Dive

**Study day:** Day 3 of the 90-day Network+ and CCNA architecture track  
**Scheduled date in the source task:** 2026-12-07  
**Task title:** Day 3 (Net+ & CCNA): IPv4 Internals, Binary Subnetting & Route Summarization  
**Source of truth:** Google Tasks task `aOW8zin-1ynhOKgM`, plus the nested checklist in the “Main Lab — Net+ & CCNA Topic Checklist” Google Doc  
**Document version:** 1.0  
**Format:** Markdown with Mermaid flowcharts, graphs, state diagrams, mind maps, and sequence diagrams. No ASCII diagrams are used anywhere in this document.

---

## Document map

| Tier | Sections | Focus |
|---|---|---|
| 0 | 0–1 | Orientation, binary, prefix anatomy, first principles |
| 1 | 2–3 | Subnetting mechanics, block-size method, /31 and /32, drills |
| 2 | 4–5 | VLSM, enterprise plans, route summarization, supernet maths |
| 2–3 | 6–7 | IPv4 header, flags, TTL, Wireshark, fragmentation, PMTUD |
| 3 | 8 | Hierarchical address design, IPAM, cloud, NAT, anycast |
| 4 | 9 | Forwarding, RIB/FIB, routing protocols, security, automation |
| 5 | 10–13 | RFC 791, formal prefix algebra, hardware, capstone design |
| Mastery | 14–17 | Exam, retention, references, appendices |

Each tier ends with a gate. The gate is a self-check, not a formality: if you cannot meet it, repeat the drills before moving on.

---

## 0. How to use this document

This is not a summary. It is a complete study environment: a textbook, a workbook, a lab manual, a design guide, an automation reference, and an assessment bank for one topic cluster. It is deliberately long because the five bullets in the Day 3 task are deceptive. On the surface they look like “subnetting practice.” Underneath, they require you to understand binary arithmetic, the IPv4 header, forwarding behaviour, hierarchical address design, route aggregation, failure domains, routing-protocol semantics, hardware lookup, and the operational governance of an address plan.

The document is organized as a ladder. Each tier has a gate. Do not skip a gate because the later material looks more exciting. God-tier network engineers are not people who memorized more trivia; they are people who can move fluidly between a single bit and a multi-region address architecture without losing precision.

### 0.1 The five task bullets, expanded

The Day 3 task names five learning outcomes:

1. **Binary/prefix-length conversion and powers of two.** You must be able to convert between dotted-decimal, binary, hexadecimal, and prefix notation quickly and accurately, and you must know the powers of two so well that they become a vocabulary rather than a calculation.
2. **VLSM allocation without a calculator.** You must be able to take a set of host requirements, sort them, choose prefix lengths, allocate aligned blocks, reserve growth space, and prove that the plan is valid, all on paper or in a spreadsheet.
3. **Route summarization and hierarchical IP block design.** You must be able to find the smallest enclosing prefix for a set of subnets, explain when aggregation is safe, design an address plan that aggregates cleanly, and predict what happens when a component inside a summary fails.
4. **IPv4 header flags and TTL inspection.** You must be able to decode the 20-byte IPv4 header field by field, explain DF, MF, fragment offset, TTL, protocol, checksum, and options, and verify real packets in Wireshark.
5. **Subnet/supernet boundary maths.** You must be able to compute network, broadcast, first host, last host, block size, and summary boundaries for any prefix from /0 to /32, including the edge cases /31 and /32.

### 0.2 What “god tier” means here

God tier is not a personality. It is a set of observable behaviours:

- You can derive the answer instead of recalling it, and you can prove the answer a second way.
- You can explain the same concept at three levels: to a beginner, to a peer, and to an architecture board.
- You can design an address plan that survives growth, mergers, cloud migration, and a disaster, and you can defend the trade-offs.
- You can automate the plan, test it in CI, and reconcile the source of truth against live devices.
- You can diagnose a failure from a packet capture, a route table, and a single symptom without guessing.
- You can identify when the textbook answer is wrong for the specific platform, protocol, or business context.

### 0.3 The tier ladder

| Tier | Name | What you can do at the exit gate | Typical study time |
|---|---|---|---|
| 0 | Absolute beginner | Explain what an IP address is, convert small binary numbers, read a prefix, find a network and broadcast address with the block-size method | 60–90 min |
| 1 | Novice | Subnet any /8–/32 accurately, choose a prefix from a host requirement, decode the IPv4 header, read TTL in a capture | 90–120 min |
| 2 | Intermediate | Build a complete VLSM plan, summarize contiguous blocks, explain LPM, run a Wireshark lab, calculate fragmentation | 2–3 h |
| 3 | Advanced | Design a hierarchical enterprise plan, reason about summarization failure domains, automate allocation, troubleshoot MTU/TTL/routing faults | 3–4 h |
| 4 | Expert | Defend a multi-region IPAM architecture, handle mergers/overlaps/NAT/dual-stack, reason about FIB/TCAM scale, write validation pipelines | 4–6 h |
| 5 | God tier | Read RFC 791 critically, prove prefix algebra, optimize aggregation, explain hardware lookup, teach the material, and operate it under failure | Ongoing |

The ladder is easier to hold in mind as a concept map. The branches are not chapters to read once; they are the questions you should be able to answer at each tier.

```mermaid
mindmap
  root((Day 3))
    Foundations
      Binary arithmetic
      Powers of two
      Prefix anatomy
      Masks and wildcards
    Subnetting
      Network address
      Broadcast address
      Block size method
      Host ranges
    VLSM
      Host requirements
      Largest first
      Growth reserve
      Alignment
    Summarization
      Smallest enclosing prefix
      Exact versus inexact
      Discard route
      Failure domains
    Header
      Fields
      DF and MF
      TTL
      Checksum
    Operations
      IPAM
      Automation
      Troubleshooting
      Design review
```

### 0.4 A realistic one-day schedule

The task is a single day in a 90-day plan, but “one day” does not mean “one sitting.” Use a timeboxed sequence with active recall and sleep-friendly spacing. The schedule below assumes an 8-hour study day with breaks.

| Block | Duration | Activity | Output |
|---|---|---|---|
| A | 20 min | Retrieval warm-up: powers of two, masks, yesterday’s encapsulation notes | Score on a blank sheet |
| B | 50 min | Tier 0–1: binary, prefix anatomy, block-size subnetting | Worked examples |
| C | 10 min | Break and walk | — |
| D | 60 min | Tier 1–2: VLSM allocation workshop | Two complete plans |
| E | 50 min | Tier 2: route summarization and hierarchical design | Summary map |
| F | 10 min | Break | — |
| G | 60 min | IPv4 header and TTL deep dive | Annotated header |
| H | 60 min | Wireshark lab and fragmentation calculations | Capture evidence |
| I | 45 min | Automation: Python `ipaddress` allocator and validator | Working script |
| J | 30 min | Tier 3–4 design scenario | Design defense notes |
| K | 30 min | Tier 5 reading: RFC 791 excerpts and prefix algebra | Margin notes |
| L | 20 min | Mastery quiz and error log | Score and next actions |

If you only have two hours, do B, D, G, and the first Wireshark exercise. If you have thirty minutes, do the diagnostic in section 0.6 and the 20 conversion drills in section 2.11.

### 0.5 The lab environment

You do not need physical hardware for this day. Any one of the following is enough:

- Cisco Packet Tracer, CML, EVE-NG, or GNS3 with two routers and two switches.
- Linux network namespaces or containers with `iproute2`, `tcpdump`, and Python 3.
- A single Linux host plus Wireshark and a downloaded packet capture.
- A cloud sandbox with a VPC and two subnets, if you want the cloud-design angle.

The reference topology for the day is deliberately small enough to reason about by hand but rich enough to expose summarization and failure-domain issues.

```mermaid
graph TD
    Internet["Internet / ISP"] --> Edge["Edge Router<br/>203.0.113.1/30"]
    Edge --> Core["Core Router<br/>10.20.0.1/18"]
    Core --> HQSW["HQ Distribution Switch<br/>10.20.0.2/18"]
    HQSW --> VLAN10["VLAN 10 Corporate<br/>10.20.0.0/22"]
    HQSW --> VLAN20["VLAN 20 Wi-Fi<br/>10.20.4.0/22"]
    HQSW --> VLAN30["VLAN 30 Voice<br/>10.20.8.0/23"]
    HQSW --> VLAN40["VLAN 40 Guest<br/>10.20.10.0/23"]
    Core --> DC1["DC1 Router<br/>10.20.64.1/19"]
    Core --> DC2["DC2 Router<br/>10.20.96.1/19"]
    Core --> BR1["Branch A Router<br/>10.20.128.1/20"]
    Core --> BR2["Branch B Router<br/>10.20.144.1/20"]
    DC1 --> DC1NET["DC1 Server VLAN<br/>10.20.64.0/22"]
    DC2 --> DC2NET["DC2 Server VLAN<br/>10.20.96.0/22"]
    BR1 --> BR1NET["Branch A LAN<br/>10.20.128.0/22"]
    BR2 --> BR2NET["Branch B LAN<br/>10.20.144.0/22"]
    Core --> WAN["WAN / Transit Block<br/>10.20.160.0/22"]
    Core --> CLOUD["Cloud Region Block<br/>10.20.192.0/18"]
```

The topology is intentionally summarized in the diagram. The detailed plan is built in Tier 2 and then stress-tested in Tier 4. Notice already that every site block is a contiguous, aligned range inside `10.20.0.0/16`. That is not an accident; it is the precondition for clean aggregation.

### 0.6 Diagnostic: where should you start?

Answer these ten questions without a calculator, then check the key in section 0.7. Do not worry about speed yet. The purpose is to locate your entry point.

1. What is `172.16.34.77/22` in binary for the third octet only?
2. What is the network address of `192.168.200.130/26`?
3. What is the broadcast address of `10.20.7.190/25`?
4. How many usable hosts are in a `/28`? A `/31`? A `/32`?
5. What prefix gives 500 usable hosts with the least waste?
6. What is the smallest enclosing prefix for `10.20.128.0/20` and `10.20.144.0/20`?
7. Which IPv4 header field prevents a packet from looping forever?
8. What do the DF and MF flags mean?
9. A 4,000-byte IPv4 datagram is fragmented over a 1,500-byte MTU. What are the fragment offsets?
10. Why does the IPv4 header checksum change at every router?

### 0.7 Diagnostic answer key

1. `34` is `00100010`; with `/22`, the third octet’s top six bits are network, so the block is `32`.
2. `/26` has a block size of 64. Multiples of 64 near 130 are 128 and 192, so the network is `192.168.200.128`.
3. `/25` has a block size of 128. `10.20.7.190` falls in `10.20.7.128/25`; broadcast is `10.20.7.255`.
4. `/28` has 16 addresses and 14 usable hosts; `/31` has 2 addresses and 2 usable hosts under RFC 3021; `/32` is a single host address.
5. 500 hosts needs 512 addresses, so `/23` is the smallest standard option. A `/23` contains 512 addresses and 510 usable hosts; the two reserved addresses are the network and broadcast addresses.
6. `10.20.128.0/19`. The two `/20` blocks cover third-octet values 128–159, which is a 32-address-aligned range, so the prefix shortens by one bit.
7. Time to Live, TTL. It is decremented by each router; a packet reaching zero is discarded and an ICMP Time Exceeded message is generated.
8. DF means “Don’t Fragment”; MF means “More Fragments.” DF forbids fragmentation on the path, while MF marks a fragment that is not the last one.
9. The first fragment carries 1,480 data bytes at offset 0, the second 1,480 bytes at offset 185, and the third 1,020 bytes at offset 370. Offsets are in 8-byte units.
10. The header checksum covers the header, including TTL, and TTL is decremented at every hop. The checksum must be recomputed, or incrementally updated, after each decrement.

Scoring guide:

- 0–3 correct: start at Tier 0 and do every exercise.
- 4–6 correct: skim Tier 0, then start at Tier 1.
- 7–8 correct: start at Tier 1, but do the Tier 2 VLSM and summarization labs slowly.
- 9–10 correct: start at Tier 2; use Tier 0–1 as a reference and focus on the design, automation, and RFC sections.

### 0.8 Conventions used in this document

- **Prefix notation:** `/24` means a 24-bit network mask. A prefix is always written with a network address and a slash, for example `10.20.4.0/22`.
- **Block size:** the number of addresses in a prefix, equal to `2^(32 - prefix_length)`.
- **Usable hosts:** for prefixes /1 through /30, `2^h - 2`, where `h = 32 - prefix_length`. For /31, two addresses are usable for point-to-point links under RFC 3021. For /32, one address is a host route.
- **Aligned:** a block is aligned if its network address is a multiple of its block size. `10.20.4.0/22` is aligned because the third octet, 4, is a multiple of 4. `10.20.6.0/22` is not aligned; the correct network for that address range is `10.20.4.0/22`.
- **Summary route:** a shorter prefix that covers a set of more-specific prefixes.
- **LPM:** longest prefix match, the rule routers use to choose the most specific route.
- **RIB:** Routing Information Base, the control-plane routing table.
- **FIB:** Forwarding Information Base, the data-plane table derived from the RIB.
- **Black hole:** a route that attracts traffic but has no working path to the destination, so packets are silently dropped.
- **Discard route:** a route pointing to a null interface, used to prevent loops and to make summaries fail closed.
- **Northbound:** toward a controller or orchestration API. **Southbound:** toward a device’s configuration or data plane.

### 0.9 Safety and production rules

Subnetting is not dangerous in a notebook. It is dangerous in production. Adopt these rules from day one:

1. Never allocate from a production block without checking the IPAM source of truth and the live routing table.
2. Never assume a free range is free because a ping fails. Firewalls, ACLs, and silent hosts lie.
3. Never summarize across a region, security zone, or failure domain unless you have explicitly modeled the consequences.
4. Never change a mask on a live interface without a rollback plan and an out-of-band path.
5. Never use a subnet range that overlaps a remote site, a VPN pool, a cloud VPC, or a container network. Overlap is the most expensive mistake in networking because it forces NAT and breaks end-to-end addressing.
6. Document the network address, mask, gateway, DHCP scope, VLAN ID, VRF, site, owner, and purpose for every allocation.
7. Prefer automation with validation over manual allocation, but never automate an unvalidated model.

---

# TIER 0 — ABSOLUTE BEGINNER

## 1. What an IPv4 address actually is

An IPv4 address is a 32-bit number. That is the whole definition. Everything else is a convention layered on top:

- It is written as four decimal octets separated by dots because humans read decimal more easily than 32 binary digits.
- It is divided into a network portion and a host portion by a mask because routers need to make forwarding decisions without storing every individual host.
- It is hierarchical because hierarchy makes routing scale; a router can know one route to a whole region instead of one route to every desk.

The 32 bits are grouped into four octets of 8 bits. Each octet ranges from 0 to 255. The dotted-decimal form `192.168.10.25` is therefore a compact notation for:

```text
11000000 10101000 00001010 00011001
```

Do not treat the dots as mathematical operators. The dots are punctuation. The number is a single 32-bit integer. `192.168.10.25` is `3232238105` in decimal, but humans almost never use the integer form. The dotted form is easier to scan and aligns with the octet boundaries used by masks.

### 1.1 The address as a coordinate

A useful beginner model is a postal address:

- The **network prefix** is the street and city. It tells the postal system which sorting centre handles the mail.
- The **host portion** is the house number. It identifies the specific destination within that street.
- The **mask** tells you how many leading bits are the street and how many trailing bits are the house number.
- The **default gateway** is the local post office: if the destination is not on your street, you hand the packet to the gateway.

This model breaks down in important ways, which is why you must eventually replace it with the binary model. A subnet is not a physical street; it is a set of addresses that share a prefix. Two hosts can be on the same switch and still be in different subnets. Two hosts can be in different buildings and be in the same subnet via a Layer 2 extension. The binary model is the truth; the postal model is only a temporary scaffold.

### 1.2 Network, host, and the mask

A mask is a 32-bit number consisting of a contiguous run of 1s followed by a contiguous run of 0s. The 1s identify the network bits; the 0s identify the host bits. The prefix length is the number of 1s.

| Prefix | Mask in dotted decimal | Binary mask (last octet shown where useful) | Block size |
|---|---|---|---|
| /8 | 255.0.0.0 | `11111111.00000000.00000000.00000000` | 16,777,216 |
| /16 | 255.255.0.0 | `11111111.11111111.00000000.00000000` | 65,536 |
| /24 | 255.255.255.0 | `11111111.11111111.11111111.00000000` | 256 |
| /25 | 255.255.255.128 | last octet `10000000` | 128 |
| /26 | 255.255.255.192 | last octet `11000000` | 64 |
| /27 | 255.255.255.224 | last octet `11100000` | 32 |
| /28 | 255.255.255.240 | last octet `11110000` | 16 |
| /29 | 255.255.255.248 | last octet `11111000` | 8 |
| /30 | 255.255.255.252 | last octet `11111100` | 4 |
| /31 | 255.255.255.254 | last octet `11111110` | 2 |
| /32 | 255.255.255.255 | last octet `11111111` | 1 |

A mask is not an address. It is a pattern used with bitwise AND. The network address is `address AND mask`. The host portion is `address AND NOT mask`. This is worth internalizing now because every shortcut later is derived from it.

### 1.3 Why the mask must be contiguous

A non-contiguous mask such as `255.0.255.0` would create a network where the “network bits” are split around host bits. Routers and longest-prefix-match algorithms assume a single prefix length. Modern routing protocols and hardware do not support arbitrary bitmask matching in the forwarding plane; they support prefixes. Some ACL wildcard masks are non-contiguous, and that is a different mechanism. For interface addressing and routing, the mask is contiguous.

### 1.4 The two reserved addresses

In a traditional subnet with at least two host bits:

- The **network address** has all host bits set to 0. It identifies the subnet itself and is not assigned to a host.
- The **broadcast address** has all host bits set to 1. It reaches every host in the subnet and is not assigned to a host.

This is why a `/24` has 256 addresses but 254 usable host addresses. A `/30` has 4 addresses and 2 usable hosts. A `/31` is a special case for point-to-point links: RFC 3021 allows both addresses to be used because there is no need for a network or broadcast address on a point-to-point link. A `/32` is a single host route, commonly used for loopbacks and anycast services.

### 1.5 Address classes are history, not design

You will see references to Class A, B, C, D, and E. They are historical:

- Class A: first bit 0, `/8` default, first octet 1–126.
- Class B: first bits 10, `/16` default, first octet 128–191.
- Class C: first bits 110, `/24` default, first octet 192–223.
- Class D: first bits 1110, multicast, 224–239.
- Class E: first bits 1111, reserved/experimental, 240–255.

Modern design uses CIDR, which ignores classes and allows any prefix length. The class system matters for exam questions, legacy protocol behaviour, and understanding why early networks wasted enormous amounts of address space. Do not design a new network around classes.

### 1.6 Public, private, and special-purpose addresses

| Range | Name | Routable on the public Internet? | Typical use |
|---|---|---|---|
| 10.0.0.0/8 | RFC 1918 private | No | Enterprise, home, labs |
| 172.16.0.0/12 | RFC 1918 private | No | Enterprise, cloud, labs |
| 192.168.0.0/16 | RFC 1918 private | No | Home, small office, labs |
| 100.64.0.0/10 | RFC 6598 shared address space | No | Carrier-grade NAT, some cloud |
| 127.0.0.0/8 | Loopback | No | Local host testing |
| 169.254.0.0/16 | Link-local | No | APIPA, point-to-point discovery |
| 192.0.2.0/24 | TEST-NET-1 | No | Documentation and examples |
| 198.51.100.0/24 | TEST-NET-2 | No | Documentation and examples |
| 203.0.113.0/24 | TEST-NET-3 | No | Documentation and examples |
| 198.18.0.0/15 | Benchmarking | No | Network device testing |
| 224.0.0.0/4 | Multicast | Not unicast-routable | Streaming, routing protocols, discovery |
| 240.0.0.0/4 | Reserved | No | Reserved, except 255.255.255.255 broadcast |

Use documentation ranges in every diagram, lab, and exam answer unless the exercise explicitly gives you a private range. It prevents accidental copying of a real address into a production plan.

### 1.7 The default gateway and the local/remote decision

A host compares the destination address with its own address and mask. If the destination is in the same subnet, the host sends the frame directly to the destination’s MAC address (after ARP resolution). If the destination is outside the subnet, the host sends the frame to the default gateway’s MAC address. The IP packet still carries the final destination IP; only the Layer 2 destination changes.

This is the first place where subnetting becomes operational: a wrong mask makes a host believe a remote destination is local, so it ARPs for an address that is not on the link, and the packet dies. A wrong gateway makes every remote destination unreachable. A wrong VLAN assignment makes two hosts in the same subnet unable to communicate at Layer 2. You will revisit these failures in the troubleshooting tier.

```mermaid
flowchart TD
    A["Host has packet for destination D"] --> B{"D AND local mask<br/>equals local network?"}
    B -- Yes --> C["Destination is local:<br/>ARP for D, send frame directly"]
    B -- No --> D["Destination is remote:<br/>ARP for default gateway"]
    D --> E["Send frame to gateway MAC<br/>IP destination remains D"]
    C --> F["Delivery on local segment"]
    E --> G["Router forwards toward D"]
    F --> H["Receiver processes packet"]
    G --> H
```

### 1.8 Your first binary octet

Binary is base 2. Each bit position has a weight that doubles from right to left:

| Bit position | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|
| Weight | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

To convert `10101100` to decimal, add the weights where the bit is 1:

`128 + 32 + 8 + 4 = 172`.

To convert `172` to binary, subtract the largest weight that fits, then repeat:

- 172 − 128 = 44
- 44 − 32 = 12
- 12 − 8 = 4
- 4 − 4 = 0
- Bits set at 128, 32, 8, and 4: `10101100`.

This is the only algorithm you need for the rest of your career. Everything else is speed and pattern recognition.

### 1.9 Checkpoint 0

Before moving on, you should be able to do the following without looking at a table:

- Write the weights 128 through 1 from memory.
- Convert `192`, `168`, `255`, `0`, `10`, and `172` to binary.
- Explain the difference between a network address and a broadcast address.
- Explain why a `/24` has 254 usable hosts.
- Explain why `/31` is useful and why `/32` is a host route.
- Given `192.168.1.0/24`, identify the network, broadcast, first host, and last host.

If you cannot do these, repeat this section with fresh examples. The rest of the document assumes this fluency.

---

## 2. Binary and prefix-length conversion

This section turns the beginner algorithm into a fast, reliable skill. The goal is not to become a human calculator for its own sake. The goal is to free working memory so that you can think about design while your hands handle the arithmetic.

### 2.1 Positional notation and the powers of two

A binary number is a sum of powers of two:

`b31 × 2^31 + b30 × 2^30 + ... + b0 × 2^0`

For an octet, only `2^7` through `2^0` matter. For a 32-bit address, the full range matters because prefixes shorter than /24 cross octet boundaries.

| Power | Value | Power | Value | Power | Value |
|---|---|---|---|---|---|
| 2^0 | 1 | 2^8 | 256 | 2^16 | 65,536 |
| 2^1 | 2 | 2^9 | 512 | 2^17 | 131,072 |
| 2^2 | 4 | 2^10 | 1,024 | 2^18 | 262,144 |
| 2^3 | 8 | 2^11 | 2,048 | 2^19 | 524,288 |
| 2^4 | 16 | 2^12 | 4,096 | 2^20 | 1,048,576 |
| 2^5 | 32 | 2^13 | 8,192 | 2^21 | 2,097,152 |
| 2^6 | 64 | 2^14 | 16,384 | 2^22 | 4,194,304 |
| 2^7 | 128 | 2^15 | 32,768 | 2^23 | 8,388,608 |
| 2^24 | 16,777,216 | 2^25 | 33,554,432 | 2^26 | 67,108,864 |
| 2^27 | 134,217,728 | 2^28 | 268,435,456 | 2^29 | 536,870,912 |
| 2^30 | 1,073,741,824 | 2^31 | 2,147,483,648 | 2^32 | 4,294,967,296 |

The last row is useful for understanding the entire IPv4 space: 4.29 billion addresses, minus reserved and unusable space. The exhaustion of this space is the reason NAT, CGNAT, and IPv6 exist.

### 2.2 The subtraction method, formalized

To convert a decimal octet `n` to binary:

1. Start with an empty 8-bit result and a remainder `r = n`.
2. For each weight from 128 down to 1:
   - If `r >= weight`, set that bit to 1 and subtract the weight.
   - Otherwise set the bit to 0.
3. Stop when `r = 0`; remaining bits are 0.

This works for any integer. For a full 32-bit address, apply it to each octet independently, then concatenate. The octet boundaries are a human convenience; the mask can cross them.

### 2.3 The division method

The subtraction method is fast for octets. The division method is useful for verifying or for programming:

1. Divide `n` by 2; record the remainder.
2. Repeat with the quotient until the quotient is 0.
3. Read the remainders from last to first.

Example: 172.

- 172 ÷ 2 = 86 remainder 0
- 86 ÷ 2 = 43 remainder 0
- 43 ÷ 2 = 21 remainder 1
- 21 ÷ 2 = 10 remainder 1
- 10 ÷ 2 = 5 remainder 0
- 5 ÷ 2 = 2 remainder 1
- 2 ÷ 2 = 1 remainder 0
- 1 ÷ 2 = 0 remainder 1

Read bottom to top: `10101100`. Correct.

### 2.4 Binary to decimal, decimal to binary: worked set

| Decimal | Binary | Verification |
|---|---|---|
| 0 | 00000000 | No bits set |
| 1 | 00000001 | 2^0 |
| 10 | 00001010 | 8 + 2 |
| 16 | 00010000 | 2^4 |
| 32 | 00100000 | 2^5 |
| 34 | 00100010 | 32 + 2 |
| 64 | 01000000 | 2^6 |
| 77 | 01001101 | 64 + 8 + 4 + 1 |
| 128 | 10000000 | 2^7 |
| 168 | 10101000 | 128 + 32 + 8 |
| 172 | 10101100 | 128 + 32 + 8 + 4 |
| 192 | 11000000 | 128 + 64 |
| 200 | 11001000 | 128 + 64 + 8 |
| 224 | 11100000 | 128 + 64 + 32 |
| 240 | 11110000 | 128 + 64 + 32 + 16 |
| 248 | 11111000 | 128 + 64 + 32 + 16 + 8 |
| 252 | 11111100 | 128 + 64 + 32 + 16 + 8 + 4 |
| 254 | 11111110 | All except 1 |
| 255 | 11111111 | All bits |

Notice the mask patterns: 128, 192, 224, 240, 248, 252, 254, 255. These eight values are the only possible values for the “interesting” octet of a contiguous mask. Memorize them as a sequence:

`128, 192, 224, 240, 248, 252, 254, 255`

Each step adds the next lower power of two: +64, +32, +16, +8, +4, +2, +1. This is why the mask table is easy to reconstruct even if you forget it.

### 2.5 Prefix length to mask

A prefix length `/p` means the first `p` bits are 1 and the remaining `32 − p` bits are 0. To write the mask:

- If `p <= 8`: the first octet is the mask pattern for `p`, and the rest are 0.
- If `8 < p <= 16`: the first octet is 255, the second is the pattern for `p − 8`, the rest are 0.
- If `16 < p <= 24`: the first two octets are 255, the third is the pattern for `p − 16`, the last is 0.
- If `24 < p <= 32`: the first three octets are 255, the last is the pattern for `p − 24`.

Examples:

- `/12` → first octet 255, second octet pattern for 4 bits = 240, so `255.240.0.0`.
- `/18` → first two octets 255, third octet pattern for 2 bits = 192, so `255.255.192.0`.
- `/22` → first three octets 255, last octet pattern for 6 bits = 252, so `255.255.252.0`.
- `/26` → last octet pattern for 2 bits = 192, so `255.255.255.192`.
- `/30` → last octet pattern for 6 bits = 252, so `255.255.255.252`.

### 2.6 Mask to prefix length

Count the 1s. For a contiguous mask, you can also use the octet patterns:

- 255 contributes 8.
- 0 contributes 0.
- Any other valid octet contributes the number of leading 1s in its 8-bit pattern.

Example: `255.255.248.0` → 8 + 8 + 5 + 0 = `/21`. The third octet 248 is `11111000`, five 1s.

Example: `255.255.255.224` → 8 + 8 + 8 + 3 = `/27`.

### 2.7 The block-size formula

For a prefix `/p`, the block size is `2^(32 − p)`. Equivalently, the number of host bits is `h = 32 − p`, and the block size is `2^h`.

| Prefix | Host bits | Block size | Usable hosts (traditional) |
|---|---|---|---|
| /0 | 32 | 4,294,967,296 | 4,294,967,294 |
| /8 | 24 | 16,777,216 | 16,777,214 |
| /16 | 16 | 65,536 | 65,534 |
| /20 | 12 | 4,096 | 4,094 |
| /21 | 11 | 2,048 | 2,046 |
| /22 | 10 | 1,024 | 1,022 |
| /23 | 9 | 512 | 510 |
| /24 | 8 | 256 | 254 |
| /25 | 7 | 128 | 126 |
| /26 | 6 | 64 | 62 |
| /27 | 5 | 32 | 30 |
| /28 | 4 | 16 | 14 |
| /29 | 3 | 8 | 6 |
| /30 | 2 | 4 | 2 |
| /31 | 1 | 2 | 2 (RFC 3021) |
| /32 | 0 | 1 | 1 (host route) |

The formula `2^h − 2` is the traditional host count. For /31 and /32, special rules apply. For /0, the “network” and “broadcast” addresses are theoretical, but nobody assigns a /0 to a host interface; it is the default route.

### 2.8 The “interesting octet” and the magic number

When the prefix is between /24 and /32, only the last octet changes. The block size is `256 − mask_last_octet`. This is the “magic number” method:

- `/25` → 256 − 128 = 128.
- `/26` → 256 − 192 = 64.
- `/27` → 256 − 224 = 32.
- `/28` → 256 − 240 = 16.
- `/29` → 256 − 248 = 8.
- `/30` → 256 − 252 = 4.

For prefixes shorter than /24, the block size spans multiple octets. Use `2^(32 − p)` instead of trying to force a single-octet magic number. For example, `/22` has a block size of 1,024, which is four /24s; the third octet advances by 4. `/20` has a block size of 4,096, which is sixteen /24s; the third octet advances by 16. `/18` advances the third octet by 64. `/16` advances the second octet by 1.

### 2.9 Hexadecimal and why it appears

Network engineers encounter hexadecimal in MAC addresses, IPv6, DSCP values, MPLS labels, and packet captures. Hex is base 16, using digits 0–9 and A–F. Each hex digit represents 4 bits, so two hex digits represent one octet.

| Hex | Binary | Decimal |
|---|---|---|
| 0 | 0000 | 0 |
| 1 | 0001 | 1 |
| 2 | 0010 | 2 |
| 3 | 0011 | 3 |
| 4 | 0100 | 4 |
| 5 | 0101 | 5 |
| 6 | 0110 | 6 |
| 7 | 0111 | 7 |
| 8 | 1000 | 8 |
| 9 | 1001 | 9 |
| A | 1010 | 10 |
| B | 1011 | 11 |
| C | 1100 | 12 |
| D | 1101 | 13 |
| E | 1110 | 14 |
| F | 1111 | 15 |

Examples:

- `AC` = 1010 1100 = 172.
- `10` = 0001 0000 = 16.
- `22` = 0010 0010 = 34.
- `4D` = 0100 1101 = 77.
- `C0.A8.0A.19` = 192.168.10.25.

The IPv4 header is often shown in hex in packet captures. For example, `45 00 00 3C` means version 4, IHL 5, DSCP 0, ECN 0, total length 60 bytes. You will decode this in Tier 2.

### 2.10 Bitwise operations you must know

Three operations explain almost all subnetting:

- **AND:** result bit is 1 only if both bits are 1. Used to find the network address: `address AND mask`.
- **OR:** result bit is 1 if either bit is 1. Used to combine flags or calculate wildcard masks in some contexts.
- **XOR:** result bit is 1 if the bits differ. Used to find the common prefix between two addresses: `a XOR b`, then count leading zeros.

Example: network address of `10.20.6.77/22`.

- Mask `/22` = `255.255.252.0` = `11111111.11111111.11111100.00000000`.
- Address third octet 6 = `00000110`.
- 6 AND 252: `00000110 AND 11111100 = 00000100` = 4.
- Network = `10.20.4.0`. The host bits are preserved only where the mask has 0s; the network bits are forced to the address’s network value.

Example: common prefix of `10.20.128.0` and `10.20.159.255`.

- Third octet 128 = `10000000`, 159 = `10011111`.
- XOR = `00011111`. The first differing bit is the fourth bit of the third octet (counting from 1), so the common prefix is 8 + 8 + 3 = `/19`.
- Common prefix = `10.20.128.0/19`.

XOR is the formal basis of the “smallest enclosing prefix” algorithm you will use for summarization.

### 2.11 Conversion speed drills

Do these in your head or on paper. The answer key follows.

1. `11000000` = ?
2. `10101000` = ?
3. `11111100` = ?
4. `00110011` = ?
5. 240 = ?
6. 129 = ?
7. 63 = ?
8. 200 = ?
9. `/21` = which mask?
10. `/13` = which mask?
11. `255.255.255.248` = which prefix?
12. `255.255.128.0` = which prefix?
13. Block size of `/27`?
14. Block size of `/19`?
15. Usable hosts in `/29`?
16. Usable hosts in `/22`?
17. What is the network of `10.1.2.3/16`?
18. What is the broadcast of `10.1.2.3/16`?
19. What is the network of `172.31.200.10/20`?
20. What is the broadcast of `172.31.200.10/20`?

### 2.12 Conversion drill answer key

1. 192.
2. 168.
3. 252.
4. 51.
5. 11110000.
6. 10000001.
7. 00111111.
8. 11001000.
9. 255.255.248.0.
10. 255.248.0.0.
11. `/29`.
12. `/17`.
13. 32 addresses.
14. 8,192 addresses.
15. 6 usable hosts.
16. 1,022 usable hosts.
17. `10.1.0.0`.
18. `10.1.255.255`.
19. `/20` has a block size of 16 in the third octet; 200 is a multiple of 8 but not 16, so the block starts at 192: `172.31.192.0`.
20. `172.31.207.255`.

If you missed more than three, repeat the drill tomorrow and again in three days. The goal is automaticity, not a one-time performance.

```mermaid
flowchart TD
    A["Decimal octet n"] --> B{"n >= 128?"}
    B -- Yes --> C["Set bit 128<br/>n = n - 128"]
    B -- No --> D["Bit 128 = 0"]
    C --> E{"n >= 64?"}
    D --> E
    E -- Yes --> F["Set bit 64<br/>n = n - 64"]
    E -- No --> G["Bit 64 = 0"]
    F --> H{"Continue with 32, 16, 8, 4, 2, 1"}
    G --> H
    H --> I["Concatenate 8 bits"]
    I --> J["Verify by summing weights"]
```

### 2.13 Common binary mistakes

- **Reversing bit order.** The leftmost bit is 128, not 1. Write the weights above the bits until it becomes automatic.
- **Forgetting a carry across octets.** `10.20.255.255 + 1` is `10.21.0.0`, not `10.20.255.256`. IPv4 arithmetic is 32-bit, not four independent 8-bit counters, even though dotted notation makes it look otherwise.
- **Treating the prefix as a mask length in bytes.** `/20` is 20 bits, not 20 bytes. The mask is 2.5 octets.
- **Assuming a mask octet can be any value.** Only 0, 128, 192, 224, 240, 248, 252, 254, and 255 are valid for a contiguous mask.
- **Confusing block size with usable hosts.** A `/24` block is 256 addresses; usable hosts are 254.
- **Forgetting the network and broadcast addresses.** A `/30` has two usable addresses, not four.

### 2.14 Gate 0–1

You may move to Tier 1 when you can:

- Convert any octet in under five seconds with better than 95% accuracy.
- Write the mask for any prefix /8–/32 from memory or by reconstruction.
- Calculate block size and usable hosts for any prefix.
- Explain why the mask must be contiguous.
- Pass the 20-question drill with at least 18 correct.

---
# TIER 1 — NOVICE: SUBNETTING WITH CONFIDENCE

## 3. Subnetting from first principles

Subnetting is the act of dividing a larger address block into smaller prefixes. It exists for four reasons:

1. **Containment:** keep broadcast traffic and failures inside a smaller domain.
2. **Policy:** apply ACLs, QoS, NAT, and security zones at boundaries.
3. **Routing:** advertise a small number of aggregate prefixes instead of millions of host routes.
4. **Address efficiency:** allocate only the addresses a segment needs, especially under VLSM.

A subnet is not a physical object. It is a set of addresses that share a prefix. The prefix defines the boundary. Everything else — VLANs, gateways, DHCP scopes, ACLs — is an operational consequence of that boundary.

### 3.1 The four questions

For any address and prefix, you must be able to answer four questions instantly:

1. What is the **network address**?
2. What is the **broadcast address**?
3. What is the **usable host range**?
4. How many **usable hosts** does the prefix support?

A fifth question appears in design work:

5. What is the **next aligned block** after this one?

### 3.2 The block-size algorithm

This is the single most useful subnetting algorithm. It works for every prefix from /0 to /32 if you handle the octet boundaries correctly.

1. Let `h = 32 − p` and `block = 2^h`.
2. Identify the **interesting octet**: the octet containing the last network bit. For `p` not a multiple of 8, it is `ceil(p / 8)`, with a per-octet block size of `2^(8 − (p mod 8))`. For `p` a multiple of 8, the last network bit is the final bit of octet `p / 8`; the per-octet block size is 1, which means that octet is unchanged and the boundary falls between octets.
3. Take the address octet at that position, divide by the block size, discard the remainder, and multiply back. That is the network’s value in that octet.
4. Set all octets to the right of the interesting octet to 0.
5. The broadcast address is the network address plus `block − 1` at the interesting octet, with all octets to the right set to 255.
6. The first usable host is the network address plus 1, except for /31 and /32.
7. The last usable host is the broadcast address minus 1, except for /31 and /32.

This algorithm is equivalent to the bitwise AND, but it is much faster for humans because it works in decimal at a single octet.

```mermaid
flowchart TD
    A["Input: address A and prefix p"] --> B["h = 32 - p<br/>block = 2^h"]
    B --> C["Locate interesting octet<br/>where the last network bit lives"]
    C --> D["Divide that octet by block<br/>discard remainder"]
    D --> E["Multiply back:<br/>aligned network octet"]
    E --> F["Set lower octets to 0<br/>network address"]
    F --> G["Network octet + block - 1<br/>lower octets = 255<br/>broadcast address"]
    G --> H["First host = network + 1<br/>Last host = broadcast - 1"]
    H --> I{"Prefix is /31 or /32?"}
    I -- Yes --> J["Apply RFC 3021 or host-route rules<br/>no traditional network/broadcast"]
    I -- No --> K["Standard usable range"]
```

### 3.3 Worked example: 172.16.34.77/22

- Prefix `/22` → `h = 10` → block = 1,024 addresses.
- The mask is `255.255.252.0`. The interesting octet is the third octet, with a per-octet block size of 4 (because 1,024 addresses = four /24s).
- Third octet 34 ÷ 4 = 8 remainder 2. Discard remainder, multiply: 8 × 4 = 32.
- Network: `172.16.32.0`.
- Broadcast: third octet 32 + 4 − 1 = 35, last octet 255 → `172.16.35.255`.
- First host: `172.16.32.1`.
- Last host: `172.16.35.254`.
- Usable hosts: 1,024 − 2 = 1,022.

Verification by AND:

- 34 = `00100010`.
- 252 = `11111100`.
- AND = `00100000` = 32.
- 77 = `01001101`; mask last octet 0, so host bits remain. Network third octet 32, last octet 0.

### 3.4 Worked example: 10.20.6.77/22 (non-aligned input)

This is the same prefix, but the input address is not itself a network address. That is normal.

- Third octet 6 ÷ 4 = 1 remainder 2 → network third octet 4.
- Network: `10.20.4.0`.
- Broadcast: third octet 4 + 4 − 1 = 7, last octet 255 → `10.20.7.255`.
- Range: `10.20.4.1` to `10.20.7.254`.
- `10.20.6.77` is a host inside this block.

This example is important because beginners often assume the network address is always the address they started with with the last octet zeroed. It is not. The boundary depends on the prefix, not on the dotted-decimal appearance.

### 3.5 Worked example: 192.168.200.130/26

- `/26` → block 64 in the last octet.
- 130 ÷ 64 = 2 remainder 2 → 2 × 64 = 128.
- Network: `192.168.200.128`.
- Broadcast: 128 + 64 − 1 = 191 → `192.168.200.191`.
- Range: `.129` to `.190`.
- Usable hosts: 62.

The four /26 blocks in `192.168.200.0/24` are:

| Block | Network | Broadcast | Usable range |
|---|---|---|---|
| 1 | 192.168.200.0 | 192.168.200.63 | .1–.62 |
| 2 | 192.168.200.64 | 192.168.200.127 | .65–.126 |
| 3 | 192.168.200.128 | 192.168.200.191 | .129–.190 |
| 4 | 192.168.200.192 | 192.168.200.255 | .193–.254 |

### 3.6 Worked example: 10.20.7.190/25

- `/25` → block 128 in the last octet.
- 190 ÷ 128 = 1 → 128.
- Network: `10.20.7.128`.
- Broadcast: `10.20.7.255`.
- Range: `10.20.7.129`–`10.20.7.254`.
- Usable hosts: 126.

### 3.7 Worked example: 203.0.113.200/29

- `/29` → block 8.
- 200 ÷ 8 = 25 exactly → 200.
- Network: `203.0.113.200`.
- Broadcast: 200 + 8 − 1 = 207 → `203.0.113.207`.
- Range: `.201`–`.206`.
- Usable hosts: 6.

The address is exactly the network address. That is legal as an input to the calculation, but you would not assign it to a host.

### 3.8 Worked example: 10.10.10.10/12

- `/12` → block 1,048,576 addresses, which is sixteen /16s.
- The interesting octet is the second octet. Per-octet block size is 16.
- 10 ÷ 16 = 0 remainder 10 → network second octet 0.
- Network: `10.0.0.0`.
- Broadcast: second octet 0 + 16 − 1 = 15, lower octets 255 → `10.15.255.255`.
- Range: `10.0.0.1`–`10.15.255.254`.
- Usable hosts: 1,048,574.

This is a case where the address looks like it belongs to `10.10.0.0/16`, but the `/12` boundary is much larger. Prefix length overrides the visual pattern.

### 3.9 Worked example: 172.31.200.10/20

- `/20` → block 4,096 addresses = sixteen /24s.
- Interesting octet is the third octet. Per-octet block size is 16.
- 200 ÷ 16 = 12 remainder 8 → 12 × 16 = 192.
- Network: `172.31.192.0`.
- Broadcast: third octet 192 + 16 − 1 = 207, last octet 255 → `172.31.207.255`.
- Range: `172.31.192.1`–`172.31.207.254`.
- Usable hosts: 4,094.

### 3.10 Worked example: 10.20.159.254/19

- `/19` → block 8,192 addresses = thirty-two /24s.
- Interesting octet is the third octet. Per-octet block size is 32.
- 159 ÷ 32 = 4 remainder 31 → 4 × 32 = 128.
- Network: `10.20.128.0`.
- Broadcast: third octet 128 + 32 − 1 = 159, last octet 255 → `10.20.159.255`.
- Range: `10.20.128.1`–`10.20.159.254`.
- Usable hosts: 8,190.

Notice that `10.20.159.254` is the last usable host in a `/19`. It is not the broadcast address. This distinction matters in firewall rules and monitoring.

### 3.11 Crossing octet boundaries

When the prefix is shorter than /24, the block size is larger than 256 and spans multiple third-octet values. The same algorithm works, but you must carry into the second octet if the third octet overflows.

Example: `10.20.250.10/21`.

- `/21` → block 2,048 addresses = eight /24s.
- Per-octet block size in the third octet is 8.
- 250 ÷ 8 = 31 remainder 2 → 31 × 8 = 248.
- Network: `10.20.248.0`.
- Broadcast: third octet 248 + 8 − 1 = 255, last octet 255 → `10.20.255.255`.
- No carry beyond the third octet because 248 + 8 = 256, which ends exactly at the boundary.

Example: `10.20.252.10/20`.

- `/20` → per-octet block 16.
- 252 ÷ 16 = 15 remainder 12 → 15 × 16 = 240.
- Network: `10.20.240.0`.
- Broadcast: 240 + 16 − 1 = 255 → `10.20.255.255`.
- Again no carry; the block ends at the /16 boundary.

Example where a carry occurs: `10.20.250.10/18`.

- `/18` → per-octet block 64.
- 250 ÷ 64 = 3 remainder 58 → 3 × 64 = 192.
- Network: `10.20.192.0`.
- Broadcast: third octet 192 + 64 − 1 = 255, last octet 255 → `10.20.255.255`. Still no carry because the block ends at the /16 boundary.

To see a block that ends at the boundary without carrying, start in a lower third-octet value: `10.20.200.10/17`.

- `/17` has 15 host bits, a block of 32,768 addresses, which is 128 /24s. The interesting octet is the third octet, with a per-octet block size of 128.
- 200 ÷ 128 = 1 remainder 72 → 1 × 128 = 128.
- Network: `10.20.128.0`.
- Broadcast: third octet 128 + 128 − 1 = 255 → `10.20.255.255`.
- `/17` blocks in `10.20.0.0/16` are `10.20.0.0/17` and `10.20.128.0/17`.

For a true carry, use a prefix shorter than /16: `10.20.200.10/15`.

- `/15` has 17 host bits, block 131,072 addresses = 2 /16s.
- The interesting octet is the second octet, per-octet block size 2.
- 20 ÷ 2 = 10 → 20 exactly; network second octet 20.
- Network: `10.20.0.0`.
- Broadcast: second octet 20 + 2 − 1 = 21, lower octets 255 → `10.21.255.255`.
- The block spans `10.20.0.0` through `10.21.255.255`.

The carry is handled by treating the 32-bit number as a whole. The octet method is a convenience; when in doubt, convert to a 32-bit integer and add the block size.

### 3.12 Reverse subnetting: choosing a prefix from a host requirement

The rule: for `H` usable hosts, find the smallest `h` such that `2^h − 2 >= H`, then `p = 32 − h`. For /31 and /32, use the special cases.

Equivalently, find the smallest power of two greater than or equal to `H + 2` (because you need two reserved addresses), then take its exponent.

| Required usable hosts | Smallest block | Prefix | Waste (addresses) |
|---|---|---|---|
| 1 | 4 | /30 | 3 (or /32 for a host route) |
| 2 | 4 | /30 | 2 (or /31 with zero waste) |
| 3–6 | 8 | /29 | 2–5 |
| 7–14 | 16 | /28 | 2–9 |
| 15–30 | 32 | /27 | 2–17 |
| 31–62 | 64 | /26 | 2–33 |
| 63–126 | 128 | /25 | 2–65 |
| 127–254 | 256 | /24 | 2–129 |
| 255–510 | 512 | /23 | 2–257 |
| 511–1,022 | 1,024 | /22 | 2–513 |
| 1,023–2,046 | 2,048 | /21 | 2–1,025 |
| 2,047–4,094 | 4,096 | /20 | 2–2,047 |
| 4,095–8,190 | 8,192 | /19 | 2–4,095 |
| 8,191–16,382 | 16,384 | /18 | 2–8,191 |
| 16,383–32,766 | 32,768 | /17 | 2–16,383 |
| 32,767–65,534 | 65,536 | /16 | 2–32,767 |

The waste column is why capacity planning matters. Allocating a /24 for 20 hosts wastes 234 addresses. At enterprise scale, that waste compounds into exhausted private space and unnecessary NAT.

### 3.13 Reverse subnetting worked examples

**Requirement: 500 hosts.** 500 + 2 = 502. The smallest power of two ≥ 502 is 512, so `h = 9`, `p = 23`. A `/23` gives 510 usable hosts. A `/24` gives only 254, so it is too small.

**Requirement: 1,000 hosts.** 1,000 + 2 = 1,002. The next power of two is 1,024, so `h = 10`, `p = 22`. A `/22` gives 1,022 usable hosts.

**Requirement: 2 hosts.** Traditional answer: `/30` (4 addresses, 2 usable). Modern point-to-point answer: `/31` (2 addresses, both usable, RFC 3021). Use `/31` where the platform and routing protocol support it; use `/30` for compatibility with older gear or when you need a network/broadcast model.

**Requirement: 1 host.** `/32` host route. This is common for loopbacks, anycast VIPs, and router IDs. Do not use a /32 on a broadcast segment; it has no address space for neighbors.

**Requirement: 250 hosts.** 250 + 2 = 252. The next power of two is 256, so `/24` gives 254 usable hosts. A `/25` gives only 126, so `/24` is correct.

### 3.14 The /31 and /32 edge cases

**/31 (RFC 3021).** A /31 has two addresses, and both are usable on a point-to-point link. There is no network or broadcast address in the traditional sense. The two endpoints can use `.0` and `.1`. This is efficient for WAN links, tunnel endpoints, and routed point-to-point links. Caveats:

- Some older devices and routing protocols do not support /31.
- Subnet calculators that assume `2^h − 2` will report zero usable hosts; that is wrong for RFC 3021.
- A /31 cannot support a broadcast segment with more than two endpoints.
- Some cloud providers reserve addresses even in small subnets; check the provider’s rules.

**/32.** A /32 is a single address. It is used for:

- Loopback interfaces, which are always reachable as long as the router is up.
- Router IDs in OSPF and BGP.
- Anycast services, where the same /32 is advertised from multiple locations.
- Host routes injected for traffic engineering, security, or migration.
- Cloud load-balancer VIPs and API endpoints.

A /32 on an Ethernet interface can work in some designs, but it usually requires a separate mechanism to reach neighbors (proxy ARP, static routes, or a point-to-point overlay). Do not assume it behaves like a normal LAN prefix.

### 3.15 /30 versus /31 versus /32 decision

```mermaid
flowchart TD
    A["Need an address block"] --> B{"How many endpoints?"}
    B -->|"One endpoint / loopback / VIP"| C["/32 host route"]
    B -->|"Two endpoints, point-to-point"| D{"Platform and protocol support /31?"}
    D -- Yes --> E["/31 RFC 3021<br/>2 usable, no waste"]
    D -- No --> F["/30<br/>2 usable, 2 reserved"]
    B -->|"Broadcast segment or more than 2"| G["Use 2^h - 2 sizing<br/>/30 or larger"]
    G --> H{"Need network and broadcast?"}
    H -- Yes --> I["Traditional subnet"]
    H -- No --> J["Point-to-point /31 only"]
```

### 3.16 Splitting a block into smaller prefixes

Splitting is the inverse of summarization. Each time you add one bit to the prefix, you halve the block:

- `/24` → two `/25`.
- `/25` → two `/26`.
- `/26` → two `/27`.
- `/27` → two `/28`.
- `/28` → two `/29`.
- `/29` → two `/30`.
- `/30` → two `/31`.
- `/31` → two `/32`.

Example: split `10.20.4.0/22` into four `/24`s:

| Subnet | Network | Broadcast | Usable |
|---|---|---|---|
| 1 | 10.20.4.0/24 | 10.20.4.255 | .1–.254 |
| 2 | 10.20.5.0/24 | 10.20.5.255 | .1–.254 |
| 3 | 10.20.6.0/24 | 10.20.6.255 | .1–.254 |
| 4 | 10.20.7.0/24 | 10.20.7.255 | .1–.254 |

Example: split `10.20.6.0/24` into four `/26`s:

| Subnet | Network | Broadcast | Usable |
|---|---|---|---|
| 1 | 10.20.6.0/26 | 10.20.6.63 | .1–.62 |
| 2 | 10.20.6.64/26 | 10.20.6.127 | .65–.126 |
| 3 | 10.20.6.128/26 | 10.20.6.191 | .129–.190 |
| 4 | 10.20.6.192/26 | 10.20.6.255 | .193–.254 |

The key rule: every split produces aligned blocks. You cannot split `10.20.6.0/24` into a `/26` starting at `10.20.6.10`; the boundary must be a multiple of 64.

### 3.17 Subnet zero and the all-ones subnet

Historically, classful routing had rules against using the first (subnet zero) and last (all-ones) subnet of a major network. Modern classless routing allows both. Cisco devices have `ip subnet-zero` enabled by default on modern IOS. For the exam, know the history; for design, use all aligned blocks unless a legacy platform forces otherwise.

### 3.18 Overlapping prefixes

Two prefixes overlap if one contains addresses in the other. Examples:

- `10.20.0.0/16` and `10.20.4.0/22` overlap; the /22 is inside the /16.
- `10.20.4.0/22` and `10.20.6.0/24` overlap; the /24 is inside the /22.
- `10.20.4.0/22` and `10.20.8.0/22` do not overlap; they are adjacent.

Overlap is not always illegal. A summary route and its more-specific components overlap by design. A routing table can contain both, and longest prefix match chooses the more specific. Overlap becomes a problem when:

- Two interfaces on the same device are configured with overlapping subnets; the device rejects or behaves unpredictably.
- Two DHCP pools overlap; clients get conflicting leases.
- Two sites use the same range; routing becomes ambiguous and NAT is forced.
- A firewall rule set assumes one range is separate from another.

A good IPAM system rejects overlaps at allocation time. A good engineer checks for them anyway.

### 3.19 The local-versus-remote sequence

This sequence shows why the mask matters at the host level. Host A is `10.20.4.10/22`; Host B is `10.20.7.20/22`; the gateway is `10.20.4.1`. Host A’s mask says the local subnet is `10.20.4.0/22`, which covers `10.20.4.0`–`10.20.7.255`. Host B is therefore local. A second destination, `10.20.8.20`, is outside the /22 and must go to the gateway.

```mermaid
sequenceDiagram
    autonumber
    participant A as Host A<br/>10.20.4.10/22
    participant SW as Switch
    participant B as Host B<br/>10.20.7.20/22
    participant GW as Gateway<br/>10.20.4.1
    participant R as Router

    A->>A: Compare 10.20.7.20 AND /22 with 10.20.4.0
    Note over A: Same subnet, so resolve B directly
    A->>SW: ARP request for 10.20.7.20
    SW->>B: Flood ARP request
    B->>SW: ARP reply with B's MAC
    SW->>A: ARP reply
    A->>B: Ethernet frame to B's MAC, IP destination 10.20.7.20

    A->>A: Compare 10.20.8.20 AND /22 with 10.20.4.0
    Note over A: Different subnet, so use the gateway
    A->>SW: ARP request for 10.20.4.1
    SW->>GW: ARP request
    GW->>SW: ARP reply with gateway MAC
    SW->>A: ARP reply
    A->>GW: Ethernet frame to gateway MAC, IP destination 10.20.8.20
    GW->>R: Route lookup and forward
```

The packet’s IP destination never changes (unless NAT is applied). Only the Layer 2 destination changes. This is a foundational concept for troubleshooting: if the ARP entry is wrong, the packet goes to the wrong MAC even though the IP is correct.

### 3.20 Common subnetting traps

1. **Zeroing the wrong octet.** For `/22`, the boundary is in the third octet, not the fourth. `172.16.34.77/22` is not `172.16.34.0/22`.
2. **Using the broadcast as a host.** The broadcast address cannot be assigned to a single host.
3. **Using the network as a host.** The network address identifies the subnet, not a host.
4. **Forgetting the gateway.** The gateway consumes a usable address. A `/30` with two routers leaves zero addresses for other devices.
5. **Assuming 256 minus prefix.** Block size is `2^(32−p)`, not `256 − p`. For `/26`, 256 − 26 = 230 is meaningless; the block is 64.
6. **Confusing prefix length with subnet mask.** `/26` is not `255.255.255.26`.
7. **Ignoring the mask on the host.** A host with the wrong mask may treat a remote destination as local, or a local destination as remote.
8. **Allocating a block that is not aligned.** `10.20.6.0/22` is not a valid network; the correct network is `10.20.4.0/22`.
9. **Summarizing non-contiguous blocks.** A summary that includes addresses you do not own creates black holes or leaks.
10. **Using a /31 on a platform that does not support it.** Verify before deploying.

### 3.21 Drill set A: find the network, broadcast, and range

Compute without a calculator. Then check the answers in section 3.22.

1. `10.20.130.5/20`
2. `10.20.159.254/19`
3. `172.31.200.10/20`
4. `192.0.2.99/27`
5. `198.51.100.14/28`
6. `100.64.12.34/10`
7. `169.254.10.20/16`
8. `10.0.0.0/8`
9. `192.168.1.1/30`
10. `10.0.0.4/31`
11. `10.0.0.7/32`
12. `10.20.6.77/22`
13. `192.168.10.25/24`
14. `10.50.7.240/30`
15. `172.16.255.255/17`

### 3.22 Drill set A answer key

| # | Network | Broadcast | First host | Last host | Usable |
|---|---|---|---|---|---|
| 1 | 10.20.128.0 | 10.20.143.255 | 10.20.128.1 | 10.20.143.254 | 4,094 |
| 2 | 10.20.128.0 | 10.20.159.255 | 10.20.128.1 | 10.20.159.254 | 8,190 |
| 3 | 172.31.192.0 | 172.31.207.255 | 172.31.192.1 | 172.31.207.254 | 4,094 |
| 4 | 192.0.2.96 | 192.0.2.127 | 192.0.2.97 | 192.0.2.126 | 30 |
| 5 | 198.51.100.0 | 198.51.100.15 | 198.51.100.1 | 198.51.100.14 | 14 |
| 6 | 100.64.0.0 | 100.127.255.255 | 100.64.0.1 | 100.127.255.254 | 4,194,302 |
| 7 | 169.254.0.0 | 169.254.255.255 | 169.254.0.1 | 169.254.255.254 | 65,534 |
| 8 | 10.0.0.0 | 10.255.255.255 | 10.0.0.1 | 10.255.255.254 | 16,777,214 |
| 9 | 192.168.1.0 | 192.168.1.3 | 192.168.1.1 | 192.168.1.2 | 2 |
| 10 | 10.0.0.4 | 10.0.0.5 (not used) | 10.0.0.4 | 10.0.0.5 | 2 (RFC 3021) |
| 11 | 10.0.0.7 | 10.0.0.7 (self) | 10.0.0.7 | 10.0.0.7 | 1 (host route) |
| 12 | 10.20.4.0 | 10.20.7.255 | 10.20.4.1 | 10.20.7.254 | 1,022 |
| 13 | 192.168.10.0 | 192.168.10.255 | 192.168.10.1 | 192.168.10.254 | 254 |
| 14 | 10.50.7.240 | 10.50.7.243 | 10.50.7.241 | 10.50.7.242 | 2 |
| 15 | 172.16.128.0 | 172.16.255.255 | 172.16.128.1 | 172.16.255.254 | 32,766 |

### 3.23 Drill set B: choose the prefix

For each requirement, choose the smallest standard prefix and state the usable host count. Assume no /31 optimization unless stated.

1. 2 hosts
2. 6 hosts
3. 14 hosts
4. 30 hosts
5. 62 hosts
6. 126 hosts
7. 254 hosts
8. 500 hosts
9. 1,000 hosts
10. 2,000 hosts
11. 4,000 hosts
12. 8,000 hosts

### 3.24 Drill set B answer key

| # | Prefix | Block | Usable | Notes |
|---|---|---|---|---|
| 1 | /30 | 4 | 2 | /31 is better for point-to-point |
| 2 | /29 | 8 | 6 |  |
| 3 | /28 | 16 | 14 |  |
| 4 | /27 | 32 | 30 |  |
| 5 | /26 | 64 | 62 |  |
| 6 | /25 | 128 | 126 |  |
| 7 | /24 | 256 | 254 |  |
| 8 | /23 | 512 | 510 | 500 hosts needs 502 addresses |
| 9 | /22 | 1,024 | 1,022 |  |
| 10 | /21 | 2,048 | 2,046 |  |
| 11 | /20 | 4,096 | 4,094 |  |
| 12 | /19 | 8,192 | 8,190 |  |

### 3.25 Drill set C: spot the error

Each statement contains one error. Identify it and correct it.

1. “`10.20.6.0/22` is the network for `10.20.6.77/22`.”
2. “A `/24` has 256 usable hosts.”
3. “A `/31` has zero usable hosts because there is no network or broadcast address.”
4. “The broadcast address of `192.168.1.128/25` is `192.168.1.128`.”
5. “`255.255.255.224` is a `/28`.”
6. “`10.20.4.0/22` and `10.20.6.0/24` do not overlap.”
7. “You can assign `10.20.7.255` to a host in `10.20.4.0/22`.”
8. “A `/32` is a valid LAN subnet for 254 hosts.”
9. “The mask `/12` is `255.255.240.0`.”
10. “The first host in `10.20.128.0/19` is `10.20.128.0`.”

### 3.26 Drill set C answer key

1. The network is `10.20.4.0/22`; `.6.0` is not aligned to a /22 boundary.
2. A `/24` has 256 addresses and 254 usable hosts.
3. A `/31` has two usable addresses under RFC 3021.
4. The broadcast is `192.168.1.255`; `.128` is the network address.
5. `255.255.255.224` is a `/27`. A `/28` is `255.255.255.240`.
6. They do overlap; the /24 is inside the /22.
7. `.7.255` is the broadcast address of `10.20.4.0/22` and cannot be assigned to a host.
8. A `/32` is a single host route, not a LAN subnet.
9. `/12` is `255.240.0.0`. `255.255.240.0` is `/20`.
10. The first host is `10.20.128.1`; `.0` is the network address.

### 3.27 Gate 1–2

You may move to VLSM when you can:

- Solve any address/prefix in under 30 seconds with a verified answer.
- Choose a prefix from a host requirement without consulting a table.
- Explain /30, /31, and /32 use cases.
- Spot an unaligned block immediately.
- Explain why the network and broadcast addresses cannot be assigned to hosts.
- Pass Drill Sets A, B, and C with at least 90% accuracy.
# TIER 2 — INTERMEDIATE: VLSM AND ADDRESS-PLAN ENGINEERING

## 4. VLSM: variable-length subnet masking

VLSM is the practice of using different prefix lengths inside the same larger address block. It is the difference between “we have a /16, carve it into /24s” and “we have a /16, give every segment exactly the space it needs, reserve growth, and keep the result summarizable.”

Classful subnetting forced every subnet of a major network to use the same mask. A Class B network was divided into /24s, whether a segment had 10 hosts or 1,000. That wasted addresses and made large flat broadcast domains attractive. CIDR removed the class constraint; VLSM applies CIDR inside an enterprise allocation.

### 4.1 Why VLSM exists

Consider a site with these requirements:

| Segment | Hosts needed |
|---|---|
| Corporate wired | 900 |
| Wi-Fi | 400 |
| Voice | 200 |
| Guest | 100 |
| IoT | 50 |
| Management | 25 |
| Point-to-point WAN 1 | 2 |
| Point-to-point WAN 2 | 2 |

With a fixed /24 mask, every segment gets 254 usable addresses. The 900-host segment does not fit, so you would need four /24s and a more complex Layer 2/Layer 3 design. The 2-host WAN links each waste 252 addresses. The total allocation would be at least 11 /24s, or 2,816 addresses, for 1,679 hosts, with the largest segment still requiring special handling.

With VLSM:

- 900 hosts → /22 (1,022 usable)
- 400 hosts → /23 (510 usable)
- 200 hosts → /24 (254 usable)
- 100 hosts → /25 (126 usable)
- 50 hosts → /26 (62 usable)
- 25 hosts → /27 (30 usable)
- 2 hosts → /30 (2 usable)
- 2 hosts → /30 (2 usable)

The total is 1,024 + 512 + 256 + 128 + 64 + 32 + 4 + 4 = 2,024 addresses, which fits in a single /21 (2,048 addresses). VLSM turns a wasteful, inflexible plan into a compact, aligned one.

### 4.2 The VLSM allocation algorithm

Use this algorithm every time. It is simple enough to do on paper and precise enough to automate.

1. **Define the parent block.** Example: `10.50.0.0/21`. Verify that it is aligned and that it is not already allocated.
2. **List requirements.** Include hosts, infrastructure, gateways, and growth. Add a growth buffer explicitly; do not hide it in “miscellaneous.”
3. **Convert each requirement to a prefix.** Use the smallest prefix that satisfies `2^h − 2 >= H`. For point-to-point links, decide between /30 and /31. For loopbacks, use /32.
4. **Sum the block sizes.** If the sum exceeds the parent block, the plan is infeasible; request a larger parent or reduce requirements.
5. **Sort descending by block size.** Largest first. This is not cosmetic; it prevents fragmentation.
6. **Set a cursor at the parent’s first address.**
7. **For each requirement, align the cursor up to the requirement’s block size.** The aligned address is the subnet’s network address.
8. **Allocate the block, then advance the cursor by the block size.**
9. **Reserve deliberate growth blocks.** Do not leave scattered holes; group reserves so they can be summarized and allocated later.
10. **Verify.** Check alignment, containment, overlap, host counts, gateway placement, and summarizability. Then document.

```mermaid
flowchart TD
    A["Parent block and requirements"] --> B["Convert hosts to prefixes<br/>2^h - 2 >= H"]
    B --> C["Sum block sizes"]
    C --> D{"Sum <= parent size?"}
    D -- No --> E["Request larger parent<br/>or reduce requirements"]
    D -- Yes --> F["Sort largest block first"]
    F --> G["Cursor = parent network address"]
    G --> H["Align cursor to next block size"]
    H --> I["Allocate block at cursor"]
    I --> J["Advance cursor by block size"]
    J --> K{"More requirements?"}
    K -- Yes --> H
    K -- No --> L["Reserve grouped growth space"]
    L --> M["Validate alignment, overlap,<br/>containment and host counts"]
    M --> N{"Validation passes?"}
    N -- No --> O["Fix plan and re-run"]
    O --> M
    N -- Yes --> P["Publish to IPAM and document"]
```

### 4.3 Worked VLSM case 1: a single site

Parent: `10.50.0.0/21` (2,048 addresses, third octet 0–7).

Requirements: 900, 400, 200, 100, 50, 25, 12, 2, 2, 2.

Prefix selection:

| Requirement | Prefix | Block | Usable |
|---|---|---|---|
| 900 | /22 | 1,024 | 1,022 |
| 400 | /23 | 512 | 510 |
| 200 | /24 | 256 | 254 |
| 100 | /25 | 128 | 126 |
| 50 | /26 | 64 | 62 |
| 25 | /27 | 32 | 30 |
| 12 | /28 | 16 | 14 |
| 2 | /30 | 4 | 2 |
| 2 | /30 | 4 | 2 |
| 2 | /30 | 4 | 2 |

Sum: 1,024 + 512 + 256 + 128 + 64 + 32 + 16 + 4 + 4 + 4 = 2,044. The parent has 2,048 addresses, leaving 4, which is exactly one more /30. Good.

Allocation, largest first:

| Order | Segment | Prefix | Network | Broadcast | Usable range |
|---|---|---|---|---|---|
| 1 | Corporate | /22 | 10.50.0.0 | 10.50.3.255 | 10.50.0.1–10.50.3.254 |
| 2 | Wi-Fi | /23 | 10.50.4.0 | 10.50.5.255 | 10.50.4.1–10.50.5.254 |
| 3 | Voice | /24 | 10.50.6.0 | 10.50.6.255 | 10.50.6.1–10.50.6.254 |
| 4 | Guest | /25 | 10.50.7.0 | 10.50.7.127 | 10.50.7.1–10.50.7.126 |
| 5 | IoT | /26 | 10.50.7.128 | 10.50.7.191 | 10.50.7.129–10.50.7.190 |
| 6 | Management | /27 | 10.50.7.192 | 10.50.7.223 | 10.50.7.193–10.50.7.222 |
| 7 | Lab | /28 | 10.50.7.224 | 10.50.7.239 | 10.50.7.225–10.50.7.238 |
| 8 | WAN 1 | /30 | 10.50.7.240 | 10.50.7.243 | 10.50.7.241–10.50.7.242 |
| 9 | WAN 2 | /30 | 10.50.7.244 | 10.50.7.247 | 10.50.7.245–10.50.7.246 |
| 10 | WAN 3 | /30 | 10.50.7.248 | 10.50.7.251 | 10.50.7.249–10.50.7.250 |
| 11 | Spare | /30 | 10.50.7.252 | 10.50.7.255 | 10.50.7.253–10.50.7.254 |

The entire plan summarizes to `10.50.0.0/21`. That is the payoff: one route can represent every segment, while the more-specific routes remain available inside the site.

Verification by binary:

- `10.50.0.0/22` covers third octet 0–3.
- `10.50.4.0/23` covers 4–5.
- `10.50.6.0/24` covers 6.
- `10.50.7.0/25` covers 7.0–7.127.
- `10.50.7.128/26` covers 7.128–7.191.
- `10.50.7.192/27` covers 7.192–7.223.
- `10.50.7.224/28` covers 7.224–7.239.
- `10.50.7.240/30` covers 7.240–7.243.
- `10.50.7.244/30` covers 7.244–7.247.
- `10.50.7.248/30` covers 7.248–7.251.
- `10.50.7.252/30` covers 7.252–7.255.

No gaps, no overlaps, perfect containment. This is what a clean VLSM plan looks like.

### 4.4 Worked VLSM case 2: enterprise site plan

Parent: `10.20.0.0/16` (65,536 addresses).

High-level requirements:

| Function | Hosts needed | Prefix | Block | Allocated |
|---|---|---|---|---|
| HQ campus | 12,000 | /18 | 16,384 | 10.20.0.0/18 |
| DC1 | 7,000 | /19 | 8,192 | 10.20.64.0/19 |
| DC2 | 7,000 | /19 | 8,192 | 10.20.96.0/19 |
| Branch A | 3,500 | /20 | 4,096 | 10.20.128.0/20 |
| Branch B | 3,500 | /20 | 4,096 | 10.20.144.0/20 |
| WAN/transit | 800 | /22 | 1,024 | 10.20.160.0/22 |
| Cloud region | 10,000 | /18 | 16,384 | 10.20.192.0/18 |
| Reserve | — | — | 7,168 | 10.20.164.0–10.20.191.255 |

The allocated blocks sum to 16,384 + 8,192 + 8,192 + 4,096 + 4,096 + 1,024 + 16,384 = 58,368. The parent has 65,536, so 7,168 addresses remain. The gap between the WAN block (160.0–163.255) and the cloud block (192.0–255.255) is `10.20.164.0`–`10.20.191.255`, which is 28 × 256 = 7,168 addresses. That matches. The reserve is exactly that gap, and it is contiguous.

The high-level plan is clean:

- HQ: 0.0/18 (0–63)
- DC1: 64.0/19 (64–95)
- DC2: 96.0/19 (96–127)
- Branch A: 128.0/20 (128–143)
- Branch B: 144.0/20 (144–159)
- WAN: 160.0/22 (160–163)
- Reserve: 164.0/22 through 191.0/22 (164–191)
- Cloud: 192.0/18 (192–255)

Now suballocate HQ. HQ has 16,384 addresses (third octet 0–63):

| Segment | Hosts | Prefix | Network | Usable |
|---|---|---|---|---|
| Corporate wired | 1,000 | /22 | 10.20.0.0 | 1,022 |
| Corporate Wi-Fi | 1,000 | /22 | 10.20.4.0 | 1,022 |
| Voice | 500 | /23 | 10.20.8.0 | 510 |
| Guest | 500 | /23 | 10.20.10.0 | 510 |
| IoT | 250 | /24 | 10.20.12.0 | 254 |
| OOB management | 250 | /24 | 10.20.13.0 | 254 |
| Local servers | 250 | /24 | 10.20.14.0 | 254 |
| Printers | 250 | /24 | 10.20.15.0 | 254 |
| Labs | 2,000 | /21 | 10.20.16.0 | 2,046 |
| Growth reserve 1 | — | /22 | 10.20.24.0 | 1,022 |
| Growth reserve 2 | — | /22 | 10.20.28.0 | 1,022 |
| Future buildings | — | /19 | 10.20.32.0 | 8,190 |

Check: 0–31 allocated, 32–63 reserved as a /19. The HQ block remains fully accounted for. The /19 reserve at 32.0 is aligned and can be split later.

Suballocate Branch A (`10.20.128.0/20`, 128–143):

| Segment | Prefix | Network | Usable |
|---|---|---|---|
| Wired | /22 | 10.20.128.0 | 1,022 |
| Wi-Fi | /22 | 10.20.132.0 | 1,022 |
| Voice | /23 | 10.20.136.0 | 510 |
| Guest | /24 | 10.20.138.0 | 254 |
| Management | /24 | 10.20.139.0 | 254 |
| Reserve | /22 | 10.20.140.0 | 1,022 |

Branch B (`10.20.144.0/20`, 144–159) is symmetric:

| Segment | Prefix | Network | Usable |
|---|---|---|---|
| Wired | /22 | 10.20.144.0 | 1,022 |
| Wi-Fi | /22 | 10.20.148.0 | 1,022 |
| Voice | /23 | 10.20.152.0 | 510 |
| Guest | /24 | 10.20.154.0 | 254 |
| Management | /24 | 10.20.155.0 | 254 |
| Reserve | /22 | 10.20.156.0 | 1,022 |

DC1 (`10.20.64.0/19`, 64–95):

| Segment | Prefix | Network | Usable |
|---|---|---|---|
| Server farm | /22 | 10.20.64.0 | 1,022 |
| Storage | /22 | 10.20.68.0 | 1,022 |
| DMZ | /22 | 10.20.72.0 | 1,022 |
| Management | /24 | 10.20.76.0 | 254 |
| OOB | /24 | 10.20.77.0 | 254 |
| Reserve | /23 | 10.20.78.0 | 510 |
| Future | /20 | 10.20.80.0 | 4,094 |

DC2 (`10.20.96.0/19`, 96–127) is symmetric:

| Segment | Prefix | Network | Usable |
|---|---|---|---|
| Server farm | /22 | 10.20.96.0 | 1,022 |
| Storage | /22 | 10.20.100.0 | 1,022 |
| DMZ | /22 | 10.20.104.0 | 1,022 |
| Management | /24 | 10.20.108.0 | 254 |
| OOB | /24 | 10.20.109.0 | 254 |
| Reserve | /23 | 10.20.110.0 | 510 |
| Future | /20 | 10.20.112.0 | 4,094 |

WAN block (`10.20.160.0/22`, 160–163):

| Link | Prefix | Network | Endpoints |
|---|---|---|---|
| HQ–DC1 | /30 | 10.20.160.0 | .1, .2 |
| HQ–DC2 | /30 | 10.20.160.4 | .5, .6 |
| HQ–Branch A | /30 | 10.20.160.8 | .9, .10 |
| HQ–Branch B | /30 | 10.20.160.12 | .13, .14 |
| DC1–DC2 | /30 | 10.20.160.16 | .17, .18 |
| DC1–Branch A backup | /30 | 10.20.160.20 | .21, .22 |
| DC2–Branch B backup | /30 | 10.20.160.24 | .25, .26 |
| ISP edge | /30 | 10.20.160.28 | .29, .30 |
| Loopbacks | /24 | 10.20.161.0 | /32 per device |
| Reserve | /24 | 10.20.162.0 | growth |
| Reserve | /24 | 10.20.163.0 | growth |

Cloud block (`10.20.192.0/18`, 192–255):

| Environment | Prefix | Network | Usable |
|---|---|---|---|
| Production | /20 | 10.20.192.0 | 4,094 |
| Staging | /20 | 10.20.208.0 | 4,094 |
| Development | /20 | 10.20.224.0 | 4,094 |
| Shared services | /20 | 10.20.240.0 | 4,094 |

This plan is not just a list of subnets. It is an architecture:

- Each site is one aggregate.
- Each function inside a site is contiguous.
- WAN and loopbacks are isolated so they can be filtered and summarized separately.
- Cloud environments are symmetric and aligned.
- The reserve is contiguous, not scattered.

### 4.5 Why largest-first matters

Suppose you allocate the 12-host block first at `10.50.0.0/28`, then the 2-host links, then the 900-host block. The 900-host block needs 1,024 addresses aligned to 1,024. The first aligned address after `10.50.0.16` is `10.50.4.0` (if 0.0 is already occupied). You have fragmented the parent and wasted `10.50.0.16`–`10.50.3.255` unless you can backfill. If you allocate largest-first, the 900-host block starts at 0.0, and the small blocks fill the tail perfectly.

This is the same principle as a binary buddy allocator: allocate large blocks before small ones, and keep free space contiguous. The formal result is not that largest-first is always optimal for every possible sequence, but it is optimal for the common case of power-of-two blocks and a single parent, and it is easy to verify. The real rule is: **never let a small allocation split a large aligned free block that a future large allocation will need.**

### 4.6 Growth headroom

A VLSM plan without growth headroom is a temporary plan. Add headroom explicitly:

- **Per-segment headroom:** size for 30–50% growth on user segments, or at least one prefix bit of slack where affordable.
- **Per-site reserve:** keep a contiguous reserve of 10–25% of the site block.
- **Per-function reserve:** keep WAN, loopback, and management reserves separate so they do not consume user space.
- **Per-region reserve:** keep a large aligned block for new sites, mergers, or cloud regions.

Do not double-count growth. If you size every segment at 50% growth and also reserve 25% at the site level, you may be over-provisioning. Choose a policy and document it. A common enterprise policy is:

- User segments: 30% growth within the allocated prefix, plus the next prefix size if utilization exceeds 80%.
- Sites: 20% reserve at the site aggregate.
- Regions: one unallocated /16 or /17 per region for acquisitions and new builds.

### 4.7 Point-to-point and loopback strategy

Point-to-point links are the simplest place to waste addresses. A classic /30 gives two usable addresses and two reserved. A /31 gives two usable addresses and zero reserved. Use /31 where supported; it is the modern default for routed point-to-point links.

Loopbacks should be /32 host routes from a dedicated loopback block. Do not allocate a /24 per router. Use a single /24 or /23 for all loopbacks and assign one /32 per device. This makes router IDs, BGP next-hops, and management reachability easy to summarize and filter.

Example loopback plan:

| Device | Loopback | Purpose |
|---|---|---|
| Core-1 | 10.20.161.1/32 | Router ID, BGP next-hop |
| Core-2 | 10.20.161.2/32 | Router ID, BGP next-hop |
| DC1-1 | 10.20.161.11/32 | Router ID |
| DC2-1 | 10.20.161.12/32 | Router ID |
| BranchA-1 | 10.20.161.21/32 | Router ID |
| BranchB-1 | 10.20.161.22/32 | Router ID |

The loopback block `10.20.161.0/24` is inside the WAN /22, so it summarizes with the WAN. That is acceptable because both are infrastructure. If you need stricter policy, put loopbacks in their own /24 outside the WAN summary and summarize them separately.

### 4.8 VLSM and summarization

VLSM and route summarization are two sides of the same design. VLSM decides how to carve; summarization decides how to advertise. A plan that is efficient but unsummarizable creates a large routing table and a large failure domain. A plan that is summarizable but wasteful may be acceptable if the address space is cheap; private IPv4 is not infinite, but it is often less expensive than operational complexity.

Design rules:

1. **Allocate by hierarchy, not by request order.** Region → site → function → segment.
2. **Keep each site’s prefixes contiguous and aligned to the site aggregate.** A site aggregate should be one prefix, not a set of unrelated ranges.
3. **Keep functional blocks contiguous across sites when policy allows.** For example, all WAN links in one /22, all loopbacks in one /24, all cloud environments in one /18.
4. **Do not mix tenants, security zones, or failure domains inside a summary** unless you intend them to share fate.
5. **Reserve at the same level as the summary.** A reserve inside a site is easy to advertise; a reserve scattered across sites is not.

### 4.9 Verification checklist

Run this checklist after every VLSM plan:

- [ ] Parent block is correct and not already allocated.
- [ ] Every requirement has a prefix that satisfies the host count.
- [ ] Every network address is aligned to its block size.
- [ ] No two blocks overlap.
- [ ] Every block is contained in the parent.
- [ ] The sum of block sizes does not exceed the parent.
- [ ] Gateways, DHCP pools, and reservations fit inside each block.
- [ ] Point-to-point links use /30 or /31 consistently.
- [ ] Loopbacks use /32 from a dedicated block.
- [ ] Growth reserves are contiguous and documented.
- [ ] The plan summarizes cleanly at the intended boundary.
- [ ] The plan is recorded in IPAM with owner, site, VLAN, VRF, and purpose.
- [ ] DNS forward and reverse zones match the plan.
- [ ] Firewall and ACL rules use the correct prefixes, not stale ranges.
- [ ] Monitoring and NetFlow exporters can distinguish the new subnets.

### 4.10 Common VLSM mistakes

1. **Allocating smallest-first.** Fragments the parent and forces inefficient backfill.
2. **Forgetting infrastructure addresses.** Gateways, HSRP/VRRP VIPs, DHCP servers, DNS, and reserved addresses consume usable space.
3. **Ignoring cloud reserved addresses.** AWS, Azure, and GCP reserve several addresses per subnet. A /29 in the cloud may have fewer usable addresses than the on-premises formula suggests.
4. **Using a /31 on an unsupported platform.** Verify before deployment.
5. **Overlapping a VPN pool or container network.** The most common enterprise overlap is between a branch LAN and a remote-access VPN pool, or between a corporate range and a Kubernetes pod CIDR.
6. **Summarizing a VLSM plan at the wrong boundary.** A summary that covers unallocated space is not automatically safe; it needs a discard route or a clear failure policy.
7. **Leaving no room for growth.** A perfectly packed plan is a plan that cannot grow without renumbering.
8. **Mixing policy domains.** Guest Wi-Fi and corporate wired in the same summary means a route leak can cross a security boundary.
9. **Forgetting reverse DNS.** Forward zones get all the attention; PTR zones are needed for troubleshooting, logging, and mail.
10. **Not documenting the plan.** An undocumented plan is a future outage.

### 4.11 The design-review sequence

VLSM is a team sport in any organization larger than a lab. This sequence shows a healthy review workflow. The key idea is that the IPAM system, not a spreadsheet on someone’s laptop, is the source of truth.

```mermaid
sequenceDiagram
    autonumber
    participant Eng as Network Engineer
    participant IPAM as IPAM / Source of Truth
    participant Rev as Design Reviewer
    participant Lab as Lab / Validation
    participant Ops as Operations

    Eng->>IPAM: Request parent block for site<br/>10.20.128.0/20
    IPAM->>IPAM: Check overlap, alignment,<br/>reservation and policy
    IPAM-->>Eng: Approve block with constraints
    Eng->>Eng: Build VLSM plan<br/>requirements to prefixes
    Eng->>IPAM: Submit allocation proposal
    IPAM->>Rev: Route for review
    Rev->>Rev: Check host counts, growth,<br/>summarization and security zones
    Rev-->>Eng: Comments or approval
    Eng->>Lab: Configure test topology
    Lab->>Lab: Verify gateways, DHCP,<br/>routing and summary behavior
    Lab-->>Eng: Test evidence
    Eng->>IPAM: Commit allocations
    IPAM->>Ops: Publish change record and DNS/DHCP updates
    Ops-->>Eng: Acknowledge deployment
```

### 4.12 Drill set D: build the plan

For each scenario, produce a full allocation table with prefix, network, broadcast, usable range, and a summary route. Verify no overlap and no gap.

**D1.** Parent `192.168.0.0/22`. Requirements: 300, 100, 50, 20, 2, 2.

**D2.** Parent `10.70.0.0/22`. Requirements: 400, 200, 100, 50, 25, 10, 2, 2, 2.

**D3.** Parent `10.80.0.0/20`. Requirements: 1,000, 500, 250, 120, 60, 30, 12, 6, 2, 2, 2, 2.

**D4.** Parent `10.90.0.0/24`. Requirements: 100, 50, 20, 10, 2, 2. Is the plan feasible? If not, what do you change?

### 4.13 Drill set D solutions

**D1 solution.** Prefixes: 300 → /23, 100 → /25, 50 → /26, 20 → /27, 2 → /30, 2 → /30. Sum 512 + 128 + 64 + 32 + 4 + 4 = 744, fits in 1,024.

| Segment | Prefix | Network | Broadcast | Usable |
|---|---|---|---|---|
| A | /23 | 192.168.0.0 | 192.168.1.255 | .0.1–.1.254 |
| B | /25 | 192.168.2.0 | 192.168.2.127 | .2.1–.2.126 |
| C | /26 | 192.168.2.128 | 192.168.2.191 | .2.129–.2.190 |
| D | /27 | 192.168.2.192 | 192.168.2.223 | .2.193–.2.222 |
| E | /30 | 192.168.2.224 | 192.168.2.227 | .2.225–.2.226 |
| F | /30 | 192.168.2.228 | 192.168.2.231 | .2.229–.2.230 |
| Reserve 1 | /29 | 192.168.2.232 | 192.168.2.239 | .2.233–.2.238 |
| Reserve 2 | /28 | 192.168.2.240 | 192.168.2.255 | .2.241–.2.254 |

Summary: `192.168.0.0/22`. The reserve is 24 addresses, which cannot be a single aligned power-of-two block because 24 is not a power of two. It splits exactly into a /29 at .232 (232–239) and a /28 at .240 (240–255). Both are aligned: 232 is a multiple of 8, and 240 is a multiple of 16. This is a useful lesson: a non-power-of-two remainder can be split into aligned sub-blocks, but you cannot force it into a single prefix.

**D2 solution.** Prefixes: 400 → /23, 200 → /24, 100 → /25, 50 → /26, 25 → /27, 10 → /28, 2 → /30 × 3. Sum 512 + 256 + 128 + 64 + 32 + 16 + 12 = 1,020, leaving 4 addresses (one /30).

| Segment | Prefix | Network | Broadcast | Usable |
|---|---|---|---|---|
| A | /23 | 10.70.0.0 | 10.70.1.255 | .0.1–.1.254 |
| B | /24 | 10.70.2.0 | 10.70.2.255 | .2.1–.2.254 |
| C | /25 | 10.70.3.0 | 10.70.3.127 | .3.1–.3.126 |
| D | /26 | 10.70.3.128 | 10.70.3.191 | .3.129–.3.190 |
| E | /27 | 10.70.3.192 | 10.70.3.223 | .3.193–.3.222 |
| F | /28 | 10.70.3.224 | 10.70.3.239 | .3.225–.3.238 |
| G | /30 | 10.70.3.240 | 10.70.3.243 | .3.241–.3.242 |
| H | /30 | 10.70.3.244 | 10.70.3.247 | .3.245–.3.246 |
| I | /30 | 10.70.3.248 | 10.70.3.251 | .3.249–.3.250 |
| Spare | /30 | 10.70.3.252 | 10.70.3.255 | .3.253–.3.254 |

Summary: `10.70.0.0/22`.

**D3 solution.** Prefixes: 1,000 → /22, 500 → /23, 250 → /24, 120 → /25, 60 → /26, 30 → /27, 12 → /28, 6 → /29, 2 → /30 × 4. Sum 1,024 + 512 + 256 + 128 + 64 + 32 + 16 + 8 + 16 = 2,056, fits in 4,096.

| Segment | Prefix | Network | Broadcast | Usable |
|---|---|---|---|---|
| A | /22 | 10.80.0.0 | 10.80.3.255 | .0.1–.3.254 |
| B | /23 | 10.80.4.0 | 10.80.5.255 | .4.1–.5.254 |
| C | /24 | 10.80.6.0 | 10.80.6.255 | .6.1–.6.254 |
| D | /25 | 10.80.7.0 | 10.80.7.127 | .7.1–.7.126 |
| E | /26 | 10.80.7.128 | 10.80.7.191 | .7.129–.7.190 |
| F | /27 | 10.80.7.192 | 10.80.7.223 | .7.193–.7.222 |
| G | /28 | 10.80.7.224 | 10.80.7.239 | .7.225–.7.238 |
| H | /29 | 10.80.7.240 | 10.80.7.247 | .7.241–.7.246 |
| I | /30 | 10.80.7.248 | 10.80.7.251 | .7.249–.7.250 |
| J | /30 | 10.80.7.252 | 10.80.7.255 | .7.253–.7.254 |
| K | /30 | 10.80.8.0 | 10.80.8.3 | .8.1–.8.2 |
| L | /30 | 10.80.8.4 | 10.80.8.7 | .8.5–.8.6 |

Summary: `10.80.0.0/20`. The reserve is `10.80.8.8`–`10.80.15.255`, a large contiguous block.

**D4 solution.** Parent `10.90.0.0/24` has 256 addresses. Requirements: 100 → /25 (128), 50 → /26 (64), 20 → /27 (32), 10 → /28 (16), 2 → /30 (4), 2 → /30 (4). Sum 128 + 64 + 32 + 16 + 4 + 4 = 248. It fits, leaving 8 addresses.

| Segment | Prefix | Network | Broadcast | Usable |
|---|---|---|---|---|
| A | /25 | 10.90.0.0 | 10.90.0.127 | .0.1–.0.126 |
| B | /26 | 10.90.0.128 | 10.90.0.191 | .0.129–.0.190 |
| C | /27 | 10.90.0.192 | 10.90.0.223 | .0.193–.0.222 |
| D | /28 | 10.90.0.224 | 10.90.0.239 | .0.225–.0.238 |
| E | /30 | 10.90.0.240 | 10.90.0.243 | .0.241–.0.242 |
| F | /30 | 10.90.0.244 | 10.90.0.247 | .0.245–.0.246 |
| Reserve | /29 | 10.90.0.248 | 10.90.0.255 | .0.249–.0.254 |

The plan is feasible and fully packed. This is a good example of a site that has no room for a second /25; if growth is expected, the parent should be a /23, not a /24.

### 4.14 Gate 2–3

You may move to route summarization when you can:

- Build a VLSM plan from requirements without a calculator.
- Explain why largest-first reduces fragmentation.
- Verify alignment, containment, overlap, and host counts.
- Design a plan that summarizes at the site and region boundaries.
- Explain the difference between a growth reserve and a scattered hole.
- Pass Drill Set D with at least three of four scenarios fully correct.
# TIER 2 — INTERMEDIATE: ROUTE SUMMARIZATION AND HIERARCHICAL DESIGN

## 5. Route summarization

Route summarization, also called route aggregation or supernetting, is the act of replacing a set of more-specific prefixes with one shorter prefix that covers all of them. It is the routing equivalent of compression. It reduces the size of routing tables, hides topology changes inside a domain, and makes hierarchical addressing possible.

A summary is not magic. It is a mathematical claim: “all addresses in this shorter prefix are reachable through me.” If that claim is false for any address in the prefix, the summary creates a black hole or a route leak. The entire art of summarization is making the claim true, or constraining the damage when it is not.

### 5.1 The smallest enclosing prefix

Given two or more prefixes, the smallest enclosing prefix is the shortest prefix that contains all of them. The algorithm:

1. Convert the lowest network address and the highest broadcast address in the set to 32-bit integers.
2. XOR the two integers.
3. Count the number of leading zero bits in the XOR result. Call this `k`.
4. The summary prefix length is `k`.
5. The summary network is the lowest address masked to `/k`.

Equivalently, find the longest common leading bit string of all addresses in the set. The summary is that common prefix.

Example: `10.20.128.0/20` and `10.20.144.0/20`.

- Lowest address: `10.20.128.0`.
- Highest broadcast: `10.20.159.255`.
- Third octet: 128 = `10000000`, 159 = `10011111`.
- XOR = `00011111`.
- Leading zeros: 3 (the first three bits of the third octet are common; the fourth differs).
- Prefix length: 8 + 8 + 3 = `/19`.
- Summary: `10.20.128.0/19`.

Check: `10.20.128.0/19` covers third octet 128–159, exactly the union of the two /20s. Exact aggregation.

Example: `10.20.64.0/19` and `10.20.96.0/19`.

- 64 = `01000000`, 96 = `01100000`.
- XOR = `00100000`.
- Leading zeros: 2.
- Prefix: 8 + 8 + 2 = `/18`.
- Summary: `10.20.64.0/18`, covering 64–127. Exact.

Example: `192.168.5.0/24` and `192.168.6.0/24`.

- 5 = `00000101`, 6 = `00000110`.
- XOR = `00000011`.
- Leading zeros: 6.
- Prefix: 8 + 8 + 8 + 6 = `/22`.
- Summary: `192.168.4.0/22`, covering 4–7.
- This is **not exact**: it includes `192.168.4.0/24` and `192.168.7.0/24`, which were not in the input set.

That last example is the central danger. The smallest enclosing prefix is always mathematically valid as a container, but it is only operationally safe if you own or can reach every address inside it.

### 5.2 Exact versus inexact aggregation

An aggregation is **exact** if the union of the more-specific prefixes equals the summary prefix. It is **inexact** if the summary contains addresses not covered by any more-specific prefix.

| Input prefixes | Summary | Exact? | Why |
|---|---|---|---|
| 10.20.128.0/20, 10.20.144.0/20 | 10.20.128.0/19 | Yes | Two /20s fill a /19 |
| 10.20.64.0/19, 10.20.96.0/19 | 10.20.64.0/18 | Yes | Two /19s fill a /18 |
| 192.168.4.0/24, 5.0/24, 6.0/24, 7.0/24 | 192.168.4.0/22 | Yes | Four /24s fill a /22 |
| 192.168.5.0/24, 6.0/24 | 192.168.4.0/22 | No | Includes 4.0 and 7.0 |
| 10.0.0.0/24, 10.0.2.0/24 | 10.0.0.0/22 | No | Includes 1.0 and 3.0 |
| 10.20.0.0/18, 10.20.64.0/18 | 10.20.0.0/17 | Yes | Two /18s fill a /17 |
| 10.20.0.0/17, 10.20.128.0/19, 10.20.160.0/22, 10.20.192.0/18 | 10.20.0.0/16 | No | Covers 0–163 and 192–255; the 164–191 reserve is a gap |
| 10.20.128.0/20, 10.20.144.0/20, 10.20.160.0/22 | 10.20.128.0/18 | No | Includes 164.0–191.255 reserve |

Inexact aggregation is not automatically forbidden. It is a policy decision:

- If the unallocated space is reserved and will never be routed elsewhere, an inexact summary can be safe.
- If the unallocated space might be allocated to another site or tenant, the summary can steal its traffic.
- If the summary is advertised to a partner or the Internet, an inexact summary can leak or black-hole someone else’s address space.
- If the summary is used internally with a discard route, it fails closed: traffic to unused space is dropped rather than looped.

The safe pattern is: **summary plus a discard route for the covered but unallocated space**, and **more-specific routes for allocated space**. The discard route prevents loops and makes the failure mode explicit.

### 5.3 Supernet boundary maths

A summary prefix `/s` has a block size of `2^(32−s)`. Its network address must be a multiple of that block size. If it is not, the prefix is invalid as written; the actual network is the aligned address below it.

Examples:

- `10.20.128.0/19`: block 32 in the third octet. 128 is a multiple of 32, so valid.
- `10.20.144.0/19`: 144 is not a multiple of 32, so invalid. The valid network is `10.20.128.0/19`.
- `10.20.160.0/22`: block 4 in the third octet. 160 is a multiple of 4, so valid.
- `10.20.164.0/22`: 164 is a multiple of 4, so valid.
- `10.20.162.0/22`: 162 is not a multiple of 4, so invalid; the valid network is `10.20.160.0/22`.
- `10.20.0.0/15`: block 2 in the second octet. 20 is a multiple of 2, so valid.
- `10.21.0.0/15`: 21 is not a multiple of 2, so invalid; the valid network is `10.20.0.0/15`.

This is the same alignment rule as subnetting, applied in reverse. A summary must start at a boundary that is a multiple of its size. You cannot summarize “from 144 to 159” with a /19; the /19 starts at 128. You can summarize 144–159 with a /20, but that is not an aggregation of two /20s; it is one of the original blocks.

### 5.4 Summarization in a hierarchy

Hierarchical addressing is the design pattern that makes summarization exact and stable:

- **Region:** a large aggregate, for example `10.20.0.0/16` for one region.
- **Site:** a contiguous sub-block, for example `10.20.128.0/20` for Branch A.
- **Function:** contiguous sub-blocks inside a site, for example wired, Wi-Fi, voice, guest.
- **Segment:** the actual subnet, for example `10.20.132.0/22` for Branch A Wi-Fi.

At each tier, the aggregate should cover exactly the child blocks at that tier. If a site has a hole because an address range was allocated to a different site, the aggregate is no longer exact. This is why allocation order matters: allocate whole site blocks first, then carve them, rather than allocating individual subnets across the parent.

```mermaid
graph TD
    R["Region 10.20.0.0/16"] --> HQ["HQ 10.20.0.0/18"]
    R --> DCS["DC Aggregate 10.20.64.0/18"]
    R --> BRS["Branch Aggregate 10.20.128.0/19"]
    R --> WAN["WAN 10.20.160.0/22"]
    R --> RES["Reserve 10.20.164.0/22 ... 10.20.191.0/22"]
    R --> CLOUD["Cloud 10.20.192.0/18"]
    DCS --> DC1["DC1 10.20.64.0/19"]
    DCS --> DC2["DC2 10.20.96.0/19"]
    BRS --> BRA["Branch A 10.20.128.0/20"]
    BRS --> BRB["Branch B 10.20.144.0/20"]
    HQ --> HQ1["Corporate 10.20.0.0/22"]
    HQ --> HQ2["Wi-Fi 10.20.4.0/22"]
    HQ --> HQ3["Voice 10.20.8.0/23"]
    HQ --> HQ4["Guest 10.20.10.0/23"]
    HQ --> HQ5["Labs 10.20.16.0/21"]
    HQ --> HQ6["Reserve 10.20.24.0/22"]
```

The tree is not just a diagram. It is the advertisement plan. The core advertises `10.20.0.0/16` to the WAN. Inside the region, the distribution layer advertises the site aggregates. Inside each site, the access layer advertises the segment prefixes. Each tier hides detail from the tier above it.

### 5.5 Longest prefix match

A router can have both a summary route and more-specific routes for the same address space. It chooses the longest prefix that matches. This is the fundamental forwarding rule.

Example routing table:

| Prefix | Next hop | Meaning |
|---|---|---|
| 0.0.0.0/0 | ISP | Default |
| 10.20.0.0/16 | Core | Region summary |
| 10.20.128.0/19 | Branch A | Branch aggregate |
| 10.20.132.0/22 | Branch A Wi-Fi | Specific segment |
| 10.20.132.10/32 | Branch A Wi-Fi host | Host route |

A packet to `10.20.132.10` matches all five routes. The /32 wins. A packet to `10.20.135.20` matches the /22, the /19, the /16, and the default; the /22 wins. A packet to `10.20.150.5` matches the /19 and the /16; the /19 wins. A packet to `10.20.170.5` matches the /16 and the default; the /16 wins, even though it falls in the reserve gap. That last case is exactly where a discard route is needed.

The matching order is:

1. Longest prefix length.
2. If multiple routes have the same prefix length, lowest administrative distance.
3. If the same distance, lowest metric.
4. If equal cost, ECMP or a platform-specific tie-break.

This order is important: a more-specific route with a worse metric still wins over a less-specific route with a better metric. Prefix length is king. That is why a summary can be overridden by a specific route, and why a leaked specific can defeat your traffic engineering.

### 5.6 Summarization by routing protocol

Different protocols summarize at different points and with different failure semantics. You must know both the command and the behaviour.

#### Static routes

A static summary is simply a route:

```text
ip route 10.20.128.0 255.255.224.0 10.20.160.1
```

If the next hop fails, the route may remain in the table depending on the platform and tracking. A static summary does not automatically know which components are alive. Pair it with a discard route and a reliable next-hop mechanism, or use a dynamic protocol.

A discard route:

```text
ip route 10.20.128.0 255.255.224.0 Null0
```

This prevents packets for unallocated space from following a default route and looping. It does not provide reachability; it provides a controlled drop.

Linux equivalent:

```bash
ip route add blackhole 10.20.128.0/19
```

#### OSPF

OSPF is hierarchical by area. Routers inside an area exchange Type 1 (router) and Type 2 (network) LSAs. Area Border Routers (ABRs) summarize Type 3 (summary) LSAs between areas. Autonomous System Boundary Routers (ASBRs) inject Type 5 (external) LSAs; NSSAs use Type 7.

ABR summarization:

```text
router ospf 1
 area 1 range 10.20.128.0 255.255.224.0
```

This tells the ABR to advertise `10.20.128.0/19` into other areas instead of the individual Type 3 LSAs for 128.0/20 and 144.0/20. The range is advertised if at least one component route is active. If all components disappear, the summary is withdrawn. You can suppress the range with `not-advertise`, and you can set a cost.

Important nuances:

- OSPF cannot summarize Type 1 or Type 2 LSAs; those stay within the area.
- Type 3 summarization happens at ABRs, not on arbitrary routers.
- Type 5 external summarization happens at ASBRs with `summary-address`.
- Type 7 summarization happens at NSSA ABRs with `summary-address`.
- A summary that includes a hole can black-hole traffic; OSPF does not automatically install a discard route for Type 3 ranges on all platforms.
- `area 1 range ... not-advertise` is useful for filtering, but it can also hide routes you intended to advertise.

#### EIGRP

EIGRP summary route on an interface:

```text
interface GigabitEthernet0/1
 ip summary-address eigrp 100 10.20.128.0 255.255.224.0
```

EIGRP installs the summary with an administrative distance of 5 and a route to Null0, which prevents loops. The summary is advertised if at least one component is present. `leak-map` can advertise selected more-specific routes along with the summary.

Important nuances:

- EIGRP auto-summary is classful and should be disabled in modern designs: `no auto-summary`.
- The Null0 route is automatic for EIGRP summaries, which is one reason EIGRP summarization is operationally convenient.
- A summary with a metric that is too attractive can attract traffic before the component is ready; verify with lab tests.

#### BGP

BGP aggregation is the most consequential because it affects the global routing table.

```text
router bgp 65000
 aggregate-address 10.20.0.0 255.255.0.0 summary-only
```

Options:

- `summary-only` suppresses the more-specific routes and advertises only the aggregate.
- Without `summary-only`, BGP advertises both the aggregate and the more-specifics.
- `suppress-map` suppresses selected more-specifics.
- `advertise-map` controls which more-specifics contribute to the aggregate.
- `attribute-map` sets attributes on the aggregate.
- `as-set` includes the AS paths of the contributing routes in the aggregate’s AS_PATH, which prevents loops but makes the path longer and less stable.

BGP does not automatically guarantee a discard route. Add an explicit null route if the aggregate covers unallocated space:

```text
ip route 10.20.0.0 255.255.0.0 Null0
```

BGP also has `atomic aggregate` and `aggregator` attributes to indicate that aggregation occurred. These are informational; they do not enforce reachability.

Important nuances:

- An aggregate is only advertised if at least one contributing route exists, unless you use `aggregate-address ... summary-only` with a static component or `advertise-map`.
- A summary-only aggregate can hide a component failure from upstream networks; that is the point of summarization, but it also hides the failure from your own traffic engineering.
- BGP best-path selection is more complex than IGP metric; prefix length, weight, local preference, AS_PATH length, origin, MED, and other attributes all matter.
- Prefix filters and RPKI must be applied to aggregates as well as specifics. An aggregate can be used to leak or hijack space if it is not authorized.

#### IS-IS

IS-IS summarizes between Level 1 and Level 2:

```text
router isis
 summary-address 10.20.128.0 255.255.224.0
```

Level 1 routers know their area; Level 2 routers know the backbone. Summarization at Level 1/2 routers hides area detail from the backbone. The same exactness and discard-route cautions apply.

### 5.7 The safe-summarization decision

```mermaid
flowchart TD
    A["Set of prefixes to summarize"] --> B["Compute smallest enclosing prefix"]
    B --> C{"Does the summary contain<br/>only addresses you own<br/>or can reach?"}
    C -- Yes --> D["Exact aggregation:<br/>advertise summary"]
    C -- No --> E{"Is the extra space reserved<br/>and never routed elsewhere?"}
    E -- Yes --> F["Advertise summary plus<br/>discard route for extra space"]
    E -- No --> G["Do not summarize at this boundary"]
    G --> H["Advertise more-specifics<br/>or choose a different boundary"]
    F --> I["Document failure policy<br/>and test component failure"]
    D --> I
    I --> J{"Does a component failure<br/>leave the summary advertised?"}
    J -- Yes --> K["Add more-specific discard<br/>or withdrawal mechanism"]
    J -- No --> L["Summary withdraws cleanly"]
    K --> M["Test black-hole behavior<br/>and backup path"]
    L --> M
```

### 5.8 Summarization failure domains

A summary creates a failure domain. If the summary stays advertised while a component is down, traffic to that component is attracted to a router that cannot deliver it. This is a black hole.

Three cases:

1. **Dynamic summary, component failure inside the same area.** The summary remains as long as at least one component is alive. Traffic to the failed component is black-holed unless a more-specific route is withdrawn or a backup path exists. This is normal and usually acceptable if the component is a single subnet and the summary is a site aggregate; the alternative is to advertise every subnet, which defeats summarization.
2. **Dynamic summary, entire site failure.** If all components in the summary disappear, the summary is withdrawn. Traffic follows a backup route or the default. This is the desired behaviour.
3. **Static summary, any failure.** The static route does not withdraw. Traffic is black-holed until the route is removed or a more-specific route takes over. Static summaries require health tracking or a dynamic alternative.

A discard route changes the failure mode from “loop or follow default” to “drop.” It does not restore connectivity. Do not confuse fail-closed with high availability.

```mermaid
sequenceDiagram
    autonumber
    participant WAN as WAN Router
    participant Core as Core Router
    participant BR as Branch A Router
    participant Host as Branch Host<br/>10.20.130.5

    Note over Core: Core advertises summary<br/>10.20.128.0/19
    WAN->>Core: Packet to 10.20.130.5
    Core->>Core: Longest match:<br/>10.20.128.0/20 via Branch A
    Core->>BR: Forward packet
    BR->>Host: Deliver

    Note over BR: Branch A link fails
    BR --x Core: No more specific route
    Note over Core: Static summary remains<br/>10.20.128.0/19 via Null0?<br/>or via a backup path?
    WAN->>Core: Packet to 10.20.130.5
    Core->>Core: Summary still matches
    alt Discard route present
        Core->>Core: Drop packet to Null0
        Note over WAN,Core: Fail-closed, no loop
    else No discard route
        Core->>Core: Follow default or backup
        Core->>WAN: Could loop or misroute
    end
```

### 5.9 Summarization and policy

Summarization is not only a routing optimization. It is a policy boundary. Consider these rules:

- **Do not summarize across security zones.** A summary that covers guest and corporate traffic can defeat a firewall policy that depends on distinct prefixes.
- **Do not summarize across tenants.** Overlapping or adjacent tenant ranges in one summary can leak reachability.
- **Do not summarize across regulatory boundaries.** A summary advertised into a regulated region can expose addresses that should not be reachable there.
- **Do not summarize across failure domains unless you intend shared fate.** A summary that covers two data centers makes a single summary outage affect both.
- **Do not summarize into the global Internet without authorization.** Use prefix filters, RPKI, and IRR objects.

A summary is a promise. Make the promise only where you can keep it.

### 5.10 Worked enterprise summary plan

Using the plan from section 4.4:

| Tier | Prefix | Covers | Advertisement point |
|---|---|---|---|
| Region | 10.20.0.0/16 | Entire enterprise | Core to WAN/cloud |
| HQ | 10.20.0.0/18 | 0–63 | HQ distribution to core |
| DC aggregate | 10.20.64.0/18 | 64–127 | DC distribution to core |
| DC1 | 10.20.64.0/19 | 64–95 | DC1 to DC aggregate |
| DC2 | 10.20.96.0/19 | 96–127 | DC2 to DC aggregate |
| Branch aggregate | 10.20.128.0/19 | 128–159 | Branch distribution to core |
| Branch A | 10.20.128.0/20 | 128–143 | Branch A to branch aggregate |
| Branch B | 10.20.144.0/20 | 144–159 | Branch B to branch aggregate |
| WAN | 10.20.160.0/22 | 160–163 | Core to WAN |
| Reserve | 10.20.164.0–10.20.191.255 | 164–191 | Core, with discard policy |
| Cloud | 10.20.192.0/18 | 192–255 | Cloud gateway to core |

The region summary `10.20.0.0/16` is exact for the entire enterprise block. The DC aggregate `10.20.64.0/18` is exact for DC1 plus DC2. The branch aggregate `10.20.128.0/19` is exact for Branch A plus Branch B. The cloud aggregate `10.20.192.0/18` is exact for the four cloud environments. The reserve is contiguous and can be advertised as a set of /22s or held back with a discard route.

At the WAN edge, the enterprise might advertise only `10.20.0.0/16` and a default route. At the core, it might advertise the site aggregates. At each site, it might advertise the segment prefixes. The result is a route table that grows with the number of sites, not the number of subnets.

### 5.11 Summary drills

Compute the smallest enclosing prefix. State whether the aggregation is exact. If inexact, state which extra addresses are included.

1. `10.20.128.0/20` + `10.20.144.0/20`
2. `10.20.64.0/19` + `10.20.96.0/19`
3. `172.16.0.0/24` + `172.16.1.0/24` + `172.16.2.0/24` + `172.16.3.0/24`
4. `192.168.5.0/24` + `192.168.6.0/24`
5. `10.0.0.0/24` + `10.0.2.0/24`
6. `10.20.0.0/18` + `10.20.64.0/18`
7. `10.20.0.0/17` + `10.20.128.0/19` + `10.20.160.0/22` + `10.20.192.0/18`
8. `203.0.113.0/26` + `203.0.113.64/26` + `203.0.113.128/26` + `203.0.113.192/26`
9. `10.10.8.0/24` + `10.10.9.0/24`
10. `10.10.9.0/24` + `10.10.10.0/24`
11. `10.20.160.0/24` + `10.20.161.0/24` + `10.20.162.0/24` + `10.20.163.0/24`
12. `10.20.128.0/20` + `10.20.144.0/20` + `10.20.160.0/22`
13. `10.20.0.0/16` + `10.21.0.0/16`
14. `10.20.0.0/15` + `10.22.0.0/15`
15. `10.20.4.0/24` + `10.20.5.0/24` + `10.20.6.0/24` + `10.20.7.0/24`

### 5.12 Summary drill answer key

1. `10.20.128.0/19`, exact.
2. `10.20.64.0/18`, exact.
3. `172.16.0.0/22`, exact.
4. `192.168.4.0/22`, inexact; includes `192.168.4.0/24` and `192.168.7.0/24`.
5. `10.0.0.0/22`, inexact; includes `10.0.1.0/24` and `10.0.3.0/24`.
6. `10.20.0.0/17`, exact.
7. `10.20.0.0/16`, inexact; the components cover 0–163 and 192–255, leaving the 164–191 reserve as a gap.
8. `203.0.113.0/24`, exact.
9. `10.10.8.0/23`, exact.
10. `10.10.8.0/22`, inexact; includes `10.10.8.0/24` and `10.10.11.0/24`.
11. `10.20.160.0/22`, exact.
12. `10.20.128.0/18`, inexact; includes `10.20.164.0`–`10.20.191.255`, the reserve.
13. `10.20.0.0/15`, exact; covers 10.20 and 10.21.
14. `10.20.0.0/14`, exact; covers 10.20–10.23.
15. `10.20.4.0/22`, exact.

### 5.13 Summary speed rules

- If you are combining `2^n` equal-sized aligned blocks that together fill a larger block, shorten the prefix by `n`. Example: four /24s aligned on a 4-block boundary → /22.
- If the blocks are not equal-sized, find the lowest and highest address and compute the common prefix.
- If the result includes blocks you do not own, it is inexact. Decide whether to use a discard route, a more-specific advertisement, or no summary.
- A summary that starts at a non-aligned address is invalid. Align first, then shorten.
- Do not summarize a set that contains a hole unless you have an explicit policy for the hole.

### 5.14 Gate 2–3 (summarization)

You may move to the IPv4 header when you can:

- Compute the smallest enclosing prefix for any set of prefixes.
- Determine whether an aggregation is exact.
- Explain the black-hole risk and the role of a discard route.
- Design a three-tier summary plan for a site with HQ, branches, WAN, and cloud.
- Explain OSPF, EIGRP, and BGP summarization differences.
- Pass the summary drills with at least 13 of 15 correct.
# TIER 2 — INTERMEDIATE: THE IPv4 HEADER, TTL, AND PACKET EVIDENCE

## 6. The IPv4 header

The IPv4 header is the control block that makes the packet routable. It is 20 bytes at minimum and 60 bytes at maximum, and every field exists for a reason that becomes obvious when something breaks. You cannot troubleshoot MTU, traceroute, fragmentation, QoS, or filtering without knowing this header.

The header sits between the Layer 2 frame and the transport-layer payload:

```mermaid
flowchart LR
    A["Ethernet II header<br/>14 bytes"] --> B["IPv4 header<br/>20-60 bytes"]
    B --> C["TCP / UDP / ICMP payload"]
    C --> D["Ethernet FCS<br/>4 bytes"]
```

The diagram shows the encapsulation order, not the physical wire order of preamble and inter-frame gap. For throughput calculations, you must include all of it; for header decoding, start at the IPv4 header.

### 6.1 The 32-bit row layout

The header is defined as a sequence of 32-bit words. The minimum header is five words (20 bytes). Options extend it to a maximum of fifteen words (60 bytes).

| Word | Bits 0–3 | Bits 4–7 | Bits 8–13 | Bits 14–15 | Bits 16–31 |
|---|---|---|---|---|---|
| 1 | Version (4) | IHL (4) | DSCP (6) | ECN (2) | Total Length (16) |
| 2 | Identification (16) | | | Flags (3) | Fragment Offset (13) |
| 3 | TTL (8) | Protocol (8) | | Header Checksum (16) | |
| 4 | Source Address (32) | | | | |
| 5 | Destination Address (32) | | | | |
| 6 (optional) | Options and padding (0–40 bytes) | | | | |

The bit numbering in the table is conceptual. The actual transmission order is most-significant bit first within each octet, and the header is transmitted in network byte order (big-endian). When you read a hex dump, the first byte contains Version in the high nibble and IHL in the low nibble.

### 6.2 Field-by-field

#### Version (4 bits)

The IP version. For IPv4, the value is 4. A value of 6 indicates IPv6, which has a completely different header. A router that receives a version it does not support drops the packet and may send an ICMP Parameter Problem message. In dual-stack troubleshooting, checking the version nibble is the fastest way to confirm which protocol stack generated the packet.

#### IHL (4 bits)

Internet Header Length, measured in 32-bit words. The minimum value is 5 (5 × 4 = 20 bytes). The maximum value is 15 (15 × 4 = 60 bytes). The payload begins at `IHL × 4` bytes from the start of the header.

If IHL is less than 5, the header is malformed. If IHL is greater than the actual captured header length, the packet is truncated or malformed. If IHL is greater than 5, options are present. Many modern networks drop packets with options, so a capture with IHL > 5 is worth investigating.

#### DSCP (6 bits) and ECN (2 bits)

The old Type of Service byte is now split into Differentiated Services Code Point (DSCP) and Explicit Congestion Notification (ECN).

DSCP values:

| Name | Decimal | Binary (6 bits) | Typical use |
|---|---|---|---|
| Default / CS0 | 0 | 000000 | Best effort |
| CS1 | 8 | 001000 | Scavenger / low priority |
| AF11 | 10 | 001010 | Assured forwarding, class 1, low drop |
| AF12 | 12 | 001100 | Class 1, medium drop |
| AF13 | 14 | 001110 | Class 1, high drop |
| CS2 | 16 | 010000 | Network management |
| AF21 | 18 | 010010 | Class 2, low drop |
| AF22 | 20 | 010100 | Class 2, medium drop |
| AF23 | 22 | 010110 | Class 2, high drop |
| CS3 | 24 | 011000 | Signaling |
| AF31 | 26 | 011010 | Class 3, low drop |
| AF32 | 28 | 011100 | Class 3, medium drop |
| AF33 | 30 | 011110 | Class 3, high drop |
| CS4 | 32 | 100000 | Real-time interactive |
| AF41 | 34 | 100010 | Class 4, low drop |
| AF42 | 36 | 100100 | Class 4, medium drop |
| AF43 | 38 | 100110 | Class 4, high drop |
| CS5 | 40 | 101000 | Broadcast video |
| EF | 46 | 101110 | Expedited forwarding, voice |
| CS6 | 48 | 110000 | Network control |
| CS7 | 56 | 111000 | Reserved |

The class selector values are multiples of 8, preserving backward compatibility with the old IP precedence field. Assured Forwarding uses the formula `AFxy = 8x + 2y` for class `x` (1–4) and drop precedence `y` (1–3). EF is 46.

ECN codepoints:

| Bits | Name | Meaning |
|---|---|---|
| 00 | Not-ECT | Not ECN-capable |
| 01 | ECT(1) | ECN-capable transport, codepoint 1 |
| 10 | ECT(0) | ECN-capable transport, codepoint 0 |
| 11 | CE | Congestion experienced |

ECN allows routers to mark packets instead of dropping them, and transports such as TCP and QUIC can react without retransmission. A full treatment belongs to QoS and transport chapters; for Day 3, know that DSCP is not a guarantee. It is a marking. A router must be configured to trust, classify, queue, and schedule based on it.

#### Total Length (16 bits)

The total length of the IP datagram in bytes, including the header and payload. Maximum value is 65,535. The payload length is `Total Length − IHL × 4`.

If Total Length is larger than the frame payload available, the packet is truncated or the frame is malformed. If Total Length is smaller than the header length, the packet is malformed. If Total Length is larger than the egress MTU and DF is set, the router drops it and sends ICMP Fragmentation Needed. If DF is clear, the router may fragment.

Jumbo frames are a Layer 2 concept. Standard IPv4 Total Length cannot exceed 65,535 bytes; jumbo frames up to 9,000 bytes fit within that limit, but the MTU must be configured consistently on every link.

#### Identification (16 bits)

An identifier for the group of fragments that belong to one original datagram. It is not a sequence number, and it is not guaranteed to be unique across the Internet. It is used with the source and destination addresses and the protocol field to reassemble fragments.

Modern stacks may set Identification to zero when DF is set, because reassembly will not be needed. Some stacks randomize it for security. Do not build security or flow tracking on Identification alone; it is too weak and too inconsistent.

#### Flags (3 bits)

| Bit | Name | Meaning |
|---|---|---|
| 0 | Reserved | Must be zero; ignored by receivers |
| 1 | DF | Don’t Fragment |
| 2 | MF | More Fragments |

DF and MF interact:

- **DF = 1, MF = 0:** the packet must not be fragmented. If a router cannot forward it without fragmentation, it drops it and sends ICMP Type 3 Code 4 (Fragmentation Needed and DF Set).
- **DF = 0, MF = 0, offset = 0:** the packet is not fragmented. It may be fragmented later if needed.
- **DF = 0, MF = 1:** this is a fragment, and more fragments follow.
- **DF = 0, MF = 0, offset > 0:** this is the last fragment.
- **DF = 1, MF = 1:** invalid in normal operation; a fragmented packet should not have DF set. Some attack tools set this combination to evade filters.

The reserved bit was historically unused. RFC 3514 proposed using it as an “evil bit” for security, but it is a joke RFC and is not implemented as a security control. Do not rely on it.

#### Fragment Offset (13 bits)

The offset of this fragment’s payload in the original datagram, measured in 8-byte units. The first fragment has offset 0. The maximum representable offset is `(2^13 − 1) × 8 = 65,528` bytes, which is close to the maximum IPv4 payload.

Because the offset is in 8-byte units, every non-last fragment’s payload must be a multiple of 8 bytes. If a fragment’s payload is not a multiple of 8 and MF is set, the receiver may discard it as malformed or handle it inconsistently. This is a common source of fragmentation bugs.

Reassembly uses the tuple (source address, destination address, protocol, Identification). The receiver collects fragments until the total length is known and all byte ranges are present. Overlapping fragments are a security risk; modern stacks use a reassembly policy (first, last, or BSD) and may drop overlaps.

#### TTL (8 bits)

Time to Live. Despite the name, it is a hop count, not a timer. Each router that forwards the packet decrements TTL by one. If TTL reaches zero, the router discards the packet and sends an ICMP Time Exceeded message (Type 11, Code 0) to the source. TTL prevents packets from looping forever in a misconfigured network.

TTL is covered in depth in section 7.

#### Protocol (8 bits)

The next-layer protocol carried in the payload.

| Decimal | Protocol | Notes |
|---|---|---|
| 1 | ICMP | Ping, traceroute, errors |
| 2 | IGMP | Multicast group management |
| 4 | IP-in-IP | Tunneling |
| 6 | TCP | Connection-oriented transport |
| 17 | UDP | Connectionless transport |
| 41 | IPv6 | 6in4 tunneling |
| 47 | GRE | Generic Routing Encapsulation |
| 50 | ESP | IPsec Encapsulating Security Payload |
| 51 | AH | IPsec Authentication Header |
| 58 | ICMPv6 | Used with IPv6, not IPv4 |
| 89 | OSPF | Routing protocol |
| 103 | PIM | Multicast routing |
| 112 | VRRP | First-hop redundancy |
| 132 | SCTP | Stream Control Transmission Protocol |

The Protocol field is how the receiver knows whether to hand the payload to TCP, UDP, ICMP, or another handler. A firewall that allows IP but blocks Protocol 6 will block TCP while still allowing ICMP and UDP.

#### Header Checksum (16 bits)

A checksum over the IPv4 header only, not the payload. It is computed as the 16-bit one’s complement of the one’s complement sum of the header’s 16-bit words, with the checksum field set to zero during computation. The receiver sums all header words including the checksum; a valid header sums to `0xFFFF` in one’s complement arithmetic.

The checksum must be recomputed at every router because TTL changes. Some implementations use an incremental update rather than recomputing the entire header; RFC 1624 defines the incremental equation and its pitfalls. The checksum protects against header corruption, not payload corruption. TCP, UDP, and other transports have their own checksums for the payload.

A capture may show a bad IPv4 checksum because of checksum offload: the NIC computes the checksum after the capture point, or the capture is taken before the NIC fills it in. Do not declare a checksum error until you have ruled out offload.

#### Source Address (32 bits)

The sender’s IPv4 address. It is used for routing replies and for anti-spoofing. In a NAT environment, the source may be translated to a public address. In a tunnel, the outer source is the tunnel endpoint, while the inner source is the original host.

#### Destination Address (32 bits)

The final destination’s IPv4 address. It is used for the longest-prefix-match lookup. In a tunnel, the outer destination is the tunnel endpoint; the inner destination is the final host. NAT may translate the destination for inbound connections.

#### Options and padding (0–40 bytes)

Options are optional and rarely used in modern networks. They must be padded to a 4-byte boundary. Common options:

- **Record Route (RR):** records the addresses of routers along the path. Limited space; often disabled for security.
- **Timestamp:** records timestamps along the path. Useful for measurement, rarely enabled.
- **Loose Source and Record Route (LSRR):** specifies a list of routers the packet should traverse, with other routers allowed in between.
- **Strict Source and Record Route (SSRR):** specifies every router on the path.
- **Security:** historical classification and handling.
- **Router Alert:** tells routers to examine the packet even if they are not the destination. Used by RSVP, IGMP, and some discovery protocols.
- **Stream ID:** historical.
- **No Operation (NOP):** padding.

Source routing is a security risk because it can bypass routing policy and reachability controls. Most enterprises disable it (`no ip source-route` on Cisco). Firewalls often drop packets with options. Router Alert is a special case: dropping it can break multicast and resource reservation protocols, so policy must be intentional.

### 6.3 Header processing at a router

A router performs a sequence of checks before forwarding. The exact order is platform-dependent, but the conceptual pipeline is stable.

```mermaid
flowchart TD
    A["Frame arrives"] --> B["Verify L2 FCS<br/>strip Ethernet header"]
    B --> C{"Version == 4?"}
    C -- No --> D["Drop or hand to IPv6 stack"]
    C -- Yes --> E{"IHL >= 5 and<br/>header complete?"}
    E -- No --> F["Drop malformed"]
    E -- Yes --> G{"Header checksum valid?"}
    G -- No --> H["Drop, count error"]
    G -- Yes --> I{"TTL > 1?"}
    I -- No --> J["Drop, send ICMP Time Exceeded"]
    I -- Yes --> K["Process options<br/>or drop if policy forbids"]
    K --> L["Longest-prefix-match lookup"]
    L --> M{"Route found?"}
    M -- No --> N["Drop, send ICMP Unreachable"]
    M -- Yes --> O["Decrement TTL<br/>update checksum"]
    O --> P{"Egress MTU smaller than packet size<br/>and DF = 0?"}
    P -- Yes --> Q["Fragment"]
    P -- No --> R{"Egress MTU smaller than packet size<br/>and DF = 1?"}
    R -- Yes --> S["Drop, send ICMP Frag Needed"]
    R -- No --> T["Rewrite L2, transmit"]
    Q --> T
```

This pipeline explains several real behaviours:

- A bad header checksum is dropped before routing.
- A TTL of 1 is dropped even if a route exists.
- A packet with options may be dropped by policy even if the header is valid.
- A route lookup can fail even when the destination is “obviously” reachable, because there is no matching prefix.
- Fragmentation happens after the route lookup, because the egress MTU is known only then.

### 6.4 A worked header decode

Consider this hex dump of an IPv4 header:

```text
45 00 00 3c 1c 46 40 00 40 06 b1 e6 ac 10 0a 63 ac 10 0a 0c
```

Decode byte by byte:

| Bytes | Field | Value | Interpretation |
|---|---|---|---|
| 45 | Version / IHL | 4 / 5 | IPv4, 20-byte header |
| 00 | DSCP / ECN | 0 / 0 | Best effort, not ECN-capable |
| 00 3c | Total Length | 60 | 60 bytes total, 40 bytes payload |
| 1c 46 | Identification | 7,238 | Fragment group ID |
| 40 00 | Flags / Offset | DF = 1, MF = 0, offset 0 | Don’t fragment, not a fragment |
| 40 | TTL | 64 | Likely Linux/macOS default |
| 06 | Protocol | 6 | TCP |
| b1 e6 | Header Checksum | 0xB1E6 | Valid for this header |
| ac 10 0a 63 | Source | 172.16.10.99 | Sender |
| ac 10 0a 0c | Destination | 172.16.10.12 | Receiver |

The payload is 40 bytes (60 − 20). If the protocol is TCP, the first 20 bytes of the payload are the TCP header, leaving 20 bytes of application data. The TCP header would begin at offset 20. The IP header does not tell you where the TCP header ends; the TCP Data Offset field does.

Checksum verification:

- Sum the 16-bit words of the header with the checksum included: `0x4500 + 0x003C + 0x1C46 + 0x4000 + 0x4006 + 0xB1E6 + 0xAC10 + 0x0A63 + 0xAC10 + 0x0A0C = 0x2FFFD`.
- Fold the carry: `0x2FFFD` → `0xFFFD + 0x2 = 0xFFFF`.
- A result of `0xFFFF` means the checksum is valid.
- To compute the checksum from scratch, set the checksum field to zero, sum the words: `0x24E17`; fold: `0x4E19`; complement: `0xB1E6`.

This is the same one’s complement arithmetic used by TCP and UDP checksums, though those cover a pseudo-header and payload as well.

### 6.5 Header overhead and goodput

A 1,500-byte Ethernet MTU is not 1,500 bytes of application data. The stack of headers consumes space:

| Layer | Overhead |
|---|---|
| Ethernet II header | 14 bytes |
| Ethernet FCS | 4 bytes |
| IPv4 header | 20 bytes (minimum) |
| TCP header | 20 bytes (minimum) |
| TCP options | 0–40 bytes |
| TLS record header | 5 bytes |
| TLS handshake / AEAD overhead | variable |

For a standard TCP/IP packet over Ethernet with no options:

- Frame payload = 1,500 bytes (IP + TCP + data).
- IP + TCP headers = 40 bytes.
- MSS = 1,460 bytes.
- Application data per packet = 1,460 bytes before TLS.
- On the wire, the frame is 1,518 bytes (14 + 1,500 + 4) plus preamble (7), SFD (1), and inter-frame gap (12), for 1,538 bytes of “wire time” per frame. At 1 Gbps, the packet rate for minimum-size frames is much higher than for 1,500-byte frames; header overhead matters more at high packet rates.

With a 9,000-byte jumbo MTU:

- MSS = 9,000 − 40 = 8,960 bytes.
- Header overhead is a much smaller fraction.
- Jumbo frames must be configured end to end; one 1,500-byte link in the path will fragment or drop.

Tunnel overhead:

| Tunnel | Approximate outer overhead | Effective MTU for 1,500 underlay |
|---|---|---|
| GRE | 24 bytes (4 GRE + 20 new IP) | 1,476 |
| IP-in-IP | 20 bytes | 1,480 |
| VXLAN | 50 bytes (14 outer Ethernet + 20 outer IP + 8 UDP + 8 VXLAN) | 1,450 |
| IPsec ESP tunnel (AES-GCM) | roughly 50–73 bytes depending on mode and IV | 1,427–1,450 |
| GRE over IPsec | GRE plus IPsec overhead | often 1,400 or lower |

These are approximations. The exact overhead depends on the encapsulation, authentication, padding, and vendor implementation. Always verify with a capture and a ping test.

For TCP over a tunnel, set MSS clamping to the effective MTU minus 40:

```text
interface Tunnel0
 ip mtu 1400
 ip tcp adjust-mss 1360
```

This prevents the sender from emitting segments that the tunnel cannot carry. It does not fix applications that send large UDP datagrams; those need application-level MTU discovery or fragmentation handling.

### 6.6 TTL in depth

TTL is an 8-bit field with a maximum of 255. It is decremented by every router that forwards the packet. The packet is discarded when TTL reaches zero. The router that discards it sends ICMP Type 11 (Time Exceeded) Code 0 (TTL exceeded in transit) to the source address.

Why TTL exists:

- **Loop prevention:** a routing loop would otherwise circulate packets forever, consuming bandwidth and CPU.
- **Traceroute:** intentionally small TTLs reveal the path.
- **Scope limiting:** multicast uses TTL to limit scope (for example, TTL 1 stays on the local link).
- **Security:** TTL can be used to limit the reach of discovery protocols and to implement GTSM.

Common initial TTL values:

| Operating system / device | Default initial TTL |
|---|---|
| Linux | 64 |
| macOS / BSD | 64 |
| Windows | 128 |
| Cisco IOS | 255 |
| Many network appliances | 255 |
| Some load balancers / proxies | 64 or 255, depending on implementation |

These are defaults, not guarantees. A host can set TTL to any value. TTL-based OS fingerprinting is therefore a hint, not proof. A capture showing TTL 63 likely means the packet originated with 64 and crossed one router. A capture showing TTL 127 likely means Windows with one hop. A capture showing TTL 254 likely means a network device with one hop.

TTL is decremented after the route lookup and before forwarding. The router that generates an ICMP Time Exceeded message uses its own source address, which is often the ingress interface or a loopback depending on configuration. That is why traceroute output can show an address that is not the next hop you expected.

#### TTL and traceroute

Classic UNIX traceroute sends UDP datagrams with incrementing TTL values to a high destination port. The first probe has TTL 1; the first router decrements it to 0, drops it, and returns ICMP Time Exceeded. The second probe has TTL 2; the first router forwards it with TTL 1, the second router drops it, and so on. When the probe reaches the destination, the destination returns ICMP Port Unreachable (because no application is listening on the high port), and traceroute stops.

Windows `tracert` uses ICMP Echo requests with incrementing TTL instead. Linux `traceroute -I` uses ICMP, and `traceroute -T` uses TCP SYN. Modern `traceroute` may use Paris mode, which varies the flow tuple to expose load-balanced paths.

```mermaid
sequenceDiagram
    autonumber
    participant S as Source<br/>traceroute
    participant R1 as Router 1
    participant R2 as Router 2
    participant D as Destination

    S->>R1: Probe TTL=1
    R1->>R1: Decrement TTL to 0
    R1-->>S: ICMP Time Exceeded<br/>from R1
    S->>R1: Probe TTL=2
    R1->>R2: Forward TTL=1
    R2->>R2: Decrement TTL to 0
    R2-->>S: ICMP Time Exceeded<br/>from R2
    S->>R1: Probe TTL=3
    R1->>R2: Forward TTL=2
    R2->>D: Forward TTL=1
    D-->>S: ICMP Port Unreachable<br/>or Echo Reply
    Note over S: Path discovered: R1, R2, D
```

Traceroute caveats:

- A router may not respond to ICMP Time Exceeded because of rate limiting, ACLs, or policy. The path can show `* * *` even though forwarding works.
- Load balancing can produce multiple addresses per hop. The path is not necessarily symmetric.
- The return path may differ from the forward path. Traceroute measures the forward path’s TTL expiry, but the ICMP reply follows the reverse path.
- NAT can rewrite the source of the ICMP reply, making the hop look like the NAT device.
- MPLS can hide hops because the TTL is copied into the label stack and the core routers may not generate ICMP.
- Anycast can make the path change between probes.

#### TTL and security

**GTSM (Generalized TTL Security Mechanism, RFC 5082).** A router can require that BGP packets arrive with TTL 255 (or a configured minimum), which means the sender must be directly connected or the packet must not have crossed any router that decremented TTL. This protects against spoofed BGP sessions from remote networks. It is configured on both ends and is especially useful for eBGP.

**TTL evasion.** An attacker can set a low TTL to make a packet expire inside a target network, or use TTL to map firewalls and routers. Some stateless filters do not inspect ICMP Time Exceeded payloads, so TTL-based reconnaissance can bypass policy.

**TTL and fragmentation.** Fragments carry the TTL of the original packet and are decremented independently. A fragment that expires triggers ICMP Time Exceeded for that fragment; reassembly fails.

**TTL and multicast.** Multicast TTL thresholds limit scope: TTL 1 is link-local, higher values cross routers according to configured thresholds. This is separate from unicast forwarding but uses the same field.

### 6.7 Wireshark: seeing the header

Wireshark is the microscope. The goal is not to click every field; it is to answer a specific question with evidence.

#### Capture points

- **Local host:** capture on the host’s interface. You see the host’s traffic, but not all traffic on the segment.
- **Switch SPAN / mirror:** copy traffic from a switch port or VLAN to a capture port. You see other hosts’ traffic, but the switch may drop oversubscribed traffic.
- **TAP:** a passive optical or copper tap. More reliable than SPAN for high rates and full-duplex links.
- **Router / firewall:** capture with embedded tools or a packet broker. You see traffic at that device’s interface, which may be before or after NAT and policy.
- **Cloud:** VPC flow logs, mirroring, or packet capture agents. The visibility model is different; not all traffic is capturable.

#### Display filters for Day 3

| Goal | Display filter |
|---|---|
| Only IPv4 | `ip` |
| Specific host | `ip.addr == 10.20.130.5` |
| Source | `ip.src == 10.20.130.5` |
| Destination | `ip.dst == 10.20.130.5` |
| TTL below 5 | `ip.ttl < 5` |
| TTL exactly 1 | `ip.ttl == 1` |
| DF set | `ip.flags.df == 1` |
| MF set | `ip.flags.mf == 1` |
| Any fragment | `ip.frag_offset > 0 or ip.flags.mf == 1` |
| First fragment | `ip.frag_offset == 0 and ip.flags.mf == 1` |
| Last fragment | `ip.frag_offset > 0 and ip.flags.mf == 0` |
| Bad IP checksum | `ip.checksum.status == "Bad"` |
| ICMP Time Exceeded | `icmp.type == 11` |
| ICMP Fragmentation Needed | `icmp.type == 3 and icmp.code == 4` |
| TCP retransmission | `tcp.analysis.retransmission` |
| ARP | `arp` |
| DNS | `dns` |
| DHCP | `bootp` |
| VLAN tag | `vlan` |
| Specific EtherType | `eth.type == 0x0800` |

#### Useful columns

Add these columns to the packet list for fast triage:

- `ip.src`
- `ip.dst`
- `ip.ttl`
- `ip.flags`
- `ip.frag_offset`
- `ip.len`
- `ip.checksum.status`
- `tcp.stream`
- `frame.time_relative`

#### Lab 1: observe TTL decrement

1. Start a capture on the host’s interface with filter `icmp`.
2. Run `ping -c 4 8.8.8.8` or ping a lab router.
3. Inspect the request TTL and the reply TTL.
4. If the destination is one hop away and the source is Linux, the request may show TTL 64 and the reply TTL 64. If the reply crosses a router, it may show 63 or lower.
5. Use `traceroute` and capture the ICMP Time Exceeded messages. Inspect the embedded original IP header and the first 8 bytes of the original payload. That embedded header is how traceroute associates the error with the probe.

#### Lab 2: observe DF and fragmentation

1. Send a large ping with DF set: Linux `ping -M do -s 1472 10.20.130.5`.
2. If the path MTU is 1,500, the packet succeeds. `1472 + 8 ICMP + 20 IP = 1500`.
3. Increase to `-s 1473`. The packet should fail with “Message too long” locally, because the IP datagram would be 1,501 bytes and DF is set.
4. Clear DF and send `-s 3000`. The packet should fragment. Capture with `ip.flags.mf == 1 or ip.frag_offset > 0` and inspect the offsets.
5. On Windows, use `ping -f -l 1472`. On macOS, use `ping -D -s 1472`.

#### Lab 3: decode a header in Wireshark

1. Capture a single TCP SYN.
2. Expand the IPv4 header.
3. Verify Version, IHL, Total Length, Identification, Flags, Fragment Offset, TTL, Protocol, Checksum, Source, and Destination.
4. Compare the checksum status. If it shows “Bad” or “Unverified,” check whether checksum offload is enabled on the capturing host. Capture on the receiving side or disable offload for the test.
5. Expand the TCP header and verify the source port, destination port, sequence number, acknowledgment number, and flags.

#### Lab 4: find the black hole

1. Build a lab with a summary route that covers an unused prefix.
2. Send a ping to an address in the unused prefix.
3. Capture on the core. Observe the packet arriving, the route lookup choosing the summary, and the packet being dropped or forwarded to Null0.
4. Add a more-specific route or a discard route and observe the change.
5. Write down the evidence: ingress interface, source, destination, TTL, matching prefix, egress decision.

### 6.8 Header-level failure signatures

| Symptom | Header evidence | Likely cause |
|---|---|---|
| Ping works locally, fails remotely | TTL 1 on egress, or TTL decremented to 0 | Routing loop or TTL set too low |
| Large packets fail, small succeed | DF = 1, ICMP Type 3 Code 4 | MTU / PMTUD black hole |
| Capture shows fragments but no reassembly | MF = 1, offsets non-contiguous | Fragment loss, ACL, or NAT |
| Checksum bad on every packet | `ip.checksum.status == "Bad"` | Checksum offload, not corruption |
| TTL unexpectedly low | TTL 32 or 64 minus many hops | Asymmetric path or hidden hops |
| TTL unexpectedly high | TTL 255 | Network device or spoofed packet |
| Protocol unreachable | Protocol field unexpected | ACL or application mismatch |
| Packet with options dropped | IHL > 5 | Firewall or router policy |
| Traceroute shows `* * *` | No ICMP Time Exceeded | Rate limiting, ACL, or MPLS |
| Same destination, different paths | TTL and source vary | ECMP or load balancing |

### 6.9 Header-based attacks and defenses

- **Fragmentation attacks:** tiny fragments, overlapping fragments, and fragment floods can evade stateless filters and exhaust reassembly resources. Defenses: normalize fragments at the firewall, drop tiny fragments, enforce minimum fragment size, use stateful inspection, and rate-limit ICMP.
- **Teardrop / overlap:** crafted overlapping offsets can crash old stacks. Modern stacks have reassembly policies, but the risk remains for embedded devices. Defenses: vendor patches, fragment normalization, and IDS signatures.
- **Ping of death:** oversized fragmented ICMP that exceeds the maximum reassembled size. Modern stacks reject it. Defenses: patches and ICMP rate limits.
- **LAND attack:** source and destination addresses and ports are identical, causing loops in old stacks. Defenses: ingress filtering and patches.
- **Source routing:** LSRR/SSRR can bypass routing policy. Defenses: disable source routing, drop options at the edge.
- **IP spoofing:** forged source addresses enable reflection and bypass trust. Defenses: BCP 38 ingress filtering, uRPF, and egress filtering.
- **Smurf / directed broadcast:** ICMP Echo to a directed broadcast is amplified by all hosts. Defenses: disable directed broadcast (`no ip directed-broadcast`), rate-limit ICMP, and filter broadcast addresses at the edge.
- **ICMP redirect:** a router tells a host to use a different gateway, which can be used for man-in-the-middle. Defenses: `no ip redirects` on routers, host-side redirect filtering.
- **TTL evasion:** low TTL can make packets expire inside a target, or evade stateless filters. Defenses: stateful firewalls, ICMP inspection, and TTL normalization where appropriate.
- **Header manipulation for firewall bypass:** overlapping fragments, invalid flags, and options can confuse middleboxes. Defenses: normalization, RFC-compliant parsing, and dropping malformed packets.

### 6.10 Gate 2–3 (header)

You may move to fragmentation and PMTUD when you can:

- Draw the IPv4 header from memory and label every field.
- Decode a hex header without a calculator.
- Explain DF, MF, fragment offset, and TTL.
- Explain why the header checksum changes at every hop.
- Capture and verify TTL, DF, and fragmentation in Wireshark.
- Explain checksum offload and why a capture may show a bad checksum.
- Describe three header-based attacks and their defenses.
# TIER 2–3 — INTERMEDIATE TO ADVANCED: FRAGMENTATION, MTU, AND PATH DISCOVERY

## 7. Fragmentation and the MTU

MTU is the maximum size of an IP packet that a link can carry. It is a property of the link, not of the protocol. Ethernet’s standard MTU is 1,500 bytes; jumbo frames are typically 9,000 bytes; PPPoE is often 1,492; some tunnels are lower. When a packet is larger than the egress MTU, the router has two choices: fragment it, or drop it and tell the sender to reduce its size. Understanding which choice was made, and why, is the difference between a five-minute fix and a week of intermittent failures.

### 7.1 MTU, MSS, and MRU

- **MTU (Maximum Transmission Unit):** the largest IP packet a link can carry, including the IP header.
- **MSS (Maximum Segment Size):** the largest TCP payload a host will send in one segment. For IPv4, MSS = MTU − 20 (IP header) − 20 (TCP header) = MTU − 40, before TCP options. For IPv6, MSS = MTU − 60.
- **MRU (Maximum Receive Unit):** the largest packet a receiver is willing to accept. Usually equal to MTU, but not always; some access technologies negotiate it separately.
- **L2 MTU:** the largest Layer 2 frame, including the Ethernet header and FCS. A 1,500-byte IP MTU corresponds to a 1,518-byte Ethernet frame without VLAN tags, or 1,522 with an 802.1Q tag.

A common confusion: changing the interface MTU on a router does not automatically change the TCP MSS advertised by hosts. MSS is negotiated end to end by TCP. Routers can clamp MSS in transit, but that is a policy action, not an automatic consequence of MTU.

### 7.2 Why fragmentation exists

IPv4 was designed for heterogeneous links with different MTUs. A router that receives a packet larger than the next link’s MTU can split it into fragments that fit. The destination reassembles the original datagram. This preserves the end-to-end packet abstraction at the cost of:

- More packets and more header overhead.
- Reassembly state at the destination.
- Higher loss probability: if one fragment is lost, the entire datagram is lost.
- Security complexity: overlapping fragments, tiny fragments, and evasion.
- Performance cost: fragmentation is often handled on a slow path.

Modern practice avoids fragmentation where possible:

- Endpoints use Path MTU Discovery (PMTUD) to choose a size that fits the path.
- Routers clamp TCP MSS to prevent oversize segments.
- Applications use smaller datagrams or application-level fragmentation.
- IPv6 forbids router fragmentation entirely; only the source can fragment.

### 7.3 Fragment arithmetic

When a router fragments an IPv4 packet:

1. The original IP header is copied to each fragment, with modifications.
2. The payload is split into chunks. Every chunk except the last must be a multiple of 8 bytes, because the Fragment Offset field counts 8-byte units.
3. Each fragment gets:
   - The same Identification as the original.
   - The same source, destination, and protocol.
   - A Fragment Offset equal to the byte offset of its payload divided by 8.
   - MF = 1 for all fragments except the last; MF = 0 for the last.
   - Its own Total Length (header + chunk).
   - Its own header checksum.
4. The first fragment has offset 0. The last fragment has MF = 0. A packet that is not fragmented has offset 0 and MF = 0.

The total bytes on the wire increase because each fragment repeats the IP header.

#### Worked example 1: 4,000-byte datagram over a 1,500-byte MTU

- Original total length: 4,000 bytes.
- Original payload: 4,000 − 20 = 3,980 bytes.
- Maximum payload per fragment: 1,500 − 20 = 1,480 bytes.
- 1,480 is a multiple of 8 (1,480 / 8 = 185), so it is a valid non-last chunk.
- Fragments:
  - Fragment 1: 1,480 payload + 20 header = 1,500 bytes; offset 0; MF = 1.
  - Fragment 2: 1,480 payload + 20 header = 1,500 bytes; offset 185; MF = 1.
  - Fragment 3: 1,020 payload + 20 header = 1,040 bytes; offset 370; MF = 0.
- Wire total: 1,500 + 1,500 + 1,040 = 4,040 bytes. The extra 40 bytes are two additional IP headers.
- The last fragment’s payload does not need to be a multiple of 8.

#### Worked example 2: 3,000-byte datagram over a 1,500-byte MTU

- Payload: 2,980 bytes.
- Fragments: 1,480 + 20 at offset 0; 1,480 + 20 at offset 185; 20 + 20 = 40 at offset 370.
- Wire total: 1,500 + 1,500 + 40 = 3,040 bytes.

This is an extreme case: the last fragment carries only 20 payload bytes and a 20-byte header, so half of the last packet is header. Fragmentation overhead is worst when the remainder is tiny.

#### Worked example 3: 4,000-byte datagram over a 1,400-byte tunnel MTU

- Maximum payload per fragment: 1,400 − 20 = 1,380 bytes.
- 1,380 is not a multiple of 8. The largest multiple of 8 less than or equal to 1,380 is 1,376 (172 × 8).
- Fragment 1: 1,376 payload + 20 = 1,396; offset 0; MF = 1.
- Remaining payload: 3,980 − 1,376 = 2,604.
- Fragment 2: 1,376 payload + 20 = 1,396; offset 172; MF = 1.
- Remaining payload: 2,604 − 1,376 = 1,228.
- Fragment 3: 1,228 payload + 20 = 1,248; offset 344; MF = 0.
- Wire total: 1,396 + 1,396 + 1,248 = 4,040 bytes.

The offsets are 0, 172, and 344. If you mistakenly use 1,380 as the chunk size, the second offset would be 172.5, which is invalid. The 8-byte granularity is not optional.

#### Worked example 4: 1,500-byte datagram over a 1,400-byte MTU

- Payload: 1,480 bytes.
- First chunk: 1,376 (multiple of 8), total 1,396; offset 0; MF = 1.
- Remaining: 104 payload, total 124; offset 172; MF = 0.
- Wire total: 1,520 bytes.

This is the common “slightly too big” case. A 100-byte reduction in MTU causes a 20-byte increase in wire bytes and two packets instead of one. In a tunnel, this happens to millions of packets; the performance cost is real.

### 7.4 Fragment reassembly

Reassembly happens at the destination, not at intermediate routers (except for specialized middleboxes that normalize fragments). The receiver uses the tuple (source address, destination address, protocol, Identification) to group fragments.

Reassembly requirements:

- The first fragment (offset 0) must arrive to establish the header and total length.
- All byte ranges must be present with no gaps.
- The total length must not exceed the maximum allowed (65,535 bytes; smaller in many implementations).
- Overlapping fragments must be resolved according to the OS policy.
- A reassembly timer bounds the wait; if fragments do not arrive in time, the buffer is discarded.

Overlap policies:

- **First wins:** the first received bytes are kept; later overlaps are ignored.
- **Last wins:** later fragments overwrite earlier bytes.
- **BSD policy:** the first fragment’s data is kept for overlapping regions, but the last fragment can update certain fields.

Different operating systems and firewalls may use different policies. This is why overlapping fragments are a classic IDS evasion technique: the IDS and the end host may reassemble the packet differently, so the IDS sees a benign payload while the host sees an attack.

Modern defenses:

- Drop overlapping fragments.
- Drop tiny fragments (especially first fragments too small to contain the transport header).
- Enforce a minimum fragment size.
- Reassemble before filtering at the firewall.
- Rate-limit fragments and ICMP.
- Use vendor patches and RFC-compliant parsers.

### 7.5 Path MTU Discovery

Path MTU Discovery (PMTUD) lets a sender discover the smallest MTU along the path and avoid fragmentation. For IPv4, the mechanism is defined in RFC 1191 and updated by RFC 8201 for IPv6; the IPv4 logic is still widely used.

How it works:

1. The sender sets DF = 1 and sends a packet at the local MTU (for example, 1,500 bytes).
2. A router with a smaller egress MTU cannot fragment because DF is set. It drops the packet and sends ICMP Type 3 Code 4 (Fragmentation Needed and DF Set).
3. The ICMP message includes the next-hop MTU in the low 16 bits of the ICMP header (the “MTU field”).
4. The sender reduces its path MTU estimate for that destination, caches it, and retransmits.
5. The process repeats until the packet reaches the destination or the sender reaches the minimum MTU.
6. The sender may age the PMTU cache and re-probe later, because paths change.

```mermaid
sequenceDiagram
    autonumber
    participant H as Host<br/>MTU 1500
    participant R1 as Router 1<br/>egress MTU 1400
    participant R2 as Router 2<br/>egress MTU 1500
    participant S as Server

    H->>R1: Data packet 1500 bytes, DF=1
    R1->>R1: Egress MTU 1400 is smaller than 1500<br/>DF set, cannot fragment
    R1-->>H: ICMP Type 3 Code 4<br/>Next-hop MTU = 1400
    Note over H: Cache PMTU 1400<br/>for this destination
    H->>R1: Retransmit 1400 bytes, DF=1
    R1->>R2: Forward 1400 bytes
    R2->>S: Forward 1400 bytes
    S-->>H: Response
    Note over H: Path works at 1400<br/>Large packets now fit
```

PMTUD failure modes:

- **ICMP blocked:** the sender never learns the smaller MTU. Small packets work; large packets disappear. This is the classic “PMTUD black hole.” Symptoms: TCP handshake succeeds, TLS ClientHello or HTTP request hangs, ping with small size works, ping with large size and DF fails.
- **ICMP filtered by NAT/firewall:** the ICMP message may be dropped because it is not associated with an existing flow, or because the firewall does not inspect the embedded packet. The sender keeps retrying at the old size.
- **ICMP rate-limited:** under load, the router may not send enough ICMP messages. Some flows learn, others do not.
- **Anycast / path change:** the PMTU cache may be stale after a path change. The sender may need to re-probe.
- **Tunnels:** the outer MTU is smaller than the inner MTU, and the tunnel endpoint may not generate the correct ICMP. This is especially common with GRE, IPsec, and VXLAN.
- **Load balancers / proxies:** the proxy may terminate the TCP connection and use a different MTU, hiding the problem from the client.

Diagnosis:

- `ping -M do -s 1472` (Linux), `ping -f -l 1472` (Windows), `ping -D -s 1472` (macOS). Reduce the size until it works.
- `tracepath` performs PMTUD and reports the MTU per hop.
- Capture ICMP Type 3 Code 4 on the sender and on the router.
- Check firewall rules for ICMP unreachable and fragmentation-needed messages.
- Check tunnel interfaces for `ip mtu` and `ip tcp adjust-mss`.

Fixes:

- Allow ICMP Type 3 Code 4 through firewalls. Do not blanket-block all ICMP.
- Clamp TCP MSS on routers at tunnel boundaries.
- Lower the interface or tunnel MTU to the real path MTU.
- Use TCP MSS clamping for TCP; use application-level sizing for UDP.
- Avoid disabling DF globally; it hides the problem and causes fragmentation.

### 7.6 MSS clamping

MSS clamping rewrites the MSS option in TCP SYN packets as they pass through a router. It is a workaround for PMTUD black holes and a standard practice at tunnel boundaries.

Cisco IOS:

```text
interface Tunnel0
 ip mtu 1400
 ip tcp adjust-mss 1360
```

The `ip mtu 1400` sets the IP MTU on the tunnel. The `ip tcp adjust-mss 1360` rewrites the MSS to 1,360, which is 1,400 − 40. The endpoints then send segments that fit the tunnel.

Linux:

```bash
# Clamp MSS on forwarded TCP SYN packets
iptables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN \
  -j TCPMSS --clamp-mss-to-pmtu
```

The `--clamp-mss-to-pmtu` option uses the route’s PMTU. You can also set an explicit MSS with `--set-mss 1360`.

Caveats:

- MSS clamping only affects TCP. UDP and other protocols need application-level sizing or fragmentation.
- It rewrites packets in transit; some firewalls and IDS may flag the change.
- It must be applied symmetrically if both directions carry large segments; usually the SYN is enough to negotiate the MSS for both directions, but asymmetric paths can still cause issues.
- It does not fix a path that is smaller than the clamped MSS; it only prevents the most common tunnel case.

### 7.7 MTU in tunnels and overlays

Tunnels add outer headers, reducing the payload that fits in the underlay MTU.

| Encapsulation | Outer overhead | Effective MTU on 1,500 underlay | TCP MSS |
|---|---|---|---|
| GRE | 24 | 1,476 | 1,436 |
| IP-in-IP | 20 | 1,480 | 1,440 |
| VXLAN | 50 | 1,450 | 1,410 |
| IPsec ESP tunnel (AES-GCM, approximate) | 50–73 | 1,427–1,450 | 1,387–1,410 |
| GRE over IPsec | 24 + IPsec | often 1,400 | 1,360 |
| PPPoE | 8 | 1,492 | 1,452 |

VXLAN is particularly important in data-center fabrics. The outer Ethernet header is 14 bytes, outer IP 20, UDP 8, VXLAN 8, for 50 bytes before the inner frame. If the underlay MTU is 1,500, the inner MTU is 1,450. Many fabrics set the underlay MTU to 1,600 or 9,000 to preserve a 1,500 inner MTU. If you see large packets failing only on VXLAN-routed traffic, check the underlay MTU first.

IPsec overhead depends on the mode (transport vs tunnel), the encryption algorithm, the integrity algorithm, and whether NAT-T is used. A safe design assumes at least 60–80 bytes of overhead and verifies with a capture. Do not size a tunnel from a vendor’s “typical” number without testing.

### 7.8 Fragmentation and security

Fragmentation is a security boundary because many filters make decisions on the first fragment only.

- **Tiny fragment attack:** the first fragment is so small that it does not contain the TCP or UDP header. A stateless firewall sees no ports and permits it; the second fragment contains the header and is permitted because it is “part of an established flow.” The target reassembles the packet and processes the attack.
- **Overlapping fragment attack:** the attacker sends overlapping fragments with different payloads. The IDS reassembles one way, the host another. The IDS sees benign data; the host sees the exploit.
- **Fragment flood:** many incomplete fragments exhaust reassembly buffers, causing a denial of service.
- **Fragment ID collision:** multiple datagrams with the same tuple and Identification can be mixed, causing corruption or evasion.

Defenses:

- Use a stateful firewall that reassembles before filtering.
- Drop fragments with offset 0 and a payload smaller than the minimum transport header.
- Drop overlapping fragments.
- Enforce a minimum fragment size (for example, 400 bytes) where appropriate.
- Rate-limit fragments and ICMP.
- Normalize fragments at the edge.
- Patch end hosts and network devices.
- Log and alert on fragment anomalies.

RFC 1858 discusses fragmentation attacks and recommends defenses. It is old but still relevant.

### 7.9 IPv6 contrast

IPv6 changes the fragmentation model:

- Routers do not fragment. Only the source can fragment, using a Fragment extension header.
- The minimum link MTU is 1,280 bytes; every IPv6 link must support at least that.
- PMTUD is mandatory in practice; ICMPv6 Packet Too Big (Type 2) is the signal.
- The IPv6 header has no header checksum; integrity is left to Layer 2 and upper layers.
- The Fragment header includes an Identification field, a fragment offset, and a more-fragments flag.

The operational lesson is the same: avoid fragmentation, allow PMTUD ICMP, and clamp TCP MSS at tunnel boundaries. The mechanisms differ, but the failure modes are familiar.

### 7.10 MTU troubleshooting playbook

| Symptom | First check | Command / evidence |
|---|---|---|
| Small ping works, large fails | Path MTU / DF | `ping -M do -s 1472`, `tracepath` |
| TCP handshake works, TLS hangs | PMTUD black hole | Capture ICMP Type 3 Code 4; check MSS |
| Only tunneled traffic fails | Tunnel overhead | `show interface tunnel`, `ip mtu`, `ip tcp adjust-mss` |
| Only VXLAN traffic fails | Underlay MTU | `show interface`, `show platform`, capture outer frame |
| Intermittent large transfers | MTU mismatch or ECMP path | Per-path ping, traceroute, capture |
| Fragments seen but no reassembly | Fragment loss or ACL | `ip.frag_offset`, `ip.flags.mf`, reassembly timeout |
| Checksum bad on all packets | Offload | Capture on receiver; disable offload |
| PPPoE users fail large downloads | PPPoE MTU 1,492 | Clamp MSS 1,452; adjust MTU |
| IPsec tunnel fails large packets | ESP overhead | Lower tunnel MTU; clamp MSS; allow ICMP |
| Jumbo frames fail | End-to-end MTU mismatch | Verify every switch and NIC; ping with DF and 8,972 bytes |

Useful commands:

```text
show interface GigabitEthernet0/1
show ip interface GigabitEthernet0/1
show interface Tunnel0
show ip route 10.20.130.5
show ip cef 10.20.130.5
show ip traffic
show ip arp
```

Linux:

```bash
ip link show
ip addr show
ip route get 10.20.130.5
tracepath 10.20.130.5
ping -M do -s 1472 10.20.130.5
ss -i
```

Wireshark:

```text
ip.flags.df == 1 and icmp.type == 3 and icmp.code == 4
ip.frag_offset > 0 or ip.flags.mf == 1
ip.id == 0x1c46
```

### 7.11 Lab: reproduce a PMTUD black hole

1. Build a lab with a host, two routers, and a server.
2. Set the middle link MTU to 1,400 on both routers.
3. On the host, set the interface MTU to 1,500.
4. Block ICMP Type 3 Code 4 on the middle router’s egress ACL (simulate a firewall).
5. From the host, ping the server with `-M do -s 1472`. It should fail.
6. Ping with `-M do -s 1372` (1,400 − 28). It should succeed.
7. Try a TCP connection with a large payload. The handshake may succeed because SYN packets are small, but the TLS handshake or HTTP request may hang.
8. Capture on the host and the server. Observe the large packets leaving the host and never arriving at the server, with no ICMP feedback.
9. Remove the ACL and repeat. Observe the ICMP Type 3 Code 4 and the host’s reduced packet size.
10. Add `ip tcp adjust-mss 1360` on the tunnel or router and repeat. Observe the MSS option in the SYN and the smaller segments.

This lab is the single best way to internalize why “ping works but the website doesn’t” is often an MTU problem.

### 7.12 Lab: inspect fragmentation in Wireshark

1. Disable IPv4 reassembly in Wireshark preferences so you can see the fragments.
2. Capture a large UDP datagram or a ping with a large payload and DF cleared.
3. Filter `ip.flags.mf == 1 or ip.frag_offset > 0`.
4. For each fragment, record:
   - Identification
   - Total Length
   - MF
   - Fragment Offset
   - Payload length
5. Verify that the offsets are in 8-byte units and that the last fragment has MF = 0.
6. Re-enable reassembly and confirm that Wireshark reconstructs the original datagram.
7. Introduce a missing fragment (drop it with a firewall rule) and observe the reassembly failure and the ICMP Time Exceeded or the lack of response.

### 7.13 Gate 3

You may move to hierarchical design and operations when you can:

- Calculate fragment sizes and offsets for any MTU.
- Explain why non-last fragments must be multiples of 8 bytes.
- Explain PMTUD and reproduce a black hole.
- Configure MSS clamping on at least one platform.
- Calculate tunnel overhead for GRE, VXLAN, and IPsec.
- Troubleshoot “small packets work, large packets fail” from evidence.
- Explain the security risks of overlapping and tiny fragments.
# TIER 3 — ADVANCED: HIERARCHICAL ADDRESS DESIGN AND OPERATIONS

## 8. Designing an address plan that survives reality

A subnetting exercise ends when the numbers add up. An address plan begins when the numbers must survive growth, mergers, cloud migration, audits, outages, and a decade of people who were not in the room when it was designed. The difference is architecture.

### 8.1 Design principles

1. **Hierarchy before efficiency.** A slightly wasteful plan that aggregates cleanly is usually better than a perfectly packed plan that fragments the routing table.
2. **Allocate whole blocks, then carve.** Reserve a site block before assigning individual subnets. This keeps the site aggregate exact.
3. **Align at every boundary.** Every block must be aligned to its size. Alignment is what makes summarization possible.
4. **Separate by policy and failure domain.** Do not put guest, corporate, OT, and management networks in one summary if they have different security or availability requirements.
5. **Reserve contiguous growth.** Scattered holes are almost impossible to aggregate and easy to forget.
6. **Document intent, not just numbers.** A subnet without an owner, purpose, and lifecycle is a future incident.
7. **Automate the source of truth.** Spreadsheets drift. IPAM with validation and APIs survives.
8. **Design for renumbering avoidance.** Choose ranges that do not overlap partners, clouds, VPNs, or container networks.
9. **Keep IPv4 stable during IPv6 transition.** Dual-stack should not force a wholesale IPv4 renumbering.
10. **Make failure explicit.** A summary with a discard route fails closed; a summary without one can fail unpredictably.

### 8.2 Bit-sliced addressing

Bit-slicing assigns meaning to groups of bits in the address. For a `10.0.0.0/8` enterprise, you might define:

| Bits | Field | Example |
|---|---|---|
| 8 | Fixed private prefix `10` | 10 |
| 4 | Region | 0–15 |
| 4 | Site | 0–15 |
| 4 | Function | 0–15 |
| 4 | Segment | 0–15 |
| 8 | Host | 0–255 |

This produces a `10.RRSSFFHH` pattern with a /24 per segment. It is simple and highly aggregatable: all sites in a region share `10.R0.0.0/12` (if the region is the high nibble of the second octet), all functions in a site share `10.RS.0.0/16`, and so on.

The trade-off is rigidity. A /24 per segment may be too large for a 10-host IoT VLAN and too small for a 2,000-host building. You can use VLSM inside the site block instead of fixed /24s, but then the bit fields must reflect the actual allocation. A common compromise:

- Region and site are fixed bit fields.
- Function and segment are allocated with VLSM inside the site block.
- Host bits vary by segment.

Example: region `10.20.0.0/14`, site `10.20.128.0/20`, function sub-blocks inside the site. The site aggregate remains stable even as the internal VLSM changes.

Bit-slicing is not mandatory. It is a tool for large, stable organizations with predictable categories. Small organizations can use a simpler sequential plan with a strong IPAM.

### 8.3 Global multi-region plan

Suppose the enterprise operates in four regions and uses `10.20.0.0/14` (10.20.0.0 through 10.23.255.255):

| Region | Block | Sites | Summary to WAN |
|---|---|---|---|
| North America | 10.20.0.0/16 | HQ, DC1, DC2, branches | 10.20.0.0/16 |
| Europe | 10.21.0.0/16 | Regional HQ, DC, branches | 10.21.0.0/16 |
| Asia-Pacific | 10.22.0.0/16 | Regional HQ, DC, branches | 10.22.0.0/16 |
| Shared services / cloud | 10.23.0.0/16 | Cloud, shared, lab | 10.23.0.0/16 |
| Global aggregate | 10.20.0.0/14 | All regions | 10.20.0.0/14 |

The global aggregate `10.20.0.0/14` is exact: four /16s fill a /14. A WAN router can carry one route to the entire enterprise, plus more-specific routes for traffic engineering. The regional aggregates are exact /16s. Inside each region, the site plan follows the same pattern.

This is the payoff of hierarchy: the global routing table does not need to know about a single VLAN.

```mermaid
graph TD
    G["Global 10.20.0.0/14"] --> NA["North America 10.20.0.0/16"]
    G --> EU["Europe 10.21.0.0/16"]
    G --> AP["Asia-Pacific 10.22.0.0/16"]
    G --> SH["Shared / Cloud 10.23.0.0/16"]
    NA --> NAHQ["HQ 10.20.0.0/18"]
    NA --> NADC["DC 10.20.64.0/18"]
    NA --> NABR["Branches 10.20.128.0/19"]
    NA --> NAWAN["WAN 10.20.160.0/22"]
    NA --> NACL["Cloud 10.20.192.0/18"]
    EU --> EUHQ["EU HQ 10.21.0.0/18"]
    EU --> EUDC["EU DC 10.21.64.0/18"]
    AP --> APHQ["AP HQ 10.22.0.0/18"]
    AP --> APDC["AP DC 10.22.64.0/18"]
```

### 8.4 The enterprise plan as an operating model

The plan in section 4.4 is not just a table. It maps to an operating model:

| Layer | Address object | Owner | Change cadence |
|---|---|---|---|
| Global | 10.20.0.0/14 | Architecture board | Annual |
| Region | 10.20.0.0/16 | Regional network lead | Quarterly |
| Site | 10.20.128.0/20 | Site network engineer | Monthly |
| Function | 10.20.132.0/22 | Service owner | Per project |
| Segment | 10.20.132.0/24 | Network operations | Per change |
| Host | 10.20.132.10/32 | System/asset owner | Continuous |

Each layer has a different change frequency. The global and regional layers should be stable for years. The site layer should be stable for the life of the site. The function and segment layers change with projects. The host layer changes constantly.

If you allocate at the host layer without a stable parent, you cannot aggregate. If you change the global layer, you renumber the world. The hierarchy is a contract between change rates.

### 8.5 IPAM: the source of truth

An IP Address Management system is not a spreadsheet with prettier colors. It is the authoritative record of allocations, status, and relationships. A good IPAM has:

- **Hierarchical blocks:** parent-child containment with no overlap.
- **Status lifecycle:** planned, reserved, allocated, active, quarantined, reclaimed.
- **Metadata:** site, region, VLAN, VRF, purpose, owner, cost center, environment, security zone, DNS zone, DHCP scope.
- **DNS/DHCP integration:** forward and reverse zones, scopes, reservations, options.
- **Workflow:** request, approval, allocation, deployment, verification, release.
- **API and automation:** allocate, reserve, query, reconcile.
- **Audit trail:** who changed what, when, and why.
- **Validation:** alignment, overlap, containment, reserved ranges, cloud constraints.
- **Reconciliation:** compare IPAM to live devices, DHCP leases, DNS records, and cloud inventories.

A minimal schema:

| Field | Example | Why it matters |
|---|---|---|
| Block | 10.20.132.0/22 | Primary key |
| Parent | 10.20.128.0/20 | Hierarchy and aggregation |
| Site | Branch A | Ownership and failure domain |
| Region | North America | Routing and policy |
| VRF | CORP | Overlap and segmentation |
| VLAN | 120 | Layer 2 mapping |
| Purpose | Corporate Wi-Fi | Human context |
| Security zone | Internal | Policy |
| Environment | Production | Change control |
| Owner | Workplace IT | Accountability |
| Status | Active | Lifecycle |
| DNS zone | wifi.branch-a.example.com | Name resolution |
| DHCP scope | 10.20.132.10–10.20.135.254 | Address assignment |
| Gateway | 10.20.132.1 | First-hop |
| Reserved | 10.20.132.1–10.20.132.20 | Infrastructure |
| Created | 2026-12-07 | Audit |
| Last verified | 2026-12-07 | Hygiene |

The schema is intentionally redundant with the network. Redundancy is healthy when it is reconciled; it is dangerous when it is assumed.

### 8.6 Address lifecycle

```mermaid
stateDiagram-v2
    [*] --> Planned: Capacity request
    Planned --> Reserved: Approved, not deployed
    Reserved --> Allocated: Assigned to project
    Allocated --> Active: Configured and verified
    Active --> Quarantined: Incident or decommission
    Quarantined --> Reclaimed: Cleanup complete
    Reclaimed --> Reserved: Returned to pool
    Planned --> Rejected: Policy or overlap
    Rejected --> [*]
    Active --> Active: Periodic reconciliation
```

The lifecycle prevents the two most common IPAM failures: allocating a block that is already in use, and never reclaiming a block after decommission. A block in quarantine should not be reused until the DNS TTLs, firewall rules, monitoring, and certificates that reference it have expired or been updated.

### 8.7 Cloud address planning

Cloud networking repeats the same principles with different constraints:

- VPC/VNet address ranges are CIDR blocks, often /16 to /28.
- Subnets are regional or zonal, and some providers reserve addresses in each subnet.
- Route tables, security groups, NACLs, and transit gateways determine reachability.
- Peering and VPN require non-overlapping ranges.
- Load balancers, NAT gateways, and private endpoints consume addresses.
- IPv4 is often scarce or charged; IPv6 is increasingly available.

Provider differences (verify current limits before design):

| Provider | VPC/VNet size | Reserved addresses per subnet | Notes |
|---|---|---|---|
| AWS | /16 to /28 | Typically 5 | Network, router, DNS, future, broadcast |
| Azure | /16 to /29 (verify) | Typically 5 | Network, gateway, two DNS, broadcast |
| GCP | /8 to /29 (verify) | Typically 4 | Network, gateway, second-to-last, broadcast |

A cloud landing zone should have:

- A dedicated cloud aggregate, for example `10.23.0.0/16` or `10.20.192.0/18`.
- One block per environment (prod, staging, dev, shared).
- One block per region, aligned for summarization.
- A transit gateway or hub VPC for shared connectivity.
- A NAT egress design that does not overlap with on-premises NAT.
- A private DNS zone that matches the IPAM.
- A policy for public IPs and BYOIP.

Cloud route tables often have a default route to an internet gateway or NAT gateway. A summary that covers unallocated cloud space can black-hole; use explicit routes and a discard policy.

### 8.8 Kubernetes, containers, and overlay networks

Container networks are a major source of overlap:

- Kubernetes cluster CIDR (pod network), for example `10.244.0.0/16`.
- Service CIDR, for example `10.96.0.0/12`.
- Node CIDR, often a /24 per node from the cluster CIDR.
- CNI-specific overlay or native routing.
- Docker default bridge `172.17.0.0/16`.
- Docker user-defined networks, often `172.18.0.0/16` and up.
- Service mesh and ingress VIPs.

If any of these overlap with corporate, VPN, or cloud ranges, routing breaks in subtle ways. A pod IP that looks like a branch LAN address can be routed to the branch instead of the cluster. A service CIDR that overlaps a remote site can black-hole traffic.

Design rules:

1. Allocate a dedicated container aggregate, for example `10.23.128.0/17`, and carve cluster CIDRs from it.
2. Keep service CIDRs separate from pod CIDRs.
3. Keep VPN pools separate from all of the above.
4. Document CNI ranges in IPAM, even though they are not physical subnets.
5. Test overlap with `ip route get` and a routing simulator before deploying.
6. Use network policies and egress controls to limit lateral movement.

### 8.9 NAT and CGNAT as architecture

NAT is often treated as a configuration detail. At scale, it is an architecture component with performance, logging, and compliance consequences.

Types:

- **Static NAT:** one-to-one mapping, often for inbound services.
- **Dynamic NAT:** pool-based mapping.
- **PAT / NAT overload:** many-to-one with port translation, the common internet access model.
- **Twice NAT:** source and destination translated, often for mergers or overlapping networks.
- **CGNAT / NAT444:** carrier-grade NAT with a private shared address space (`100.64.0.0/10`) between the subscriber and the provider NAT.
- **NAT64 / DNS64:** IPv6-only clients reaching IPv4 services.
- **464XLAT:** combination of CLAT and PLAT for IPv4 applications on IPv6-only networks.

CGNAT implications:

- Address space: `100.64.0.0/10` is not private in the RFC 1918 sense; it is shared address space. Do not use it for corporate LANs unless you control the provider relationship.
- Port allocation: each subscriber gets a range of ports; logging is required for abuse attribution.
- Protocols: some protocols embed IP addresses (FTP, SIP, H.323) and need ALGs or traversal.
- Performance: state tables and port allocation can bottleneck; size accordingly.
- Hairpin: internal clients reaching an internal public VIP may need hairpin NAT.
- Legal: retention and privacy requirements for NAT logs vary by jurisdiction.

NAT is not a substitute for a good address plan. It hides overlap; it does not resolve it. Prefer unique addressing, VRFs, or a planned renumbering over indefinite NAT.

### 8.10 Anycast and service addressing

Anycast advertises the same prefix from multiple locations. Routing delivers each packet to the topologically nearest instance. It is used for DNS root servers, CDNs, DDoS scrubbing, and global load balancers.

Design considerations:

- **Prefix size:** a /32 host route is common for services; a /24 is common for a site’s anycast aggregate.
- **Routing:** BGP advertises the prefix; the network’s best-path decision determines the catch radius.
- **State:** stateless services (DNS, QUIC, HTTP/3) are natural fits. Stateful TCP anycast can work with consistent hashing or global load balancers, but connection migration and mid-flow path changes are tricky.
- **Failure:** withdrawing the prefix shifts traffic; a flapping prefix causes churn. Use BFD and a stable IGP.
- **Security:** anycast can be hijacked like any BGP prefix; use RPKI and prefix filters.
- **TTL:** TTL does not select the nearest instance; BGP does. TTL can limit the scope of a multicast or discovery protocol, not anycast.
- **Catch radius:** the set of users routed to an instance. It depends on the surrounding BGP topology, not on geography.
- **DDoS:** anycast spreads attack traffic across instances; scrubbing centers can absorb it. Without sufficient capacity, anycast can spread the outage.

### 8.11 Dual-stack and IPv4 stability

IPv6 does not replace IPv4 overnight. A dual-stack design runs both protocols, with parallel address plans:

- IPv4: regional /16, site /20, segment /24 or VLSM.
- IPv6: regional /32 or /40, site /48, segment /64.
- DNS: A and AAAA records, with happy eyeballs.
- Routing: separate address families, often with independent policies.
- Security: firewall rules for both; do not assume IPv6 is “just like IPv4.”
- Management: IPv6 loopbacks, link-local, and NDP.
- Transition: NAT64/DNS64 for IPv6-only clients, 464XLAT for legacy apps, or dual-stack everywhere.

Design rules:

1. Do not force IPv4 VLSM thinking onto IPv6. A /64 per segment is the default; do not subnet below /64 unless you have a specific reason (point-to-point /127 is an exception).
2. Keep the IPv4 plan stable during transition. Renumbering both families at once multiplies risk.
3. Allocate IPv6 provider-independent space if you need multihoming; use provider-assigned space only if you accept renumbering.
4. Plan DNS and reverse zones for both families.
5. Test applications for IPv6-only operation, not just dual-stack.

### 8.12 Mergers, acquisitions, and overlapping networks

Overlap is the hardest address-planning problem because it is political, not mathematical. Two organizations with `10.0.0.0/8` both believe they own it.

Options:

| Option | Pros | Cons | When to use |
|---|---|---|---|
| Renumber one side | Clean, end-to-end | Expensive, risky, slow | Long-term integration |
| VRFs | Fast isolation, no renumbering | Route leaking complexity, operational overhead | Temporary or permanent segmentation |
| NAT | Fast, hides overlap | Breaks end-to-end, ALGs, logging | Transition or limited connectivity |
| Dual-stack / new range | Clean for new services | Does not fix legacy | Greenfield or phased |
| Proxy / gateway | Limited scope | Application-specific | Point solutions |

Decision flow:

```mermaid
flowchart TD
    A["Overlap discovered"] --> B{"Can one side renumber<br/>within the merger timeline?"}
    B -- Yes --> C["Plan renumbering<br/>with parallel run and DNS"]
    B -- No --> D{"Is segregation acceptable<br/>long term?"}
    D -- Yes --> E["VRFs and controlled route leaking"]
    D -- No --> F{"Is connectivity limited<br/>to specific services?"}
    F -- Yes --> G["NAT or proxy with logging"]
    F -- No --> H["Revisit requirements<br/>or phase the integration"]
    C --> I["Validate with IPAM and lab"]
    E --> I
    G --> I
    H --> I
```

Renumbering checklist:

- Inventory every static IP, DNS record, certificate, ACL, NAT rule, monitoring check, and hard-coded application config.
- Lower DNS TTLs well in advance.
- Run old and new in parallel where possible.
- Use NAT or proxy for legacy clients during the transition.
- Update DHCP scopes, reservations, and options.
- Update firewall rules and security groups.
- Update routing advertisements and summarization.
- Test from every class of endpoint, including OT and voice.
- Keep the old range quarantined, not immediately reused.
- Communicate a rollback plan.

### 8.13 Capacity and growth math

Address capacity is a function of growth and allocation policy.

- **Current utilization:** assigned addresses / total addresses. But “assigned” is not “active”; use DHCP leases, ARP tables, and monitoring to find real utilization.
- **Growth rate:** users, devices, sites, cloud accounts. A 20% annual growth rate doubles in about 3.8 years (rule of 72).
- **Renumbering threshold:** if a site exceeds 70–80% utilization and has no contiguous reserve, plan expansion before it hits 90%.
- **Route table growth:** each site aggregate adds routes; summarization keeps the core table proportional to sites, not subnets.
- **Prefix fragmentation:** the number of prefixes, not just addresses, drives FIB scale. A plan with many small discontiguous blocks costs more than its address count suggests.

A simple capacity model:

`required addresses = current hosts × (1 + growth rate)^years × safety factor`

For example, 1,000 hosts, 20% growth, 3 years, 1.3 safety factor: 1,000 × 1.728 × 1.3 ≈ 2,246 addresses, so a /20 (4,094) is comfortable and a /21 (2,046) is insufficient.

### 8.14 The IPAM automation sequence

```mermaid
sequenceDiagram
    autonumber
    participant App as Service Team
    participant API as IPAM API
    participant Val as Validation Engine
    participant Net as Network Automation
    participant DNS as DNS / DHCP
    participant Mon as Monitoring

    App->>API: Request /24 for new segment<br/>site=BranchA, zone=internal
    API->>Val: Check parent capacity,<br/>alignment, overlap, policy
    Val-->>API: Valid, candidate 10.20.140.0/24
    API->>API: Reserve candidate,<br/>status=Reserved
    API-->>App: Reservation ID and candidate
    App->>API: Approve and deploy
    API->>Net: Generate config intent<br/>VLAN, SVI, gateway, ACL
    Net->>Net: Apply with idempotent pipeline
    Net->>DNS: Create forward and reverse records,<br/>DHCP scope and reservations
    DNS-->>Net: Confirmed
    Net->>Mon: Add subnet to monitoring,<br/>NetFlow and baseline checks
    Mon-->>API: Health confirmed
    API->>API: Mark Active, record audit trail
    API-->>App: Allocated and active
```

The sequence is intentionally explicit about validation, reservation, deployment, and verification. Skipping the reservation step causes double allocation. Skipping verification causes drift between IPAM and reality.

### 8.15 Design review checklist

Use this before approving any address plan:

- [ ] Business requirements and growth assumptions are documented.
- [ ] Parent block is unique and owned by the organization.
- [ ] Hierarchy maps to regions, sites, functions, and policy domains.
- [ ] Every block is aligned and contained in its parent.
- [ ] No overlaps with cloud, VPN, container, partner, or legacy ranges.
- [ ] VLSM allocations satisfy host counts with explicit growth.
- [ ] Infrastructure (gateways, VIPs, DHCP, DNS, OOB) is reserved.
- [ ] Summaries are exact or have a documented discard policy.
- [ ] Failure domains and security zones are respected.
- [ ] IPv6 plan exists or a transition strategy is documented.
- [ ] IPAM, DNS, DHCP, firewall, and monitoring are integrated.
- [ ] Renumbering and rollback are considered.
- [ ] The plan is reviewed by operations, security, and architecture.

### 8.16 Architecture Decision Record template

An ADR captures the decision and its consequences. A short template:

```text
Title: Address plan for Branch A expansion
Status: Proposed / Accepted / Superseded
Context: Branch A is at 78% utilization; a new building adds 400 hosts.
Decision: Expand Branch A from 10.20.128.0/20 to 10.20.128.0/19 by
reclaiming the adjacent /20 from the reserve, and renumber the guest
VLAN from 10.20.138.0/24 to 10.20.158.0/24.
Alternatives: (1) Add a second /20 elsewhere and route it separately;
(2) NAT the new building; (3) defer and monitor.
Consequences: One-time guest outage; DNS and firewall updates; the
branch aggregate remains exact; the reserve shrinks by one /20.
Validation: Lab test, DHCP/DNS reconciliation, routing table check.
```

### 8.17 Gate 3–4

You may move to the expert tier when you can:

- Design a multi-region plan with exact aggregation at each tier.
- Explain the trade-offs of bit-slicing, VLSM, and sequential allocation.
- Model cloud, container, VPN, and NAT overlap risks.
- Write an IPAM schema and a lifecycle.
- Defend a renumbering versus NAT versus VRF decision.
- Produce an ADR and a design-review checklist for a real scenario.
# TIER 4 — EXPERT: FORWARDING, PROTOCOLS, SECURITY, AND AUTOMATION

## 9. From prefix to forwarding decision

A prefix is an abstraction until a packet arrives. The expert-level question is: how does a router turn a 32-bit destination into an egress interface, next-hop MAC, and rewritten frame, at line rate, while the control plane is changing the table?

### 9.1 RIB, FIB, and the control plane

- **RIB (Routing Information Base):** the control-plane table built by routing protocols, static routes, connected routes, and policy. It contains candidates, metrics, administrative distances, and protocol-specific attributes.
- **FIB (Forwarding Information Base):** the data-plane table derived from the RIB. It contains the selected prefix, next-hop, egress interface, adjacency, and sometimes encapsulations.
- **Adjacency table:** the Layer 2 rewrite information for each next hop: destination MAC, source MAC, VLAN, and MTU.
- **LFIB:** the label forwarding table for MPLS.
- **Hardware tables:** TCAM, SRAM, hash tables, and on-chip caches that implement the FIB at line rate.

The control plane is optimized for correctness and policy. The data plane is optimized for speed. The FIB is the contract between them. When the FIB and RIB disagree, you get forwarding anomalies that a `show ip route` will not explain; you need `show ip cef`, `show adjacency`, or platform-specific FIB commands.

### 9.2 Longest prefix match algorithms

A router must find the most specific prefix that matches the destination. The naive approach is a linear scan of every prefix, which is too slow at millions of routes. Real implementations use specialized data structures.

| Algorithm | Lookup complexity | Update cost | Memory | Notes |
|---|---|---|---|---|
| Linear scan | O(N) | O(1) | Low | Only for tiny tables or software prototypes |
| Binary trie | O(W), W = 32 | O(W) | High pointer overhead | Simple, predictable |
| Path-compressed trie (Patricia) | O(W) | O(W) | Lower than binary trie | Compresses unary paths |
| Multibit trie | O(W/k) | More complex | Moderate | Looks at k bits per step |
| TCAM | O(1) | Slow, power-hungry | High cost/area | Ternary match, parallel |
| DIR-24-8 | ~2 memory accesses | Moderate | Moderate | Common for IPv4 |
| Hash-based | O(1) average | O(1) | Moderate | Needs collision handling and multiple tables |

A binary trie for IPv4 has at most 32 levels. Each bit of the destination selects a child. The longest matching prefix is the deepest marked node along the path. Path compression removes chains of single-child nodes, which reduces memory and lookup steps.

```mermaid
graph TD
    R["root"] --> B0["0"]
    R --> B1["1"]
    B0 --> P8["10.0.0.0/8"]
    P8 --> P16["10.20.0.0/16"]
    P16 --> P19["10.20.128.0/19"]
    P19 --> P20["10.20.128.0/20"]
    P20 --> P22["10.20.132.0/22"]
    P22 --> H["10.20.132.10/32"]
    P16 --> OTHER["other /16 branches"]
    P19 --> P19B["10.20.144.0/20"]
```

For a packet to `10.20.132.10`, the lookup walks the path `10/8 → 10.20/16 → 10.20.128/19 → 10.20.128/20 → 10.20.132/22 → /32`. The deepest marked node is the /32 host route. If the /32 were absent, the /22 would win. If the /22 were absent, the /20 would win, and so on.

TCAM stores prefixes as ternary entries: each bit can be 0, 1, or “don’t care.” All entries are compared in parallel, and the longest match is selected by priority. TCAM is fast but expensive in power, area, and cost; updates are slow and can cause table churn. Many platforms split IPv4 routes between TCAM and algorithmic tables, or use a hash-based FIB for host routes.

### 9.3 Prefix distribution and FIB scale

The global IPv4 routing table has grown to roughly one million prefixes. The exact number changes daily, but the order of magnitude matters:

- A full BGP table is large and growing.
- Hardware FIBs vary from a few thousand to several million entries depending on platform and license.
- Prefixes are not uniformly distributed; most are /24s, with a long tail of more-specifics.
- Route churn is driven by BGP updates, link flaps, and policy changes.
- Summarization reduces the number of prefixes, not just the number of addresses.

When someone says “we have plenty of address space,” ask about prefix count, not just addresses. A plan with 10,000 /28s consumes more FIB entries and creates more churn than a plan with 100 /20s, even if the total address count is similar.

### 9.4 The forwarding sequence

```mermaid
sequenceDiagram
    autonumber
    participant In as Ingress Line Card
    participant FIB as FIB / TCAM
    participant Adj as Adjacency Table
    participant ARP as ARP Cache
    participant CPU as Control Plane
    participant Out as Egress Line Card

    In->>In: Receive frame, verify FCS,<br/>strip L2, parse IPv4 header
    In->>FIB: Lookup destination 10.20.132.10
    FIB-->>In: Longest match 10.20.132.0/22<br/>next-hop 10.20.128.1, egress Gi0/2
    In->>Adj: Resolve adjacency for next-hop
    alt Adjacency present
        Adj-->>In: Destination MAC, VLAN, MTU
        In->>In: Decrement TTL, update checksum,<br/>rewrite L2, apply QoS
        In->>Out: Transmit frame
    else Adjacency missing
        Adj->>CPU: Punt or trigger ARP
        CPU->>CPU: ARP request for next-hop
        CPU-->>Adj: Install adjacency
        Adj-->>In: Retry forwarding
        In->>Out: Transmit frame
    end
```

The key expert insight: the FIB lookup is only half the decision. The adjacency must be resolved, and the rewrite must fit the egress MTU. A route can be present while the adjacency is incomplete, which is why “the route exists but traffic fails” is a real and common condition.

### 9.5 Routing protocol behaviour that changes the plan

#### OSPF

- Areas bound the LSDB and SPF scope. Area 0 is the backbone; all other areas must connect to it, directly or via a virtual link.
- ABRs summarize Type 3 LSAs with `area range`. ASBRs summarize Type 5 externals with `summary-address`.
- Type 1 and Type 2 LSAs stay within an area; they are not summarized across areas.
- NSSAs use Type 7 LSAs; the NSSA ABR translates or summarizes them.
- Stub areas block Type 5 externals; totally stubby areas block Type 3 and Type 5. This reduces table size but limits reachability.
- OSPF prefers intra-area routes over inter-area over external; the metric is cost, and the path selection is SPF.
- MTU mismatch, hello/dead mismatch, area mismatch, authentication mismatch, duplicate router ID, and network type mismatch are common adjacency failures.
- OSPF summarization can hide a component failure; a summary remains as long as one component is alive.

#### EIGRP

- DUAL computes successors (best) and feasible successors (loop-free backups). The feasibility condition compares the reported distance to the feasible distance.
- EIGRP summary routes have an administrative distance of 5 and a Null0 route, which prevents loops.
- `leak-map` allows selective more-specific advertisements alongside a summary.
- Query scope matters: a query that cannot be answered can cause stuck-in-active (SIA). Stub routing and summarization reduce query propagation.
- EIGRP classic metrics use bandwidth and delay; wide metrics add latency, jitter, and energy. Named mode is the modern configuration style.

#### BGP

- eBGP exchanges routes between autonomous systems; iBGP exchanges routes within an AS.
- iBGP requires a full mesh or route reflectors/confederations to avoid loops and scale.
- Best-path selection order includes weight, local preference, locally originated, AS_PATH length, origin, MED, eBGP over iBGP, IGP metric to next hop, oldest route, router ID, and cluster list. The exact order is platform- and implementation-specific after the main attributes.
- Aggregation is configured with `aggregate-address`, `summary-only`, `suppress-map`, `advertise-map`, and `as-set`.
- Prefix filters, max-prefix, RPKI, and IRR are mandatory at the edge.
- BGP is policy-first: a path can be technically reachable but not selected because of policy.
- BGP convergence is slower than IGP; BFD and graceful restart improve it but do not eliminate the fundamental path-vector behaviour.

#### IS-IS

- Level 1 is intra-area; Level 2 is the backbone. Level 1/2 routers connect them.
- NET addresses identify the router; wide metrics are the modern default.
- Summarization is configured at Level 1/2 boundaries.
- IS-IS is common in service provider and large data-center fabrics because it is extensible and stable.

#### MPLS, VXLAN, and EVPN

- MPLS labels switch packets through a provider core; VRFs isolate customer addresses.
- VXLAN encapsulates Layer 2 frames in UDP; a 24-bit VNI identifies the segment.
- EVPN uses BGP to distribute MAC and IP reachability, enabling efficient multitenancy.
- MTU overhead is real: VXLAN adds 50 bytes, MPLS adds 4 bytes per label, IPsec adds more.
- Summarization at the PE or border reduces the routes advertised into the core; the core does not need every tenant subnet.

#### SD-WAN

- An overlay tunnels traffic over one or more underlays (MPLS, internet, LTE/5G).
- BFD and application-aware routing select paths based on latency, jitter, loss, and SLA.
- Local internet breakout avoids backhauling SaaS traffic to HQ.
- Address planning must account for overlay tunnel endpoints, underlay addresses, and NAT at branches.
- Summarization at the branch and regional hub keeps the overlay routing table manageable.

### 9.6 Security at the address and routing layer

Subnetting is a security boundary. The mask determines the broadcast domain, the ACL scope, and the first-hop policy. Routing is a trust boundary. The following controls are baseline:

- **BCP 38 / ingress filtering:** drop packets with source addresses that could not legitimately originate from the ingress network. This is the single most effective anti-spoofing control.
- **uRPF:** unicast Reverse Path Forwarding checks that the source is reachable via the ingress interface. Strict mode is strongest; loose mode is weaker; feasible mode accounts for asymmetric routing.
- **RPKI / ROV:** publish Route Origin Authorizations and validate BGP announcements. Reject invalid origins at the edge.
- **IRR and prefix filters:** register routes and filter what you accept and advertise. Do not accept default or bogons from peers.
- **Max-prefix:** limit the number of prefixes a peer can send, with a shutdown or alert threshold.
- **TTL security (GTSM):** require TTL 255 on eBGP sessions to prevent remote spoofing.
- **TCP-AO / MD5:** protect BGP sessions from injection and reset attacks. TCP-AO is the modern choice.
- **Route leak prevention:** tag routes with communities, use prefix lists, and never advertise a summary that covers space you do not own.
- **RTBH (Remotely Triggered Black Hole):** advertise a host route to Null0 to drop attack traffic. Use with caution and automation.
- **FlowSpec:** distribute traffic-filtering rules via BGP to scrub DDoS traffic closer to the source.
- **First-hop security:** DHCP snooping, Dynamic ARP Inspection, port security, IPv6 RA Guard, ND inspection, and private VLANs.
- **Segmentation:** separate guest, IoT, OT, management, and corporate traffic into distinct subnets and VRFs/firewall zones. Do not rely on a flat /16.

A summary route is also a security object. If a summary covers a guest range and a corporate range, a route leak can expose guest traffic to corporate policy or vice versa. Keep summaries aligned with security zones.

### 9.7 Troubleshooting playbook

Troubleshooting is not guessing. It is the disciplined reduction of uncertainty.

#### The framework

1. **Define the symptom:** what exactly fails, for whom, since when, and how often?
2. **Scope the blast radius:** one host, one subnet, one site, one application, one direction?
3. **Establish a timeline:** what changed? Deployments, routing changes, DHCP changes, firewall changes, certificates, DNS?
4. **Collect evidence:** captures, counters, logs, route tables, ARP, DNS, NAT, interface statistics.
5. **Form hypotheses:** list at least three plausible causes.
6. **Design a discriminating test:** a test that distinguishes between hypotheses, not one that merely confirms the first idea.
7. **Fix the root cause:** not the symptom.
8. **Verify:** test the original symptom and adjacent paths.
9. **Document:** update the error log, IPAM, and runbook.

#### Command matrix

| Layer | Cisco IOS | Linux | What it tells you |
|---|---|---|---|
| L1 | `show interfaces` | `ip -s link` | Errors, CRC, duplex, speed |
| L2 | `show mac address-table`, `show arp` | `ip neigh`, `bridge fdb` | MAC learning, ARP |
| L3 | `show ip route`, `show ip cef` | `ip route`, `ip route get` | RIB/FIB choice |
| L3 | `show ip interface` | `ip addr` | MTU, masks, ACLs |
| L4 | `show ip nat translations` | `ss`, `conntrack -L` | NAT and sockets |
| L4 | `show ip access-lists` | `nft list ruleset` | Policy |
| Routing | `show ip ospf neighbor`, `show ip bgp` | `vtysh` / FRR | Protocol state |
| DNS | `nslookup`, `dig` | `dig`, `resolvectl` | Name resolution |
| Path | `traceroute`, `mtr` | `traceroute`, `mtr` | Hops and loss |
| Packets | SPAN + Wireshark | `tcpdump`, Wireshark | Ground truth |

#### Decision tree

```mermaid
flowchart TD
    A["Symptom reported"] --> B{"Is it one host<br/>or many?"}
    B -- One host --> C{"Local gateway reachable?"}
    C -- No --> D["Check L1/L2, VLAN,<br/>ARP, port security, DHCP"]
    C -- Yes --> E{"DNS resolves?"}
    E -- No --> F["Check DNS, search domains,<br/>firewall to resolver"]
    E -- Yes --> G{"TCP connects?"}
    G -- No --> H["Check route, ACL, NAT,<br/>firewall, SYN capture"]
    G -- Yes --> I["Application / TLS / MTU"]
    B -- Many hosts --> J{"One subnet or many?"}
    J -- One subnet --> K["Check SVI, gateway, DHCP,<br/>broadcast, L2 loop"]
    J -- Many subnets --> L{"One site or many?"}
    L -- One site --> M["Check site aggregate,<br/>WAN, routing, firewall"]
    L -- Many sites --> N["Check core, routing protocol,<br/>summary, DNS, cloud"]
    H --> O["Capture and compare<br/>ingress and egress"]
    I --> O
    K --> O
    M --> O
    N --> O
    O --> P["Root cause and fix"]
```

#### Case 1: duplicate IP address

Symptoms: intermittent connectivity, ARP flapping, “IP conflict” warnings, one host works while another fails.

Evidence:

- `arp -a` / `show ip arp` shows the MAC changing for one IP.
- `arping -I eth0 10.20.132.10` from Linux detects multiple responders.
- DHCP logs show a lease for the same address.
- Switch MAC table shows the address on two ports.

Root causes: static IP inside a DHCP pool, stale reservation, VM cloned without sysprep, container with a fixed IP, misconfigured HA VIP.

Fix: identify both MACs, shut the unauthorized port, correct DHCP/static assignment, enable DHCP snooping and DAI, add conflict detection. Prevent: exclude static addresses from DHCP pools, use reservations, monitor ARP changes.

#### Case 2: MTU black hole

Symptoms: ping works, TCP handshake works, TLS/HTTP hangs, large transfers stall, small requests succeed.

Evidence:

- `ping -M do -s 1472` fails; `-s 1372` succeeds.
- Capture shows large packets leaving the sender and not arriving.
- No ICMP Type 3 Code 4 reaches the sender.
- Tunnel or VXLAN interface has a lower MTU.

Root cause: PMTUD is blocked, or MSS is not clamped at a tunnel.

Fix: allow ICMP Type 3 Code 4, clamp MSS, lower tunnel MTU, verify end to end. Prevent: standardize tunnel MTU/MSS templates, monitor PMTUD failures.

#### Case 3: summary black hole

Symptoms: a site or subnet is unreachable from a remote region, but the site’s local routes look fine; the core has a summary route but no more-specific.

Evidence:

- `show ip route 10.20.130.5` on the core shows the summary, not the /20.
- `show ip bgp` or `show ip ospf` shows the component missing.
- `traceroute` stops at the core or follows a backup path.
- A discard route to Null0 is present or absent.

Root cause: the summary is still advertised after the component failed; or the summary covers unallocated space and there is no discard route; or a route filter removed the more-specific.

Fix: restore the component, withdraw the summary, add a more-specific backup, or add a discard route. Prevent: test component failure in the lab, monitor summary-to-specific consistency, document failure policy.

#### Case 4: asymmetric routing through a stateful firewall

Symptoms: TCP handshake completes, data stalls; one direction works, the other does not; ping may work.

Evidence:

- `traceroute` forward and reverse paths differ.
- Firewall session table shows only one direction or out-of-window drops.
- Capture on both sides shows SYN/ACK but no ACK, or ACK dropped.

Root cause: the return path bypasses the firewall, or NAT is applied on only one path, or the firewall’s state does not see the flow.

Fix: make the path symmetric with routing metrics, local preference, or policy; or use asynchronous routing support; or NAT consistently. Prevent: design symmetric paths for stateful devices, document traffic engineering.

#### Case 5: DHCP relay failure

Symptoms: clients on a new VLAN get APIPA or no address; other VLANs work.

Evidence:

- `show ip helper-address` on the SVI.
- DHCP server logs show no DISCOVER from the new subnet.
- Capture shows DISCOVER with `giaddr` 0.0.0.0 or the wrong relay address.
- Option 82 mismatch or VRF-aware relay missing.

Root cause: missing helper, wrong VRF, ACL blocking UDP 67/68, relay source interface not reachable, option 82 policy.

Fix: add the helper, correct the VRF, allow DHCP, set the relay source, fix option 82. Prevent: template the SVI configuration, test new VLANs in a lab, monitor DHCP scope utilization.

### 9.8 Automation: make the plan executable

The reference toolkit below is intentionally small and dependency-free. It implements the three operations you need most: summarize, allocate, validate. The code is tested and produces the same plan as the manual VLSM case.

```python
#!/usr/bin/env python3
"""Day 3 reference toolkit: summarize, allocate VLSM, validate."""
from __future__ import annotations
import ipaddress
from dataclasses import dataclass
from typing import Iterable

@dataclass(frozen=True)
class Allocation:
    name: str
    network: ipaddress.IPv4Network

def smallest_enclosing(prefixes: Iterable[str]) -> ipaddress.IPv4Network:
    """Return the shortest prefix covering every input prefix."""
    nets = [ipaddress.ip_network(p, strict=True) for p in prefixes]
    if not nets:
        raise ValueError("at least one prefix is required")
    lo = int(min(n.network_address for n in nets))
    hi = int(max(n.broadcast_address for n in nets))
    xor = lo ^ hi
    common = 32 if xor == 0 else 32 - xor.bit_length()
    return ipaddress.ip_network((lo, common), strict=False)

def prefix_for_hosts(hosts: int, allow_31: bool = False) -> int:
    """Smallest prefix with at least `hosts` usable addresses."""
    if hosts <= 0:
        raise ValueError("hosts must be positive")
    if allow_31 and hosts == 2:
        return 31
    if hosts == 1:
        return 32
    bits = (max(2, hosts + 2) - 1).bit_length()
    return 32 - bits

def vlsm(parent: str, requirements: list[tuple[str, int]]) -> list[Allocation]:
    """Allocate largest-first inside parent; return aligned allocations."""
    parent_net = ipaddress.ip_network(parent, strict=True)
    entries = []
    for name, hosts in requirements:
        p = prefix_for_hosts(hosts)
        entries.append((name, p, 1 << (32 - p)))
    entries.sort(key=lambda e: (-e[2], e[0]))
    cursor = int(parent_net.network_address)
    out: list[Allocation] = []
    for name, p, size in entries:
        cursor = (cursor + size - 1) // size * size
        out.append(Allocation(name, ipaddress.ip_network((cursor, p), strict=False)))
        cursor += size
    used = sum(size for _, _, size in entries)
    if used > parent_net.num_addresses:
        raise ValueError(f"requirements need {used} > {parent_net.num_addresses} addresses")
    if cursor - 1 > int(parent_net.broadcast_address):
        raise ValueError("allocation ran past the parent block")
    return out

def validate(parent: str, allocations: list[Allocation]) -> None:
    parent_net = ipaddress.ip_network(parent, strict=True)
    for a in allocations:
        n = a.network
        if not (int(n.network_address) >= int(parent_net.network_address) and
                int(n.broadcast_address) <= int(parent_net.broadcast_address)):
            raise ValueError(f"{a.name} {n} is outside {parent_net}")
        if int(n.network_address) % n.num_addresses != 0:
            raise ValueError(f"{a.name} {n} is not aligned")
    for i, a in enumerate(allocations):
        for b in allocations[i+1:]:
            if a.network.overlaps(b.network):
                raise ValueError(f"{a.name} {a.network} overlaps {b.name} {b.network}")

if __name__ == "__main__":
    parent = "10.50.0.0/21"
    reqs = [("corporate", 900), ("wifi", 400), ("voice", 200),
            ("guest", 100), ("iot", 50), ("mgmt", 25), ("lab", 12),
            ("wan1", 2), ("wan2", 2), ("wan3", 2)]
    allocs = vlsm(parent, reqs)
    validate(parent, allocs)
    print(f"Parent: {parent}")
    for a in allocs:
        n = a.network
        print(f"{a.name:10s} {str(n):18s} usable={n.num_addresses-2:4d} "
              f"range={n.network_address+1}-{n.broadcast_address-1}")
    print(f"Summary: {smallest_enclosing([str(a.network) for a in allocs])}")
    print("Validation: PASS (aligned, contained, non-overlapping)")
```

Observed output:

```text
Parent: 10.50.0.0/21
corporate  10.50.0.0/22       usable=1022 range=10.50.0.1-10.50.3.254
wifi       10.50.4.0/23       usable= 510 range=10.50.4.1-10.50.5.254
voice      10.50.6.0/24       usable= 254 range=10.50.6.1-10.50.6.254
guest      10.50.7.0/25       usable= 126 range=10.50.7.1-10.50.7.126
iot        10.50.7.128/26     usable=  62 range=10.50.7.129-10.50.7.190
mgmt       10.50.7.192/27     usable=  30 range=10.50.7.193-10.50.7.222
lab        10.50.7.224/28     usable=  14 range=10.50.7.225-10.50.7.238
wan1       10.50.7.240/30     usable=   2 range=10.50.7.241-10.50.7.242
wan2       10.50.7.244/30     usable=   2 range=10.50.7.245-10.50.7.246
wan3       10.50.7.248/30     usable=   2 range=10.50.7.249-10.50.7.250
Summary: 10.50.0.0/21
Validation: PASS (aligned, contained, non-overlapping)
```

The allocator’s key line is the alignment:

```python
cursor = (cursor + size - 1) // size * size
```

This rounds the cursor up to the next multiple of the block size. It is the same operation a router performs when it validates a prefix, and the same operation you perform mentally when you find the next aligned block.

#### Tests that should run in CI

```python
import ipaddress

def test_alignment():
    for net in allocations:
        assert int(net.network_address) % net.num_addresses == 0

def test_no_overlap():
    for i, a in enumerate(allocations):
        for b in allocations[i+1:]:
            assert not a.overlaps(b)

def test_containment():
    parent = ipaddress.ip_network("10.20.0.0/16")
    for net in allocations:
        assert net.subnet_of(parent)

def test_summary_is_exact():
    summary = smallest_enclosing([str(n) for n in allocations])
    assert sum(n.num_addresses for n in allocations) == summary.num_addresses
```

#### Ansible

Ansible’s `ipaddr` filter can compute network, broadcast, wildcard, and next subnet:

```yaml
- name: Derive network facts
  ansible.builtin.set_fact:
    network: "{{ '10.20.132.10/22' | ansible.netcommon.ipaddr('network') }}"
    broadcast: "{{ '10.20.132.10/22' | ansible.netcommon.ipaddr('broadcast') }}"
    wildcard: "{{ '10.20.132.0/22' | ansible.netcommon.ipaddr('wildcard') }}"
    next_subnet: "{{ '10.20.132.0/22' | ansible.netcommon.ipaddr('next_subnet') }}"
```

Use the filter to generate router configuration from a source of truth, then run `--check --diff` before applying. Do not let a template be the source of truth; the IPAM should be.

#### Terraform

Terraform’s `cidrsubnet` and `cidrhost` functions are useful for cloud plans:

```hcl
locals {
  vpc_cidr      = "10.23.0.0/16"
  prod_subnet   = cidrsubnet(local.vpc_cidr, 4, 0)   # 10.23.0.0/20
  staging_subnet = cidrsubnet(local.vpc_cidr, 4, 1)  # 10.23.16.0/20
  dev_subnet    = cidrsubnet(local.vpc_cidr, 4, 2)   # 10.23.32.0/20
  first_host    = cidrhost(local.prod_subnet, 10)    # 10.23.0.10
}
```

The `cidrsubnet` function takes a prefix, a number of additional bits, and a network number. It is convenient but easy to misuse: `cidrsubnet("10.23.0.0/16", 4, 3)` produces `10.23.48.0/20`, not `10.23.3.0/20`. Always print the plan before applying.

#### CI pipeline

```mermaid
sequenceDiagram
    autonumber
    participant Dev as Network Engineer
    participant Git as Git Repository
    participant CI as CI Pipeline
    participant IPAM as IPAM API
    participant Lab as Lab / Dry Run
    participant Prod as Production

    Dev->>Git: Commit plan.yaml + templates
    Git->>CI: Trigger validation
    CI->>CI: Parse YAML, check schema
    CI->>CI: Assert alignment, containment,<br/>no overlap, host counts
    CI->>IPAM: Query existing allocations
    IPAM-->>CI: Current state
    CI->>CI: Diff desired vs current
    alt Validation fails
        CI-->>Dev: Fail with evidence
    else Validation passes
        CI->>Lab: Render config, apply dry run
        Lab-->>CI: Diff and test results
        CI->>Prod: Approval gate and apply
        Prod-->>CI: Post-check results
        CI-->>Dev: Merge and deploy evidence
    end
```

### 9.9 Capacity and failure math

#### Availability

For components in series (both must work):

`A_total = A1 × A2 × ... × An`

For components in parallel (at least one must work):

`A_total = 1 − (1 − A1)(1 − A2) ... (1 − An)`

Examples:

- Two serial 99.9% components: 0.999 × 0.999 = 0.998001, or 99.8001%.
- Two parallel 99.9% components: 1 − (0.001 × 0.001) = 0.999999, or 99.9999%.
- Five nines is 99.999%, or about 5.26 minutes of downtime per year.
- Four nines is 99.99%, or about 52.6 minutes per year.

A summary route can reduce availability if it hides a failure and attracts traffic to a black hole. A more-specific route with a backup path can improve availability, but it increases table size and complexity.

#### Convergence

- IGP convergence depends on failure detection, SPF computation, and FIB update.
- BFD can detect failures in milliseconds; without it, routing protocol hellos may take seconds.
- Summarization hides churn from upstream routers, which improves stability but slows failure propagation.
- Fast reroute (FRR) and TI-LFA precompute backup paths; they are not a substitute for a correct address plan.
- Route dampening can suppress flapping routes but may also delay legitimate convergence.

#### Blast radius

- A flat /16 with thousands of hosts has a large broadcast domain, large ARP table, and large failure domain.
- A /24 with 254 hosts is a common access-segment size; it keeps broadcasts and ARP manageable.
- A /22 with 1,022 hosts may be appropriate for a large wired VLAN, but monitor broadcast and ARP rates.
- A summary that covers multiple sites increases blast radius if it black-holes.
- A VLAN that spans buildings increases Layer 2 failure domain; route between buildings instead.

#### Address and prefix scale

- ARP/ND table size limits the number of neighbors a device can support.
- DHCP pool size limits the number of clients; lease time affects churn.
- NAT session table size limits concurrent translations; CGNAT port allocation limits subscribers.
- FIB size limits the number of prefixes; TCAM updates are slower than reads.
- Route churn affects CPU and convergence; summarization and prefix filters reduce it.

### 9.10 Gate 4–5

You may move to the god tier when you can:

- Explain RIB, FIB, adjacency, and LPM with a packet walk.
- Compare trie, TCAM, and hash-based lookup.
- Explain OSPF, EIGRP, BGP, and IS-IS summarization behaviour.
- Design routing security controls (BCP38, uRPF, RPKI, max-prefix, GTSM).
- Troubleshoot duplicate IP, MTU, summary black hole, asymmetry, and DHCP relay.
- Write and test an allocator/validator, and integrate it into CI.
- Compute availability and blast radius for a redundant design.
# TIER 5 — GOD TIER: PRIMARY SOURCES, FORMAL REASONING, AND DESIGN AT SCALE

## 10. Reading RFC 791 like an engineer

RFC 791, “Internet Protocol,” was published in September 1981. It replaced RFC 760 and defined the IPv4 datagram, addressing, fragmentation, and the header fields you have been using. Reading it is not nostalgia. It is how you resolve vendor ambiguities, understand why a field exists, and recognize when a “best practice” is actually a deviation from the standard.

### 10.1 The design intent

RFC 791 opens with a statement of scope: the protocol is designed for use in interconnected systems of packet-switched computer communication networks, with minimal assumptions about the underlying networks. The key design choices:

- **Datagrams are independent.** Each packet carries enough information to be routed without per-flow state in the network.
- **The network is best effort.** There is no guarantee of delivery, ordering, or duplicate suppression.
- **Fragmentation is allowed.** Gateways may fragment; destinations reassemble.
- **Addresses are fixed length.** 32 bits, with a network/host split defined by the address format and, later, by masks.
- **The header is variable length.** Options allow extensibility, at a cost in processing.

These choices explain why IPv4 is resilient and why it is hard to secure. The network does not maintain flow state, so filtering, NAT, and QoS must be added as overlays. The address is both an identifier and a locator, which makes mobility and multihoming difficult. IPv6 separates some of these concerns but does not eliminate the tension.

### 10.2 Field definitions and requirements

RFC 791 defines each field with a set of requirements. The exact wording matters:

- **Version:** “The Version field indicates the format of the internet header.” For IPv4, 4.
- **IHL:** “Internet Header Length is the length of the internet header in 32 bit words, and thus points to the beginning of the data.” Minimum 5, maximum 15.
- **Type of Service:** precedence, delay, throughput, reliability. Modern DSCP/ECN replaces the semantics but reuses the byte.
- **Total Length:** “The length of the datagram, measured in octets, including internet header and data.” Maximum 65,535.
- **Identification:** “An identifying value assigned by the sender to aid in assembling the fragments of a datagram.”
- **Flags:** three bits; bit 0 reserved, bit 1 DF, bit 2 MF.
- **Fragment Offset:** “This field indicates where in the datagram this fragment belongs.” Measured in 8-octet units.
- **Time to Live:** “This field indicates the maximum time the datagram is allowed to remain in the internet system.” Originally seconds; in practice, hops.
- **Protocol:** “This field indicates the next level protocol used in the data portion of the internet datagram.”
- **Header Checksum:** “A checksum on the header only.” Recomputed at each gateway because TTL changes.
- **Source Address:** the sender.
- **Destination Address:** the receiver.
- **Options:** variable length, padded to a 32-bit boundary.

RFC 791 uses “shall,” “should,” and “may” in the style of early standards. Later documents (RFC 1122, RFC 1812) refine the requirements for hosts and routers. For example, RFC 1122 requires hosts to reassemble datagrams of at least 576 bytes, and RFC 1812 specifies router behaviour for fragmentation, redirects, and source routing.

### 10.3 The fragmentation algorithm in the RFC

RFC 791 describes fragmentation as a procedure:

1. If the datagram is larger than the maximum transmission size of the next network, the gateway may fragment it.
2. The header is copied to each fragment, with the Total Length, Flags, Fragment Offset, and Header Checksum adjusted.
3. The data is divided into fragments whose lengths (except the last) are multiples of 8 octets.
4. The first fragment has offset 0; the last has MF = 0.
5. The destination reassembles using the source, destination, protocol, and Identification.

The RFC also notes that fragmentation can be avoided by setting DF, in which case the gateway should return an ICMP Destination Unreachable with code 4 (Fragmentation Needed and DF Set). That is the seed of PMTUD.

Two subtleties:

- The RFC says the gateway “may” fragment, not “must.” A router can drop and rely on PMTUD, and many modern routers do for DF traffic. For non-DF traffic, fragmentation is still permitted in IPv4.
- The RFC’s TTL is in seconds, but the operational interpretation is a hop count. Each gateway decrements by at least one, and may decrement more if it holds the packet. Modern stacks decrement by one per hop.

### 10.4 The checksum algorithm

RFC 791 defines the header checksum as the 16-bit one’s complement of the one’s complement sum of all 16-bit words in the header, with the checksum field set to zero. The receiver computes the same sum including the checksum; if the result is all ones (`0xFFFF`), the header is valid.

Properties:

- It detects single-bit errors and many multi-bit errors, but it is not a cryptographic integrity check.
- It is endian-sensitive; the sum is over 16-bit words in network byte order.
- It must be recomputed when TTL changes, or updated incrementally.
- It covers only the header, not the payload. TCP/UDP checksums cover the payload and a pseudo-header.

RFC 1624 discusses incremental checksum updates and the “checksum of a checksum” pitfall. The equation is:

`HC' = ~(~HC + ~m + m')`

where `HC` is the old checksum, `m` is the old value of the changed 16-bit word, and `m'` is the new value. The double complement is easy to get wrong; many implementations recompute the whole header instead.

### 10.5 Options and the extensibility problem

IPv4 options were intended to provide flexibility:

- Security and handling restrictions.
- Loose and strict source routing.
- Record route.
- Timestamp.
- Stream ID.

In practice, options are rarely used and often dropped because:

- They complicate hardware parsing.
- They create security risks (source routing, router alert).
- They are not consistently supported across vendors.
- They increase header size and reduce payload.

The result is a protocol that is technically extensible but operationally rigid. IPv6 moved extensibility to extension headers, which are more structured but still subject to filtering and parsing inconsistency.

### 10.6 RFC 791 versus modern practice

| Topic | RFC 791 | Modern practice |
|---|---|---|
| TTL | Seconds, minimum decrement | Hop count, decrement by 1 |
| Type of Service | Precedence, delay, throughput, reliability | DSCP + ECN |
| Fragmentation | Gateways may fragment | Prefer PMTUD; avoid fragmentation; IPv6 forbids router fragmentation |
| Options | Supported | Often disabled or dropped |
| Source routing | Supported | Disabled for security |
| Checksum | Header checksum | Still present in IPv4; removed in IPv6 |
| Address classes | Implied by high-order bits | CIDR, classless |
| Broadcast | Defined | Still used; IPv6 uses multicast |
| Reassembly | Destination | Destination; firewalls may normalize |

The gap between the RFC and practice is where god-tier engineers work. You need to know what the standard requires, what the vendor implements, and what the operational policy is. When these three disagree, the packet capture is the arbiter.

### 10.7 RFC 1122 and RFC 1812 requirements

RFC 1122 (host requirements) and RFC 1812 (router requirements) turn the original specification into implementable requirements. Key points:

- Hosts must reassemble datagrams of at least 576 bytes.
- Hosts must be able to send datagrams of at least 576 bytes.
- Routers must not fragment a datagram with DF set; they must send ICMP Fragmentation Needed.
- Routers should send ICMP Time Exceeded when TTL expires.
- Routers should not send ICMP redirects for routes learned via ICMP redirect.
- Routers must not forward packets to `0.0.0.0/8`, `127.0.0.0/8`, or other special addresses.
- Routers should implement source address validation where feasible.

These requirements explain many “why is this packet dropped?” behaviours. A router that forwards a packet with a source of `127.0.0.1` is non-compliant; a host that cannot reassemble 576 bytes is broken.

---

## 11. Formal prefix algebra

God-tier understanding means you can prove the rules, not just apply them. This section formalizes CIDR.

### 11.1 Prefixes as intervals

An IPv4 address is an integer in `[0, 2^32 − 1]`. A prefix `/p` with network address `N` represents the interval:

`P = [N, N + 2^(32−p) − 1]`

where `N` is a multiple of `2^(32−p)`. The size of the interval is `2^(32−p)`.

Examples:

- `10.20.128.0/19` = `[10.20.128.0, 10.20.159.255]`, size 8,192.
- `10.20.144.0/20` = `[10.20.144.0, 10.20.159.255]`, size 4,096.
- `10.20.128.0/20` = `[10.20.128.0, 10.20.143.255]`, size 4,096.

### 11.2 The laminar family theorem

**Theorem:** Any two CIDR prefixes are either disjoint or one contains the other.

**Proof:** Let `P1` be a `/p1` prefix with network `N1`, and `P2` a `/p2` prefix with network `N2`. Without loss of generality, assume `p1 <= p2` (P1 is the shorter prefix, so it is at least as large). If `N2` lies inside `P1`, then because `P1` is aligned to its size and `P2` is smaller, the entire interval of `P2` lies inside `P1`; otherwise `N2` lies outside `P1`, and because `P2` is contained in the aligned block of size `2^(32−p2)` that contains `N2`, it cannot cross into `P1` without `N2` being inside `P1`. Therefore `P1` and `P2` are either disjoint or `P2` is contained in `P1`. If `p1 = p2`, they are either identical or disjoint. QED.

This is why routing tables can be organized as a trie and why longest-prefix match is well-defined. It is also why a summary and its components can coexist without ambiguity: the summary contains the components, and the components are more specific.

### 11.3 Containment test

`P2 ⊆ P1` if and only if:

- `p2 >= p1`, and
- `N2 AND mask(p1) = N1`.

Example: is `10.20.144.0/20` inside `10.20.128.0/19`?

- `p2 = 20 >= p1 = 19`.
- `10.20.144.0 AND 255.255.224.0 = 10.20.128.0 = N1`. Yes.

Example: is `10.20.160.0/22` inside `10.20.128.0/19`?

- `p2 = 22 >= 19`.
- `10.20.160.0 AND 255.255.224.0 = 10.20.160.0`, not `10.20.128.0`. No. The /22 is outside the /19 (it starts after 159).

### 11.4 The smallest enclosing prefix theorem

**Theorem:** The smallest prefix containing a set of addresses is the longest common prefix (LCP) of the lowest and highest addresses in the set.

**Proof sketch:** Any prefix containing the set must contain the interval from the lowest to the highest address. The smallest aligned interval containing that range is determined by the highest differing bit between the two endpoints; all bits above that bit are common and fixed, and the prefix length is the number of common leading bits. The LCP is exactly that prefix. QED.

This theorem justifies the XOR algorithm. It also shows why the summary can include addresses not in the set: the smallest aligned interval may be larger than the union of the input prefixes.

### 11.5 Exact aggregation

Let `S` be a set of prefixes. An aggregate `A` is exact if:

`A = ∪ P` for `P ∈ S`.

For a set of aligned, power-of-two blocks, exact aggregation is equivalent to repeatedly merging sibling prefixes:

- Two `/p` siblings that share a `/p−1` parent merge into that parent.
- Repeat until no siblings remain.

Example: four /24s `10.20.4.0`, `5.0`, `6.0`, `7.0` merge into `10.20.4.0/22`. The merge is exact because the four /24s are the two children of `10.20.4.0/23` and `10.20.6.0/23`, which are the two children of `10.20.4.0/22`.

If the set has holes, exact aggregation may be impossible at a single prefix. You can either:

- Use multiple prefixes that cover the set exactly.
- Use a larger summary plus a discard route for the holes.
- Use a more specific route for the holes to a different next hop.

### 11.6 Minimal prefix cover

The problem of covering a set of addresses with the fewest prefixes is related to set cover. For a set of prefixes that forms a subtree, the canonical sibling merge is optimal. For an arbitrary set of addresses with exceptions, the problem can become combinatorial. In practice:

- Aggregate hierarchical allocations by merging siblings.
- Keep exceptions as more-specifics.
- Do not chase theoretical optimality at the cost of operational complexity.
- Use a tool to compute the cover and verify it.

A canonical algorithm:

1. Start with the list of prefixes, sorted by address.
2. Merge adjacent siblings of the same length into their parent.
3. Repeat until no merges are possible.
4. Remove prefixes contained in another prefix.
5. Verify that the union equals the original set; if not, you have a hole.

This is deterministic and easy to test.

### 11.7 Longest-prefix-match correctness

**Claim:** For a set of prefixes and a destination address `d`, the LPM result is the unique prefix with the largest `p` such that `d ∈ P`.

**Proof:** By the laminar family theorem, the prefixes containing `d` form a chain under containment: if two contain `d`, one contains the other. The largest prefix length is the smallest set in the chain, and it is unique because two distinct prefixes of the same length containing `d` would be identical (they are aligned and have the same size). QED.

This is why LPM is deterministic even when multiple routes match. The only ambiguity is when multiple routes have the same prefix length and different next hops; then the tie-break is administrative distance, metric, or ECMP.

### 11.8 Trie depth and lookup complexity

A binary trie has depth at most 32. A lookup visits at most 32 nodes, so the worst-case complexity is O(32) = O(1) for fixed-width IPv4. A multibit trie visits fewer nodes but each node has more children. A TCAM performs a parallel match in O(1) but with hardware constraints.

Memory is the real constraint:

- A binary trie with one node per bit can have up to `2^(33)−1` nodes in the worst case, though real tables are much smaller.
- Path compression reduces unary chains.
- Multibit tries trade memory for fewer memory accesses.
- TCAM entries are limited and expensive.

### 11.9 Failure-domain algebra

A summary `A` covering components `C1...Cn` has a failure policy. If a component fails:

- If the summary is withdrawn, traffic follows a less-specific route.
- If the summary remains, traffic to the failed component is black-holed unless a more-specific backup exists.
- If a discard route covers the hole, traffic is dropped deterministically.

The availability of the summary path is not simply the availability of the components. It depends on the routing policy and the failure detection. A summary can improve stability by hiding churn, but it can also hide a failure from upstream. This is a trade-off, not a free win.

---

## 12. Hardware, performance, and scale

### 12.1 The packet pipeline

A modern switch or router pipeline:

1. **Parser:** identifies headers, VLANs, MPLS labels, tunnels, and metadata.
2. **Lookup:** FIB/TCAM/hash for destination, ACL, QoS, NAT, and policy.
3. **Decision:** drop, forward, mirror, trap to CPU, or apply encapsulation.
4. **Rewrite:** decrement TTL, update checksum, rewrite MACs, push/pop labels, encapsulate.
5. **Traffic manager:** queue, shape, schedule, mark ECN, drop.
6. **Egress:** transmit.

The pipeline is pipelined and often runs at a fixed packet rate per stage. Features that require multiple passes or CPU intervention reduce throughput. Fragmentation, options, and ICMP generation are often slow-path operations.

### 12.2 TCAM and hash tables

- **TCAM:** parallel ternary match; ideal for ACLs and LPM; expensive in power and area; updates are slow and can cause brief drops.
- **SRAM:** fast, dense, but not ternary; used for exact-match tables and adjacency.
- **Hash:** exact-match lookups for host routes, MAC tables, and flows; collisions require chaining or multiple probes.
- **Algorithmic LPM:** tries and DIR-24-8 use memory accesses instead of TCAM; more scalable for large tables but sensitive to memory latency.

A platform may use TCAM for ACLs and a hash/trie for routes, or vice versa. The exact architecture matters when you push scale.

### 12.3 Route churn and control-plane load

BGP churn consumes CPU, memory, and FIB update bandwidth. Summarization reduces churn propagation. Prefix filters and max-prefix protect the control plane. Route dampening can suppress flaps but may delay convergence. Graceful restart and BFD improve availability but add state.

### 12.4 Offload and capture artifacts

Modern NICs offload:

- Checksum computation (IPv4, TCP, UDP).
- Segmentation (TSO/GSO).
- Receive coalescing (GRO).
- VLAN insertion/stripping.
- Encapsulation.

A capture taken before the NIC computes the checksum can show a bad checksum. A capture taken after GRO can show a giant “packet” that never existed on the wire. A capture taken on the sender can show a different packet size than the receiver because of TSO. Always note the capture point and the offload state.

### 12.5 XDP, eBPF, and DPDK

- **XDP:** early packet processing in the NIC driver; can drop, redirect, or pass packets before the kernel stack.
- **eBPF:** programmable kernel hooks for tracing, filtering, and load balancing.
- **DPDK:** user-space packet processing for high throughput.
- **P4:** programmable data-plane pipelines.

These technologies let you implement custom forwarding, but they also let you create new failure modes. Test them with the same rigor as hardware.

---

## 13. Capstone: Northwind Global address architecture

### 13.1 Scenario

Northwind Global has:

- 5,000 users at HQ.
- 40 branches, about 300 users each.
- Three primary data centers (NA, EU, APAC) and one DR site.
- A hybrid cloud footprint with production, staging, development, and shared services.
- Guest Wi-Fi, IoT, OT, voice, management, and out-of-band networks.
- A remote-access VPN for 2,000 concurrent users.
- Kubernetes clusters with pod and service networks.
- A merger with a company that uses `10.0.0.0/8` heavily; overlap must be managed.

### 13.2 Requirements and constraints

- Use a single private aggregate with room for 10 years of growth.
- Keep each region summarizable to one prefix.
- Keep security zones separate: corporate, guest, IoT, OT, management, OOB.
- Support dual-stack eventually; IPv4 plan must remain stable.
- Avoid overlap with the merger, VPN, containers, and cloud.
- Provide a disaster-recovery path and a documented failure policy.
- Automate validation and IPAM.

### 13.3 Proposed plan

Parent: `10.40.0.0/14` (10.40.0.0–10.43.255.255).

| Region | Block | Purpose |
|---|---|---|
| North America | 10.40.0.0/16 | HQ, DC1, DC2/DR, branches |
| Europe | 10.41.0.0/16 | Regional HQ, DC, branches |
| Asia-Pacific | 10.42.0.0/16 | Regional HQ, DC, branches |
| Shared / cloud | 10.43.0.0/16 | WAN, VPN, containers, cloud, shared services |

North America:

| Function | Prefix | Notes |
|---|---|---|
| HQ | 10.40.0.0/18 | 0–63 |
| DC1 | 10.40.64.0/19 | 64–95 |
| DC2 / DR | 10.40.96.0/19 | 96–127 |
| Branches | 10.40.128.0/17 | 128–255; 40 branches at /23 each |

HQ sub-plan:

| Segment | Prefix | Usable |
|---|---|---|
| Corporate wired | 10.40.0.0/22 | 1,022 |
| Corporate Wi-Fi | 10.40.4.0/22 | 1,022 |
| Voice | 10.40.8.0/23 | 510 |
| Guest | 10.40.10.0/23 | 510 |
| IoT | 10.40.12.0/24 | 254 |
| OOB management | 10.40.13.0/24 | 254 |
| Local services | 10.40.14.0/24 | 254 |
| Printers | 10.40.15.0/24 | 254 |
| Labs | 10.40.16.0/21 | 2,046 |
| Reserve | 10.40.24.0/22 | 1,022 |
| Transition reserve | 10.40.28.0/22 | 1,022 |
| Future buildings | 10.40.32.0/19 | 8,190 |

Branch allocation (40 branches, each /23, starting at 10.40.128.0):

| Branch | Prefix | Usable |
|---|---|---|
| Branch 01 | 10.40.128.0/23 | 510 |
| Branch 02 | 10.40.130.0/23 | 510 |
| Branch 03 | 10.40.132.0/23 | 510 |
| ... | ... | ... |
| Branch 40 | 10.40.206.0/23 | 510 |

The branch aggregate `10.40.128.0/17` covers 128 /24s; 40 branches × 2 /24s = 80 /24s, leaving 48 /24s reserve. If each branch needs more than 510 hosts, use a /22 for selected branches and reduce the count or expand the aggregate.

EU and APAC follow the same pattern:

| Region | HQ | DC | Branches |
|---|---|---|---|
| EU | 10.41.0.0/18 | 10.41.64.0/19 | 10.41.128.0/17 |
| APAC | 10.42.0.0/18 | 10.42.64.0/19 | 10.42.128.0/17 |

In each region the `x.96.0/19` block is held as a second-DC or reserve block, so the region still fills its `/16` exactly when that block is allocated.

Shared / cloud `10.43.0.0/16`:

| Function | Prefix | Notes |
|---|---|---|
| WAN transit | 10.43.0.0/22 | /30s and /31s |
| Loopbacks | 10.43.4.0/24 | /32 per device |
| Remote-access VPN | 10.43.8.0/21 | 2,046 addresses; 2,000 users |
| Containers | 10.43.16.0/20 | Pods and services |
| Cloud production | 10.43.32.0/19 | 8,190 |
| Cloud staging | 10.43.64.0/19 | 8,190 |
| Cloud development | 10.43.96.0/19 | 8,190 |
| Shared services | 10.43.128.0/18 | 16,382 |
| Reserve | 10.43.192.0/18 | 16,382 |

### 13.4 Summarization plan

| Tier | Summary | Covers |
|---|---|---|
| Global | 10.40.0.0/14 | All regions |
| NA | 10.40.0.0/16 | HQ, DC1, DC2, branches |
| EU | 10.41.0.0/16 | EU HQ, DC, branches |
| APAC | 10.42.0.0/16 | APAC HQ, DC, branches |
| Shared | 10.43.0.0/16 | WAN, VPN, containers, cloud |
| HQ | 10.40.0.0/18 | HQ segments |
| Branches | 10.40.128.0/17 | 40 branches |
| Cloud environments | 10.43.32.0/19 and 10.43.64.0/18 | Production (32–63), staging and development (64–127) |

The cloud row is deliberately not a single `/18`. Production occupies 32–63, staging 64–95, and development 96–127. An `/18` is aligned to multiples of 64, so `10.43.32.0/18` is invalid, and the two valid `/18`s are `10.43.0.0/18` (0–63) and `10.43.64.0/18` (64–127). The latter covers staging and development exactly, while production remains a separate `/19`. The smallest single prefix covering all three is `10.43.0.0/17` (0–127), which would also include the WAN, loopback, VPN, and container blocks. That may be acceptable if policy treats all of those as one shared aggregate, but it violates the goal of keeping WAN and VPN separate. The safer advertisement is the exact pair: `10.43.32.0/19` plus `10.43.64.0/18`.

### 13.5 Failure scenarios

| Scenario | Impact | Detection | Response |
|---|---|---|---|
| HQ link to core fails | HQ isolated | BFD, IGP | Backup path, summary withdrawal |
| DC1 fails | Production degraded | Health checks, BGP | Shift to DC2/DR, withdraw DC1 summary |
| Branch aggregate link fails | Branch isolated | BFD, OSPF | Backup LTE/5G, more-specific route |
| Cloud region fails | Cloud apps degraded | BGP, health checks | Failover to second region, DNS |
| Summary black hole | Remote site unreachable | Traceroute, route table | Withdraw summary, add specific, discard route |
| VPN pool exhausted | Remote users cannot connect | Monitoring | Expand pool, reclaim leases |
| Container CIDR overlap | Pod traffic misrouted | `ip route get`, CNI logs | Re-IP cluster, policy, NAT |
| Merger overlap | Ambiguous routing | IPAM audit | VRF/NAT/renumber |

### 13.6 Deliverables

Produce:

1. Address plan spreadsheet with every prefix, status, owner, site, VLAN, VRF, and purpose.
2. Summary map with exact/inexact annotations.
3. IPAM schema and lifecycle.
4. Validation script and CI pipeline.
5. Failure-mode table and test plan.
6. ADR for the merger overlap decision.
7. Migration plan with phases, rollback, and communication.
8. One-page executive summary.

### 13.7 Design defense questions

Be ready to answer:

- Why `10.40.0.0/14` and not `10.0.0.0/8`? Because we want a bounded aggregate that does not collide with the merger’s `10.0.0.0/8`; the /14 gives 262,144 addresses, enough for 10 years, and leaves the rest of 10/8 for other uses or acquisitions.
- Why /23 per branch instead of /24? 300 users plus voice, guest, and growth; /24 gives only 254 usable, too tight.
- Why not summarize cloud to one /18? Because the aligned /18 would include WAN/VPN/container space; policy requires separate advertisements.
- What happens if a branch link fails? The branch aggregate remains if other branches are up; the specific /23 is withdrawn, and the backup path or discard route handles the gap.
- How do you prevent overlap with the merger? IPAM audit, VRFs, NAT for legacy, and a phased renumbering.
- How do you validate the plan? Python allocator/validator, CI, lab dry run, and reconciliation.

### 13.8 Gate 5

You are at god tier when you can:

- Read RFC 791 and explain where modern practice diverges.
- Prove the laminar family theorem and the LPM correctness claim.
- Compute exact versus inexact aggregation and design a failure policy.
- Explain TCAM, trie, and hash trade-offs.
- Defend a multi-region plan to an architecture board.
- Teach the capstone to a beginner without losing precision.
# MASTERY, RETENTION, AND REFERENCE

## 14. Mastery exam

This exam is deliberately mixed. It tests recall, calculation, interpretation, design, and judgment. Do it closed-book first. Then score it with the key in section 14.2 and log every miss in the error log template in section 15.3.

### 14.1 Questions

1. For `10.20.6.77/22`, state the network, broadcast, first host, last host, and usable host count.
2. For `172.16.34.77/22`, state the same five values.
3. What is the smallest prefix that supports 500 usable hosts? How many addresses does it contain?
4. Why is a `/31` preferred over a `/30` on a modern point-to-point link? When would you still use a `/30`?
5. Summarize `10.20.64.0/19` and `10.20.96.0/19`. Is the result exact?
6. Summarize `192.168.5.0/24` and `192.168.6.0/24`. Is the result exact? Which extra addresses does it include?
7. In the IPv4 header, what do DF and MF mean, and what does a fragment offset of 185 represent?
8. A 4,000-byte IPv4 datagram is fragmented over a 1,500-byte MTU. List the size, offset, and MF value of each fragment.
9. A packet leaves a host with TTL 64 and crosses three routers. What TTL does the fourth router receive? What happens if it reaches 0?
10. Why does the IPv4 header checksum change at every router, and what does it cover?
11. Give the protocol numbers for TCP, UDP, ICMP, OSPF, GRE, and ESP.
12. An IPv4 header has IHL = 5. How many bytes is the header? If Total Length is 60, how many payload bytes are there?
13. What ICMP type and code are used for PMTUD? What information does the message carry?
14. What is the TCP MSS for an IPv4 path with MTU 1,400? What about 1,500 and 9,000?
15. From `10.60.0.0/21`, allocate 900, 400, 200, 100, 50, 25, 12, 2, 2, 2 using VLSM. Give the first three allocations and the summary.
16. Is `10.20.144.0/19` a valid network? Why or why not?
17. Is `10.20.160.0/22` contained in `10.20.128.0/19`? Show the test.
18. What is the smallest enclosing prefix for `10.20.0.0/17`, `10.20.128.0/19`, `10.20.160.0/22`, and `10.20.192.0/18`? Is it exact?
19. Explain why a summary route can create a black hole, and how a discard route changes the failure mode.
20. What is the first usable host in `10.20.128.0/19`? What is the broadcast?
21. What is the broadcast of `10.20.7.190/25`?
22. What is the network of `10.10.10.10/12`? Explain why it is not `10.10.0.0/16`.
23. How many usable hosts are in `/29`, `/31`, and `/32`? Explain the special cases.
24. Write Wireshark display filters for: DF set, MF set, any fragment, ICMP fragmentation needed, and TTL below 5.
25. A 3,000-byte datagram is fragmented over a 1,500-byte MTU. List the fragment sizes and offsets.
26. Why must every non-last fragment payload be a multiple of 8 bytes?
27. What is longest prefix match? If a router has `10.20.0.0/16` and `10.20.132.0/22`, which route wins for `10.20.132.10`, and why?
28. What is the difference between the RIB and the FIB? Why can a route exist while forwarding still fails?
29. Design a plan from `10.70.0.0/21` for HQ 400 hosts, Branch 200 hosts, two /30 WAN links, and a contiguous reserve. Give the allocations and summary.
30. Why is anycast not the same as a broadcast, and what does “catch radius” mean?
31. What is CGNAT, which prefix is reserved for it, and why does it complicate logging?
32. You see small pings succeed and large TCP transfers hang, with no ICMP errors. What are the three most likely causes, and what evidence would you collect?
33. A remote site is unreachable from one region but reachable from another. The core has a summary route, but no specific route for the site. What is the likely cause and the first three checks?
34. Explain the laminar family theorem and why it matters for LPM.
35. Why is a summary of `10.20.32.0/19` plus `10.20.64.0/19` plus `10.20.96.0/19` not `10.20.32.0/18`?

### 14.2 Answer key

1. Network `10.20.4.0`, broadcast `10.20.7.255`, first `10.20.4.1`, last `10.20.7.254`, usable 1,022.
2. Network `172.16.32.0`, broadcast `172.16.35.255`, first `172.16.32.1`, last `172.16.35.254`, usable 1,022.
3. 500 + 2 = 502; next power of two is 512; `/23`; 512 addresses, 510 usable.
4. `/31` gives two usable addresses and no waste under RFC 3021. Use `/30` when the platform or protocol does not support `/31`, or when a vendor requires a network/broadcast model.
5. `10.20.64.0/18`, exact; the two /19s fill the /18.
6. `192.168.4.0/22`, inexact; includes `192.168.4.0/24` and `192.168.7.0/24`.
7. DF = Don’t Fragment; MF = More Fragments. Offset 185 means the fragment’s payload starts at byte 1,480 of the original payload (185 × 8).
8. Fragment 1: 1,500 bytes, offset 0, MF 1. Fragment 2: 1,500 bytes, offset 185, MF 1. Fragment 3: 1,040 bytes, offset 370, MF 0.
9. The fourth router receives TTL 61 (64 − 3). If it reaches 0, the router discards the packet and sends ICMP Type 11 Code 0.
10. The checksum covers the header, including TTL; TTL changes at each hop, so the checksum must be recomputed or incrementally updated. It covers the header only, not the payload.
11. TCP 6, UDP 17, ICMP 1, OSPF 89, GRE 47, ESP 50.
12. IHL 5 means 5 × 4 = 20 bytes. Total Length 60 means 40 payload bytes.
13. ICMP Type 3 Code 4 (Destination Unreachable, Fragmentation Needed and DF Set). It carries the next-hop MTU in the low 16 bits of the ICMP header.
14. MTU 1,400 → MSS 1,360; 1,500 → 1,460; 9,000 → 8,960. For IPv4, subtract 40 bytes of IP and TCP headers.
15. `10.60.0.0/22` for 900; `10.60.4.0/23` for 400; `10.60.6.0/24` for 200. Summary `10.60.0.0/21`.
16. No. A `/19` network must be aligned to a multiple of 32 in the third octet; 144 is not. The valid network is `10.20.128.0/19`.
17. No. `10.20.160.0 AND 255.255.224.0 = 10.20.160.0`, not `10.20.128.0`. The /22 starts after the /19’s broadcast (`10.20.159.255`).
18. `10.20.0.0/16`, inexact. The components cover 0–163 and 192–255, leaving `10.20.164.0`–`10.20.191.255` (the reserve) as a gap.
19. The summary attracts traffic for a component that is down or unallocated; without a more-specific route or discard, the packet follows the summary and is dropped or misrouted. A discard route sends it to Null0 deterministically, so it fails closed instead of looping or following a default.
20. First host `10.20.128.1`; broadcast `10.20.159.255`.
21. `10.20.7.255`; `/25` block 128, network `10.20.7.128`.
22. `10.0.0.0`; `/12` has a block size of 16 in the second octet, so 10 AND 240 = 0, and the broadcast is `10.15.255.255`.
23. `/29` = 6 usable; `/31` = 2 usable under RFC 3021; `/32` = 1 host route.
24. `ip.flags.df == 1`, `ip.flags.mf == 1`, `ip.frag_offset > 0 or ip.flags.mf == 1`, `icmp.type == 3 and icmp.code == 4`, `ip.ttl < 5`.
25. 1,500 at offset 0 MF 1; 1,500 at offset 185 MF 1; 40 at offset 370 MF 0.
26. The Fragment Offset field counts 8-byte units; a non-last fragment with a non-multiple-of-8 payload cannot be represented exactly.
27. LPM chooses the longest matching prefix. `10.20.132.0/22` wins for `10.20.132.10` because /22 is longer than /16.
28. RIB is the control-plane routing table; FIB is the data-plane forwarding table derived from it. A route can exist while forwarding fails because the adjacency is unresolved, the FIB has not converged, an ACL/NAT policy drops the packet, or the egress MTU is too small.
29. HQ `10.70.0.0/23`; Branch `10.70.2.0/24`; WAN1 `10.70.3.0/30`; WAN2 `10.70.3.4/30`; reserve `10.70.3.8`–`10.70.7.255`; summary `10.70.0.0/21`.
30. Anycast advertises the same address from multiple locations; each packet goes to the nearest instance, not to all instances. Broadcast goes to all hosts in a subnet. Catch radius is the set of users routed to a given anycast instance.
31. Carrier-grade NAT, often NAT444, uses `100.64.0.0/10` shared address space; many subscribers share a public address and port range, so abuse attribution requires per-subscriber NAT logs with timestamps and port blocks.
32. PMTUD black hole (ICMP Type 3 Code 4 blocked), MSS/tunnel MTU mismatch, or a stateful device dropping large packets. Collect `ping -M do` results at several sizes, `tracepath`, captures on both sides, ICMP counters, tunnel MTU/MSS config, and firewall logs.
33. The summary is still advertised while the specific route is missing; likely a summary black hole or a route filter. Check the core’s route table for the specific, the routing protocol adjacency/LSA, and whether a discard route or backup path exists.
34. Any two CIDR prefixes are either disjoint or one contains the other; therefore prefixes containing a destination form a chain, and the longest match is unique. This makes LPM deterministic and enables trie lookup.
35. `10.20.32.0/19` covers 32–63; `10.20.64.0/19` covers 64–95; `10.20.96.0/19` covers 96–127. A `/18` is aligned to multiples of 64, so `10.20.32.0/18` is invalid. The two valid `/18`s are `10.20.0.0/18` (0–63) and `10.20.64.0/18` (64–127); neither covers 32–127 alone. The smallest single prefix covering all three `/19`s is `10.20.0.0/17` (0–127), which also includes 0–31. An exact two-prefix cover is `10.20.32.0/19` plus `10.20.64.0/18`.

### 14.3 Scoring

| Score | Level | Next action |
|---|---|---|
| 30–35 | God tier | Teach it, then move to Day 4 |
| 25–29 | Expert | Review the missed areas, redo the capstone |
| 18–24 | Advanced | Redo VLSM, summarization, and header labs |
| 10–17 | Intermediate | Repeat Tier 2 with fresh drills |
| 0–9 | Beginner | Repeat Tier 0–1 and the diagnostic |

Do not count a question as correct if you got the right answer by luck. Explain the reasoning aloud; if you cannot, log it as a miss.

---

## 15. Retention and deliberate practice

### 15.1 Spaced repetition schedule

| Review | When | What |
|---|---|---|
| R1 | Same day, 4–6 hours later | 10 mixed drills, no notes |
| R2 | Day 2 | Rebuild the 10.50.0.0/21 VLSM plan from scratch |
| R3 | Day 4 | Summarize the plan and explain failure modes |
| R4 | Day 7 | Wireshark lab: TTL, DF, fragments |
| R5 | Day 14 | Capstone design defense |
| R6 | Day 30 | Full mastery exam, closed book |
| R7 | Day 90 | Teach a junior engineer; update the plan |

### 15.2 Anki card patterns

Use cloze and “why” cards, not just “what” cards.

- **Cloze:** `A /{{c1::23}} has {{c2::510}} usable hosts and a block size of {{c3::512}}.`
- **Why:** `Why does the IPv4 header checksum change at every router?` → `Because TTL is part of the header and is decremented at each hop.`
- **Contrast:** `DF vs MF` → `DF forbids fragmentation; MF marks a fragment that is not the last.`
- **Design:** `When is an inexact summary acceptable?` → `When the extra space is reserved, has a discard policy, and cannot be allocated elsewhere.`
- **Diagnostic:** `Small pings work, large transfers hang. First test?` → `Path MTU with DF at increasing sizes; check ICMP Type 3 Code 4.`
- **Math:** `Fragment a 4,000-byte datagram over 1,500 MTU.` → `1500@0 MF1, 1500@185 MF1, 1040@370 MF0.`

### 15.3 Error log template

| Date | Topic | Question / symptom | My answer | Correct answer | Root cause of my error | Review date |
|---|---|---|---|---|---|---|
| 2026-12-07 | VLSM | 500 hosts prefix | /24 | /23 | Used 256 instead of 512 | 2026-12-09 |
| 2026-12-07 | Header | MF/DF | Swapped | DF forbids, MF more | Memorized names, not meaning | 2026-12-09 |

The error log is more valuable than a list of correct answers. It shows the shape of your mistakes: arithmetic, terminology, alignment, failure-mode reasoning, or tooling.

### 15.4 Teach-back

Explain these five topics to a peer or a rubber duck, without notes:

1. Why a `/24` has 254 usable hosts.
2. How to find the network and broadcast of any prefix.
3. Why largest-first VLSM allocation reduces fragmentation.
4. Why a summary can black-hole and how a discard route helps.
5. What happens to TTL at each router and how traceroute exploits it.

If you stumble, you have found a gap. Go back to the relevant tier, not to a random video.

### 15.5 Connection to the rest of the 90-day plan

Day 3 is the addressing foundation for everything that follows:

- **Day 4 (IPv6):** the same hierarchy and aggregation logic, with 128-bit addresses and NDP.
- **Day 5 (Transport):** MSS, window scaling, and BDP build on MTU and header overhead.
- **Day 6 (Switching):** VLANs, CAM tables, and ARP build on subnet boundaries.
- **Day 7 (Lab):** VLSM, switch hardening, and Wireshark dissection combine the week.
- **Later routing days:** OSPF areas, EIGRP summaries, BGP aggregation, and MPLS/VXLAN all depend on clean addressing.
- **Automation days:** the allocator/validator you wrote is the seed of an IPAM pipeline.
- **Architecture days:** the capstone is a template for the 90-day final design.

---

## 16. References and further reading

### 16.1 Primary standards

- RFC 791, Internet Protocol — the IPv4 specification.
- RFC 792, Internet Control Message Protocol.
- RFC 793, Transmission Control Protocol.
- RFC 826, Address Resolution Protocol.
- RFC 950, Internet Standard Subnetting Procedure.
- RFC 1122, Requirements for Internet Hosts — Communication Layers.
- RFC 1812, Requirements for IP Version 4 Routers.
- RFC 1191, Path MTU Discovery.
- RFC 1858, Security Considerations for IP Fragment Filtering.
- RFC 1918, Address Allocation for Private Internets.
- RFC 3021, Using 31-Bit Prefixes on IPv4 Point-to-Point Links.
- RFC 4632, Classless Inter-domain Routing (CIDR).
- RFC 5082, Generalized TTL Security Mechanism (GTSM).
- RFC 6598, IANA-Reserved IPv4 Prefix for Shared Address Space.
- RFC 6890, Special-Purpose IP Address Registries.
- RFC 8201, Path MTU Discovery for IPv6 (for contrast).
- RFC 4271, BGP-4.
- RFC 2328, OSPF Version 2.
- RFC 1195, IS-IS.
- RFC 5340, OSPF for IPv6 (for contrast).

### 16.2 Books

- W. Richard Stevens, *TCP/IP Illustrated, Volume 1* — the classic packet-level reference.
- Jeff Doyle and Jennifer Carroll, *Routing TCP/IP, Volume 1* — routing protocols and addressing.
- Kevin Wallace, *CCNA 200-301 Official Cert Guide* — exam alignment.
- Russ White and Jeff Tantsura, *Computer Networking Problems and Solutions* — architecture and design.
- Ivan Pepelnjak, *MPLS and VPN Architectures* — MPLS/VPN context.
- Radia Perlman, *Interconnections* — bridging, routing, and protocol design.

### 16.3 Tools

- Wireshark and tshark.
- tcpdump.
- iproute2 (`ip`, `ss`, `bridge`).
- `ping`, `traceroute`, `mtr`, `tracepath`.
- Python `ipaddress` and `netaddr`.
- Ansible `ansible.netcommon.ipaddr` filter.
- Terraform `cidrsubnet`, `cidrhost`, `cidrnetmask`.
- Cisco CML, EVE-NG, GNS3, Containerlab.
- IPAM platforms: NetBox, phpIPAM, Infoblox, BlueCat (concepts apply across vendors).

### 16.4 How to read a standards document

1. Read the abstract and scope.
2. Read the field definitions and note every “must,” “should,” and “may.”
3. Read the algorithms (fragmentation, checksum, reassembly).
4. Read the security considerations.
5. Read the errata and updates.
6. Compare with a vendor implementation and a packet capture.
7. Write a one-page summary in your own words.

---

## 17. Appendices

### 17.1 CIDR reference table

| Prefix | Mask | Block size | Usable hosts | Typical use |
|---|---|---|---|---|
| /0 | 0.0.0.0 | 4,294,967,296 | 4,294,967,294 | Default route |
| /1 | 128.0.0.0 | 2,147,483,648 | 2,147,483,646 | Rare |
| /2 | 192.0.0.0 | 1,073,741,824 | 1,073,741,822 | Rare |
| /3 | 224.0.0.0 | 536,870,912 | 536,870,910 | Rare |
| /4 | 240.0.0.0 | 268,435,456 | 268,435,454 | Rare |
| /5 | 248.0.0.0 | 134,217,728 | 134,217,726 | Rare |
| /6 | 252.0.0.0 | 67,108,864 | 67,108,862 | Rare |
| /7 | 254.0.0.0 | 33,554,432 | 33,554,430 | Rare |
| /8 | 255.0.0.0 | 16,777,216 | 16,777,214 | Large enterprise |
| /9 | 255.128.0.0 | 8,388,608 | 8,388,606 | Large |
| /10 | 255.192.0.0 | 4,194,304 | 4,194,302 | Large |
| /11 | 255.224.0.0 | 2,097,152 | 2,097,150 | Large |
| /12 | 255.240.0.0 | 1,048,576 | 1,048,574 | Large |
| /13 | 255.248.0.0 | 524,288 | 524,286 | Large |
| /14 | 255.252.0.0 | 262,144 | 262,142 | Multi-region |
| /15 | 255.254.0.0 | 131,072 | 131,070 | Multi-region |
| /16 | 255.255.0.0 | 65,536 | 65,534 | Region / large site |
| /17 | 255.255.128.0 | 32,768 | 32,766 | Large site |
| /18 | 255.255.192.0 | 16,384 | 16,382 | Campus |
| /19 | 255.255.224.0 | 8,192 | 8,190 | Campus / DC |
| /20 | 255.255.240.0 | 4,096 | 4,094 | Site / DC |
| /21 | 255.255.248.0 | 2,048 | 2,046 | Site |
| /22 | 255.255.252.0 | 1,024 | 1,022 | Large VLAN |
| /23 | 255.255.254.0 | 512 | 510 | Medium VLAN |
| /24 | 255.255.255.0 | 256 | 254 | Standard VLAN |
| /25 | 255.255.255.128 | 128 | 126 | Small VLAN |
| /26 | 255.255.255.192 | 64 | 62 | Small segment |
| /27 | 255.255.255.224 | 32 | 30 | Small segment |
| /28 | 255.255.255.240 | 16 | 14 | Small segment |
| /29 | 255.255.255.248 | 8 | 6 | Appliance / small |
| /30 | 255.255.255.252 | 4 | 2 | Point-to-point |
| /31 | 255.255.255.254 | 2 | 2 (RFC 3021) | Point-to-point |
| /32 | 255.255.255.255 | 1 | 1 | Host route |

### 17.2 Powers of two

| n | 2^n | n | 2^n | n | 2^n |
|---|---|---|---|---|---|
| 0 | 1 | 11 | 2,048 | 22 | 4,194,304 |
| 1 | 2 | 12 | 4,096 | 23 | 8,388,608 |
| 2 | 4 | 13 | 8,192 | 24 | 16,777,216 |
| 3 | 8 | 14 | 16,384 | 25 | 33,554,432 |
| 4 | 16 | 15 | 32,768 | 26 | 67,108,864 |
| 5 | 32 | 16 | 65,536 | 27 | 134,217,728 |
| 6 | 64 | 17 | 131,072 | 28 | 268,435,456 |
| 7 | 128 | 18 | 262,144 | 29 | 536,870,912 |
| 8 | 256 | 19 | 524,288 | 30 | 1,073,741,824 |
| 9 | 512 | 20 | 1,048,576 | 31 | 2,147,483,648 |
| 10 | 1,024 | 21 | 2,097,152 | 32 | 4,294,967,296 |

### 17.3 Protocol numbers

| Number | Protocol | Number | Protocol |
|---|---|---|---|
| 1 | ICMP | 47 | GRE |
| 2 | IGMP | 50 | ESP |
| 4 | IP-in-IP | 51 | AH |
| 6 | TCP | 58 | ICMPv6 |
| 17 | UDP | 89 | OSPF |
| 41 | IPv6 | 103 | PIM |
| 42 | IPv6-Frag | 112 | VRRP |
| 43 | IPv6-Route | 132 | SCTP |

### 17.4 Wireshark display filters

| Purpose | Filter |
|---|---|
| IPv4 only | `ip` |
| Host | `ip.addr == 10.20.130.5` |
| Subnet | `ip.addr == 10.20.128.0/19` |
| TTL | `ip.ttl < 5` |
| DF | `ip.flags.df == 1` |
| MF | `ip.flags.mf == 1` |
| Fragment | `ip.frag_offset > 0 or ip.flags.mf == 1` |
| First fragment | `ip.frag_offset == 0 and ip.flags.mf == 1` |
| Last fragment | `ip.frag_offset > 0 and ip.flags.mf == 0` |
| Bad checksum | `ip.checksum.status == "Bad"` |
| ICMP time exceeded | `icmp.type == 11` |
| ICMP frag needed | `icmp.type == 3 and icmp.code == 4` |
| TCP retransmission | `tcp.analysis.retransmission` |
| TCP RST | `tcp.flags.reset == 1` |
| ARP | `arp` |
| DNS | `dns` |
| DHCP | `bootp` |
| VLAN | `vlan` |
| EtherType IPv4 | `eth.type == 0x0800` |

### 17.5 CLI quick reference

Cisco IOS:

```text
show ip interface brief
show ip interface GigabitEthernet0/1
show interfaces GigabitEthernet0/1
show ip route
show ip route 10.20.130.5
show ip cef 10.20.130.5
show ip arp
show ip ospf neighbor
show ip bgp summary
show ip bgp 10.20.130.0/24
show ip nat translations
show access-lists
show ip traffic
```

Linux:

```bash
ip addr show
ip link show
ip route show
ip route get 10.20.130.5
ip neigh show
ip -s link show
ss -tan
ss -i
tcpdump -ni eth0 'icmp or tcp port 443'
tracepath 10.20.130.5
ping -M do -s 1472 10.20.130.5
```

### 17.6 Glossary

| Term | Definition |
|---|---|
| Alignment | A block starts at a multiple of its size |
| Anycast | Same address advertised from multiple locations |
| ARP | Address Resolution Protocol, maps IPv4 to MAC |
| BCP 38 | Ingress filtering best practice |
| BGP | Border Gateway Protocol |
| Black hole | Traffic is attracted but silently dropped |
| Block size | Number of addresses in a prefix, 2^(32−p) |
| Broadcast | All-ones host portion; reaches all hosts in a subnet |
| CIDR | Classless Inter-Domain Routing |
| CGNAT | Carrier-grade NAT, often using 100.64.0.0/10 |
| DF | Don’t Fragment flag |
| Discard route | Route to Null0 used to drop traffic deterministically |
| DSCP | Differentiated Services Code Point |
| ECN | Explicit Congestion Notification |
| EIGRP | Enhanced Interior Gateway Routing Protocol |
| FIB | Forwarding Information Base |
| Fragment offset | Position of a fragment’s payload in 8-byte units |
| GTSM | Generalized TTL Security Mechanism |
| IHL | Internet Header Length, in 32-bit words |
| Inexact summary | Summary that includes addresses not in the input set |
| IPAM | IP Address Management |
| LPM | Longest Prefix Match |
| MF | More Fragments flag |
| MSS | Maximum Segment Size |
| MTU | Maximum Transmission Unit |
| NAT | Network Address Translation |
| NDP | Neighbor Discovery Protocol (IPv6) |
| OSPF | Open Shortest Path First |
| PDU | Protocol Data Unit |
| PMTUD | Path MTU Discovery |
| Prefix | Network address plus prefix length |
| RIB | Routing Information Base |
| RPKI | Resource Public Key Infrastructure |
| ROV | Route Origin Validation |
| Subnet | A prefix used to segment a network |
| Supernet | A shorter prefix covering multiple subnets |
| TCAM | Ternary Content-Addressable Memory |
| TTL | Time to Live, a hop count in practice |
| uRPF | Unicast Reverse Path Forwarding |
| VLSM | Variable-Length Subnet Masking |
| VRF | Virtual Routing and Forwarding |
| VXLAN | Virtual Extensible LAN |

### 17.7 Lab report template

```text
Title:
Date:
Engineer:
Objective:
Topology:
Address plan:
Commands used:
Evidence (captures, show output):
Expected result:
Actual result:
Root cause:
Fix:
Verification:
Follow-up:
```

### 17.8 Document checklist against the Day 3 task

- [x] Binary/prefix-length conversion and powers of two.
- [x] VLSM allocation without a calculator.
- [x] Route summarization and hierarchical IP block design.
- [x] IPv4 header flags and TTL inspection.
- [x] Subnet/supernet boundary maths.
- [x] Complete beginner to god-tier progression.
- [x] Mermaid flowcharts, graphs, state diagrams, mind maps, and sequence diagrams.
- [x] No ASCII diagrams.
- [x] Labs, drills, answer keys, automation, capstone, and assessment.

### 17.9 Final note

The goal of Day 3 is not to memorize a table. It is to make the address plan a thinking tool: a way to see the network as intervals, hierarchy, policy, and failure domains. When you can look at a prefix and immediately see its boundaries, its summary, its failure modes, and its operational owner, you have the foundation. The rest of the 90 days will build routing, switching, security, automation, and architecture on top of it.

Keep the plan executable. Keep the evidence. Keep the error log. And when you teach it, teach the why before the how.
