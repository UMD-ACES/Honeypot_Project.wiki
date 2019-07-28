# Snoopy Logger

## Definitions

*CTID*: Container ID

## Installation

Download, install and configure Snoopy Logger:
1. pct exec *CTID* -- apt-get install -y git build-essential autoconf libtool-bin socat  
1. pct exec *CTID* -- bash -c "cd /root/ && git clone https://github.com/a2o/snoopy.git"  
1. pct exec *CTID* -- bash -c "cd /root/snoopy/ && git submodule init && git submodule update && ./bootstrap.sh"  
1. pct exec *CTID* -- bash -c "cd /root/snoopy/ && ./configure && make && make install && make enable"  
  
Restart the container
1. pct stop *CTID*  
1. pct unmount *CTID* 
1. pct start *CTID*  
1. pct mount *CTID*  