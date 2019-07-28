# SSH


## SSH non interactive mode

Ability to run any number of actions (e.g. `echo hello > temp; wget google.com; rm temp`) per successful login

## SSH Server Configuration

One can configure the SSH server by editing the **/etc/ssh/sshd_config** file.
* ***Be aware*** *of which sshd_config is being accessed/modified (Proxmox Host vs. Honeypots)*