# Proxmox Workstation VM

## Configuration

* Base image: [Proxmox 5.4](https://github.com/UMD-ACES/Lab/wiki/Proxmox-5.4)
* Network Configuration:
  * enp4s1 (Shared External Network): Keep _DHCP_ as the IP, netmask, gateway and DNS info is provided by a DHCP server on this network.
  * enp4s2 (Safe Private Network): Keep _DHCP_ as the IP and netmask info is provided by the DHCP server run by Cypherpath on this network.
  * enp4s3, enp4s4 and enp4s5: Removed auto configuration of these interfaces as they does not exist.
* Add instructor's SSH public key to the root user (**do not remove**)
  * Public key added to /root/.ssh/authorized_keys
* Edit banner: /usr/bin/pvebanner
* Installation of GNOME GUI:
  * apt-get install gnome chromium lightdm
* Installation of wireshark
  * apt-get install wireshark -y

Note:

To login, you must click on "Not listed?", enter "root" as the username and then the password for _root_.