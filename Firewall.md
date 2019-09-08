# Firewall

## Objective

Provide students with a mandatory firewall that protects the overall infrastructure.

## Expectations

* **Always run the firewall provided.** 
* You may make the firewall rules more restrictive but not more permissive.
 * For example, you can block all FTP traffic but not allow FTP traffic without the traffic first traversing through the tcp_flood chain which rate limits the number of new TCP connections per minute

# Resources

* View [the firewall rules](https://github.com/UMD-ACES/Honeypot_Project/blob/master/firewall/firewall_rules.sh)
* Check out debugging firewall rules

## To run the firewall
* Run `firewall_rules.sh` located in the folder /root/Honeypot_Project/firewall/
* 