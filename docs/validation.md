# Validation

## Historical testing

During earlier lab development, I successfully tested DHCP and gateway connectivity. The original test results were not recorded in detail.

## Release verification

The sanitized [SecureBank.pkt](../lab/SecureBank.pkt) was compared against the original saved lab.

| Check | Result |
| --- | --- |
| Binary integrity | **Passed.** The container integrity tag, compression framing, and decoded XML were verified. |
| Configuration preservation | **Passed.** All 23 device objects, 22 links, nine VLANs, and eight IOS running/startup configuration pairs matched the original. Routing, service settings, security configurations, and SSH key records were identical. |
| Native file opening | **Passed.** A byte-identical test copy opened in Cisco Packet Tracer 9.0.1 and displayed the expected topology. |

**Release SHA-256**

`16ae9f38d1402ce696d923b3963fb7054ad2e99f0e920ff955a88d4a6117b84f`

## Proposed operational tests

The following checks remain to be performed on the release. The expected outcomes are based on its saved configurations.

| Area | Test and expected evidence |
| --- | --- |
| Topology and VLANs | Confirm active links, access-port membership, and trunk VLANs. |
| DHCP | Renew leases on VLANs 30, 110, and 210. Check the assigned range, mask, gateway, and DNS server. Review the default server pool separately. |
| Gateway connectivity | Verify local gateway reachability from each endpoint where policy permits. |
| DNS | Resolve the configured lab hostnames and compare the returned addresses with the addressing plan. |
| Inter-VLAN routing and RIPv2 | Inspect learned routes and test permitted inter-VLAN and intersite paths. |
| WAN failover | Interrupt and restore one intersite link. Record the alternate route, packet loss, and recovery time. |
| PAT | Reach the simulated public server from an allowed internal host and inspect NAT translations. |
| ACL enforcement | Test the allowed and denied flows in the policy table and check ACL counters. |
| SSH administration | Test access from the HQ IT workstation and rejection from an unauthorized workstation. |
| Port security and BPDU Guard | Trigger and observe each protection mechanism on a designated test port. |
| Syslog and NTP | Generate a benign event, confirm log receipt, and check time synchronization. |

### Access policy test cases

| Source | Destination or service | Expected outcome |
| --- | --- | --- |
| HQ employee | HQ management, finance, or backup server | Denied |
| Branch employee | HQ management, finance, or backup server | Denied |
| Branch manager | Approved routed lab destinations | Permitted by the staff ingress policy |
| Branch ATM | Central DNS and transaction server using allowed protocols | Permitted |
| Branch ATM | Backup server or simulated ISP network | Denied |
| HQ IT workstation | SSH to bank network devices | Permitted |
| Other workstation | SSH to bank network devices | Denied |

Run disruptive tests on a separate lab copy. Record the date, procedure, source and destination, expected result, observed result, and pass/fail outcome. Capture relevant routing tables, client addressing details, NAT translations, ACL counters, port-security status, and monitoring observations with credentials and personal information redacted.
