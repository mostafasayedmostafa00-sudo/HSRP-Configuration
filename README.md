# HSRP Configuration Lab

This repository contains a Markdown version of the **24-1 HSRP Configuration** lab.

## Files

- `HSRP_Lab_Exercise.md` — The lab instructions and questions.
- `HSRP_Configuration_Answer_Key.md` — The answer key, Cisco IOS commands, verification commands, and expected results.

## Lab Objectives

In this lab, you will:

- Configure basic HSRP for the `10.10.10.0/24` network.
- Configure the HSRP virtual IP address `10.10.10.1`.
- Verify which router is active and which router is standby.
- Test connectivity to the HSRP default gateway.
- Verify upstream connectivity to `203.0.113.1`.
- Check physical and virtual MAC addresses.
- Configure HSRP priority.
- Configure pre-emption.
- Test HSRP failover by rebooting `R1`.
- Verify that `R2` becomes active when `R1` fails.
- Verify that `R1` becomes active again after it returns because pre-emption is enabled.

## Lab Files

Open the following Packet Tracer file to perform the lab:

```text
24-1 HSRP Configuration.pkt
```

## Main Verification Command

```cisco
show standby
```

This command is used throughout the lab to verify:

- HSRP state.
- Active router.
- Standby router.
- Virtual IP address.
- Virtual MAC address.
- Priority.
- Pre-emption status.

## HSRP Virtual IP

```text
10.10.10.1
```
# HSRP-Configuration
