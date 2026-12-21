# awesome-ipv6 [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of IPv6 materials and learning resources


## Contents

- [Books](#books)
- [Cheatsheets](#cheatsheets)
- [Courses](#courses)
- [Tools](#tools)
- [Services](#services)
- [Commands](#commands)
  - [ping6](#ping6)
  - [ip](#ip)
  - [Bluetooth 6LoWPAN](#bluetooth-6lowpan)
- [Configurations](#configurations)
  - [Radvd](#radvd)
  - [IPv6 conf](#ipv6-conf)
  - [Disable Privacy Extensions](#disable-privacy-extensions)
- [Labs](#labs)
- [RFCs](#rfcs)

## Books
- [IPv6 Fundamentals: A Straightforward Approach to Understanding IPv6](https://www.amazon.com.br/dp/B07212JBMT)
- [IPv6 Security](https://www.amazon.com.br/dp/B001PBSDKC)
- [Linux IPv6 HowTo](https://www.tldp.org/HOWTO/Linux+IPv6-HOWTO/) - IPv6 on Linux, end to end.

## Cheatsheets
- [IPv6 Essentials Cheat Sheet](http://teachmeipv6.com/IPv6-Essentials-Reference-Sheet.pdf)
- [Internet Protocol Version 6 (IPv6) Basics Cheat Sheet by Jens Roesen](https://www.roesen.org/files/ipv6_cheat_sheet.pdf)
- [IPv6 Addressing Guide (pt-BR)](http://ipv6.br/media/arquivo/ipv6/file/46/enderec-v6.pdf)

## Courses
- [IPv6 Training Recommendations from Internet Society](https://www.internetsociety.org/deploy360/ipv6/training/)
- [Linux IPv6 Crash Course](https://www.linux.com/tutorials/ipv6-crash-course-linux/)

## Tools
- [Bash ULA Generator](https://github.com/adeverteuil/bash-ula-generator)
- [Radvd](https://github.com/reubenhwk/radvd)
- [IPv6 Subnet Calculator](https://dailydebian.com/pages/ipv6-subnet-calculator) - Web tool: expand/compress addresses, prefix ranges, subnet splits.
- [ipv6calc](https://github.com/pbiering/ipv6calc) - Address and prefix math, reverse DNS names.
- [Kea](https://www.isc.org/kea/) - ISC DHCPv6 server with prefix delegation.
- [dnsmasq](https://thekelleys.org.uk/dnsmasq/doc.html) - RA and DHCPv6 for small networks.
- [Jool](https://jool.mx/) - NAT64/SIIT on Linux.
- [ndisc6](https://www.remlab.net/ndisc6/) - `rdisc6` and `ndisc6` - Debug RA and ND.
- [Wireshark](https://www.wireshark.org/) - Packet capture and analysis.
- [THC-IPv6](https://github.com/vanhauser-thc/thc-ipv6) - IPv6 attack and test toolkit.
- [Nmap](https://nmap.org/) - Network scanner; use `-6` for IPv6 targets.

## Services
- [IPv6.rs](https://ipv6.rs) - IPv6 tunnel provider.
- [17NAS IPv6 Test](https://17nas.com/ipv6-test.php) - IPv6 connection test.
- [IP for AI](https://ipforai.cc/en) - Shows your IPv4 and IPv6 exit addresses separately.
- [Hurricane Electric Tunnel Broker](https://tunnelbroker.net/) - Free 6in4 tunnels.
- [test-ipv6.com](https://test-ipv6.com/) - Checks whether a client is ready for IPv6.
- [Simafri Free VPS](https://www.simafri.com/en/free-vps/) - Free Linux VPS with its own public IPv6 address, root SSH and Docker; websites also reach IPv4 visitors through a shared front end. Requires a "Powered by Simafri VPS" link on the site and goes through a waiting list.

## Commands

### ping6
[Documentation](https://linux.die.net/man/8/ping6)
- `ping6 <node address>` - Ping a node
- `ping6 ff02::1%<interface>` - Ping all-nodes multicast address on link

### ip
[Documentation](https://linux.die.net/man/8/ip)
- `ip -6 neigh show` - Show neighbor cache
- `ip -6 addr`/`ip -6 a`/ `ip -6 address` - Show IPv6 interfaces addresses
- `ip address add 2002:db6::1/64 dev bt0` - Add an IPv6 address to an interface
- `ip -6 addr flush dev <interface>` - Remove all IPv6 addresses from an interface

### Bluetooth 6LoWPAN
- Enable 6LoWPAN over Bluetooth
  1. `modprobe bluetooth_6lowpan`
  2. `echo 35 > /sys/kernel/debug/bluetooth/6lowpan_psm`
  3. `echo 1 > /sys/kernel/debug/bluetooth/6lowpan_enable`
- Connect device to host
  - `echo "connect XX:XX:XX:XX:XX:XX 2" | sudo tee /sys/kernel/debug/bluetooth/6lowpan_control`

## Configurations

### Radvd
[Documentation](https://www.systutorials.com/docs/linux/man/5-radvd.conf/)
```
interface $iface
{
  AdvSendAdvert on;

  prefix 2001:db8:0:1::/64
  {
    AdvOnLink on;
    AdvAutonomous on;
    AdvRouterAddr on;
  };
};
```

### IPv6 conf
IPv6 configuration in `/etc/sysctl.conf`, `all` can be replaced with interface name
- `net.ipv6.conf.all.accept_ra=2` - Accept Router Advertisements
  - 0 -> Never
  - 1 -> Only if forwarding=0
  - 2 -> Even if forwarding=1
- `net.ipv6.conf.all.forwarding=1` - Enable IPv6 forwarding
- `net.ipv6.conf.all.accept_ra_defrtr=1` - Learn the default router from Router Advertisements
- `net.ipv6.conf.all.router_solicitations=1` - Router Solicitations to send before assuming no router

### Disable Privacy Extensions
With privacy extensions off, the Interface ID comes from the MAC address (EUI-64). If the OS randomizes the MAC, the Interface ID still changes.

Windows, as Administrator:
```
netsh interface ipv6 set global randomizeidentifiers=disabled store=active
netsh interface ipv6 set global randomizeidentifiers=disabled store=persistent
netsh interface ipv6 set privacy state=disabled store=active
netsh interface ipv6 set privacy state=disabled store=persistent
```

Linux with netplan, in the YAML file under `/etc/netplan`:
```
network:
  version: 2
  ethernets:
    enp0s3:
      ipv6-privacy: off
      ipv6-address-generation: eui64
  renderer: NetworkManager
```

## Labs
- [CORE - Open source packet-tracer-like program to create IPv6-enabled environments (pt-BR)](http://ipv6.br/pagina/downloads)

## RFCs
- [RFC8504: IPv6 Node Requirements Best Current Practice 220](https://tools.ietf.org/html/rfc8504)
- [RFC8200: (STD 86) Internet Protocol, Version 6 (IPv6) Specification](https://tools.ietf.org/html/rfc8200)
- [RFC4291: IP Version 6 Addressing Architecture](https://tools.ietf.org/html/rfc4291)
- [RFC4861: Neighbor Discovery for IP version 6 (IPv6)](https://tools.ietf.org/html/rfc4861)
- [RFC4862: IPv6 Stateless Address Autoconfiguration](https://tools.ietf.org/html/rfc4862)
- [RFC4941: Privacy Extensions for Stateless Address Autoconfiguration in IPv6](https://tools.ietf.org/html/rfc4941)
- [RFC4443: Internet Control Message Protocol (ICMPv6) for the Internet Protocol Version 6 (IPv6) Specification](https://tools.ietf.org/html/rfc4443)
- [RFC8106: IPv6 Router Advertisement Options for DNS Configuration](https://tools.ietf.org/html/rfc8106)
- [RFC8415: Dynamic Host Configuration Protocol for IPv6 (DHCPv6)](https://tools.ietf.org/html/rfc8415)
- [RFC3596: DNS Extensions to Support IP Version 6](https://tools.ietf.org/html/rfc3596)
- [RFC6724: Default Address Selection for Internet Protocol Version 6 (IPv6)](https://tools.ietf.org/html/rfc6724)
- [RFC7381: Enterprise IPv6 Deployment Guidelines](https://tools.ietf.org/html/rfc7381)

## Contribute

Contributions welcome! Read the [contribution guidelines](CONTRIBUTING.md) first.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0)

To the extent possible under law, Gabriel Cruz has waived all copyright and
related or neighboring rights to this work.
