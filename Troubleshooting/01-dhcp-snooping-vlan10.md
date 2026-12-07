# DHCP fails on VLAN 10 only

**Area:** Addressing / switching

## Symptom
Hosts on VLAN 10 (EXEC) behind BLD1-ACC-01 get no DHCP address. Hosts on every other VLAN, and Building 2, get leases from the core.

## Scope
BLD1-ACC-01 uplink (Po1), VLAN 10 only. Static addressing on a VLAN 10 PC pings across the network, so routing and the trunk are fine.

## Hypothesis
The VLAN 10 pool is exhausted or has a bad excluded range.

## Commands used
`show ip dhcp pool EXEC`, `show ip dhcp binding`, `show run | include excluded`, Simulation mode on the core and ACC-01, `show run | include snooping`

## Root cause
The pool was healthy and the excluded list was correct, so the pool hypothesis was wrong. Simulation mode showed the DHCP discover reaching the core and the reply never returning. DHCP snooping was still enabled on BLD1-ACC-01. Packet Tracer cannot trust a Port-channel, and trust on the member ports had no effect, so snooping dropped the core's replies as untrusted server traffic.

## Fix
Removed the snooping commands from the Building 1 access switches. They are kept as comments in the configs for real hardware.

## Verification
A PC on VLAN 10 received a 192.168.2.19x lease, shown in `show ip dhcp binding` on the core.

## Prevention
When one VLAN fails and the rest work, compare the path (the switch features on it) before suspecting the pool. Document snooping trust on the Port-channel for real hardware, and test DHCP on every VLAN after enabling any security feature.
