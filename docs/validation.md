# Validation

## Evidence status

The configuration review inspected the saved Packet Tracer topology, IPv4 addressing, IOS running and startup configurations, and service settings. The eight original running/startup configuration pairs matched and were preserved in the sanitized release.

The project owner confirms that **DHCP and gateway connectivity were previously tested successfully**. These are owner-confirmed historical results. The specific test date, device coverage, and command outputs were unavailable for this documentation. Repeat operational testing on the release remains pending.

## Release verification

The sanitized [SecureBank.pkt](../lab/SecureBank.pkt) passed the following checks.

| Check | Result |
| --- | --- |
| Binary integrity | **Passed.** The container integrity tag, compression framing, and decoded XML were verified. |
| Metadata sanitization | **Passed.** Removed 1,052 saved command history entries and four recent-file paths. Reset the saved login timestamp. |
| Configuration preservation | **Passed.** All 23 device objects, 22 links, nine bank VLANs, and eight IOS running/startup configuration pairs matched the original. Service settings, ACLs, SSH settings, and lab credential records were preserved. |
| Native file opening | **Passed.** A verified byte-identical test copy opened in Cisco Packet Tracer 9.0.1 and displayed the expected topology. |
| Original backup | **Passed.** Its SHA-256 hash matched the original review. The backup remains excluded from Git. |

The release file has the following SHA-256 hash.

`16ae9f38d1402ce696d923b3963fb7054ad2e99f0e920ff955a88d4a6117b84f`

The retained educational credentials are intended exclusively for this simulated lab. The project owner confirmed that the manually configured credentials have never been reused elsewhere.

## Validation matrix

The matrix records saved configuration evidence, historical testing, and the operational checks pending on the release.

| Test area | Current evidence and status | Expected verification |
| --- | --- | --- |
| Topology and VLANs | Saved configuration verified and native file opening successful. Operational link and VLAN checks pending. | Confirm expected links, VLAN membership, access ports, and trunks. |
| DHCP | **Successful (owner-confirmed historical).** Saved pools, relay, and client settings verified. | Renew a lease in each of VLANs 30, 110, and 210. Check the expected range, subnet mask, gateway, and DNS server. Inspect the default server pool separately. |
| Gateway connectivity | **Successful (owner-confirmed historical).** Saved gateway configuration verified. | Test each endpoint's reachability to its assigned local gateway where policy permits. |
| DNS | Saved server and A records verified. Operational test pending. | Resolve the configured lab hostnames and confirm that the responses match the addressing plan. |
| Inter-VLAN routing and RIPv2 | Saved routing configuration verified. Operational test pending. | Inspect the routing table and reach approved destinations across the LAN and WAN. |
| WAN failover | Alternate physical path and RIPv2 design verified. Operational test pending. | Interrupt and restore a single intersite link. Record route changes, packet loss, and recovery time. |
| PAT | Saved overload rule verified. Operational test pending. | Reach the simulated public server from an allowed internal host and inspect NAT translations. |
| ACL enforcement | Saved ACL entries and interface bindings verified. Operational test pending. | Exercise allowed and denied flows. Confirm the results with ACL counters. |
| SSH administration | Saved SSHv2 and VTY restrictions verified. Operational test pending. | Confirm access from the HQ IT workstation and rejection from an unauthorized endpoint. |
| Port security and BPDU Guard | Saved access-port protection verified. Operational test pending. | Test violation handling and BPDU Guard on a designated test port. |
| Syslog and NTP | Saved destinations and server settings verified. Operational test pending. | Generate a benign network event, confirm log receipt, and check device time synchronization. |

## Access policy test cases

| Source | Destination or service | Expected outcome under the saved policy |
| --- | --- | --- |
| HQ employee | HQ finance or backup server | Denied |
| Branch employee | HQ management office, finance, or backup server | Denied |
| Branch manager | Approved routed destinations within the lab | Permitted by the staff ingress policy |
| Branch ATM | Central DNS and transaction server using the permitted protocols | Permitted |
| Branch ATM | Backup server or simulated ISP network | Denied |
| HQ IT workstation | SSH to bank network devices | Permitted |
| Other workstation | SSH to bank network devices | Denied |

These are expected outcomes from the saved policy. Test each case on a separate release copy.

## Evidence to collect

Use a separate lab copy for testing, particularly for WAN interruptions and switch security events. Record the test date, source and destination, procedure, expected result, observed result, and pass/fail outcome. Useful evidence includes redacted client address details, routing tables, NAT translations, ACL counters, port-security status, and Syslog or NTP observations. Review all captures and command output for credentials and personal information before publication.
