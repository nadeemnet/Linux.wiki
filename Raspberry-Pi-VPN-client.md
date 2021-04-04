# Building Raspberry Pi as WireGuard VPN client

Raspberry Pi was installed with Ubuntu 20.04 LTS Server.

## Configure DHCP server
* Raspberry Pi will act as a DHCP server for local segment
* install package isc-dhcp-server

`# /etc/dhcp/dhcpd.conf`
`subnet 192.168.10.0 netmask 255.255.255.0 {`
  `range 192.168.10.101 192.168.10.110;`
  `option broadcast-address 192.168.10.255;`
  `option routers 192.168.10.11;`
  `option domain-name-servers 8.8.8.8;`
`}`
