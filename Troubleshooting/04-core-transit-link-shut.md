# Core loses its default route when the transit link is shut

**Area:** Routing / resilience (injected fault)

## Symptom
After shutting core Gi0/1 (the link to BLD1-RTR-01), the core loses `O*E2 0.0.0.0/0` and hosts lose internet access.

## Scope
Building 1 and Building 2 access to the internet. Local VLAN traffic keeps working.

## Hypothesis
The single transit link is a single point of failure.

## Commands used
`show ip route 0.0.0.0` (core), `show ip ospf neighbor`, `no shutdown` on Gi0/1

## Root cause
The OSPF adjacency to BLD1-RTR-01 is the only source of the default route. Shutting the link removes the neighbor and every route learned through it.

## Fix
Ran `no shutdown` on core Gi0/1. The adjacency reformed and the default route returned.

## Verification
`show ip ospf neighbor` shows FULL and the core table shows `O*E2 0.0.0.0/0` again.

![Evidence Transit](../Testing/evidence/End-End/transit-link.png)

## Prevention
Documented as a known single point of failure. The recommendation is a second core and edge router with HSRP or VRRP, and a second routed uplink.
