# Networking configuration for Honeypots

## What you need
* Public UMD IP addresses
* _i_ which starts at 0 and is incremented by 1 every time you use it.
* Decide which container private IP is associated with which UMD Public IP
  * By default, the private network is 172.20.0.0/16. You must use an assignable IP address within this range: this address will be considered the "private ip"
  * By default, the "bridge ip address" is 172.20.0.1 which can be determined by executing `ifconfig vmbr0`
  * Example: Container IP 172.20.0.2 is for UMD IP 128.8.37.245

## On Proxmox Host
* First UMD Public IP assigned in 128.8.37.96/27, run `ifconfig enp4s1 <UMD Public IP> netmask 255.255.255.224`
* For each other UMD IP assigned in 128.8.37.96/27, run `ifconfig enp4s1:<i> <UMD Public IP> netmask 255.255.255.224`
* For each UMD IP assigned in 128.8.238.64/26, run `ifconfig enp4s1:<i> <UMD Public IP> netmask 255.255.255.192`
* Edit /etc/iproute2/rt_tables and add the following two lines (required only the first time)  
10      ct1  
11      ct2  
[rt_tables picture](https://github.com/UMD-ACES/Honeypot_Architecture/blob/master/images/rt_tables.png)
* Run `ip route add default via 128.8.37.97 table ct1`
* Run `ip route add 128.8.37.96/27 dev enp4s1 table ct1`
* Run `ip route add default via 128.8.238.65 table ct2`
* Run `ip route add 128.8.238.64/26 dev enp4s1 table ct2`
* Run `ip rule add from <container private IP> table ct1` where container IP is the 172.20.0.0/16 address that is associated with the UMD public IP in 128.8.37.96/27
* Run `ip rule add from <container private IP> table ct2` where container IP is the 172.20.0.0/16 address that is associated with the UMD public IP in 128.8.238.64/26
* Run `ip rule` to see if the above rules were applied.
* Run `ip rule list table ct1` and `ip rule list table ct2` to see that the rules destined inside the table were applied.

## Debugging
* Run `ip rule` to see if the rules are applied.
* Run `ip rule list table ct1` and `ip rule list table ct2` to see that the rules destined inside the table are there.