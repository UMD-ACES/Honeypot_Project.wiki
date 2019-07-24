# Honeypot Architecture

## Topology

![Honeypot Architecture Topology](https://github.com/UMD-ACES/Honeypot_Project/blob/master/images/Honeypot%20Architecture%20Topology.png)

## Networks

* **UMD Network**: Public facing UMD associated IP addresses
* **Shared External Network**: ACES internal network connected to the Internet
* **Unsafe Network**: Internal Network to transfer unknown/malicious files from Proxmox Host VM to Proxmox Sandbox VM
* **Safe Network**: Internal Network to transfer known/harmless files between Proxmox Host VM and Proxmox Workstation VM

## Machines

* **[Proxmox Host VM](https://github.com/UMD-ACES/Honeypot_Project/wiki/Proxmox-Host-VM)**
  * Honeypots
  * Scripts (recycling, monitoring, data collection)
* **Proxmox Workstation VM**
  * Graphical User Interface
  * Network analysis (Wireshark)
  * Data Analysis
  * Testing (scripts, software, container)
* **Proxmox Sandbox VM**
  * Analyze malicious files on an isolated container