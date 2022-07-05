## Create a bridge for the guests
Create in Proxmox VE Web UI or modify /etc/network/interfaces.  
Replace vmbr197 with the name which you want to use in your Proxmox VE Server.  
Replace 192.168.97.1/24 with the subnet which you want to use for the guests.  
Use `ifup -a` to apply the change of network configuration.


## Setup DHCP Server
__Install isc-dhcp-server__
```
apt install isc-dhcp-server
```

## Debugging
If the service could not start properly, you could refer to the steps below for debugging.  
```
systemctl status isc-dhcp-server.service
```
Get the status of DHCP services. Below is an example of the output.
```console
● isc-dhcp-server.service - LSB: DHCP server
     Loaded: loaded (/etc/init.d/isc-dhcp-server; generated)
     Active: failed (Result: exit-code) since Mon 2022-07-04 11:25:00 UTC; 16h ago
       Docs: man:systemd-sysv-generator(8)
    Process: 752846 ExecStart=/etc/init.d/isc-dhcp-server start (code=exited, status=1/FAILURE)
        CPU: 16ms

Jul 04 11:24:58 pve-cloud dhcpd[752861]: before submitting a bug.  These pages explain the proper
Jul 04 11:24:58 pve-cloud dhcpd[752861]: process and the information we find helpful for debugging.
Jul 04 11:24:58 pve-cloud dhcpd[752861]: 
Jul 04 11:24:58 pve-cloud dhcpd[752861]: exiting.
Jul 04 11:25:00 pve-cloud isc-dhcp-server[752846]: Starting ISC DHCPv4 server: dhcpdcheck syslog for dia>
Jul 04 11:25:00 pve-cloud isc-dhcp-server[752868]:  failed!
Jul 04 11:25:00 pve-cloud isc-dhcp-server[752869]:  failed!
Jul 04 11:25:00 pve-cloud systemd[1]: isc-dhcp-server.service: Control process exited, code=exited, stat>
Jul 04 11:25:00 pve-cloud systemd[1]: isc-dhcp-server.service: Failed with result 'exit-code'.
Jul 04 11:25:00 pve-cloud systemd[1]: Failed to start LSB: DHCP server.
```
Get the PID of dhcpd from the output. The PID of dhcpd above is 752861.  
You could use `journalctl _PID=752861` to get detailed information. (Replace 752561 with the PID in your output)  
You could get the detailed information below.
```console
-- Journal begins at Thu 2022-06-30 03:57:44 UTC, ends at Tue 2022-07-05 04:01:53 UTC. --
Jul 04 11:24:58 pve-cloud dhcpd[752861]: Wrote 0 leases to leases file.
Jul 04 11:24:58 pve-cloud dhcpd[752861]: 
Jul 04 11:24:58 pve-cloud dhcpd[752861]: No subnet declaration for vmbr197 (192.168.197.1).
Jul 04 11:24:58 pve-cloud dhcpd[752861]: ** Ignoring requests on vmbr197.  If this is not what
Jul 04 11:24:58 pve-cloud dhcpd[752861]:    you want, please write a subnet declaration
Jul 04 11:24:58 pve-cloud dhcpd[752861]:    in your dhcpd.conf file for the network segment
Jul 04 11:24:58 pve-cloud dhcpd[752861]:    to which interface vmbr197 is attached. **
Jul 04 11:24:58 pve-cloud dhcpd[752861]: 
Jul 04 11:24:58 pve-cloud dhcpd[752861]: 
Jul 04 11:24:58 pve-cloud dhcpd[752861]: Not configured to listen on any interfaces!
Jul 04 11:24:58 pve-cloud dhcpd[752861]: 
Jul 04 11:24:58 pve-cloud dhcpd[752861]: If you think you have received this message due to a bug rather
Jul 04 11:24:58 pve-cloud dhcpd[752861]: than a configuration issue please read the section on submitting
Jul 04 11:24:58 pve-cloud dhcpd[752861]: bugs on either our web page at www.isc.org or in the README file
Jul 04 11:24:58 pve-cloud dhcpd[752861]: before submitting a bug.  These pages explain the proper
Jul 04 11:24:58 pve-cloud dhcpd[752861]: process and the information we find helpful for debugging.
Jul 04 11:24:58 pve-cloud dhcpd[752861]: 
Jul 04 11:24:58 pve-cloud dhcpd[752861]: exiting.

```
## Reference
* [How To Setup A Proxmox DHCP Server To Assign IPs To Guests](https://blog.f2h.cloud/proxmox-dhcp-server/)
