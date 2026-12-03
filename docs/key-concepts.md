# Key Concepts

## Private vs. Public IPv4 Addresses (RFC 1918)

| Range | CIDR | Class |
|-------|------|-------|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 | A |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 | B |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 | C |

Anything outside these ranges is public and routable on the Internet. Private addresses are not routed across the Internet, which is why NAT is needed.

## DHCP

DHCP automatically assigns IP address, subnet mask, default gateway and DNS to clients (DORA process: Discover, Offer, Request, Acknowledge).

On a SOHO wireless router the pool is defined by:

- **Start address** – first assignable address
- **Maximum number of users** – size of the pool

```text
last address = start + users - 1
192.168.5.126 + 75 - 1 = 192.168.5.200
```

Renewing a lease in Packet Tracer: `IP Configuration > Static`, then back to `DHCP`.

## NAT / PAT

- **NAT** translates private source addresses to a public address on the way out.
- **PAT** (overload) maps many private hosts to a single public address by using different source ports.
- The router stores a translation table to map return traffic to the right internal host.

Observed in Simulation mode: the SRC IP in *Inbound PDU Details* is private; in *Outbound PDU Details* it is the router's public address.

## Useful Commands (Packet Tracer PC)

| Command | Purpose |
|---------|---------|
| `ipconfig` / `ipconfig /all` | Show IP configuration |
| `ping <ip>` | Test connectivity |
| `tracert <ip>` | Show the path to a destination |
