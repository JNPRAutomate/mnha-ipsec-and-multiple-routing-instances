# MNHA IPSec vSRX Configuration

Configuration files extracted from the Juniper community blog post:
**INET.0 – What? MNHA, IPSec and Multiple Routing Instances**
https://community.juniper.net/blogs/james-rathbun/2026/03/30/mnha-ipsec-and-multiple-routing-instances

---

## Prerequisites

Before applying any configuration, install the new IKE package on both nodes:

```
request system software add optional://junos-ike.tgz
```

Validate the IKE process is running (not the legacy KMD process):

```
show system processes | grep ike
```

---

## File Structure & Configuration Order

Files are numbered to match the blog's configuration sequence.
Apply each step on the indicated node(s) before moving to the next.

Files with no device suffix are identical on both nodes — apply to both.
Files ending in `-vsrx-a` or `-vsrx-b` are node-specific.
The `-rtr` file applies to the internal routers, NOT the vSRX nodes.

| File | Applies To | Description |
|------|-----------|-------------|
| `01-interfaces-vsrx-a.set` | VSRX-A | Interface addressing |
| `01-interfaces-vsrx-b.set` | VSRX-B | Interface addressing |
| `02-security-zones-vsrx-a.set` | VSRX-A | Zone-to-interface mappings |
| `02-security-zones-vsrx-b.set` | VSRX-B | Zone-to-interface mappings |
| `03-management.set` | Both | Management instance isolation |
| `04-routing-instances-vsrx-a.set` | VSRX-A | VRF / routing instance definitions |
| `04-routing-instances-vsrx-b.set` | VSRX-B | VRF / routing instance definitions |
| `05-intrazone-security-policy.set` | Both | EXT-to-EXT policy required for IKE and ESP |
| `06-mnha-ha-vsrx-a.set` | VSRX-A | MNHA base ICL peering |
| `06-mnha-ha-vsrx-b.set` | VSRX-B | MNHA base ICL peering |
| `07-mnha-srg1-l3-vsrx-a.set` | VSRX-A | SRG1 L3 mode (site-to-site VPN) |
| `07-mnha-srg1-l3-vsrx-b.set` | VSRX-B | SRG1 L3 mode (site-to-site VPN) |
| `08-mnha-srg2-hybrid-vsrx-a.set` | VSRX-A | SRG2 hybrid mode (remote access VPN) |
| `08-mnha-srg2-hybrid-vsrx-b.set` | VSRX-B | SRG2 hybrid mode (remote access VPN) |
| `09-mnha-icd-vsrx-a.set` | VSRX-A | Inter-chassis datapath (asymmetric flow support) |
| `09-mnha-icd-vsrx-b.set` | VSRX-B | Inter-chassis datapath (asymmetric flow support) |
| `10-icmp.set` | Both | ICMP session sync (testing/validation) |
| `11-service-redundancy.set` | Both | Additional VIPs for ISP-facing NAT pool reachability |
| `12-active-backup.set` | Both | SRG2 signal routes and active/backup route conditions |
| `13-bgp-isp-policies-vsrx-a.set` | VSRX-A | ISP BGP export policy and IP spoofing egress control |
| `13-bgp-isp-policies-vsrx-b.set` | VSRX-B | ISP BGP export policy and IP spoofing egress control |
| `14-bgp-internal-policies-vsrx-a.set` | VSRX-A | SRG1 signal route condition, internal prefix lists, MED routing policy |
| `14-bgp-internal-policies-vsrx-b.set` | VSRX-B | SRG1 signal route condition, internal prefix lists, MED routing policy |
| `14-bgp-internal-policies-rtr.set` | **RTR-A & RTR-B** | MED-to-local-pref translation policy — **apply on internal routers only** |
| `15-ipsec-ra-vpn.set` | Both | Remote access VPN — address pool, IKE, IPSec, tunnel, remote access profile |
| `16-access-radius.set` | Both | RADIUS server configuration |
| `17-additional-configs.set` | Both | Web management, SSL, TCP encap, access profile, firewall authentication |
| `18-ipsec-s2s-vpn.set` | Both | Site-to-site VPN — IKE, IPSec, tunnel, traffic selectors, route leaking |

---

## Placeholders to Replace

| Placeholder | File | Description |
|-------------|------|-------------|
| `X.X.X.X` | `16-access-radius.set` | Node-specific RADIUS source address |
| `WINLAB-DC1_1` | `15-ipsec-ra-vpn.set` | CA profile name for certificate trust |
| `MNHA-RA-VPN` (certificate) | `15-ipsec-ra-vpn.set` | Local certificate name |
| `client.ra-vpn.winlab.local` | `15-ipsec-ra-vpn.set` | RA VPN dynamic hostname |
| `mnha-ra-vpn.winlab.local` | `15-ipsec-ra-vpn.set` | Remote access profile FQDN |
# mnha-ipsec-and-multiple-routing-instances
