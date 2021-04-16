# Services

`service --status-all`  
Some service status may be "unknown" if command is ran as non-root.  
`systemctl status ssh`  
Shows the service status in this case ssh.  
`systemctl enable radiusd.service`.  
Puts service in startup.  
`systemctl start radiusd.service`.     
Start the service.  
`systemctl enable radiusd.service --now`.  
Puts the service in startup as well as start it now.  
`systemctl restart radiusd.service`.  
Restart a service


# Networking
Adding an IP address to an interface.  
`ip address add 192.168.1.1/24 dev eth0`  
Adding a static route (non-persistent)   
`ip route add 192.168.1.0/24 via 172.28.128.3 dev eth1`. 

Starting with RHEL 8, network-scripts are no more supported. NMCLI is the preferred way to configure IP addresses.
```
 nmcli connection add con-name mgmt ifname ens192 type ethernet
'mgmt' is the name of the connection profile

 nmcli connection modify mgmt ipv4.addresses 165.124.189.17/25
 nmcli connection modify mgmt ipv4.method manual
 nmcli connection modify mgmt ipv4.gateway 165.124.189.1
 nmcli connection modify mgmt ipv4.dns "165.124.188.53 165.124.188.52"
 nmcli connection modify mgmt ipv4.dns-search qatar.northwestern.edu
 nmcli connection up mgmt (This activates the connection profile)
```

**DNS**.  
How to find out current DNS resolvers.  `resolvectl status`.  
How to flush DNS entries.  `resolvectl flush-caches`   
resolvectl may be used to resolve domain names, IPv4 and IPv6 addresses, DNS resource records and services with the systemd-resolved.service

# Processes

`ps aux` shows all process `ps -ef`.  
`ps -fax` shows hierarchical relationship between process    
`ps -fu Linda` shows all processes owned by user Linda.  
`ps -f -C sshd` shows process tree for a specific process.  
`ps -eo pid,ppid,user,cmd` for customized output.  
