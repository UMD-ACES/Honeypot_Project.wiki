# Networking Tips

## 0.0.0.0

Indicates to the service to bind on all network interfaces

## Private IPv4 addresses

* 192.168.0.0/16
* 172.16.0.0/12
* 10.0.0.0/8

Sending an IP packet on the Internet with one of these addresses as either its source or destination will most likely **not** elicit a response as they are not supposed to be globally routable addresses.
* If the private IP address is part of the source field of the IP packet and not the destination, the IP packet should reach its destination but the destination will most likely **not** be able to reach back to your device.
* The majority of the other IP addresses are globally routable and thus allow two devices on the Internet to communicate with one another.

## SSH fingerprint

Identify the SSH server that the SSH client is connecting to



