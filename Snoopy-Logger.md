# Snoopy Logger

## Definitions

***CTID***: Container ID

## Installation

pct exec <CTID> -- apt-get install -y git build-essential autoconf libtool-bin socat  
pct exec <CTID> -- bash -c "cd /root/ && git clone https://github.com/a2o/snoopy.git"  
pct exec <CTID> -- bash -c "cd /root/snoopy/ && git submodule init && git submodule update && ./bootstrap.sh"  
pct exec <CTID> -- bash -c "cd /root/snoopy/ && ./configure && make && make install && make enable"  
  
pct stop <CTID>  
pct unmount <CTID>  
pct start <CTID>  
pct mount <CTID>  