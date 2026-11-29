# Captures

One entry per capture: where it was taken, the question it answers, and the frames that answer it.
Open a file in Wireshark and follow the frame numbers or the display filters given.

| Capture | Date | Capture point | What it shows |
|---|---|---|---|
| `p1-8021q-trunk.pcap` | 22 Nov | acc-sw1 Et2 (trunk) | The 802.1Q tag on a trunk |
| `p1-stp-core-root.pcap` | 25 Nov | core-sw Et1 (trunk) | core-sw is the STP root; user traffic crosses the core |
| `p1-intervlan-routed-ping.pcap` | 26 Nov | core-sw Et1 (trunk) | Routing between VLANs: each packet crosses the trunk twice |
| `p1-dhcp-relay-trunk.pcap` | 28 Nov | core-sw Et1 (trunk) | The relay's answers to the clients; a routed renewal |
| `p1-dhcp-relay-et3.pcap` | 28 Nov | core-sw Et3 (to srv-dns) | The relay's requests to srv-dns; dnsmasq's ping queue |
| `p1-dhcp-rogue-attack.pcap` | 29 Nov | core-sw Et2 (trunk) | A rogue DHCP server wins the race |
| `p1-dhcp-rogue-blocked.pcap` | 29 Nov | core-sw Et2 (trunk) | The same attack after the ACL fix |

## p1-8021q-trunk.pcap: the VLAN tag on a trunk (22 Nov 2026)

| | |
|---|---|
| Capture point | acc-sw1 Et2, the trunk to acc-sw2 |
| Filter | None |
| Setup | VLANs 10 and 100 configured; STP not tuned yet (acc-sw2 was the root); static addresses: user-pc1 10.18.0.2, user-pc2 10.18.0.3 |
| Question | Does a frame on a trunk carry its VLAN? |

**Evidence** (display filters)
- `icmp`: 3 pings user-pc1 → user-pc2 and their replies. Each frame is 102 bytes with an 802.1Q tag, VLAN 100: 98 bytes untagged plus the 4-byte tag.
- `stp`: BPDUs with root 32768/00:1c:73:1e:70:04, which is acc-sw2. Before topic 2, that's why the ping crossed the acc-sw1–acc-sw2 trunk.
- `arp`: unicast ARP requests a few seconds after the pings, tagged too: Linux re-checking a stale neighbour entry.

**Rule.** A switch tags a frame when it sends it out a trunk (VLAN 100 isn't the native VLAN) and removes the tag when it sends it out an access port. The hosts never see the tag.

## p1-stp-core-root.pcap: core-sw is the root (25 Nov 2026)

| | |
|---|---|
| Capture point | core-sw Et1, the trunk to acc-sw1 |
| Filter | None |
| Setup | core-sw set to MST0 priority 4096 |
| Question | After the change, does user traffic between the access switches cross core-sw? |

**Evidence** (display filters)
- `stp`: core-sw's BPDUs: root 4096/00:1c:73:7b:25:db, cost 0. The sender's bridge ID equals the root ID.
- `icmp`: 3 pings user-pc1 (10.18.0.2) → user-pc2 (10.18.0.3) and their replies, VLAN 100. The path is now acc-sw1 → core-sw → acc-sw2.

**Rule.** The root sends BPDUs with cost 0 and its own bridge ID as the root ID.

## p1-intervlan-routed-ping.pcap: routing between VLANs (26 Nov 2026)

| | |
|---|---|
| Capture point | core-sw Et1, the trunk to acc-sw1 |
| Filter | `vlan and icmp` |
| Setup | core-sw `ip routing`, SVIs Vlan100 10.18.0.1 and Vlan10 10.19.64.33; static addresses: user-pc1 10.18.0.2, guest-kali 10.19.64.34 (both on acc-sw1) |
| Question | What happens to a packet routed between two hosts on the same access switch? |

**Evidence.** 12 frames for 3 pings user-pc1 → guest-kali: each request and each reply crosses the trunk twice.

| Copy | VLAN | Source MAC → destination MAC | TTL |
|---|---|---|---|
| Request, going up | 100 | user-pc1 → core-sw (00:1c:73:7b:25:db) | 64 |
| Same request, routed, going down | 10 | core-sw → guest-kali | 63 |
| Reply, going up | 10 | guest-kali → core-sw | 64 |
| Same reply, routed, going down | 100 | core-sw → user-pc1 | 63 |

**Rule.** A router keeps both IP addresses, puts new MACs on the frame and lowers the TTL by 1. Wireshark marks the first copy of each request "no response found": an artifact of seeing it twice, not a loss.

## p1-dhcp-relay-trunk.pcap: the relay's answers to the clients (28 Nov 2026)

| | |
|---|---|
| Capture point | core-sw Et1, the trunk to acc-sw1 ("point 2"), both directions |
| Filter | `vlan and (udp port 67 or udp port 68)` |
| Setup | srv-dns up. Capture started **before** `ip helper-address` was added on core-sw and stopped about 2 minutes after. GUEST lease 2 minutes at the time, to catch a renewal |
| Question | What does the relay send back to the clients, and does a renewal go through the relay? |

**Evidence** (times in seconds from the first frame)

| Frames | Time | What they show |
|---|---|---|
| 1–15 | 0.00–17.87 | Discovers in VLAN 100 and VLAN 10 before the helper existed: no answer. core-sw drops a broadcast that no service on its SVI wants |
| 19 | 38.16 | user-pc1's Offer (xid 0x5d8e7474): from 10.18.0.1 to 10.18.2.180, TTL 64, unicast to user-pc1's MAC (broadcast flag 0) |
| 29 | 44.24 | guest-kali's Offer (xid 0x2fcda30b): from 10.19.64.33 to 10.19.64.57, TTL 64 |
| 17, 20, 23, 27, 30 | 35.14–44.25 | user-pc2's broadcasts (xid 0x8f46a554) appear here although it sits behind acc-sw2: core-sw floods them through VLAN 100. Its unicast answers leave by Et2 and don't appear |
| 35–36 | 105.35–105.37 | guest-kali's renewal at 50 % of its lease: Request 10.19.64.57 → 10.19.64.66 (TTL 64, giaddr 0.0.0.0), ACK from 10.19.64.66 with TTL 63: routed both ways |

**Surprise.** More packets than hosts: Discovers, Requests, Offers and ACKs repeat with the same xid (dnsmasq's ping queue, next entry).

**Rule.** The relay builds its answer itself: source = the SVI's address, TTL 64. A unicast to the server is routed: same addresses, TTL − 1.

## p1-dhcp-relay-et3.pcap: the relay's requests to srv-dns (28 Nov 2026)

| | |
|---|---|
| Capture point | core-sw Et3, toward srv-dns ("point 3"); a routed port, so no VLAN tag |
| Filter | `udp port 67 or udp port 68` |
| Setup | Taken at the same time as the trunk capture; its first frame is the first relayed Discover |
| Question | What does the relay send to the server, and why are there so many packets? |

**Evidence** (times in seconds from the first frame)

| Frames | Time | What they show |
|---|---|---|
| 1–2 | 0.00 | Relayed Discovers for user-pc1 and user-pc2: 10.18.0.1 → 10.19.64.66, UDP 67 → 67, TTL 64, giaddr 10.18.0.1 |
| 4 | 3.03 | srv-dns's first Offer, to giaddr 10.18.0.1 (user-pc1: 10.18.2.180), 3.03 s after the first Discover: the ping check |
| 7, 16 | 5.78, 9.11 | guest-kali's Discover relayed from 10.19.64.33 (giaddr 10.19.64.33), so srv-dns answers from the GUEST pool: 10.19.64.57 |
| 1–24 | 0.00–9.14 | 24 DHCP packets for 3 leases in about 9 s. While dnsmasq pings a new address (about 3 s, one request at a time), udhcpc resends with the same xid, and dnsmasq answers every copy |
| 25–26 | 70.22–70.24 | guest-kali's renewal: 10.19.64.57 → 10.19.64.66, UDP 68 → 67, TTL 63, giaddr 0.0.0.0 (routed); the ACK goes straight back to the client |

**Rules.** giaddr = the address of the SVI where the broadcast arrived, and srv-dns picks the pool whose subnet contains it. The relay talks to the server from UDP 67 to UDP 67, in both directions.

## p1-dhcp-rogue-attack.pcap: a rogue DHCP server wins the race (29 Nov 2026)

| | |
|---|---|
| Capture point | core-sw Et2, the trunk to acc-sw2, both directions |
| Filter | `vlan and (udp port 67 or udp port 68 or arp or icmp)` |
| Setup | Real server: srv-dns (dnsmasq), reached through the DHCP relay on core-sw Vlan10. Rogue: udhcpd (BusyBox 1.31.1) on guest-kali, range .60–.62, gateway .59. Victim: guest-pc1 on acc-sw2 Et4, VLAN 10. |
| Question | When two servers answer the same Discover, whose Offer does the guest take, and why? |

**What happened.** guest-pc1 released its lease and started again. Both servers check an address before offering it: the rogue with ARP (2 s wait), srv-dns with a ping (3 s wait). The rogue's Offer arrived about 1 s earlier. guest-pc1 took it and got 10.19.64.62 with the attacker (10.19.64.59) as its default gateway.

**Evidence** (times in seconds from the Release, frame 1)

| Frame | Time | Packet |
|---|---|---|
| 1 | 0.000 | Release: guest-pc1 (.57) → srv-dns (.66), routed by core-sw (not relayed) |
| 2 | 2.020 | Discover, broadcast, option 50 = .57 (asks for its old address) |
| 3 | 2.021 | srv-dns's ping check to .57, routed by core-sw (TTL 63) |
| 4 | 2.022 | The rogue's ARP check: who has .62? tell .59 |
| 5 | 4.038 | The rogue's Offer: .62, router .59, lease 600 s (2.016 s after its ARP) |
| 6 | 4.053 | guest-pc1's Request: option 54 = .59, option 50 = .62 |
| 7 | 4.067 | The rogue's ACK |
| 8 | 5.026 | srv-dns's Offer through the relay: .57, router .33, lease 7200 s (3.005 s after its ping): too late |
| 9–15 | 5.026–8.096 | guest-pc1 tries to forward the late Offer: ARP for .57 three times, ICMP Redirect, then Host unreachable to .33 |

**Surprises**
- The rogue's Offer and ACK are broadcast (ff:ff:ff:ff:ff:ff, 255.255.255.255) although the client set the broadcast flag to 0. Flag 0 allows a unicast reply; it does not require one. BusyBox udhcpd always broadcasts to a client that has no address yet, while the relay on core-sw unicasts to yiaddr at chaddr (frame 8). The client recognises its answer by xid and chaddr.
- guest-pc1 forwards IP packets: `sysctl net.ipv4.ip_forward` shows 1 (checked 29 Nov), most likely inherited from the laptop, where Docker turns forwarding on. So when srv-dns's late Offer arrived for an address it no longer owned, it tried to route it, sent an ICMP Redirect, and reported Host unreachable after 3 unanswered ARPs.

**Rules**
- A rogue DHCP server only catches clients that broadcast: new devices, reboots, releases and rebinds. A normal renewal is a unicast to the real server and never reaches the rogue.
- A race is not a defence: the attacker sets his own timing (`udhcpd -a 0`). The network must decide who may answer: drop DHCP server replies arriving on host ports.

**Interview version.** "I ran a rogue DHCP server on the guest VLAN and captured the race on the trunk. The real server pings an address for 3 seconds before offering it, the rogue only waits 2 seconds for ARP, so the rogue answered one second earlier and the victim took the attacker as its gateway. Timing can't fix that, so the fix belongs on the switch: block DHCP server replies coming in from host ports."

## p1-dhcp-rogue-blocked.pcap: the same attack after the fix (29 Nov 2026)

| | |
|---|---|
| Capture point | core-sw Et2, the trunk to acc-sw2, both directions |
| Filter | `vlan and (udp port 67 or udp port 68 or arp or icmp)` |
| Setup | As in the previous entry, plus the ingress ACL `DHCP_ROGUE` on every host port of acc-sw1 and acc-sw2: it drops UDP 67 → 68 (a DHCP server's answer) entering a host port. guest-pc1 still held the rogue's lease (.62) |
| Question | Does the ACL stop the rogue's answers without breaking DHCP? |

**What happened.** guest-pc1 released the rogue's lease and started again. udhcpd logged `sending OFFER to 10.19.64.62`, but nothing from guest-kali reached core-sw: acc-sw1 Et4 dropped the Offer on the way in. guest-pc1 took srv-dns's Offer for the same address and got `default via 10.19.64.33`.

**Evidence** (times in seconds from the Release, frame 1)

| Frame | Time | Packet |
|---|---|---|
| 1 | 0.000 | Release: guest-pc1 (.62) → the rogue (.59), switched through core-sw in VLAN 10 |
| 2 | 2.021 | Discover, broadcast, option 50 = .62 |
| 3 | 2.023 | srv-dns's ping check to .62 (TTL 63) |
| 4 | 5.028 | srv-dns's Offer through the relay: .62, router .33, lease 7200 s (3.005 s after its ping) |
| 5 | 5.039 | guest-pc1's Request: option 54 = .66, option 50 = .62 |
| 6 | 5.044 | srv-dns's ACK through the relay |

The proof is what's missing: no Offer, ACK or ARP from guest-kali (`eth.src == aa:c1:ab:13:fc:15` shows nothing).

**Surprise.** udhcpd sent no ARP check this time. ARP isn't IP, so the ACL would have let it through and the capture would show it. udhcpd most likely reused the address it had leased to guest-pc1 and answered at once, about 3 s before srv-dns. The ACL decided, not the timing.

**Second run** (same attack, after `counters per-entry` was added on acc-sw1; not captured): the deny line's counter rose.

**Interview version.** "After proving the attack, I put an ingress ACL on every host port that drops UDP from port 67 to port 68, a DHCP server's answer, and ran the same attack again. The rogue still sent its Offer, but it never reached the core, the deny counter rose, and the victim got its lease from the real server through the same filtered port."
