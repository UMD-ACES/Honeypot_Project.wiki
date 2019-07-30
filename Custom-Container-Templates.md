# Backup and Restore Container / Create and use custom container templates

## Objective

Instead of re-populating the files and programs after the re-creation of a container, it is possible to backup a container and then restore it even with a different configuration.

## Backup a container / Create a custom container template

* Create a snapshot of the container's current state
  * `vzdump <CTID> --mode snapshot`
* The info text on the screen will display where the contents of the container is located.

## Restore a container / Create a container with the custom container template

`pct restore <CTID> <custom container template> --storage local-lvm`

## Example

Suppose that we have a container named 101 and we would like to make an exact replica of 101 except that it should have a different IP address for its network interface.

* Create container 101 from the Ubuntu template
  * `pct create 101 /var/lib/vz/template/cache/ubuntu-16.04-standard_16.04.5-1_amd64.tar.gz --storage local-lvm --net0 name=eth0,ip=172.20.0.2/16,bridge=vmbr0,gw=172.20.0.1`
* Work inside container 101 - download files, install programs, etc...
* Create the custom container template
  * `vzdump 101 --mode snapshot`
* Create a container using the just created custom container template 
  * `pct restore 102 /var/lib/vz/dump/vzdump-lxc-101-2019_07_30-01_25_06.tar --storage local-lvm --net0 name=eth0,ip=172.20.0.3/16,bridge=vmbr0,gw=172.20.0.1`

***Ensure to read the [man pages](https://pve.proxmox.com/pve-docs/pct.1.html) for `pct restore` to view its full potential***
