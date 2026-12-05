# Phase 2 notes: perimeter and segmentation

## Topic 1: WAN side and outbound NAT (4 Dec)

### What was built
- Two new containerlab nodes: **isp-rtr** (a simulated ISP: two public /30 links, Linux forwarding, a strict reverse-path check) and **ext-host** (any outside computer), plus the `br-wan` bridge node. All in `topology/p1-enterprise.clab.yml`.
- OPNsense's WAN (vtnet1): 203.0.113.2/30, gateway WAN_GW 203.0.113.1, IPv6 off, "Block private networks" on.
- **Option A:** WAN_GW is OPNsense's only upstream gateway; MGMT's DHCP gateway is marked down, so user traffic can never leave through MGMT.
- LAN: aliases `INET_CLIENTS`, `PRIVATE_NETS`, `WEB_PORTS` and two pass rules (web and ping from USERS and GUEST to non-private destinations).
- Source NAT in **hybrid** mode with one manual rule: `INET_CLIENTS` out WAN, translated to 203.0.113.2.
- Before any change: a firmware check, the snapshot `pre-p2-topic1` and an encrypted config backup kept outside the repo.
- Details in `docs/lld.md` section 10; the captures in `captures/README.md`.

### Best practices first (decision 25)
The table (approved 4 Dec) added three things the design doc didn't have: egress filtering by source, destination and service; a reverse-path check on the ISP side; and keeping "Block private networks" on (the design doc said to untick it). "Block bogon networks" was the one practice the lab can't keep: its Internet, 203.0.113.0/24, is itself a bogon. It was tested before being turned off, and the gap is written in `docs/lld.md` section 10.6.

### Tests and predictions
| Test | Prediction | Result |
|---|---|---|
| Automatic NAT only: user-pc1 → ext-host | Fails: automatic mode doesn't cover subnets learned through OSPF | Correct: the automatic rules listed only OPNsense's own LAN /30 and loopback; isp-rtr saw `10.18.3.161 > 203.0.113.14`, no reply |
| Hybrid rule added: ping | Works | 3/3 |
| TTL in the two captures (Exercise 3) | Request 63 on LAN, 62 on WAN; reply 63 on WAN, 62 on LAN; the ping shows 61 | Correct |
| Addresses in the WAN-side capture (Exercise 3) | First answered with the inside address; corrected: 203.0.113.2 | 203.0.113.2 |
| curl to ext-host | A page, or a reset if ext-host has no web server | A reset: `Connection refused`. ext-host has no web server |
| Faked private source from ext-host | Dropped by isp-rtr before OPNsense | Correct (mastery check); OPNsense's own layer was tested from isp-rtr (test 8) |
| Block bogon networks on: user-pc1 → ext-host | Still works: replies match the state table before any rule | Correct |

### Security analysis
- **Faked sources from the Internet: two layers, two owners.** isp-rtr's strict reverse-path check drops a packet whose source it would never route back through the link it came in on; OPNsense's "Block private networks" drops private sources on WAN. If one is missing, the other still holds.
- **Egress:** the LAN rules decide who may go out (USERS and GUEST), where (not to private ranges, so not to MGMT or another zone) and how (web and ping). An "any to any" rule would have let users reach OPNsense's MGMT address, any port outside, and any source out.
- **Fail closed:** without WAN_GW, OPNsense has no default route at all. Users get `Destination Net Unreachable` from core-sw (10.18.0.1) instead of a path through the management network.

### Observations
- OPNsense 26.7 renamed several fields: the interface's "IPv4 gateway rules" (formerly "IPv4 Upstream Gateway") no longer chooses the default route, the gateway's Upstream flag and priority do; Outbound NAT is now **Source NAT**; the translation field is "Translate Source IP" (empty = the interface address).
- Automatic NAT rules also exist on MGMT, because OPNsense still counts it as an interface with a gateway. Harmless: no route sends data out through MGMT.
- NAT rewrites the ICMP echo identifier like a port (5 → 46754) and rewrites TCP source ports (33972 → 53739), but leaves the IP ID unchanged.
- acc-sw2's saved config contains the `DHCP_ROGUE` lines (checked before the redeploy): the open question from 29 Nov is closed.

### Problems and fixes
- The clab file: `exec:` was indented at the level of the node names (YAML read it as a node called "exec"); the sysctl lines had no `sysctl -w`; `image:` was missing on both nodes, then misspelled (`helltl`). Fixed in review, before the destroy and deploy.
- A `curl` typed on the laptop instead of in user-pc1 timed out: the laptop has no route to the lab's 203.0.113.0/24. In user-pc1 it gave `Connection refused`. `curl -s` hides errors: use `-v` when a test prints nothing.

### Lessons
- Rules are checked on the interface where a packet **enters**; NAT happens on the interface where it **leaves**. The LAN rule sees 10.18.3.161; the WAN side only ever sees 203.0.113.2.
- The state table is checked before any rule: replies get in without a WAN rule, and a block rule (bogons) never sees them.
- Automatic conveniences cover only what the device can see on its own interfaces: subnets learned through a routing protocol need their own NAT rule.
- Capture both sides of a NAT device at the same time: the pair shows exactly what it changed (addresses, ports, identifiers, TTL) and what it didn't (the IP ID).
- A security failure should fail closed: no Internet is better than an Internet path through management.
