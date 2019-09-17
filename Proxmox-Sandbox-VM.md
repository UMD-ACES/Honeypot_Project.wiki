# Proxmox Sandbox VM

## Configuration
* Base image: [Proxmox 5.4](https://github.com/UMD-ACES/Lab/wiki/Proxmox-5.4)
* Network Configuration:
  * enp4s1 (Shared External Network): Keep _DHCP_ as the IP, netmask, gateway and DNS info is provided by a DHCP server on this network.
  * enp4s2 (Safe Private Network): Set to _static_: 10.2.0.2/16
  * enp4s3, enp4s4 and enp4s5: Removed auto configuration of these interfaces as they does not exist.