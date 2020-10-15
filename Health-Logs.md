# Health Logs

## Objective

Monitor the the Proxmox host and the containers to maintain a stable environment

## Expectations

* Monitor and store usage information on an *hourly* basis to a Google sheet shared with the teaching staff.

## Resources

> NOTE: this instruction may be out of date

* View [instructions](https://github.com/UMD-ACES/Health_Logs) on how to configure a Google sheet to programmatically allow the insertion of a new line to the sheet

## Google Sheet Requirements/Format for each row:
**For column names, please follow the example in the next section**

Identifier:
* Current Date and Time

Proxmox Host Information:
* Host: RAM available in MB
* Host: Disk space available in MB
* Host: Average system load for the past 15 min
* Host: Network Traffic since last boot
  * Incoming Network Traffic on the UMD Network interface in KB (RX bytes)
  * Outgoing Network Traffic on the UMD Network interface in KB (TX bytes)
  * _Note: Report the network traffic in KB (take the number in bytes and divide it by 1024). If the number is less than 1, simply record it as 0._

For each container on the same row:
  * RAM available in MB
  * Disk space available in MB
  * System Load for the past 15 minutes
  * Network Traffic since container startup
    * Incoming Network Traffic on the eth0 network interface in KB (RX bytes)
    * Outgoing Network Traffic on the eth0 network interface in KB (TX bytes)
  * _Note: Report the network traffic in KB (take the number in bytes and divide it by 1024). If the number is less than 1, simply record it as 0._


## Example (Numbers are completely arbitrary):
| Host: RAM | Host: Disk | Host: Load | Host: Inc. Traffic | Host: Out. Traffic | CT101: RAM | CT101: Disk | CT101: Load | CT101: Inc. Traffic | CT101: Out. Traffic | CT102: RAM | CT102: Disk | CT102: Load | CT102: Inc. Traffic | CT102: Out. Traffic | (and so on) | 
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 100 | 1000 | 0.5 | 10000 | 2000 | 500 | 100 | 0.3 | 2000 | 40000 | 50 | 400 | 0.1 | 3000 | 1000 | |
| 200 | 2000 | 0.4 | 20000 | 3000 | 400 | 100 | 0.3 | 2000 | 40000 | 40 | 400 | 0.1 | 3000 | 1000 | |
| 300 | 3000 | 0.3 | 30000 | 4000 | 300 | 100 | 0.3 | 2000 | 40000 | 30 | 400 | 0.1 | 3000 | 1000 | |
| 400 | 4000 | 0.2 | 40000 | 5000 | 200 | 100 | 0.3 | 2000 | 40000 | 20 | 400 | 0.1 | 3000 | 1000 | |
| 500 | 5000 | 0.1 | 50000 | 7000 | 100 | 100 | 0.3 | 2000 | 40000 | 10 | 400 | 0.1 | 3000 | 1000 | |


