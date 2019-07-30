# Snoopy Logger

## Definitions

*CTID*: Container ID

## Installation

Download, configure and install Snoopy Logger
- `pct exec <CTID> -- apt-get update`
- `pct exec <CTID> -- apt-get install -y git build-essential autoconf libtool-bin socat`  
- `pct exec <CTID> -- bash -c "cd /root/ && git clone https://github.com/a2o/snoopy.git"`  
- `pct exec <CTID> -- bash -c "cd /root/snoopy/ && git submodule init && git submodule update && ./bootstrap.sh"`  
To make changes to the build process of Snoopy Logger, see section 3.3 of the [Snoopy install manual](https://github.com/a2o/snoopy/blob/master/doc/INSTALL.md).
- `pct exec <CTID> -- bash -c "cd /root/snoopy/ && ./configure && make && make install && make enable"`  
  
Restart the container:
1. `pct stop <CTID>`  
1. `pct unmount <CTID>` 
1. `pct start <CTID>`  
1. `pct mount <CTID>`  

## Configuration

To configure Snoopy Logger after installation, check out **/etc/snoopy.ini** inside the container.
In this configuration file, the following can be modified:
- Log Message Format
- Filter Chain
- Output
- Error Logging
- Syslog Ident
- Syslog Level

The configuration file is very detailed and includes a few examples.

## Running Snoopy

Snoopy should automatically be running.

## Exfiltrating data collected

Since attackers acting as root on the honeypot can delete log files, it is important to constantly exfiltrate auth.log since this is where Snoopy Logger writes its output.
* The `tail` command allows one to constantly monitor a file for new content. Be wary of which follow option to choose.
