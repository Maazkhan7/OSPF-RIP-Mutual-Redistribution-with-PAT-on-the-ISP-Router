<div align="center">

# OSPF and RIPv2 Mutual Redistribution with PAT

![Lab](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-OSPF-2ea44f)

</div>

---

## Overview

Two offices use two different routing protocols: OSPF area 0 on one side and RIPv2 on the other. The router in the middle redistributes between them and also translates both sites with PAT toward a web server.

| Item | Detail |
|---|---|
| **Lab date** | 16 February 2026 |
| **Routing** | OSPF 1 (area 0) and RIPv2 |
| **ASBR** | ISP router, 200.100.10.1 |
| **Offices** | 192.168.1.0 to 192.168.6.0, each site with Wi-Fi |
| **Web server** | 200.100.10.2 |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Key Configuration

```cisco
router ospf 1
 redistribute rip subnets
!
router rip
 redistribute ospf 1 metric 2
```

## Verification

### R2 route table

R2 sees the RIP networks as `O E2`.

![R2 route table](01-r2-route-table.png)

### OSPF external routes

External type 2 routes keep the cost 20 everywhere.

![OSPF external routes](02-ospf-external-routes.png)

### OSPF neighbor

The ISP router and R2 are FULL.

![OSPF neighbor](03-ospf-neighbor.png)

### OSPF database Type-5

Five Type-5 LSAs, all created by the ASBR 200.100.10.1.

![OSPF database Type-5](04-ospf-database-type5.png)

### PAT translations

Hosts from both sites share one public address.

![PAT translations](05-pat-translations.png)

### NAT statistics

Two inside serial interfaces, one outside FastEthernet.

![NAT statistics](06-nat-statistics.png)

### Ping across domains

The first attempt fails completely, and after redistribution works the ping gets 4 of 4.

![Ping across domains](07-ping-across-domains.png)

### Ping from other site

The same test from the other office.

![Ping from other site](08-ping-from-other-site.png)

### Web page

The web page opened through PAT.

![Web page](09-web-page.png)

## Key Takeaways

- `O E2` marks a route that came from outside OSPF. Its cost of 20 does not grow inside the area.
- RIP needs a hop count (`metric 2`) for redistributed routes, or it treats them as unreachable.
- Redistribution must work in both directions. A ping needs a route back too.

## Files

| File | Description |
|---|---|
| `OSPF-RIP-Mutual-Redistribution-with-PAT-on-the-ISP-Router.pkt` | Packet Tracer lab file |
| `topology.png` | Network diagram |
| `01-r2-route-table.png` to `09-web-page.png` | Verification screenshots |

*Lab completed on 16 February 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>
