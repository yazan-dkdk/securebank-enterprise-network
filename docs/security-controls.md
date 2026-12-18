# Security Controls

SecureBank applies layered network security controls within an AI-assisted academic Packet Tracer simulation. The settings described here were checked during the configuration review and preserved in the sanitized release. Their operational behavior remains pending validation in the simulator.

## Network segmentation and ACLs

The design uses nine VLANs to group departments, branch staff, ATMs, and data-center servers. Inbound ACLs on selected router subinterfaces restrict routed traffic based on its source, destination, and protocol.

| Policy | Saved rule behavior |
| --- | --- |
| HQ employee VLAN 30 | Denies routed access to the HQ management office, finance VLAN, and backup server. Permits other traffic and DHCP requests. |
| Branch staff VLANs 110 and 210 | Permits DHCP and broad access from each designated manager address. Denies ordinary staff access to HQ management, finance, and the backup server, then permits other traffic. |
| ATM VLANs 120 and 220 | Permits DNS to the central DNS server and ICMP, HTTP, and HTTPS to the transaction server. Denies other routed ATM traffic. |
| Administration | Restricts inbound VTY access on the seven bank network devices to the HQ IT workstation. |

Cisco IOS ACLs process entries in order. The broad staff permits and the manager exceptions define the intended scope of this lab's restrictions. [Cisco IOS ACL configuration guidance](https://www.cisco.com/c/en/us/support/docs/ip/access-lists/26448-ACLsamples.html)

The data-center servers share VLAN 50, and managers and employees at each branch share a staff VLAN. Additional segmentation and source validation would strengthen protection against lateral traffic and address-based impersonation. The ATM policy also permits cleartext HTTP, which would require further review in a real environment.

## Secure administration

- SSH version 2 and local-user authentication are configured on the three bank routers and four bank switches.
- The bank VTY lines are configured for SSH input, with a standard ACL restricting the source to the HQ IT workstation (`192.168.40.10`).
- The bank switches use management addresses on their local VLAN interfaces.

The saved configuration also uses legacy IOS credential storage. Stronger credential management, unique administrative credentials, and role-based access are areas for further hardening. [Cisco credential protection guidance](https://www.cisco.com/site/us/en/about/trust-center/protecting-secrets-on-cisco-network-devices.html)

## Switch security

| Control | Verified saved configuration |
| --- | --- |
| Access ports | Explicit VLAN assignment on all connected endpoint access ports |
| Port security | Sticky MAC configuration on 13 endpoint-facing ports, with each recorded MAC matching its attached endpoint |
| BPDU Guard | Enabled with PortFast on the same 13 ports |
| Unused ports | 87 unused physical switch ports configured for administrative shutdown |

Explicit trunk VLAN allowlists, DHCP snooping, and source validation are further hardening opportunities. Port-security violation handling and BPDU Guard response require controlled tests in the simulator.

## Edge, monitoring, and service exposure

HQ provides a saved PAT configuration for simulated external connectivity. The routed ACLs define the specific traffic rules listed above. The WAN configuration contains no RIPv2 interface authentication.

All seven bank network devices are configured to send Syslog messages to the backup server and use it for NTP. Logging timestamps are enabled on those network devices. The server has both services enabled, with NTP authentication disabled. Actual log receipt and time synchronization remain pending verification.

All four simulated servers also have FTP, TFTP, HTTP, SMTP, and POP3 enabled. A smaller service footprint and authenticated management and monitoring would reduce exposure in a hardened design.

## Publication hygiene

The [sanitized lab release](../lab/SecureBank.pkt) has passed binary integrity, configuration preservation, and native file-opening checks. Saved command history and personal file metadata were removed. The original backup is excluded from Git.

The included educational credentials are intended exclusively for the simulation. The project owner confirmed that the manually configured credentials were created for this lab and have never been reused elsewhere. Operational security testing on the release remains pending.

For planned allow/deny and resilience tests, see [Validation](validation.md).
