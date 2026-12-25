# Standard ACL Configuration and Verification in GNS3

**Author:** Anthony Ochuba  
**Platform:** GNS3, Cisco IOS, VPCS  
**Project type:** Hands-on network security lab  
**Status:** Completed and tested

## 1. Project overview

This project demonstrates how to configure a **numbered Standard IPv4 Access Control List (ACL)** on a Cisco IOS router in GNS3. The lab uses three Cisco IOS devices labeled PC1, PC2, and PC3, one router (R1), two Ethernet switches, and one VPCS endpoint labeled Server.

The security requirement is to **deny PC2 (192.168.1.20) access to the server-side network** while allowing PC1 and PC3. Standard ACLs match the **source IPv4 address**, not the destination or transport-layer port. Applying the ACL outbound on the router interface toward the server LAN limits its effect to traffic leaving that interface.

> **Important lab note:** PC1, PC2, and PC3 are Cisco IOS nodes named as PCs, not ordinary desktop operating systems. The 'Server' is a VPCS endpoint used to test ICMP connectivity, not a full application server. Device names are logical labels.

## 2. Objectives

- Build a two-subnet topology in GNS3.
- Configure router interfaces and endpoint IP addresses.
- Configure static default routes on the Cisco IOS PC nodes.
- Verify baseline connectivity before applying any ACL.
- Create Standard ACL 10 with a specific deny and a general permit.
- Apply ACL 10 **outbound on R1 Ethernet0/3**.
- Verify that PC1 and PC3 retain access while PC2 is blocked.
- Save and document the configuration and test evidence.

## 3. Topology

```text
PC1 (192.168.1.10) --\
PC2 (192.168.1.20) ---- SW1 ---- R1 ---- SW2 ---- Server (192.168.2.50)
PC3 (192.168.1.30) --/          e0/0   e0/3
                               .1.1   .2.1

PC LAN: 192.168.1.0/24       Server LAN: 192.168.2.0/24
```

**Topology screenshot:** Add your GNS3 screenshot as `images/standard-acl-topology.png` and embed it here:

`![GNS3 Standard ACL topology](images/standard-acl-topology.png)`

### Device inventory and addressing

| Device | Type in this lab | Interface | IPv4 address / mask | Gateway / next hop |
|---|---|---|---|---|
| PC1 | Cisco IOS node | Ethernet1/1 | 192.168.1.10/24 | 192.168.1.1 |
| PC2 | Cisco IOS node | Ethernet1/2 | 192.168.1.20/24 | 192.168.1.1 |
| PC3 | Cisco IOS node | Ethernet1/0 | 192.168.1.30/24 | 192.168.1.1 |
| R1 | Cisco IOS router | Ethernet0/0 | 192.168.1.1/24 | Directly connected |
| R1 | Cisco IOS router | Ethernet0/3 | 192.168.2.1/24 | Directly connected |
| SW1 | GNS3 Ethernet switch | Switching ports | No management IP needed | N/A |
| SW2 | GNS3 Ethernet switch | Switching ports | No management IP needed | N/A |
| Server | VPCS | e0 | 192.168.2.50/24 | 192.168.2.1 |

## 4. Configuration procedure

### 4.1 R1: Configure both routed interfaces

Run in the **R1 Cisco IOS console**:

```cisco
enable
configure terminal
interface Ethernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
 exit
interface Ethernet0/3
 ip address 192.168.2.1 255.255.255.0
 no shutdown
 exit
end
write memory
```

Verify with:

```cisco
show ip interface brief
```

**Observed:** Ethernet0/0 and Ethernet0/3 both had the expected IP addresses and `up/up` status.

### 4.2 PC1: Configure interface and route

Run on **PC1**:

```cisco
enable
configure terminal
interface Ethernet1/1
 ip address 192.168.1.10 255.255.255.0
 no shutdown
 exit
ip route 0.0.0.0 0.0.0.0 192.168.1.1
end
write memory
```

### 4.3 PC2: Configure interface and route

Run on **PC2**:

```cisco
enable
configure terminal
interface Ethernet1/2
 ip address 192.168.1.20 255.255.255.0
 no shutdown
 exit
ip route 0.0.0.0 0.0.0.0 192.168.1.1
end
write memory
```

### 4.4 PC3: Configure interface and route

Run on **PC3**:

```cisco
enable
configure terminal
interface Ethernet1/0
 ip address 192.168.1.30 255.255.255.0
 no shutdown
 exit
ip route 0.0.0.0 0.0.0.0 192.168.1.1
end
write memory
```

**Why the default routes?** These nodes run Cisco IOS with IP routing enabled. The `0.0.0.0/0` route sends traffic without a more specific route to R1 at 192.168.1.1. The previously entered `ip default-gateway` setting is not a substitute for a default static route when IP routing is enabled.

Verify on each PC:

```cisco
show ip interface brief
show ip route
ping 192.168.1.1
```

### 4.5 Server: Configure VPCS

Run in the **Server VPCS console** (not Cisco IOS):

```text
ip 192.168.2.50 255.255.255.0 192.168.2.1
show ip
ping 192.168.2.1
```

**Observed:** Server gateway ping returned five replies.

### 4.6 Switches

SW1 and SW2 were used for basic Layer 2 forwarding. In this lab, no additional switch configuration was required. The Standard ACL is enforced on **R1**, not on either switch.

## 5. Baseline connectivity test (before ACL)

From each Cisco IOS PC node:

```cisco
ping 192.168.2.50
```

| Test | Observed result before ACL |
|---|---|
| PC1 → Server | 5/5 replies, 100% |
| PC2 → Server | 5/5 replies, 100% |
| PC3 → Server | 5/5 replies, 100% |
| Server → R1 (192.168.2.1) | 5/5 replies |

**Interpretation:** Inter-subnet routing and return traffic worked before the filtering policy was enabled. This baseline is important: without it, a failed ping after applying an ACL might be a routing problem rather than an ACL result.

## 6. Configure Standard ACL 10 on R1

Run on **R1**:

```cisco
enable
configure terminal
access-list 10 deny host 192.168.1.20
access-list 10 permit any
interface Ethernet0/3
 ip access-group 10 out
 exit
end
write memory
```

### Rule explanation

| Rule | Effect |
|---|---|
| `access-list 10 deny host 192.168.1.20` | Denies traffic whose **source IP** is PC2. |
| `access-list 10 permit any` | Permits other source IPs, including PC1 and PC3. |
| `ip access-group 10 out` | Applies ACL 10 to packets **leaving R1 via Ethernet0/3** toward the server LAN. |

**Why outbound Ethernet0/3?** Standard ACLs match only the source address. Placing this ACL toward the destination prevents PC2's traffic from reaching the server-side LAN without broadly filtering all PC2 traffic as it enters R1. ACL entries are evaluated in order; the explicit `permit any` prevents the implicit final deny from blocking all remaining sources.

**Scope:** This ACL denies **all routed IP traffic sourced from PC2 that exits Ethernet0/3**, not only ping and not only traffic destined to 192.168.2.50. It does not block traffic from PC2 that stays within the PC LAN or leaves through a different router interface.

## 7. Verification commands

On **R1**:

```cisco
show access-lists
show ip interface Ethernet0/3
show ip interface brief
show running-config
```

Check for ACL 10 with the deny/permit entries and an **outgoing** ACL assignment on Ethernet0/3. The observed ping behavior below confirms the intended policy outcome; the exact ACL command output was not included in the captured screenshots.

## 8. Post-ACL test evidence

Run on each PC:

```cisco
ping 192.168.2.50
```

| Test | Expected policy | Observed after ACL | Outcome |
|---|---|---|---|
| PC1 → Server | Permit | 5/5, 100% | PASS |
| PC2 → Server | Deny | 0/5, 0% | PASS |
| PC3 → Server | Permit | 5/5, 100% | PASS |

The supplied console screenshots show PC2 initially pinging the server successfully and then failing after ACL application. PC1 and PC3 continued to ping successfully. These observations are **consistent with ACL 10 functioning as designed**.

### Suggested evidence images

Save your screenshots in an `images/` folder:

- `standard-acl-topology.png`: completed GNS3 topology
- `pc1-allowed.png`: PC1 ping, 100% success
- `pc2-blocked.png`: PC2 ping, 0% success
- `pc3-allowed.png`: PC3 ping, 100% success
- `server-gateway.png`: server-to-router ping

You can embed screenshots in this README with Markdown image syntax after uploading them to the repository.

## 9. Troubleshooting notes

| Issue | Cause or check | Resolution |
|---|---|---|
| `ip ...` fails at `PC1#` | PC1 is a Cisco IOS node, not VPCS. | Configure its actual Ethernet interface using IOS configuration mode. |
| `show ip brief` invalid | Incomplete IOS command. | Use `show ip interface brief`. |
| Interface `administratively down` | Interface is shut down. | Enter interface configuration mode and run `no shutdown`. |
| PC can ping R1 but not server | Missing route, wrong gateway, interface issue, or ACL. | Check `show ip route`, both R1 interfaces, and ACL application. |
| Server VPCS rejects `configure terminal` | VPCS uses different syntax. | Use `ip 192.168.2.50 255.255.255.0 192.168.2.1`. |
| First ping loses one packet | Possible ARP resolution delay. | Repeat ping and verify stable connectivity. |
| All PCs lose access after ACL | Missing permit rule or wrong ACL placement. | Check `show access-lists` and `show ip interface Ethernet0/3`. |

## 10. Lessons learned

1. **Standard ACLs filter by source IPv4 address.**
2. **ACL placement matters:** outbound on the server-facing interface limited the filter to that routed path.
3. **ACL order matters:** a specific deny must precede the general permit.
4. **Implicit deny matters:** without `permit any`, other sources would be blocked too.
5. **Routing must work before filtering:** baseline pings separated network setup from ACL behavior.
6. **Verification matters:** both successful and blocked traffic are evidence of policy enforcement.
7. **GNS3 node types matter:** Cisco IOS endpoints and VPCS endpoints use different configuration syntax.

## 11. Project outcome

**Completed:** A working GNS3 Standard ACL lab in which PC1 and PC3 could ping the server, while PC2 could not. The lab demonstrates basic Cisco IOS interface configuration, static default routing, source-based packet filtering, interface direction, and validation using ICMP ping.

## 12. Suggested repository structure

```text
gns3-standard-acl-lab/
  README.md
  images/
    standard-acl-topology.png
    pc1-allowed.png
    pc2-blocked.png
    pc3-allowed.png
    server-gateway.png
```

> Add only screenshots that you have actually captured. No GNS3 project file or Cisco configuration export is included in this README.

## 13. References

- Cisco, **Creating an IP Access List and Applying It to an Interface**: https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_data_acl/configuration/15-mt/sec-data-acl-15-mt-book/sec-create-ip-apply.pdf
- Cisco, **Configure IP Access Lists**: https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/23602-confaccesslists.html
- Cisco, **Configure Commonly Used IP ACLs**: https://www.cisco.com/c/en/us/support/docs/ip/access-lists/26448-ACLsamples.html

---

*This documentation describes a personal GNS3 practice lab and its observed test results. It does not claim production deployment or enterprise implementation.*
