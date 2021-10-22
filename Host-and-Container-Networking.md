# Host/Container Networking

## Objective

Enable the Honeypot to be publicly accessible

## Resources

See the HACS101 Firewall HW

## Network Architecture Guidelines

* Network Traffic originating from the Host must be sent to the Shared External Network gateway (172.**30**.0.1) 
  * _The Shared External Network is what's providing the Host with its Internet access_
* Network Traffic originating from the containers/honeypots must be sent to one of the UMD network gateways.
* The IP address of each container is associated with a UMD public IP address (assigned arbitrarily)
* Each UMD subnet is associated with its own routing table on the Host (assigned arbitrarily)

## Network Interfaces
The network interfaces are mounted in the order in which they appear in the hypervisor environment (ACES Lab), meaning that for example, `enp4s1` interface corresponds with the first network interface mounted on the hypervisor and `enp4s2` corresponds to the second.

Network interfaces other than the first one are disabled by default (i.e. `state DOWN` when you run `ip addr`), to enable certain interfaces, you can run `ip link set dev [interface name] up` to set the state to `UP`. If you want DHCP to be persistently enabled to receive an IP address from the network, edit the `/etc/netplan/*.yml` file (where `*.yml` is the name of the lowest numbered configuration file in that directory). Add any new interfaces that should have DHCP enabled, example below:
```
network:
  renderer: networkd
  version: 2
  ethernets:
    enp4s1:
      dhcp4: true
      dhcp-identifier: mac    ### do not change this for enp4s1
    enp4s3:
      dhcp4: true
```

Once the netplan configuration file has been saved, run `netplan apply` to apply it and you can check by running `ip addr show [interface name]` to see if IP addresses were automatically assigned via DHCP.

## Details

* Host
  * Public UMD IP addresses
    * Bind assigned globally routable IP addresses to the Host to enable any device on the Internet to communicate directly with your host.
      * `ip addr add <UMD Public IP>/<netmask> brd + dev <UMD Network interface>`
    * Ensure the interface is "up" - the interface should say `state UP` when you run `ip addr show <UMD Network interface>`
      * `ip link set dev <UMD Network interface> up`
  * Router
    * Allow traffic to pass through the Host to reach its final destination (i.e. the containers)
      * `sysctl -w net.ipv4.ip_forward=1`
      * To verify: `sysctl net.ipv4.ip_forward`
  * Routing Table
    * Setup a routing table for each of the UMD subnets
      * Add `<unique number> <routing table name>` to /etc/iproute2/rt_tables
      * ***unique number*** must be between 2 and 252 (inclusive)
    * For each of the routing table, set the default gateway for that UMD subnet
      * `ip route add default via <gateway> table <routing table>`
      * To verify: `ip route list table <routing table>`
    * For each container, set the routing table that it should use
      * `ip rule add from <container IP> table <routing table>`
      * To verify: `ip rule`
  * Network Address Translation (NAT)
    * PREROUTING: Incoming connections from the Internet to each of the UMD public IP addresses which is then forwarded to the respective container.
      * `iptables --table nat --insert PREROUTING --source 0.0.0.0/0 --destination <UMD Public IP> --jump DNAT --to-destination <container IP>`
      * To verify: `iptables --table nat --list --numeric --verbose`
    * ***Side Note***: At this point, devices on the Internet can successfully initiate a connection to the containers but containers should not be able to successfully initiate a connection to the Internet.
    * POSTROUTING: Outgoing connections from the container masked as its respective UMD public IP address to the Internet
      * `iptables --table nat --insert POSTROUTING --source <container IP> --destination 0.0.0.0/0 --jump SNAT --to-source <UMD public IP>`
      * To verify: `iptables --table nat --list --numeric --verbose`

## Important Note
Make sure your scripts configure these things on start-up since most of these are temporary configurations. 