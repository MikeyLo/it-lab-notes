# IT Lab Notes

Hands-on labs from my home network while I study for the CompTIA A+. I write up what I ran, what I saw, and what it showed me.

**Environment:** Mac Studio (macOS/zsh), Windows on Dell OptiPlexes, Lubuntu laptop, TP-Link AX21 router, Cisco WAP, Raspberry Pi running Pi-hole.

## Completed

### 1. Reading my IP configuration
Used the terminal to find my IPv4 address, subnet mask, default gateway, DHCP server and link-local (fe80::) address, and identified it as a private RFC 1918 address.

### 2. Ping ladder
Pinged loopback (127.0.0.1), then my own IP, the gateway, 8.8.8.8 and google.com. Each step tests one more layer, so the first failure shows where the problem is (stack, LAN, internet or DNS).

## Home network work
- Migrated the home Wi-Fi to WPA3
- Fixed iPad parental controls broken by MAC address randomization
- Tracked down AP isolation blocking an LG ThinQ appliance
- Running Pi-hole on a dedicated Raspberry Pi for network-wide DNS filtering

## Up next
DHCP release/renew, traceroute, ARP table, DNS lookups, and a physical button that cuts a device off the internet.# i
