# Switch-Communication


## Overview

communication between multiple computers using a network switch in Cisco Packet Tracer.

A switch connects multiple devices within a Local Area Network (LAN) and forwards data to the intended destination device using MAC addresses.

## Network Configuration

| Device | IP Address   | Subnet Mask |
| ------ | ------------ | ----------- |
| PC0    | 172.10.11.15 | 255.255.0.0 |
| PC1    | 172.10.12.6  | 255.255.0.0 |
| PC2    | 172.10.16.5  | 255.255.0.0 |
| PC3    | 172.10.18.1  | 255.255.0.0 |

## Tools Used

- Cisco Packet Tracer

## Implementation

1. Open Cisco Packet Tracer.
2. Add one 2960-24TT switch to the workspace.
3. Add four PCs (PC0, PC1, PC2, and PC3).
4. Connect all four PCs to the switch using Copper Straight-Through cables.
5. Click PC0 and navigate to **Desktop → IP Configuration**.
6. Select Static IP Configuration.
7. Assign IP address `172.10.11.15` and subnet mask `255.255.0.0`.
8. Configure PC1 with IP address `172.10.12.6` and subnet mask `255.255.0.0`.
9. Configure PC2 with IP address `172.10.16.5` and subnet mask `255.255.0.0`.
10. Configure PC3 with IP address `172.10.18.1` and subnet mask `255.255.0.0`.
11. Verify that all PCs are connected to the switch.
12. Open the Command Prompt on any PC.
13. Use the `ping` command to test communication between the connected PCs.

## Testing

Check the IP configuration:

```bash
ipconfig
```

Test communication between PC0 and PC1:

```bash
ping 172.10.12.6
```

Test communication between PC0 and PC2:

```bash
ping 172.10.16.5
```

Test communication between PC0 and PC3:

```bash
ping 172.10.18.1
```

## Expected Output

- All four PCs are successfully connected to the switch.
- Each PC has a unique static IP address.
- All devices belong to the same LAN.
- Successful ping responses verify communication between the PCs.

## Project File

Download the `.pkt` file from this repository and open it using Cisco Packet Tracer.

##
