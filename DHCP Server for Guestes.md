## Create a bridge for the guestes
Create in Proxmox VE Web UI or modify /etc/network/interfaces.
```
auto vmbr198
iface vmbr198 inet manual
        bridge-ports none
        bridge-stp off
        bridge-fd 0
```
Change vmbr198 to the name which you want to use in your Proxmox VE Server.

## Setup DHCP Server
__Install isc-dhcp-server__
```
apt install isc-dhcp-server
```
