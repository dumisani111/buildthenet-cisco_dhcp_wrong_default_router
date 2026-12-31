[Completion summary and commands](COMPLETION.md)

# DHCP Clients Receive Invalid Gateway Option

_Incident response · Routing · LAN · DHCP_

**Status: Verified.** Completed on 2026-12-31; every requirement was machine-checked against the network built in BuildTheNet and passed.

Snapshot taken 2026-12-31. Built in a simulation — no physical or production equipment was involved.

## Scenario

Clients that lease from PDX-RTR-DHCP receive a default gateway that exists on their LAN · Statically addressed devices keep working: the router's LAN address does not change

## Requirements

| # | Requirement | Status | Checked by |
|---|---|---|---|
| 1 | The pool hands leased clients the router's real LAN address as their gateway. | Passed | Sandbox check |

## Topology

![Topology diagram](topology.svg)

## Addressing

| Device | Interface | Address | Mask | Mode | Gateway |
|---|---|---|---|---|---|
| PDX-Client-Station | Fa0 | 192.168.156.15/24 | 255.255.255.0 | VLAN 1 | 192.168.156.254 |
| PDX-RTR-DHCP | Gi0/0 | 192.168.156.1/24 | 255.255.255.0 | routed |  |
| PDX-RTR-DHCP | Gi0/1 | 10.0.0.1/30 | 255.255.255.252 | routed |  |

## Device configurations

Running-configs as `show running-config` prints them in the BuildTheNet sandbox. <removed>

- [PDX-SW-Edge](configs/PDX-SW-Edge.txt)
- [PDX-RTR-DHCP](configs/PDX-RTR-DHCP.txt)

---

Built on [BuildTheNet](https://www.buildthenet.io/live)
