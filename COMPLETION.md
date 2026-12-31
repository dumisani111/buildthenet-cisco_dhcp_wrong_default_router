# DHCP Clients Receive Invalid Gateway Option

BuildTheNet · Verified

The pool hands leased clients the router's real LAN address as their gateway.

## Objective

Clients that lease from PDX-RTR-DHCP receive a default gateway that exists on their LAN · Statically addressed devices keep working: the router's LAN address does not change

## Starting state

Since the branch router was replaced, workstations that get their address by DHCP can reach each other but nothing off the LAN. PDX-Client-Station's ipconfig shows address 192.168.156.15 and default gateway 192.168.156.254. Statically addressed devices are fine.

## Commands and actions

    PDX-SW-Edge# en
    PDX-RTR-DHCP# en
    PDX-RTR-DHCP# show running-config
    PDX-RTR-DHCP# en
    PDX-RTR-DHCP# show ip int vr
    PDX-RTR-DHCP# show ip int br
    PDX-RTR-DHCP# en
    PDX-RTR-DHCP# config t
    PDX-RTR-DHCP# IP dhcp BRANCH_POOL
    PDX-RTR-DHCP# IP dhcp pool BRANCH_POOL
    PDX-RTR-DHCP# default-router 192.168.156.1
    PDX-RTR-DHCP# end
    PDX-RTR-DHCP# show ip int b
    PDX-RTR-DHCP# show interfaces
    PDX-RTR-DHCP# show int go/1
    PDX-RTR-DHCP# show int g0/1
    PDX-RTR-DHCP# show int g0/0
    PDX-Client-Station# ipconfig /all
    PDX-Client-Station# ipconfig /all

## Final verified state

The pool hands leased clients the router's real LAN address as their gateway.

Skills practiced — Incident response, Routing, LAN, DHCP

689 s · 25 XP · 1 day streak

https://www.buildthenet.io/live
