# Phase 1 notes: HQ core

## Topic 1: VLANs and trunks (19–22 Nov)

### What was built
- containerlab lab `p1-enterprise`: core-sw, acc-sw1 and acc-sw2 (cEOS 4.32.5.1M) in a triangle, plus three test hosts: user-pc1, user-pc2 and guest-kali.
- VLAN 10 (GUEST) and VLAN 100 (USERS) on all three switches. Links between switches are 802.1Q trunks allowing 10,100; host ports are access ports. Details in `docs/lld.md`.

### Tests and results
| Test | Expected | Result |
|---|---|---|
| No config: user-pc1 → user-pc2 | Works: every port starts in VLAN 1 | As expected: 3/3 replies |
| No config: guest-kali → user-pc1 | Fails: other subnet, no gateway | As expected: `Network is unreachable` |
| acc-sw2 not configured yet: user-pc1 → user-pc2 | Fails: VLAN 100 vs VLAN 1 | As expected: 100% loss |
| All configured: user-pc1 → user-pc2 | Works | As expected: 3/3 replies |
| All configured: user-pc1 → guest-kali | Fails: no inter-VLAN routing yet | As expected: `Network is unreachable` |
| `show interfaces trunk`, `show lldp neighbors` | Trunks up; neighbours match the port plan | As expected |
| Capture on acc-sw1 eth2 during a ping | Frames carry an 802.1Q tag with VLAN 100 | As expected: `captures/p1-8021q-trunk.pcap` |

### Observations
- STP (MSTP, the EOS default) blocks acc-sw1 Ethernet1, and core-sw is not the root bridge. A ping between user-pc1 and user-pc2 only crosses the acc-sw1–acc-sw2 trunk. To fix in topic 2.
- A tagged ping frame is 102 bytes; untagged it would be 98. The difference is the 4-byte 802.1Q tag.
- The capture shows ARP requests after the pings: Linux re-checks a stale neighbour entry with a unicast ARP request about 5 s after using it. Both hosts did it at the same moment.

### Problems and fixes
- The draft configs of the access switches had no trunk on Ethernet2 (acc-sw1 ↔ acc-sw2). STP blocks only one end of a loop, and the blocked link is the backup path, so both ends must be trunks. Fixed before deploy.
- clab file: a node name typo, missing `exec` address lines, and a /22 mask on guest-kali instead of /27. The file was first saved as `p1-entreprise.clab.yml`. Fixed in review.
- Config export: the first lines of the `Cli -c` output are not config; removed from the saved files.

### Lessons
- The subnet mask is checked on the host, before anything is sent ("direct or via my gateway?"). The VLAN is enforced by the switches. Without a router, two hosts talk only if both match.
- One VLAN = one subnet: a router picks the VLAN from the subnet.

## Topic 2: STP (22–25 Nov)

### What was built
- core-sw is the root bridge of MST0 (priority 4096).
- PortFast and BPDU Guard on the three host ports. Details in `docs/lld.md` section 4.

### Tests and predictions
| Test | Prediction | Result |
|---|---|---|
| Find the root from the port states seen on 22 Nov (core-sw Et1, Et2 forwarding; acc-sw1 Et1 blocked) | acc-sw2. acc-sw1 can't be root, because the root has no blocked port. core-sw can't either: acc-sw1 would use its direct link Et1 | Confirmed with `show spanning-tree` on acc-sw2: "This bridge is the root" |
| acc-sw1 port roles before the change | Et1 alternate, Et2 root, Et3 and Et4 designated | As predicted. Et3 and Et4 also showed `P2p Edge` (EOS auto-edge) |
| core-sw priority set to 4096 | core-sw root; acc-sw1 Et1 and acc-sw2 Et1 root ports; acc-sw1 Et2 alternate (same cost, acc-sw2 has the lower MAC) | As predicted |
| Ping user-pc1 → user-pc2 after the change | Path: acc-sw1 Et1 → core-sw → acc-sw2 Et1 (no longer the acc-sw1–acc-sw2 trunk) | Confirmed: `captures/p1-stp-core-root.pcap` on core-sw eth1 shows the pings (VLAN 100) |
| BPDUs in the same capture | Root = core-sw, cost 0 | `Root = 4096/0/00:1c:73:7b:25:db`, cost 0; the sender's bridge ID equals the root ID |
| PortFast and BPDU Guard in the saved configs | Present on acc-sw1 Et3, Et4 and acc-sw2 Et3 | Checked with `grep`. Attack test planned in Phase 4 |

### Security analysis: a rogue switch on a host port
- Without BPDU Guard, a switch plugged into acc-sw1 Ethernet4 that sends BPDUs with priority 0 becomes the root: STP believes any BPDU. Every switch rebuilds its tree, which means a short outage; repeated, it's a denial of service.
- With a second cable from the rogue switch to acc-sw2, the access switches' direct trunk and one core-sw port get blocked, so user-pc1 → user-pc2 traffic crosses the attacker's switch: a man-in-the-middle.
- Fix: BPDU Guard on every host port. A low priority on core-sw alone doesn't stop the attack, because the attacker can send priority 0 too. BPDU Filter (ignore BPDUs) would hide loops and risk a broadcast storm.

### Observations
- MST0 carries both VLANs, so they share one tree and one blocked port. Separate MSTP instances could block a different link per VLAN.
- A switch has one system MAC, used in the bridge ID, and one MAC per port, used as the source of frames, BPDUs included. BPDUs go to 01:80:c2:00:00:00, which switches never forward: each BPDU travels one link.
- EOS shows a path cost of 20000 per link here; the rule is the same (lowest total wins).
- In the 802.1Q tag, the 3-bit priority (PCP 0) is QoS and has nothing to do with the STP priority.
- After `destroy` and `deploy`, the saved switch configs and system MACs were kept; the test hosts got new MACs.

### Problems and fixes
- `spannig-tree` typo → `% Invalid input`. Use Tab to complete keywords.
- tcpdump with `-i Ethernet1` → tcpdump runs in Linux, where the port is `eth1`.
- `docker exec … sh running-config` ran the Linux shell. EOS commands need `Cli -p 15 -c "…"`.
- containerlab with a wrong `-t` path tried to download the file as a web address. Run from the repo root with `topology/p1-enterprise.clab.yml`.

### Lessons
- Port roles reveal the root: assume each switch is the root, then check against what you see.
- A root port always faces a designated port. On each link, the designated end is the switch closer to the root (lower own root cost), then the lower bridge ID.
- Choose the root on purpose (the core), and protect host ports with BPDU Guard.

## Topic 3: inter-VLAN routing (25–26 Nov)

### What was built
- core-sw routes between the VLANs: `ip routing`, `interface Vlan100` 10.18.0.1/22 and `interface Vlan10` 10.19.64.33/27. These are the hosts' default gateways.
- Each host's default route is in its clab `exec` lines (commit `f8e69d6`), so it comes back after a redeploy.
- Management VRF on core-sw: Management0 and its default route moved to VRF MGMT; SSH, eAPI, gNMI and NETCONF run in VRF MGMT only. Details in `docs/lld.md` sections 5 and 6.

### Tests and predictions
| Test | Expected | Result |
|---|---|---|
| user-pc1 → guest-kali | Works, `ttl=63`: core-sw lowers the TTL once when it forwards | As expected: `ttl=63` |
| guest-kali → 172.20.20.4 (core-sw's Management0), before the fix | Must fail: the guest VLAN must never reach a management address | Replied with `ttl=64`: core-sw answered for itself. This is the management leak (security analysis below) |
| Capture on core-sw eth1, filter `vlan and icmp`, during `ping -c 3` user-pc1 → guest-kali | 4 frames per ping (table below) | 12 frames: `captures/p1-intervlan-routed-ping.pcap`. Prediction 6/8: missed the destination MAC going down (guest-kali, not user-pc1) and the TTL going down (63) |
| `ip route` on the three hosts after `destroy` + `deploy` | `default via` the gateway on each host | As expected |

What the capture shows for each ping (core-sw eth1 is the trunk to acc-sw1):

| Frame | Direction | VLAN | Source MAC → destination MAC | TTL |
|---|---|---|---|---|
| Request | acc-sw1 → core-sw | 100 | user-pc1 → core-sw | 64 |
| Same request, routed | core-sw → acc-sw1 | 10 | core-sw → guest-kali | 63 |
| Reply | acc-sw1 → core-sw | 10 | guest-kali → core-sw | 64 |
| Same reply, routed | core-sw → acc-sw1 | 100 | core-sw → user-pc1 | 63 |

### Security analysis: the management leak
- **Cause:** Management0 was in VRF default, the same routing table as Vlan100 and Vlan10, with `ip routing` on. So the connected route 172.20.20.0/24 and containerlab's default route via 172.20.20.1 were in the table the VLANs use, and 172.20.20.4 counted as one of core-sw's own addresses for packets from the VLANs.
- **Leak 1, guest VLAN → switch management (proven 26 Nov):** from guest-kali, `nmap 172.20.20.4` found 22 and 443 open (21 closed, 979 filtered). `ssh admin@172.20.20.4` with containerlab's default `admin/admin` gave the CLI, and `enable` asked for no password: full admin rights from the guest VLAN. core-sw recorded it: `Last login: Thu Nov 26 11:25:21 2026 from 10.19.64.34`. `ssh admin@10.19.64.33` (the guest gateway) worked too: a service listens on every own address of its VRF.
- **Leak 2, user traffic out Management0 (explained, not captured):** traffic from the VLANs to unknown destinations matched the default route via 172.20.20.1 and left through Management0 to the laptop. The laptop forwarded it out the Wi-Fi untranslated (Docker's MASQUERADE only matches `-s 172.20.20.0/24`), so lab addresses reached the home network and no reply came back.
- **Path B, a host using its own management interface (checked, closed):** the hosts have no `eth0` (`network-mode: none`); `ip route get 172.20.20.4` gives `via` the gateway on all three.
- **The fix (core-sw), in an order that never cuts the laptop off:**
  1. `vrf instance MGMT`; SSH and eAPI enabled in VRF MGMT.
  2. `interface Management0` → `vrf MGMT`. EOS removed its IPv4 and IPv6 addresses, so `ip address 172.20.20.4/24` again (IPv6 left off).
  3. `ip route vrf MGMT 0.0.0.0/0 172.20.20.1`; the old default route and the stale `ipv6 route ::/0 3fff:172:20:20::1` removed.
  4. `management ssh` → `vrf default` → `shutdown`.
- **Second finding (26 Nov afternoon):** a scan of both SVIs from guest-kali still found NETCONF (TCP 830) and gNMI (TCP 6030) open: containerlab's default cEOS config enables them in VRF default. NETCONF reset the connection (it runs over SSH, already shut in VRF default); gNMI was probably usable (no gNMI client on the hosts to prove it). Fixed by moving both into VRF MGMT (`transport … default` → `vrf MGMT`).
- Still open: GUEST ↔ USERS traffic is routed. The guest ACL comes in Phase 2.

Retest after the fix (26 Nov, all passed):

| Test | Must give | Result |
|---|---|---|
| guest-kali → ping 172.20.20.4 | `Network unreachable` | Passed |
| guest-kali → `ssh admin@10.19.64.33` | `Connection refused` | Passed |
| guest-kali → `nmap` ports 22, 443, 830, 6030 on 10.19.64.33 and 10.18.0.1 | Nothing open | Passed: closed or filtered |
| user-pc2 → ping 8.8.8.8 | Fails: no default route in VRF default | Passed |
| user-pc1 → ping guest-kali | Still works, `ttl=63` | Passed |
| Laptop → `ssh admin@172.20.20.4`, ports 443, 830, 6030 | Work | Passed |
| core-sw `show ip route` | Only the two VLAN routes | Passed |
| core-sw `show ip route vrf MGMT` | C 172.20.20.0/24, S 0.0.0.0/0 via 172.20.20.1 | Passed |

### Observations
- Both SVIs use core-sw's system MAC (00:1c:73:7b:25:db). No conflict: a MAC only has to be unique inside one VLAN, and MAC tables are kept per VLAN.
- user-pc1 and guest-kali are both on acc-sw1, yet the routed ping crosses the acc-sw1–core-sw trunk twice: up to the gateway in one VLAN, back down in the other.
- Routing took about 0.6 ms (request at 0.000000 s, routed copy at 0.000590 s).
- Wireshark marks each first copy of a request "no response found": the capture sees every packet twice; nothing was lost.
- Three different errors: `Network unreachable` = core-sw has no route to the address; `Connection refused` = the device was reached, but nothing listens on that port; connection reset on port 830 = the port accepted the connection, but no SSH server was behind it.
- `show management ssh` never listed VRF MGMT, even with SSH working there. A login from the laptop is the real proof.
- core-sw's own Internet is now in VRF MGMT: `ping 8.8.8.8` fails, `ping vrf MGMT 8.8.8.8` works.

### Problems and fixes
- 25 Nov: `deploy` failed with "network namespace is not available (status=Stopped)". acc-sw1, from an earlier deploy, had crashed (`systemd-journald` watchdog timeout; cause not confirmed). Fix: `destroy` + `deploy` without `--cleanup`; the saved configs were kept.
- EOS removed Management0's addresses when it moved to VRF MGMT. Fix: set the IPv4 address again right after `vrf MGMT`.
- Two commits with the same message (`c1b2a13`, `2661222`): the second only removed the export's first lines. Clean the export before `git add`.
- The first fix only covered SSH and eAPI. gNMI and NETCONF were found open by a scan later the same day (security analysis).

### Lessons
- One shared VRF caused both leaks: with management and users in one routing table, each side can reach the other.
- "Is it mine?" comes before the routing table, per VRF: a router answers for every own address of the VRF the packet arrived in. Moving Management0 isn't enough; turn the services off in VRF default too.
- Isolation is enforced by the network, not by the host: the fix is in core-sw's VRFs, not in a host route or a host firewall.
- After a management fix, scan every management port (22, 80, 443, 830, 6030, 8080) on every own address, from a host in each VLAN.
- Routing looks at the destination, NAT at the source: Leak 2's packets were forwarded, but never translated.
- Change the management path in a safe order: services in the new VRF first, then move the interface.
- A router lowers the TTL when it forwards a packet, not when the packet is for itself: 64 = core-sw answered, 63 = forwarded once.

## Topic 4: DHCP relay and rogue DHCP (27–29 Nov)

### What was built
- Server zone 10.19.64.64/28 on the host bridge `br-srv`: core-sw Ethernet3 is a routed port with 10.19.64.65/28 (the zone's gateway in Phase 1), and srv-dns is 10.19.64.66.
- srv-dns: a small custom image, `p1-srv-dns:1.0` (Alpine 3.24 + dnsmasq, 8.92 MB), because the host image has no dnsmasq and the lab has no Internet to install it. Two pools: USERS 10.18.0.2–10.18.3.224 (24 h, router 10.18.0.1) and GUEST 10.19.64.34–10.19.64.62 (2 h, router 10.19.64.33). The config lives in the repo (`configs/srv-dns/dnsmasq.conf`) and is mounted read-only.
- DHCP relay on core-sw: `ip helper-address 10.19.64.66` under Vlan100 and Vlan10.
- All hosts on DHCP (`udhcpc -i eth1 -b` in the clab file), and a fourth host, guest-pc1 on acc-sw2 Ethernet4 (VLAN 10), as the victim for the rogue DHCP test.
- Rogue DHCP defence: the ingress ACL `DHCP_ROGUE` on every host port of acc-sw1 and acc-sw2.
- Details in `docs/lld.md` sections 7 and 8. Every capture is indexed in `captures/README.md`.

### Tests and predictions: the relay (28 Nov)
Predictions were written the day before (DHCP exercises) and checked in two captures taken at the same time: point 2 = core-sw Ethernet1 (trunk to acc-sw1), point 3 = core-sw Ethernet3 (to srv-dns). Both were started before `ip helper-address`.

| Test | Prediction | Result |
|---|---|---|
| Discovers sent before the helper existed | No answer: core-sw drops a broadcast that no service on its SVI wants | As expected: repeated Discovers, no Offer |
| P1: IP source of the relayed Discover at point 3 | 10.18.0.1, the SVI where the broadcast arrived | Correct: 10.18.0.1 for VLAN 100, 10.19.64.33 for VLAN 10 |
| P2: its TTL | 64: the relay builds a new packet | Correct: 64 |
| P3: IP source of the relayed Offer at point 2 | 10.18.0.1 | Correct: 10.18.0.1, TTL 64 |
| P4: the clients' broadcast flag | No guess | 0: the relay sends the Offer unicast to yiaddr at the chaddr MAC |
| Leases | The right pool and gateway on each host | user-pc1 10.18.2.180/22, guest-kali 10.19.64.57/27, user-pc2 in 10.18.0.0/22, each with `default via` its SVI |
| guest-kali's renewal at 50 % (2-minute test lease) | Unicast to 10.19.64.66, routed, giaddr 0.0.0.0 | Correct: TTL 63 at point 3; its ACK came back routed (TTL 63 at point 2) |
| `nmap` from guest-kali, ports 22, 80, 443, 830, 6030 and 8080 on 10.19.64.65, 10.19.64.33 and 10.18.0.1 | Nothing open on core-sw's new address | Nothing open |
| UDP ports of the relayed packets (read 29 Nov) | — | 67 → 67 between core-sw and srv-dns, both ways; 67 → 68 from core-sw to the client |

### Security analysis: a rogue DHCP server (29 Nov)
- **Setup:** the rogue is BusyBox `udhcpd` 1.31.1 on guest-kali (acc-sw1 Ethernet4, 10.19.64.59), range .60–.62, with `opt router 10.19.64.59`: its own address as the gateway. The victim, guest-pc1, is on the other access switch (acc-sw2 Ethernet4), so the rogue's answers must cross both trunks and core-sw: "same VLAN" doesn't mean "same switch". Capture on core-sw Ethernet2, the trunk to acc-sw2.
- **The race:** both servers check an address before offering it. udhcpd sends an ARP request and waits up to 2 s (it sits on the clients' link). dnsmasq pings and waits about 3 s (srv-dns is on another subnet, so its ping is routed by core-sw). For a client srv-dns doesn't know, the rogue answers about 1 s earlier. A client that holds a lease would get srv-dns's answer at once, without a ping, so guest-pc1 released its lease first.
- **Prediction:** a ladder of 8 packets (Release, Discover, srv-dns's ping, the rogue's ARP, the rogue's Offer, Request, the rogue's ACK, srv-dns's Offer), written before the capture. All 8 appeared. The wrong fields: the rogue's Offer and ACK were predicted unicast and were broadcast, and the ACK came 14 ms after the Request, not at 5 s.

| Time (s) | Packet (`captures/p1-dhcp-rogue-attack.pcap`) |
|---|---|
| 0.000 | Release: guest-pc1 gives back 10.19.64.57 (routed to srv-dns) |
| 2.020 | Discover, broadcast; asks for .57 again in option 50 |
| 2.021 | srv-dns's ping to .57, routed by core-sw (TTL 63) |
| 2.022 | The rogue's ARP: who has 10.19.64.62? tell 10.19.64.59 |
| 4.038 | The rogue's Offer: .62, gateway .59, lease 600 s (2.016 s after its ARP) |
| 4.053 | Request with option 54 = 10.19.64.59 |
| 4.067 | The rogue's ACK |
| 5.026 | srv-dns's Offer through the relay (3.005 s after its ping): too late |

- **Result:** guest-pc1 got 10.19.64.62/27 with `default via 10.19.64.59`.
- **Man in the middle:** with forwarding on and ICMP redirects off on guest-kali, guest-pc1's ping to 10.18.0.1 got 3/3 replies, `ttl=64`, about 2 ms. tcpdump on guest-kali showed each request twice (in from guest-pc1 with TTL 64, out to core-sw with TTL 63, same IP ID) and no replies: core-sw sends them straight to guest-pc1, which is in its connected subnet. The victim notices nothing; its only clue is its gateway's MAC in `ip neigh`, which is guest-kali's, not core-sw's. Predictions: the pings work (correct); two lines per ping and no replies (correct); `ttl=63` (wrong: the ping shows the reply's TTL, and core-sw creates the reply, so 64).
- Once caught, the victim kept renewing with the rogue by unicast every 300 s (half of the rogue's 600 s lease). srv-dns never got a chance.
- **The fix:** the ingress ACL `DHCP_ROGUE` on every host port (`docs/lld.md` section 8). The first draft applied it `out`, which would also have dropped srv-dns's answers: they use the same ports (67 → 68). The real and the rogue answers differ only in where they enter the network.
- **Prove again:** the same attack, captured as `captures/p1-dhcp-rogue-blocked.pcap`.

| Check | Result |
|---|---|
| udhcpd's log | `sending OFFER to 10.19.64.62`, and no ACK after it |
| core-sw Ethernet2 | No frame from guest-kali: its Offer was dropped at acc-sw1 Ethernet4, on the way in |
| guest-pc1 | 10.19.64.62 from srv-dns (it asked for its last address), `default via 10.19.64.33` |
| acc-sw1's deny counter (second run, with `counters per-entry`) | Rose |
| DHCP for normal clients | Still works through a filtered port (guest-pc1's lease) |

- In that run udhcpd sent no ARP first. ARP isn't IP, so the ACL would have let it through and the capture would show it. It most likely reused the address it had leased to guest-pc1 and answered at once, about 3 s before srv-dns: the ACL decided, not the timing.
- **Two "what if" cases (answered 29 Nov):** a client that renews normally sends a unicast to its own server, so the rogue never sees it: a rogue only catches clients that broadcast (new devices, reboots, releases, rebinds). And `no-ping` on srv-dns would win this race, but it isn't a fix: the attacker can shorten his own check (`udhcpd -a 0`).

### Observations
- dnsmasq's ping check makes a queue: 24 DHCP packets and about 9 s for 3 leases on 28 Nov (point 3), first Offer 3.03 s after the first Discover. udhcpc resends after 3 s with the same xid, and dnsmasq answers every copy; the client keeps the first answer.
- A ping is a weaker check than ARP: a host firewall can drop a ping, not ARP. And dnsmasq's ping trusts core-sw's ARP table: on 29 Nov core-sw sent the ping for .57 straight to guest-pc1's old MAC, without asking.
- BusyBox udhcpd broadcasts its Offer and ACK (ff:ff:ff:ff:ff:ff, 255.255.255.255) to a client that has no address yet, even with broadcast flag 0; the relay on core-sw unicasts. Flag 0 allows a unicast answer, it doesn't require one.
- The host containers forward IP packets (`net.ipv4.ip_forward = 1`). srv-dns's late Offer for .57 reached guest-pc1 after it had switched to .62, so guest-pc1 tried to route it: three ARPs for .57, an ICMP Redirect to 10.19.64.33, then Host unreachable (`p1-dhcp-rogue-attack.pcap`, frames 9–15).
- A client asks for its last address in its Discover (option 50), and srv-dns gave it back each time it was free (.57, then .62).
- cEOS-lab enforces an IPv4 ACL on a Layer 2 port (ingress). This was the open question from the 11 Nov ACL test, which only used routed ports.

### Problems and fixes
- The first deploy with srv-dns failed ("Failed to verify bind path") after the old lab had been destroyed, so the lab stayed down: `dnsmasq.conf` had been created in `images/srv-dns/`, and the clab file mounts it from `configs/srv-dns/`. `images/<node>/` holds what builds the image; `configs/<node>/` holds the files mounted at run time. Check that every `binds` path exists before a `destroy`.
- Caught in review before deploying: `binds:` (not `bind:`), `udhcpc` (not `udhcp`), and the dnsmasq lease `24h` (not `24hr`, which stops dnsmasq from starting).
- EOS: `ping -c 2` is Linux syntax (EOS uses `ping <ip> repeat 2`); `ip address` typed before `no switchport` is ignored with a warning; `switchport access vlan10` without the space is invalid.
- acc-sw2 Ethernet4, a new host port, first got only its VLAN lines; PortFast and BPDU Guard were added afterwards. Every new host port now also needs `DHCP_ROGUE`.
- ACL syntax: EOS has no `extended` keyword; ports need `eq` (`eq bootps`); without `counters per-entry`, `show ip access-lists` shows no matches.
- dnsmasq reads its config only when it starts: the GUEST lease change (2 minutes → 2 hours) needed a redeploy.

### Lessons
- The relay is a service, triggered by a packet's destination: a broadcast on the SVI goes to UDP 67, where the relay listens; a unicast to the server is routed like any other packet. Relayed: a new packet, source = the SVI's address, TTL 64. Routed: the same IP addresses, TTL − 1.
- The answer comes back the way the request went. A server asks three questions, in order, to address its answer: did the request come through a relay (giaddr set)? Then to giaddr. Does the client already have an address (ciaddr set)? Then to ciaddr. Otherwise, the broadcast flag decides.
- A rogue DHCP server only has to answer first, and it only catches clients that broadcast. A race is no defence: the network must decide who may answer, at the port where the answers enter.
- Predicting the capture first pays off: the ladder had every expected packet, and the wrong fields came from one program's choice (udhcpd's broadcast). Knowing the protocol isn't the same as knowing an implementation.
- Prove, fix, prove again: the second capture and the counter prove the fix; the victim's new lease proves nothing else broke.

## Topic 5: OSPF with OPNsense (29 Nov–3 Dec)

### What was built
- The link core-sw Ethernet4 (10.19.64.89/30) ↔ OPNsense LAN vtnet2 (10.19.64.90/30), through the host bridge `br-lan`: a new `br-lan` node and the link `["core-sw:eth4", "br-lan:core-sw-eth4"]` in the clab file.
- OSPF area 0 on that link: point-to-point, cost 10, router IDs by hand, HMAC-SHA-256 authentication. core-sw advertises USERS, GUEST, the server zone and the /30; OPNsense advertises a default route without `always` (option A).
- OPNsense: firmware updated to 26.7.10p1 (snapshot `pre-update-3dec` taken first), the os-frr plugin installed, FRR in Manual config mode so it can use HMAC-SHA, one hand-written LAN rule for OSPF, default-block logging on, SSH on MGMT.
- Details in `docs/lld.md` section 9; the capture in `captures/README.md`.

### Best practices first (decision 25)
For the first time, the topic opened with a best-practice table (security, design, operations), researched in vendor docs, RFCs and hardening guides (DISA STIG, NSA) and approved on 30 Nov, before the refresher and the lab. The final status of each practice is in `docs/lld.md` section 9.5.

- **Authentication: decided by three checks in the lab.** EOS offered `sha256` (up to `sha512`) for `ip ospf message-digest-key`. OPNsense runs FRR 10.7.1, new enough for HMAC-SHA key chains, but the plugin's GUI offers only MD5 and plain. Reading the plugin's source showed why (its template only writes MD5 or plain) and showed the way out: Manual config, where you own `frr.conf`. Both ends could do SHA, so the approved rule ("SHA if both ends can") applied.
- **The plugin's "Firewall rules" box:** its code adds `quick` pass rules for OSPF with no interface and no source. They would be checked before the hand-written rule and let OSPF in from anyone on any interface, so the box stays off.

### Tests and predictions
| Test | Prediction | Result |
|---|---|---|
| OPNsense → 10.19.64.89 ping, before any rule | Works: OPNsense starts the conversation, its state lets the replies in | Correct |
| core-sw → 10.19.64.90 ping | Fails: no state, no rule, default deny | Correct: 100 % loss; 3 red "Default deny" lines in the Live View |
| Neighbour state | FULL on both | core-sw `FULL`, OPNsense `Full/-` |
| Routes | `O E2 0.0.0.0/0` on core-sw; the 3 HQ subnets on OPNsense | As expected |
| user-pc1 and guest-kali → 8.8.8.8 | Fails, dropped by OPNsense's default deny | Correct: 100 % loss; drops in the Live View. Not said: the drop is silent, so no error message |
| nmap on core-sw's and OPNsense's addresses from both VLANs | Nothing open | Nothing open (details in `docs/lld.md` section 9.6) |
| Capture: who sends the first DBD | OPNsense, flag MS | Partly: OPNsense, with I + M + MS; every router opens ExStart claiming master, the higher router ID wins |
| Capture: LSA headers per DBD | core-sw 1, OPNsense 2 | Correct |
| Capture: where DBD, LSR, LSU and LSAck go | 224.0.0.5 | Correct for 37 of 38; one direct LSAck went unicast to 10.19.64.90 |
| Reboot OPNsense | Neighbour back to FULL by itself | Correct: FULL again on core-sw, so Manual config keeps `frr.conf` |

### Security analysis: who may speak OSPF to whom
- **The threat:** a rogue router injecting routes, for example a /32 for srv-dns's address that beats the connected /28 (longest prefix) and pulls the traffic to the attacker.
- **The layers:** passive interfaces keep core-sw silent towards the hosts; OPNsense accepts OSPF on LAN only from 10.19.64.89; authentication protects both ends of the link.
- **Why authentication matters most (mastery check):** a guest host can fake the source 10.19.64.89 and send OSPF unicast to 10.19.64.90. core-sw routes it (the address isn't its own), and the source filter lets it in. Only the digest check stops it: the attacker has no key.
- **Not attacked in the lab yet:** a rogue OSPF router in GUEST. Planned for Phase 4 (attack validation from guest-kali).

### Observations
- A GUI and the engine it wraps are two different things: FRR could do HMAC-SHA, the plugin couldn't write it. The plugin's code answered what its documentation didn't.
- EOS caps OSPF keys at 16 characters, even with SHA-256.
- HMAC-SHA-256 works between EOS and FRR, but they read the sequence-number rule differently: EOS repeats one number within a second, FRR's strict default (RFC 7474) drops the repeats, and retransmissions every 5 s make up for it (`captures/README.md`).
- With authentication on one end only, neither side shows a neighbour: the packets are discarded before OSPF reads them.
- core-sw's Router LSA changed each time a `network` line was added (sequence 0x80000004, 0x80000005, 0x80000006): one LSU and one LSAck per change, no new DBD exchange.
- FRR picked OPNsense's MGMT address as router ID for 41 s, before `ospf router-id` applied.

### Problems and fixes
- The lab file: the `br-lan` node was indented with 5 and 7 spaces instead of 4 and 6, so the YAML didn't parse; and an earlier edit was still open in vim, not saved. Checked with a YAML parser before the deploy.
- EOS: `ip address` typed before `no switchport` is ignored with a warning (as on 11 Nov).
- OPNsense alias: two addresses typed in one entry are rejected; each address is its own entry.
- `conf t` typed in OPNsense's FreeBSD shell: "command not recognized". FRR's CLI is `vtysh`.
- Pasting a long key into the VM console window doesn't work: SSH to OPNsense on MGMT instead.
- EOS refused the first key (32 characters; the limit is 16). That key had also been pasted into a chat, so it was replaced (`openssl rand -base64 12`, 16 characters).
- core-sw ran OSPF on Ethernet4 for 16 minutes without authentication (no neighbour on either side) before the authentication lines were added.
- `ip ospf area 0.0.0.0` was typed on Ethernet4 as well as a `network` line for the same subnet. One method only: removed the same evening with `no ip ospf area 0.0.0.0` (EOS wants the area in the `no` form too).
- RAM: Firefox used about 5 GB; its tabs were closed before the deploy.

### Lessons
- Best practices first: the table turned "MD5 is what the GUI offers" into "find out what both ends can really do", and the answer was HMAC-SHA.
- When a GUI can't do something, check the engine underneath, then read the wrapper's code. Check what a convenience checkbox really creates before ticking it.
- A `network` line turns OSPF on for an interface; `passive` keeps it quiet; LSAs carry the networks, Hellos only find neighbours.
- Same RFC, different implementations: the capture showed a real interop difference that no show command did.
- Firewall drop vs routing drop: with option A, a user's packet dies silently at OPNsense's LAN; without a default route, core-sw reports "Destination Net Unreachable" from 10.18.0.1.
- A key that has been shown anywhere is a leaked key: replace it.
