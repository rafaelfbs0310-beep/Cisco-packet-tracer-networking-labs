# Lab 03 – DHCP Configuration on a Wireless Router

## Objectives

- Connect 3 PCs to a wireless router
- Change the router's DHCP settings to a specific address range
- Configure the clients to obtain addresses via DHCP

## Scenario

A home user wants to connect 3 PCs through a wireless router. All three PCs must obtain their addressing automatically from the router.

## Topology

```text
            +-----------------+
 PC0 -------| Ethernet ports  |
 PC1 -------|  Wireless Router|
 PC2 -------|  (DHCP server)  |
            +-----------------+
```

3 generic PCs, each connected to an Ethernet port of the wireless router with a straight-through cable.

## Addressing Plan

| Item | Default | After configuration |
|------|---------|---------------------|
| Router LAN IP / default gateway | `192.168.0.1` | `192.168.5.1` |
| DHCP start address | `192.168.5.100` (after IP change) | `192.168.5.126` |
| Maximum number of users | default | `75` |
| Resulting DHCP range | – | `192.168.5.126 – 192.168.5.200` |
| PC0 (observed) | – | `192.168.5.126` |
| PC1 (observed) | – | `192.168.5.127` |

## Procedure

### Part 1 – Build the topology
1. Add three generic PCs.
2. Connect each PC to an Ethernet port of the wireless router.

### Part 2 – Observe the default DHCP settings
1. On PC0: `Desktop > IP Configuration > DHCP`.
2. Record the default gateway (`192.168.0.1`).
3. Open the Web Browser, browse to the gateway address and log in with the lab credentials.
4. Review the Basic Setup page: DHCP enabled, start address and address range.

### Part 3 – Change the router IP
1. Set the router IP to `192.168.5.1` and click **Save Settings**.
2. The page loses connectivity (expected, since the LAN changed).
3. On the PC, switch `IP Configuration` to **Static** and back to **DHCP** to renew the lease.
4. Reconnect to `192.168.5.1`.

### Part 4 – Change the DHCP range
1. The DHCP start address follows the new router network.
2. Set the start address to `192.168.5.126`.
3. Set the maximum number of users to `75`.
4. Save, then renew the lease on the PC.
5. Run `ipconfig` in the Command Prompt to confirm the new lease.

### Part 5 – Enable DHCP on the other PCs
- On PC1 and PC2: `Desktop > IP Configuration > DHCP`.

### Part 6 – Verify connectivity
From PC2 (Command Prompt):

```text
ipconfig
ping 192.168.5.1      # router
ping 192.168.5.126    # PC0
ping 192.168.5.127    # PC1
```

All pings must succeed.

## Result

Every client received an address inside the custom pool, and full connectivity between all hosts and the router was confirmed.

## What I Learned

- DHCP pool boundaries are defined by a *start address* plus a *maximum number of users*.
- Changing the router's LAN IP also moves the DHCP network, so clients must renew their leases.
- Releasing and renewing a lease (Static → DHCP) is a quick way to force a new address in Packet Tracer.

## Files

The original Cisco activity guide is not redistributed. The `.pka` for this lab can be added to this folder as `dhcp-wireless-router.pka`.
