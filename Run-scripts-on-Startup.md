# Run multiple scripts on startup

## What you need
* Your script named "team_script"
  * This can be a custom script or the firewall rule script

## Commands to run only once
* `echo -e '#!/bin/sh -e\n\n' > /etc/rc.local`
* `chmod a+x /etc/rc.local`

## Commands to run for each script
* `echo -e '<path_to_script><team_script>\n\n' >> /etc/rc.local`
  * Replace path_to_script with the full path to your script (make sure to include "/" at the end)
* `chmod a+x <path_to_script><team_script>`
  * Replace path_to_script with the full path to your script (make sure to include "/" at the end)
  