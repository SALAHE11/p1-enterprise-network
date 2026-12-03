# Low-level design (LLD)

Project 1, HQ switching and routing. Updated topic by topic; this version covers Phase 1, topics 1 (VLANs and trunks), 2 (STP), 3 (inter-VLAN routing), 4 (DHCP relay and rogue DHCP defence) and 5 (OSPF with OPNsense).

## 1. VLANs
| VLAN ID | Name | Subnet | Gateway (core-sw SVI) | Access ports |
|---|---|---|---|---|
| 10 | GUEST | 10.19.64.32/27 | 10.19.64.33 (Vlan10) | acc-sw1 Ethernet4, acc-sw2 Ethernet4 |
| 100 | USERS | 10.18.0.0/22 | 10.18.0.1 (Vlan100) | acc-sw1 Ethernet3, acc-sw2 Ethernet3 |

VLAN 1 carries no user traffic: it is not in any trunk's allowed list.

The server zone 10.19.64.64/28 is not a VLAN: in Phase 1 it hangs off a routed port of core-sw (section 7).

## 2. HQ switch ports
| Switch | Port | Mode | VLANs | Connects to |
|---|---|---|---|---|
| core-sw | Ethernet1 | trunk | 10,100 (native 1) | acc-sw1 Ethernet1 |
| core-sw | Ethernet2 | trunk | 10,100 (native 1) | acc-sw2 Ethernet1 |
| core-sw | Ethernet3 | routed, 10.19.64.65/28 | none | host bridge `br-srv` (srv-dns) |
| core-sw | Ethernet4 | routed, 10.19.64.89/30 | none | host bridge `br-lan` (OPNsense LAN, vtnet2); OSPF (section 9) |
| acc-sw1 | Ethernet1 | trunk | 10,100 (native 1) | core-sw Ethernet1 |
| acc-sw1 | Ethernet2 | trunk | 10,100 (native 1) | acc-sw2 Ethernet2 |
| acc-sw1 | Ethernet3 | access | 100 | user-pc1 |
| acc-sw1 | Ethernet4 | access | 10 | guest-kali |
| acc-sw2 | Ethernet1 | trunk | 10,100 (native 1) | core-sw Ethernet2 |
| acc-sw2 | Ethernet2 | trunk | 10,100 (native 1) | acc-sw1 Ethernet2 |
| acc-sw2 | Ethernet3 | access | 100 | user-pc2 |
| acc-sw2 | Ethernet4 | access | 10 | guest-pc1 |

Every access port also has PortFast and BPDU Guard (section 4.3) and the ingress ACL `DHCP_ROGUE` (section 8).

## 3. Test hosts
| Host | Switch port | VLAN | Address | Default gateway | Role in security tests |
|---|---|---|---|---|---|
| user-pc1 | acc-sw1 Ethernet3 | 100 | DHCP, USERS pool | 10.18.0.1 | |
| user-pc2 | acc-sw2 Ethernet3 | 100 | DHCP, USERS pool | 10.18.0.1 | |
| guest-kali | acc-sw1 Ethernet4 | 10 | DHCP, GUEST pool | 10.19.64.33 | attacker |
| guest-pc1 | acc-sw2 Ethernet4 | 10 | DHCP, GUEST pool | 10.19.64.33 | victim (added 28 Nov) |

- Since topic 4 every host gets its address and default route from srv-dns: each host's only `exec` line in `topology/p1-enterprise.clab.yml` is `udhcpc -i eth1 -b` (BusyBox DHCP client). `-b` makes it keep trying in the background, so `deploy` doesn't wait for core-sw to boot. udhcpc's script sets the address and, from option 3, the default route.
- Addresses aren't fixed. srv-dns picks one from a hash of the client's MAC, and the hosts get new MACs at every redeploy, so they get new addresses too (on 29 Nov: guest-kali 10.19.64.59, guest-pc1 10.19.64.62). Find one with `docker exec clab-p1-enterprise-<host> ip -4 addr show eth1`.
- The hosts have no management interface (`network-mode: none`): `eth1` is their only interface, so everything they send goes through their gateway.
- Lab limit: the host containers forward IP packets (`net.ipv4.ip_forward = 1`, checked on guest-pc1 on 29 Nov), unlike real PCs. A packet sent to an address a host no longer owns is routed on instead of dropped (`captures/p1-dhcp-rogue-attack.pcap`, frames 9–15).

## 4. Spanning tree
Mode: MSTP (EOS default), one instance (MST0) carrying all VLANs, so VLAN 10 and VLAN 100 share the same tree and the same blocked port.

### 4.1 Bridge priorities
| Switch | MST0 priority | System MAC | Role |
|---|---|---|---|
| core-sw | 4096 | 00:1c:73:7b:25:db | Root bridge |
| acc-sw1 | 32768 (default) | 00:1c:73:c0:10:f8 | |
| acc-sw2 | 32768 (default) | 00:1c:73:1e:70:04 | |

The core switch is the root on purpose: every access switch reaches it directly, and traffic between access switches crosses the core.

### 4.2 Port roles (all links up, verified 25 Nov with `show spanning-tree`)
| Switch | Port | Role | State |
|---|---|---|---|
| core-sw | Ethernet1, Ethernet2 | designated | forwarding |
| acc-sw1 | Ethernet1 | root | forwarding |
| acc-sw1 | Ethernet2 | **alternate** | **discarding** |
| acc-sw1 | Ethernet3, Ethernet4 | designated (edge) | forwarding |
| acc-sw2 | Ethernet1 | root | forwarding |
| acc-sw2 | Ethernet2 | designated | forwarding |
| acc-sw2 | Ethernet3 | designated (edge) | forwarding |

acc-sw2 Ethernet4 (guest-pc1) was added on 28 Nov, after this check. As an edge host port it should be designated and forwarding too; not re-checked with `show spanning-tree`.

Why acc-sw1 Ethernet2 is blocked: both access switches are one link from the root, so the bridge ID decides; acc-sw2 has the lower MAC, so its end of the link is designated.

### 4.3 Host port protection
- `spanning-tree portfast` and `spanning-tree bpduguard enable` on every host port: acc-sw1 Ethernet3 and Ethernet4, acc-sw2 Ethernet3 and Ethernet4 (Ethernet4 since 28 Nov; both lines are in its saved config).
- PortFast: the port forwards immediately. BPDU Guard: the first BPDU received shuts the port down (errdisabled), so a switch plugged into a host port can't join or take over the tree.
- EOS treats ports that hear no BPDUs as edge ports by default (auto-edge), but that doesn't enable BPDU Guard, so it is configured explicitly.
- Never on trunks between switches: they must receive BPDUs.

## 5. Routing and management VRF (core-sw)
core-sw routes between the VLANs (`ip routing`, one SVI per VLAN). Its management port is in a separate VRF, so the VLANs can't reach it.

### 5.1 VRFs
| VRF | Interfaces | Routing table | Forwards between its interfaces |
|---|---|---|---|
| default | Vlan100 10.18.0.1/22, Vlan10 10.19.64.33/27, Ethernet3 10.19.64.65/28 (since 27 Nov), Ethernet4 10.19.64.89/30 (since 3 Dec) | C 10.18.0.0/22, C 10.19.64.32/27, C 10.19.64.64/28, C 10.19.64.88/30; O E2 0.0.0.0/0 via 10.19.64.90 (OSPF from OPNsense, since 3 Dec) | Yes (`ip routing`) |
| MGMT | Management0 172.20.20.4/24 | C 172.20.20.0/24, S 0.0.0.0/0 via 172.20.20.1 (the laptop) | No (`no ip routing vrf MGMT`, added by EOS): only core-sw's own traffic |

- A VRF is a separate routing table with its own list of own addresses; each interface belongs to exactly one VRF. A packet that arrives on an SVI is looked up in VRF default only, so 172.20.20.0/24 doesn't exist for the VLANs.
- Why: with Management0 in VRF default, the guest VLAN could log in to core-sw, and user traffic followed containerlab's default route out Management0 (`docs/phase-notes/phase-1.md`, topic 3).
- core-sw's own Internet access is in VRF MGMT: `ping vrf MGMT 8.8.8.8`.
- The VLANs have no Internet yet. Since topic 5, core-sw has a default route from OPNsense by OSPF, but OPNsense's LAN drops user traffic until Phase 2 (option A, section 9).

### 5.2 Management services on core-sw
| Service | Port | VRF MGMT | VRF default | Config |
|---|---|---|---|---|
| SSH | TCP 22 | on | off | `management ssh` → `vrf MGMT` → `no shutdown`; `vrf default` → `shutdown` |
| eAPI (HTTPS) | TCP 443 | on | off (443 refused on the SVIs, 26 Nov) | `management api http-commands` → `vrf MGMT` → `no shutdown`; no `vrf default` line (open item) |
| gNMI | TCP 6030 | on | off | `management api gnmi` → `transport grpc default` → `vrf MGMT` |
| NETCONF | TCP 830 | on | off | `management api netconf` → `transport ssh default` → `vrf MGMT` |

- A service listens on every own address of its VRF. Turning it off in VRF default closes it on both SVIs.
- In `transport grpc default` and `transport ssh default`, `default` is the transport's name, not the VRF.
- IPv6 on Management0: the address 3fff:172:20:20::4/64, removed on 26 Nov, is back in the saved config (seen 29 Nov), probably re-added by containerlab at a redeploy (to confirm). It is in VRF MGMT, so the VLANs can't reach it. There is no IPv6 default route. Open item (section 11).
- Checked 26 Nov: from guest-kali, ports 22, 443, 830 and 6030 on 10.19.64.33 and 10.18.0.1 are closed or filtered (`nmap`); from the laptop, SSH, 443, 830 and 6030 on 172.20.20.4 work.
- Checked again on 28 Nov, after core-sw got a third own address in VRF default (Ethernet3, 10.19.64.65): from guest-kali, nothing open on ports 22, 80, 443, 830, 6030 and 8080 of 10.19.64.65, 10.19.64.33 and 10.18.0.1.
- Checked again on 3 Dec, after the fourth own address in VRF default (Ethernet4, 10.19.64.89): from user-pc1 and guest-kali, nothing open on the same ports of 10.19.64.89 (closed; 8080 filtered).

## 6. Management
| Switch | Management0 | VRF | Default route | Management services |
|---|---|---|---|---|
| core-sw | 172.20.20.4/24 | MGMT | 0.0.0.0/0 via 172.20.20.1, in VRF MGMT | VRF MGMT only (section 5.2) |
| acc-sw1 | 172.20.20.2/24 | default | 0.0.0.0/0 via 172.20.20.1 | containerlab defaults (SSH, eAPI, gNMI, NETCONF) in VRF default |
| acc-sw2 | 172.20.20.3/24 | default | 0.0.0.0/0 via 172.20.20.1 | same as acc-sw1 |

- Management is out-of-band only (design decision 16): Management0 sits on the containerlab management network 172.20.20.0/24 and is managed from the laptop (`ssh admin@172.20.20.4`).
- The access switches keep Management0 in VRF default for now. The VLANs can't reach them: they have no `ip routing` and no SVI, and core-sw has no route to 172.20.20.0/24 in VRF default. They get the management VRF in Phase 3, with the automation template.

## 7. Server zone and DHCP
srv-dns is the DHCP server for both VLANs. It sits in the server zone, behind core-sw, and core-sw relays the clients' broadcasts to it.

### 7.1 Server zone (Phase 1 layout)
| Item | Value |
|---|---|
| Subnet | 10.19.64.64/28 |
| Gateway | 10.19.64.65: core-sw Ethernet3 (routed port) in Phase 1; the FortiGate's port3 from Phase 2 |
| Layer 2 | Host bridge `br-srv` (NetworkManager, `bridge.stp no`). containerlab plugs core-sw Ethernet3 and srv-dns into it (`kind: bridge` node; laptop-side ends `core-sw-eth3` and `srv-dns-eth1`) |
| Servers | srv-dns 10.19.64.66; srv-app 10.19.64.67 (planned) |

- Why a bridge and not a direct cable: a containerlab link has exactly two ends, and srv-app and the FortiGate's port3 will join the same segment.
- Phase 2 cutover: remove 10.19.64.65 from core-sw Ethernet3 **before** the FortiGate's port3 takes it, or two devices would hold one address. The servers keep the same gateway address and need no change.

### 7.2 srv-dns
| Item | Value |
|---|---|
| Image | `p1-srv-dns:1.0` (Alpine 3.24 + dnsmasq, 8.92 MB), built from `images/srv-dns/Dockerfile` with `docker build -t p1-srv-dns:1.0 images/srv-dns`, from the repo root |
| Process | `dnsmasq -k --log-facility=-`: stays in the foreground; logs with `docker logs clab-p1-enterprise-srv-dns 2>&1` |
| Config | `configs/srv-dns/dnsmasq.conf`, mounted read-only at `/etc/dnsmasq.conf` (`binds`). dnsmasq reads it only when it starts, so a change needs a redeploy |
| Interface | eth1 10.19.64.66/28, default route via 10.19.64.65 (clab `exec` lines) |
| Management interface | None (`network-mode: none`) |
| DNS | Off for now (`port=0`) |
| Logging | `log-dhcp`: every DHCP step, each line starting with the xid (in decimal) |

### 7.3 DHCP pools
| Pool (tag) | Range | Mask | Lease | Option 3 (router) |
|---|---|---|---|---|
| users | 10.18.0.2 – 10.18.3.224 | 255.255.252.0 (/22) | 24 h | 10.18.0.1 |
| guest | 10.19.64.34 – 10.19.64.62 | 255.255.255.224 (/27) | 2 h | 10.19.64.33 |

- 10.18.3.225 – 10.18.3.254 stay outside the USERS pool, for the 30 planned printers (static addresses).
- dnsmasq picks the pool whose subnet contains giaddr, the relay's address. A pool reached through a relay must give its mask, or dnsmasq finds no range for the request.
- No option 6 (DNS server) yet: it comes with srv-dns's DNS role.
- Address choice: a hash of the client's MAC, so a client gets the same address back. A client that asks for its last address (option 50) gets it if it's free.
- Before offering an address the client doesn't hold, dnsmasq pings it and waits about 3 s, one request at a time. A client that holds a lease gets its address at once, without the ping.

### 7.4 DHCP relay (core-sw)
```
interface Vlan100
   ip helper-address 10.19.64.66
interface Vlan10
   ip helper-address 10.19.64.66
```
- `show ip dhcp relay`: relay active on Vlan10 and Vlan100, server 10.19.64.66, option 82 off.
- What triggers it: a client's broadcast reaches the SVI ("is it mine?": yes, it's a broadcast) and goes to UDP 67, where the relay listens. A unicast to srv-dns, such as a renewal, isn't addressed to core-sw, so it is routed like any other packet.

Behaviour proven in the captures of 28 Nov (`captures/README.md`):

| Packet | IP source → destination | UDP ports | TTL | giaddr |
|---|---|---|---|---|
| Relayed request (core-sw → srv-dns) | The SVI's address (10.18.0.1 or 10.19.64.33) → 10.19.64.66 | 67 → 67 | 64 | The SVI where the broadcast arrived |
| srv-dns's answer (srv-dns → core-sw) | 10.19.64.66 → giaddr | 67 → 67 | 64 | Unchanged |
| Relayed answer (core-sw → client) | The SVI's address → yiaddr, at the chaddr MAC | 67 → 68 | 64 | Unchanged |
| Renewal at 50 % of the lease (routed, not relayed) | Client → 10.19.64.66 | 68 → 67 | 63 at srv-dns | 0.0.0.0 |
| Its ACK (routed back) | 10.19.64.66 → client | 67 → 68 | 63 after core-sw | 0.0.0.0 |

- The relay builds a new packet in each direction: new IP source, fresh TTL 64. A router would keep both IP addresses and lower the TTL by 1.
- The answer comes back the way the request went: a first lease is relayed both ways, a renewal routed both ways. A rebind (a broadcast Request at 87.5 % of the lease) is relayed, so its ACK goes to giaddr even though the client has an address (not captured yet).
- The clients' broadcast flag is 0, so the relay sends its answers unicast to yiaddr at the chaddr MAC. It can't use ARP: the client doesn't own that address yet.

## 8. DHCP security: rogue DHCP server defence
Any host can run a DHCP server. Its Offer names its own address as the gateway, so a victim that takes it sends all its off-subnet traffic through the attacker. Proven on 29 Nov (`docs/phase-notes/phase-1.md`, topic 4).

### 8.1 The ACL
```
ip access-list DHCP_ROGUE
   counters per-entry
   10 deny udp any eq bootps any eq bootpc
   20 permit ip any any
interface Ethernet3-4
   ip access-group DHCP_ROGUE in
```

| Switch | Ports (ingress) | `counters per-entry` |
|---|---|---|
| acc-sw1 | Ethernet3 (user-pc1), Ethernet4 (guest-kali) | Yes |
| acc-sw2 | Ethernet3 (user-pc2), Ethernet4 (guest-pc1) | Yes |

- Line 10 matches a DHCP server's answer: UDP from port 67 (bootps) to port 68 (bootpc). Line 20 lets everything else through; without it, the implicit deny at the end would drop all traffic.
- Why it never touches srv-dns's answers: they use the same ports, but they reach the access switches through the trunk from core-sw and leave by the host ports. They never enter on a host port. Clients send from port 68, so their own DHCP packets never match.
- On every host port, not only the guest ones: any host port can hold a rogue server tomorrow.
- Not on trunks or on core-sw: the real answers arrive there.
- Not a race: making srv-dns answer faster (`no-ping`) isn't a defence, because the attacker sets his own timing (`udhcpd -a 0`). The switch must decide who may answer.
- cEOS-lab enforces an IPv4 ACL on a Layer 2 (switchport) port, ingress: tested on 29 Nov. EOS DHCP snooping was not used: on EOS it mainly adds option 82, and port trust isn't supported (an Arista community answer; not tested here).

### 8.2 Proof (29 Nov)
| Check | Before the ACL | After the ACL |
|---|---|---|
| Whose Offer guest-pc1 takes | The rogue's: 10.19.64.62, gateway 10.19.64.59 | srv-dns's: 10.19.64.62, gateway 10.19.64.33 |
| The rogue's Offer at core-sw Ethernet2 | Present (`p1-dhcp-rogue-attack.pcap`, frame 5) | Absent (`p1-dhcp-rogue-blocked.pcap`) |
| udhcpd's log | `sending OFFER`, then `sending ACK` | `sending OFFER`, and no ACK after it |
| acc-sw1's deny counter | — | Rose (second run, after `counters per-entry` was added) |

### 8.3 Not covered by this ACL
- DHCP starvation: a flood of Discovers with fake chaddr values can use up the 29 addresses of the GUEST pool. These are client packets (port 68), so the ACL lets them through.
- ARP spoofing: a man in the middle without DHCP, by answering ARP for the gateway's address.
- IPv6: no filtering of rogue router advertisements or DHCPv6.

Open items in section 11.

## 9. OSPF with OPNsense
core-sw and OPNsense form one OSPF adjacency in area 0, over the link 10.19.64.88/30. core-sw advertises the HQ subnets; OPNsense advertises a default route (option A, section 9.6). Built and proven on 3 Dec (`docs/phase-notes/phase-1.md`, topic 5).

### 9.1 The link
| Item | core-sw | OPNsense |
|---|---|---|
| Interface | Ethernet4, routed (`no switchport`), description `to opnsense LAN vtnet2` | LAN = vtnet2 (OPT1 role, third card of the VM) |
| Address | 10.19.64.89/30 | 10.19.64.90/30, no upstream gateway |
| MTU | 1500 (`show interfaces Ethernet4`) | 1500 (`ifconfig vtnet2`) |
| Blocks on the interface | "Block private networks" and "Block bogon networks" don't exist on EOS | Both unticked: 10.19.64.89 is a private address |

- Layer 2: the host bridge `br-lan` (created by `topology/bridges-up.sh`, `bridge.stp no`). containerlab plugs core-sw Ethernet4 into it (`kind: bridge` node, laptop-side end `core-sw-eth4`). libvirt plugs OPNsense's third card into it at every VM start, as a tap interface `vnetN` (the number changes; on 3 Dec `vnet2`). Match them by MAC: the tap's MAC is the card's MAC with the first byte set to `fe` (vtnet2 `52:54:00:13:1a:2b`, tap `fe:54:00:13:1a:2b`).
- Before OSPF: OPNsense → 10.19.64.89 ping works with no rule (OPNsense starts the conversation, its state lets the replies in); core-sw → 10.19.64.90 fails (no rule on LAN, the default deny drops it and logs it).

### 9.2 OSPF settings
| Setting | core-sw (cEOS 4.32.5.1M) | OPNsense (FRR 10.7.1, os-frr 2.1, OPNsense 26.7.10p1) |
|---|---|---|
| Process | `router ospf 1` (the 1 is a local process ID, never compared) | `router ospf` (FRR's single instance; a number would mean FRR's multi-instance mode) |
| Router ID | `router-id 10.19.64.89` | `ospf router-id 10.19.64.90` |
| Where OSPF runs | `network` lines for 10.18.0.0/22, 10.19.64.32/27, 10.19.64.64/28 and 10.19.64.88/30, area 0.0.0.0 | vtnet2 only (`ip ospf area 0` under the interface, no `network` line) |
| Passive | `passive-interface default`, `no passive-interface Ethernet4` | no other interface runs OSPF |
| Network type | `ip ospf network point-to-point` on Ethernet4 | `ip ospf network point-to-point` on vtnet2 |
| Cost | `ip ospf cost 10` | `ip ospf cost 10` |
| Timers | defaults: hello 10 s, dead 40 s | same |
| Authentication | `ip ospf authentication message-digest` + `ip ospf message-digest-key 1 sha256 0 <key>` | `key chain OSPF-CORE` → `key 1` → `key-string <key>`, `cryptographic-algorithm hmac-sha-256`; `ip ospf authentication key-chain OSPF-CORE` on vtnet2 |
| Logging | `log-adjacency-changes detail` | `log-adjacency-changes detail` |
| Default route | receives `O E2 0.0.0.0/0` via 10.19.64.90 | `default-information originate` (no `always`) |
| LSA limit | `max-lsa 12000` (EOS default, shown in the running config) | none set |

- Ethernet4 also carries `ip ospf area 0.0.0.0`, typed during the lab: it does the same job as the `network 10.19.64.88/30` line. One method only: to remove (section 11).
- `network` lines turn OSPF on for the interfaces whose address falls inside them; `no passive-interface` only lets an interface that already runs OSPF send Hellos. Networks travel in LSAs (core-sw's Router LSA), never in Hellos.
- Both ends must agree on the key ID (1), the algorithm and the key. EOS limits the key to 16 characters, even with SHA-256 (`LINE Auth key (max 16 chars)`), so the key is 16 characters from `openssl rand -base64 12` (96 random bits).

### 9.3 OPNsense's FRR config: Manual config
- The os-frr 2.1 GUI writes only MD5 or plain authentication: its template (`net/frr/.../templates/OPNsense/Quagga/Config/ospfd.conf` in `opnsense/plugins`) emits `message-digest-key N md5` or `authentication-key`, and the dropdown offers None, MD5 and plain. FRR 10.7 itself supports HMAC-SHA key chains. Without Manual config, the plugin rewrites `frr.conf` from the GUI fields at every save and reboot, so hand-typed lines would vanish.
- Routing → General: **Enable** on, **Manual config** on (the plugin stops generating `/usr/local/etc/frr/frr.conf`; added in os-frr 1.54), **Enabled daemons** `ospf`, **Firewall rules** off. With Manual config on, the GUI's OSPF pages disappear.
- The config is typed in `vtysh` (FRR's own CLI; the FreeBSD shell doesn't know `conf t`) and saved with `write memory`, which writes `/usr/local/etc/frr/frr.conf`.
- The repo copy, with the key replaced, is `configs/opnsense/frr.conf`. OPNsense's own backup (`config.xml`) doesn't contain this file: the repo is its backup.
- Reboot test (3 Dec): passed. After `virsh reboot`, the neighbour came back FULL on its own, so `frr.conf` survives a reboot in Manual config.
- Admin access used for this: SSH on OPNsense, listening on MGMT only, root with a password (System → Settings → Administration). Key-only login is a Phase 2 hardening item (section 11).

### 9.4 OPNsense firewall rule (LAN)
| Item | Value |
|---|---|
| Alias | `OSPF_DST`, type Host(s): `224.0.0.5`, `10.19.64.90` (one entry each) |
| Rule | Pass, in, IPv4, protocol OSPF, source single host 10.19.64.89, destination `OSPF_DST`, description `OSPF from core-sw` |
| Everything else entering LAN | Default deny, logged (Firewall → Settings → Advanced → Logging → Default block) |

- The plugin's automatic rules stay off. Its code (`frr_firewall()` in `src/etc/inc/plugins.inc.d/frr.inc`) passes OSPF to 224.0.0.5, 224.0.0.6 and more with no interface and no source, as `quick` rules loaded ahead of the user's rules: any interface, any sender.
- 224.0.0.6 isn't needed: it's only used on broadcast networks, for the designated routers.

### 9.5 Best-practice table: final status
Researched and approved on 30 Nov (decision 25). Status after the lab of 3 Dec.

| Practice | Status | Notes |
|---|---|---|
| HMAC-SHA authentication on the link, one key per link | Done | HMAC-SHA-256 on both ends (OPNsense through Manual config, section 9.3). Gap: EOS caps the key at 16 characters |
| Passive by default, OSPF active only on the /30 | Done | core-sw: `passive-interface default`; OPNsense: OSPF on vtnet2 only |
| One hand-written rule on OPNsense's LAN; automatic rules off | Done | Section 9.4 |
| Never advertise a management network; no redistribution on OPNsense | Done | OPNsense advertises its /30 and the default route only. But see section 9.7: before its router ID was set, FRR picked the MGMT address as router ID |
| A default route only from the Internet edge, without `always` | Done | Option A, proven (section 9.6) |
| OSPF key out of the public repo | Done | Placeholder `<OSPF_KEY>` in `configs/core-sw/core-sw.cfg` and `configs/opnsense/frr.conf`; the real key in `~/.p1-ospf-key` (mode 600) on the laptop. A first key was pasted into a chat on 3 Dec and replaced at once |
| Point-to-point network type | Done | Both ends |
| Router ID set by hand | Done | Set it before OSPF starts on any interface (section 9.7) |
| Same explicit cost on both ends | Done | 10 on both. The defaults weren't read first |
| Default timers; BFD only with a backup path | Done | No BFD in v1 |
| Log neighbour changes | Done | `log-adjacency-changes detail` on both |
| Same MTU on both ends | Done | 1500 on both |
| Redistribute only through a route map | Phase 2 | core-sw's static route to the server zone via the FortiGate |
| One data default gateway on OPNsense (WAN), none through MGMT | Phase 2 flag | Clashes with MGMT getting its gateway from libvirt by DHCP; decide when WAN is wired |
| An LSA limit, set high | Present | EOS default `max-lsa 12000`; review in the Phase 2 hardening |
| Scripted health checks | Phase 4 | Neighbour FULL, expected routes, OSPF on no other interface |
| Key rotation | Runbook (later) | The DISA STIG flags keys older than 180 days |

### 9.6 Verification (3 Dec)
| Test | Must give | Result |
|---|---|---|
| core-sw: `show ip ospf neighbor` | 10.19.64.90 FULL | FULL |
| OPNsense: `vtysh -c "show ip ospf neighbor"` | 10.19.64.89 Full | `Full/-` (no DR on point-to-point) |
| core-sw: `show ip route ospf` | `O E2 0.0.0.0/0` via 10.19.64.90, Ethernet4 | As expected |
| OPNsense: `vtysh -c "show ip route ospf"` | 10.18.0.0/22, 10.19.64.32/27, 10.19.64.64/28 via 10.19.64.89 | As expected |
| Option A: user-pc1 and guest-kali `ping -c 2 -W 1 8.8.8.8` | No reply | 100 % loss, no error message (a silent firewall drop) |
| Option A: OPNsense Live View | The drops on LAN, label "Default deny" | As expected |
| `nmap -Pn -p 22,80,443,830,6030,8080` from user-pc1 and guest-kali to 10.19.64.89, 10.19.64.90 and 192.168.122.184 | Nothing open | 10.19.64.89: closed, 8080 filtered; 10.19.64.90 and 192.168.122.184 (OPNsense's MGMT address): all filtered |

- Why the pings fail silently: core-sw now has a default route, so it sends the packet to OPNsense, and OPNsense's LAN drops it on the way in. Before topic 5, core-sw had no default route and answered "Destination Net Unreachable" itself.
- 192.168.122.184 is filtered too: the packet enters OPNsense through LAN, so LAN's rules decide, whatever interface owns the address.

### 9.7 Findings from the capture (`captures/p1-ospf-adjacency.pcap`)
- **HMAC-SHA-256 works between EOS and FRR.** EOS's `message-digest-key … sha256` and FRR's key chain produce the same 32-byte digest (RFC 5709).
- **Authentication mismatch = no neighbour on either side.** From 15:46:47 to 16:03:01 core-sw ran OSPF on Ethernet4 without authentication (98 Hellos, authentication type 0) while OPNsense's Hellos were authenticated. Each side discarded the other's packets, so both kept listing no neighbour: not even Init.
- **Sequence numbers: EOS and FRR read the rule differently.** With cryptographic authentication each packet carries a sequence number. EOS gives every packet sent in the same second the same number (212135 on four packets at 16:03:11). FRR's default is the strict check of RFC 7474 (`compatible rfc7474`, on by default in FRR's source): a number must be higher than the last one received, so FRR dropped all but the first packet of each burst. The 5-second retransmissions recovered them: FULL took about 15 s instead of milliseconds, and every later burst can cost 5 s. Decision (3 Dec): keep the strict check (better replay protection). To relax it: `ip ospf compatible rfc7474 disable` under vtnet2. FRR's log: confirmed in OPNsense's log: `ospf_check_hmac_sha bad sequence 212150 (expect > 212150), Router-ID: 10.19.64.89` at 16:03:26. The same message came back at 17:58 and 18:55, when core-sw's periodic LSA refreshes sent bursts too, so the delay recurs.
- **Router ID picked automatically.** OPNsense's first 5 Hellos (14:53:08 to 14:53:49) carried router ID 192.168.122.184, its MGMT address, chosen by FRR before `ospf router-id 10.19.64.90` was in place. It exposed the management address in packets on LAN for 41 s. Set the router ID before OSPF starts on any interface.

## 10. Configs
| Device | File |
|---|---|
| core-sw | `configs/core-sw/core-sw.cfg` |
| acc-sw1 | `configs/acc-sw1/acc-sw1.cfg` |
| acc-sw2 | `configs/acc-sw2/acc-sw2.cfg` |
| srv-dns | `configs/srv-dns/dnsmasq.conf` (image: `images/srv-dns/Dockerfile`) |
| OPNsense (FRR) | `configs/opnsense/frr.conf` (Manual config, section 9.3) |

Switch configs are exported from the repo root with:
```bash
for s in core-sw acc-sw1 acc-sw2; do docker exec clab-p1-enterprise-$s Cli -p 15 -c "show running-config" | sed -n '/^! Command:/,$p' > configs/$s/$s.cfg; done
```
The `sed` keeps the output from the `! Command:` line on, which drops the lines Cli prints before the config.

OPNsense's FRR config is copied from the repo root with:
```bash
scp root@192.168.122.184:/usr/local/etc/frr/frr.conf configs/opnsense/
```

**The OSPF key never goes into the repo.** After every export, before `git add`, replace it with a placeholder:
```bash
sed -i -E 's/(message-digest-key [0-9]+ sha256) .*/\1 0 <OSPF_KEY>/' configs/core-sw/core-sw.cfg
sed -i -E 's/(key-string) .*/\1 <OSPF_KEY>/' configs/opnsense/frr.conf
grep -rn "<OSPF_KEY>" configs/
```
Whatever form EOS shows the key in (`0` in clear, `7` which can be reversed, or `8a` encrypted with AES-256-GCM), it is replaced. The real key is kept on the laptop only, in `~/.p1-ospf-key` (mode 600).

## 11. Open items
- The native VLAN is still 1 (default) on all trunks. Hardening option: use an unused VLAN as the native VLAN on every trunk (to decide later).
- BPDU Guard attack test: needs a tool that forges BPDUs; planned for Phase 4 (attack validation from guest-kali).
- No backup root: if core-sw fails, the lowest MAC wins (acc-sw2). Option: give acc-sw2 priority 8192 as the planned backup root.
- Link-failure test not done yet: with core-sw ↔ acc-sw1 down, acc-sw1 Ethernet2 should become its root port.
- Guest ACL (Phase 2): core-sw routes GUEST ↔ USERS today (user-pc1 → guest-kali works, `ttl=63`). Planned: ACL on Vlan10 that permits DNS to OPNsense, denies all internal ranges and permits the rest.
- Management VRF on acc-sw1 and acc-sw2: Phase 3, with the automation template.
- eAPI in VRF default: no explicit `vrf default` → `shutdown` line. 443 is refused on the SVIs, but confirm with the `VRFs:` line of `show management api http-commands`, or add the line.
- SSH service ACL (Phase 2 hardening, audit item 6): decide whether it is still needed now that SSH runs in VRF MGMT only.
- Review `default-control-plane-acl` (`show ip access-lists default-control-plane-acl`): it probably explains the `filtered` ports in the nmap results.
- containerlab's default login (`admin/admin`) is still in use and `enable` asks for no password: replace with local admin accounts in the Phase 2 hardening.
- Phase 2, FortiGate rule for DHCP: srv-dns will sit behind the FortiGate. Allow 10.18.0.0/22 and 10.19.64.32/27 → 10.19.64.66, UDP 67. This one rule covers the relayed requests (their source is an SVI address, inside those subnets) and the renewals (sent by the clients themselves). A rule that allows only the relay's addresses breaks the renewals at 50 %.
- Phase 2 cutover of 10.19.64.65: remove it from core-sw Ethernet3 before the FortiGate's port3 takes it (section 7.1).
- srv-dns's DNS role: turn DNS on (remove `port=0`) and add option 6 to both pools.
- dnsmasq's ping check makes a queue (about 3 s per new address, one at a time): fine for 4 hosts, a delay if hundreds of users arrive at once. Keep the ping, because it protects addresses set by hand.
- Host-port template (Phase 3 automation): every new host port needs its access VLAN, PortFast, BPDU Guard and `DHCP_ROGUE`. On 28 Nov acc-sw2 Ethernet4 first got only its VLAN lines.
- Not covered yet (Phase 4 attack validation): DHCP starvation, ARP spoofing and IPv6 rogue router advertisements (section 8.3).
- core-sw's Management0 has its IPv6 address back (section 5.2): confirm whether containerlab re-adds it at every deploy, then remove it after each deploy (automation) or accept it in VRF MGMT.
- OPNsense SSH: opened on 3 Dec on MGMT, with root and a password, to type the FRR config. Phase 2 hardening: key-only login, then an admin user instead of root.
- OPNsense's FRR config lives outside the GUI and outside `config.xml` (Manual config, section 9.3): copy `frr.conf` to the repo after every change. Phase 4 automation can push it from the repo instead.
- OSPF key rotation: a runbook step (the DISA STIG flags keys older than 180 days). Not tested yet: rotating without losing the adjacency (EOS accepts several `message-digest-key` IDs; FRR key chains have lifetimes). EOS caps the key at 16 characters.
- FRR's strict sequence-number check against EOS's repeated numbers (section 9.7): every burst of OSPF packets can cost up to 5 s. Revisit in Phase 2 if convergence time matters (`ip ospf compatible rfc7474 disable` on vtnet2).
- Rogue OSPF router attack from guest-kali (fake LSAs, a faked source address): Phase 4 attack validation.
- OSPF cost: set to 10 by hand on both ends; the platform defaults weren't read first.
- Phase 2: one data default gateway on OPNsense (WAN), none through MGMT. Clashes with MGMT getting its gateway from libvirt by DHCP; decide when WAN is wired.
- Phase 2: core-sw's static route to the server zone via the FortiGate goes into OSPF only through a route map that names the prefix.
- core-sw Ethernet4: remove the duplicate `ip ospf area 0.0.0.0` (the `network 10.19.64.88/30` line already covers it), then export again.
- How EOS stores the OSPF key in its config (in clear, type 7 or AES `8a`, which `?` offers): check, and encrypt it if possible (Phase 2 hardening).
