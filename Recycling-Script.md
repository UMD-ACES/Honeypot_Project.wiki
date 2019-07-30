# Recycling Script

## Objective

Resetting the honeypot to a clean state after a compromise

## Expectations

Destroying and re-creating the honeypot while taking into consideration all of the other components of the Honeypot Architecture

## Resources

* [pct man pages](https://pve.proxmox.com/pve-docs/pct.1.html)

## Necessary baseline items:

* Destroying and re-creating the container
* Re-configure the container's network interfaces
* Re-institute safeguards for the container
* Re-install/start Data Collection
* Reset the recycling script
* Continue monitoring the status of the honeypot (Health Logs)
* Place honey or other type of files and/or software inside the honeypot
