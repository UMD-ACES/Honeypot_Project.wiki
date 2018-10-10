## Please follow the following instructions:

* Run `cd /root/`
* Run `git clone https://github.com/UMD-ACES/Honeypot_Architecture`
* Run `cd /root/MITM/`
* Run `git pull origin master`
  * If you run into an issue that says: "your local changes will be overwritten by merge", then follow the following instructions:
  * Run `git status`
  * Add all the files that have been modified using `git add <file>` (you may need to specify the directory to the file
  * Run `git commit`, type in "Modifications" and save and exit the file
  * Run `git pull origin master` and it should work.
  * If you have an issue that says you have a conflict in one or more files. You will need to resolve the conflicts by editing the files. Make sure all of the MITM code is there by looking into the [MITM repository](https://github.com/UMD-ACES/MITM)
  * Add all the conflicting files using `git add <file>`
  * Finally, run `git commit` and save and exit the file
* Follow the instructions located [here](https://github.com/UMD-ACES/Honeypot_Architecture/wiki/Run-scripts-on-Startup) to setup the firewall rules to run automatically on startup
  * Firewall script is located in `/root/Honeypot_Architecture/firewall/firewall_rules.sh`
* Reboot your system using `reboot`
* Follow the instructions [here](https://github.com/UMD-ACES/Honeypot_Architecture/wiki/Setup-a-honeypot) to setup networking again. **Instructions have changed**
  * These instructions must be executed every time you or a team member reboots the Proxmox Host.

## New Info
More info on firewall rules is located [here](https://github.com/UMD-ACES/Honeypot_Architecture/wiki/Firewall)