# Proxmox Host/Container Networking

## Objective

Enable the Honeypot to be publicly accessible

## Resources

See the HACS101 Firewall HW

## Network Architecture Guidelines

* Network Traffic originating from the Proxmox Host must be sent to the Shared External Network gateway (172.**30**.0.1) 
  * _The Shared External Network is what's providing the Proxmox host with its Internet access_
* Network Traffic originating from the containers/honeypots (172.**20**.0.0/16) must be sent to one of the UMD network gateways.
  * _Note that the container private network is the 172.**20** prefix, whereas the Shared External Network uses the 172.**30** prefix_
* The IP address of each container is associated with a UMD public IP address (assigned arbitrarily)
* Each UMD subnet is associated with its own routing table on the Proxmox Host (assigned arbitrarily)

## Details

* Proxmox Host
  * Public UMD IP addresses
    * Bind assigned globally routable IP addresses to the Proxmox Host to enable any device on the Internet to communicate directly with your host.
      * `ip addr add <UMD Public IP>/<netmask> dev <UMD Network interface>`
  * Router
    * Allow traffic to pass through the Proxmox Host to reach its final destination (i.e. the containers)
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
      * `iptables --table nat --append PREROUTING --source 0.0.0.0/0 --destination <UMD Public IP> --jump DNAT --to-destination <container IP>`
      * To verify: `iptables --table nat --list --numeric --verbose`
    * ***Side Note***: At this point, devices on the Internet can successfully initiate a connection to the containers but containers should not be able to successfully initiate a connection to the Internet.
    * POSTROUTING: Outgoing connections from the container masked as its respective UMD public IP address to the Internet
      * `iptables --table nat --append POSTROUTING --source <container IP> --destination 0.0.0.0/0 --jump SNAT --to-source <UMD public IP>`
      * To verify: `iptables --table nat --list --numeric --verbose`