# SSH login rejected for username admin

**Area:** Security / device access

## Symptom
From an IT PC, `ssh -l admin 10.10.0.1` reaches the `Password:` prompt and then returns `% Login invalid`.

## Scope
BLD1-CORE-01 SSH. Connectivity was fine (ping worked).

## Hypothesis
The password is wrong, or SSH or the RSA key is not set up.

## Commands used
`show ip ssh`, `show running-config | section line vty`, `show running-config | include username`, recreating the account with `secret` and with `password`, `ssh -l admin` from BLD1-RTR-01

## Root cause
`show ip ssh` reported SSH enabled (version 2.0), the VTY lines had `login local` and `transport input ssh`, and the stored hash for `admin` matched a second account with the same password. A new account named `admin1` with the same password logged in without a problem. The failure followed the username `admin`. The exact cause is not identified and looks like a Packet Tracer quirk.

## Fix
Created a different username (`admin1`) with the same privilege and password and used it for SSH.

## Verification
`ssh -l admin1 10.10.0.1` from an IT PC reaches `BLD1-CORE-01#`. Telnet is refused.

![Evidence SSH](../Testing/evidence/End-End/SSH.png)
![Evidence Telnet](../Testing/evidence/End-End/telnet.png)

## Prevention
Compare a failing account with a working one before changing more settings. Test logins from a second device to separate client from server problems.