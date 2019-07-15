# Proxmox Host VM

## Configuration

* Base image: [Proxmox 5.4](https://github.com/UMD-ACES/Lab/wiki/Proxmox-5.4)
* Network Configuration:
  * enp4s1 (UMD Network): Set to _manual_ as the IP and netmask must be assigned statically
  * enp4s2 (Shared External Network): Keep _DHCP_ as the IP, netmask, gateway and DNS info is provided by a DHCP server on this network.
  * enp4s3 (Safe Private Network): Keep _DHCP_ as the IP and netmask info is provided by the DHCP server run by Cypherpath on this network.
  * enp4s4 (Unsafe Private Network): Keep _DHCP_ as the IP and netmask info is provided by the DHCP server run by Cypherpath on this network.
