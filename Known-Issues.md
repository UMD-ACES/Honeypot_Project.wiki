# Known Issues

## Proxmox

### Container mounting on boot

Steps to replicate:
- Container is set to start on boot
- Container is running
- Container is mounted
- Proxmox Host is restarted 
- Proxmox states (`pct list`) that the container is mounted
- No directories shown in the mounted path

Steps to resolve:
- Unmount and mount the container after system reboot
