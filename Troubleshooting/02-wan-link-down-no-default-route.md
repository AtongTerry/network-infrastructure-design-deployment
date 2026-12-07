# 8.8.8.8 unreachable, core has no default route

**Area:** Routing

## Symptom
Staff and guest laptops report destination unreachable when pinging 8.8.8.8. `show ip route` on the core shows no gateway of last resort.

## Scope
Whole network. Core and BLD1-RTR-01 had an OSPF neighbor in FULL state and Building 2 routes were present.

## Hypothesis
OSPF is not advertising the default route (`default-information originate` missing) or the neighbor is broken.

## Commands used
`show ip route` (core), `show ip ospf neighbor`, `show ip int brief` (BLD1-RTR-01), `show ip route 0.0.0.0`, `ping 203.0.113.1`

## Root cause
OSPF was healthy. BLD1-RTR-01 Gi0/0/0 (WAN) was `down/down` even after `no shutdown`, so the static default route was never installed. With no default route in its table the router had nothing to originate into OSPF.

## Fix
Deleted the cable on Gi0/0/0 in Packet Tracer and re-added it. The interface came up, the static route installed, and the core learned `O*E2 0.0.0.0/0`.

## Verification
The core route table shows `O*E2 0.0.0.0/0`. Staff, guest and Logistics PCs ping 8.8.8.8.

## Prevention
If `default-information originate` is configured but no default route reaches the neighbors, check the WAN interface state and the router's own default route first. Check `show ip int brief` before debugging a routing protocol.
