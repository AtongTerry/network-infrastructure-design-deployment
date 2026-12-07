# Building 2 loses its default route when the inter-building link is shut

**Area:** Routing / resilience (injected fault)

## Symptom
After shutting BLD1-RTR-01 Gi0/0/2, Building 2 keeps its local LAN but loses the internet and Building 1.

## Scope
Building 2 (Logistics) only.

## Hypothesis
The inter-building link is a single point of failure for Building 2.

## Commands used
`show ip route` on BLD2-RTR-01 (before, during and after), `show ip ospf neighbor`, `interface GigabitEthernet0/0/2`, `shutdown`, `no shutdown` on BLD1-RTR-01

## Root cause
BLD2-RTR-01 learns its default route and all Building 1 routes over this one link. When Gi0/0/2 on BLD1-RTR-01 was shut, the console logged the OSPF adjacency with neighbor 10.10.0.38 going from FULL to DOWN (interface down), and BLD2-RTR-01 removed every route learned through it.

## Fix
Ran `no shutdown` on the interface. OSPF reformed and the routes returned.

## Verification
- **Before the break:** `show ip route` on BLD2-RTR-01 showed `O*E2 0.0.0.0/0` via 10.10.0.37 and the Building 1 subnets as OSPF routes.
- **During the break:** `show ip route` showed `Gateway of last resort is not set` and only connected and local routes (10.10.0.36/30, 10.10.0.40/29 and 192.168.3.0/27).
- **After `no shutdown`:** the OSPF adjacency returned to FULL (after LOADING) and `show ip route` showed `O*E2 0.0.0.0/0 [110/1] via 10.10.0.37` with the Building 1 subnets back.

![Evidence Building Link](../Testing/evidence/End-End/Building-link.png)

## Prevention
Documented as a known issue. The recommendation is a second inter-building path.
