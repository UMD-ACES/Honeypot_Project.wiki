# Proxmox Workstation VM

## Configuration

* Base image: [Proxmox 5.4](https://github.com/UMD-ACES/Lab/wiki/Proxmox-5.4)
* Network Configuration:
  * enp4s1 (Shared External Network): Keep _DHCP_ as the IP, netmask, gateway and DNS info is provided by a DHCP server on this network.
  * enp4s2 (Safe Private Network): Keep _DHCP_ as the IP and netmask info is provided by the DHCP server run by Cypherpath on this network.
  * enp4s3, enp4s4 and enp4s5: Removed auto configuration of these interfaces as they does not exist.
* Add instructor's SSH public key to the root user (**do not remove**)
  * Public key added to /root/.ssh/authorized_keys
* Clone _Honeypot_Project_ and _MITM_ repositories
* [MITM Installation](https://github.com/UMD-ACES/MITM/wiki/Installation)
  * Installation of _curl_, _build-essential_, _sudo_, _php-cli_, _gcc_, _g++_, _make_
* Edit banner: /usr/bin/pvebanner

