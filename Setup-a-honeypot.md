## What we will utilize:
* A public IP address (globally routable)
* The "UMD Network" Network Switch
* The Proxmox Host VM
* A private IP address within the Proxmox Host VM's bridge network

## How it is connected:
* The "UMD Network" will provide the public IP address
* The "Proxmox Host VM" has a network interface connected to the "UMD Network"

## Instructions (on the Proxmox Host VM):
* `ip addr add <public ip> dev <UMD Network interface>`
* * By default, the UMD Network Interface is **enp4s1**
* `pveam update`
* * Updates the list of container templates from proxmox
* `pveam available`
* * Shows all of the possible container templates
* `pveam download local ubuntu-16.04-standard_16.04-1_amd64.tar.gz` 
* * Downloads the Ubuntu 16.04 container template image. You can use another OS if it is relevant to your question.
* `pct create 101 /var/lib/vz/template/cache/ubuntu-16.04-standard_16.04-1_amd64.tar.gz --storage local-lvm --net0 name=eth0,ip=<private ip>/<netmask>,bridge=vmbr0,gw=<bridge ip address> --cores 1 --memory 4096 --swap 0` 
* * _The arguments presented are the bare minimum for honeypot use_
* * By default, the private network is 172.20.0.0/16
* * By default, the "bridge ip address" is 172.20.0.1 which can be determined by executing `ifconfig vmbr0`
* * By changing the argument for cores, you can allocate more or less CPU units to a container
* * By changing the argument for memory, you can allocate more or less RAM to a container
* * You may **not** change the argument for swap
* `pct start 101`
* * Starts the container 101
* `iptables -t nat -A PREROUTING -d <public ip> -j DNAT --to-destination <private ip>`
* `iptables -t nat -A POSTROTUING -s <private ip> -j SNAT --to-source <public ip>`
* If you are not using the MITM, then you are done; your honeypot is directly accessible from the Internet




## Testing:
* Outside of the Proxmox VM, use `ping <public ip>` to make sure it reaches the Proxmox Host VM.
* Use `ip addr` to look at the public ip addresses that are attached to the *UMD Network Interface*

