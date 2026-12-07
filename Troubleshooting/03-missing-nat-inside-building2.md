# Building 2 has no internet, servers still reachable

**Area:** Routing / NAT (injected fault)

## Symptom
After removing `ip nat inside` from BLD1-RTR-01 Gi0/0/2, a Logistics PC (192.168.3.3) pings the file server but `ping 8.8.8.8` returns four `Request timed out` (100% loss).

## Hypothesis
NAT is not translating traffic that arrives from the inter-building link.

## Commands used
`show ip nat translations` (before, during and after), `configure terminal`, `interface GigabitEthernet0/0/2`, `no ip nat inside`, `ip nat inside`, ping 8.8.8.8 from the Logistics PC

## Root cause
Without `ip nat inside` on Gi0/0/2, traffic from 192.168.3.0/27 is not translated, leaves with a private source address, and the ISP router has no route back to it. Internal routing is unaffected, which is why the file server still answers.

## Fix
Restored `ip nat inside` on Gi0/0/2 and saved the configuration.

## Verification
- **Before:** the Logistics PC pinged 8.8.8.8 successfully and `show ip nat translations` listed ICMP entries from 192.168.3.3 translated to 203.0.113.2.
- **During the fault:** after `no ip nat inside` on Gi0/0/2, the ping timed out 4 of 4 and no new translations appeared.
- **After the fix:** with `ip nat inside` restored, the ping returned 4 of 4 replies and `show ip nat translations` showed new entries for 192.168.3.3 (203.0.113.2 to 8.8.8.8).

![Guest ACL counters](Testing/evidence/End-End/ip-nat.png)

## Prevention
Mark every interface that carries internal traffic as `ip nat inside` when it is added, and include a NAT check for each building in the post-change tests.
