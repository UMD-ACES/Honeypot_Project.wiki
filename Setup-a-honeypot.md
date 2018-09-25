What we will utilize:
* A public IP address (globally routable): **public ip**
* The "UMD Network" Network Switch
* The Proxmox Host VM

Instructions (on the Proxmox Host VM):
* `ip addr add <public ip> dev <UMD Network interface>`


Testing:
* Outside of the Proxmox VM, use `ping <public ip>` to make sure it reaches the Proxmox Host VM.


