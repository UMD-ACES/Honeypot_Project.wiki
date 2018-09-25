## What we will utilize:
* A public IP address (globally routable)
* The "UMD Network" Network Switch
* The Proxmox Host VM

## How it is connected:
* The "UMD Network" will provide the public IP address
* The "Proxmox Host VM" has a network interface connected to the "UMD Network"

## Instructions (on the Proxmox Host VM):
* `ip addr add <public ip> dev <UMD Network interface>` # With the default configuration, the UMD Network Interface is **enp4s1**
* `pveam update` # Download all the container templates from promox.

## Testing:
* Outside of the Proxmox VM, use `ping <public ip>` to make sure it reaches the Proxmox Host VM.
* Use `ip addr` to look at the public ip addresses that are attached to the *UMD Network Interface*

