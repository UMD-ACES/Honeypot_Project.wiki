# Run a script on startup

## What you need
* Your script named "team_script"

## Commands to run for the first time
* `echo -e "#!/bin/sh -e\n\n" > /etc/rc.local`
* `chmod a+x /etc/rc.local`

## Commands to Run
* `echo -e "<path_to_script><team_script>" >> /etc/rc.local`
  * Replace path_to_script with the full path to your script (make sure to include "/" at the end)
* `chmod a+x <path_to_script><team_script>`
  * Replace path_to_script with the full path to your script (make sure to include "/" at the end)
  