# Guest ACL looks missing from the interface

**Area:** Policy / ACL

## Symptom
After applying `ip access-group GUEST-IN in` on VLAN 90, `show ip interface vlan 90` says `Inbound access list is not set` and `show running-config | include access-group` prints nothing.

## Scope
Core VLAN 90 SVI.

## Hypothesis
The ACL is not applied.

## Commands used
`show access-lists GUEST-IN`, `show running-config | begin interface Vlan90`, repeat ping tests and compare ACL match counters

## Root cause
The ACL was enforcing traffic. The deny counters on the 192.168.0.0/16 and 10.0.0.0/8 lines rose from 4 to 8 after four more pings from the guest laptop. Packet Tracer does not display `ip access-group` in the running config or `show ip interface`.

## Fix
No change needed. Reapplied the command and saved to make sure.

## Verification
Guest laptop cannot reach 192.168.2.226 or 10.10.0.1 and can reach 8.8.8.8, with the ACL counters as evidence.

![Evidence ACL Test](../Testing/evidence/End-End/Guest-acl-test.png)

## Prevention
In Packet Tracer verify ACLs with match counters and behavior, not with the interface display. On real hardware use `show ip interface` and `show access-lists` together.
