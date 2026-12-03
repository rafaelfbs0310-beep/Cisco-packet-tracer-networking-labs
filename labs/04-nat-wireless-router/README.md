# Lab 04 – Examining NAT on a Wireless Router

## Objectives

- Examine the NAT configuration of a wireless router
- Configure 4 PCs to connect to a wireless router using DHCP
- Examine traffic that crosses the network using NAT

## Topology

```text
 PC x4 ---- Wireless Router ---- (Internet / ISP) ---- Web server (ciscolearn.nat.com)
 private LAN   NAT inside | outside public
```

## Procedure Summary

### Part 1 – Inspect the external (Internet) side
1. Add 1 PC, connect it to the router and set it to **DHCP**.
2. Record the default gateway and open it in the Web Browser (admin login).
3. `Status > Router`: read the **Internet connection** address assigned by the ISP.
   - If `0.0.0.0` appears, wait a few seconds and reload; the router is still obtaining an address from the ISP's DHCP server.

**Finding:** the Internet-port address is a **public** IP address.

### Part 2 – Inspect the internal (LAN) side
1. `Status > Local Network`.
2. Review the LAN address, the DHCP server information and the assignable range.

**Finding:** the LAN addresses are **private** IP addresses.

### Part 3 – Connect 3 more PCs
1. Add 3 PCs, connect them to the router, and enable DHCP on each.
2. Run `ipconfig /all` on each PC to confirm the configuration.

Private addresses cannot be routed across the Internet, so NAT translation is required.

### Part 4 – Watch NAT in Simulation mode
1. Switch to **Simulation mode**.
2. Set event filters: *Show All/None*, then enable only **TCP** and **HTTP**.
3. Add a **Complex PDU**:
   - Source: one of the PCs
   - Application: **HTTP**
   - Destination: server `ciscolearn.nat.com`
   - Source port: `1000`
   - Simulation settings: **Periodic**, interval `120` s
4. Press **Play** and observe the packet flow (use *View Previous Events* when the buffer is full).

### Part 5 – Inspect packet headers
1. Open an event from the simulation panel to see the PDU information.
2. **Inbound PDU Details:** note the source (SRC) and destination IP.
3. **Outbound PDU Details:** note that the **source IP changes** after the router translates it.

## Key Takeaway

| Direction | Source IP | Meaning |
|-----------|-----------|---------|
| Before the router (inside) | Private (RFC 1918) | Original host address |
| After the router (outside) | Public (router's Internet port) | Address rewritten by NAT/PAT |

The router keeps a translation table so that replies from the server are mapped back to the correct internal host.

## What I Learned

- How to tell public and private addresses apart in a real router GUI.
- How Simulation mode and PDU details expose the SRC address rewrite performed by NAT.
- Why private hosts can still reach the Internet through a single public address.

## Files

The original Cisco activity guide is not redistributed. The `.pka` for this lab can be added to this folder as `nat-wireless-router.pka`.
