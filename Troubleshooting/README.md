# Troubleshooting Log

One entry per issue. Each follows: Symptom, Scope, Hypothesis, Commands used, Root cause, Fix, Verification, Prevention.

| # | Issue | Area |
|---|---|---|
| 1 | [DHCP fails on VLAN 10 only](01-dhcp-snooping-vlan10.md) | Addressing / switching |
| 2 | [8.8.8.8 unreachable, core has no default route](02-wan-link-down-no-default-route.md) | Routing |
| 3 | [Building 2 has no internet, servers still reachable](03-missing-nat-inside-building2.md) | Routing / NAT (injected fault) |
| 4 | [Core loses its default route when the transit link is shut](04-core-transit-link-shut.md) | Routing / resilience (injected fault) |
| 5 | [Building 2 loses its default route when the inter-building link is shut](05-inter-building-link-shut.md) | Routing / resilience (injected fault) |
| 6 | [Guest ACL looks missing from the interface](06-guest-acl-not-shown-in-config.md) | Policy / ACL |
| 7 | [SSH login rejected for username admin](07-ssh-login-invalid-for-admin.md) | Security / device access |
