This guide contains some instructions that are applicable for the installation of Unipept servers. You can always go back and check the different instructions in this file on how to configure specific parts of each server.

# Installing TailScale
Every Unipept machine is registered in a shared TailNet which allows us to access these machines without the need for an additional VPN-connection to the datacenter. Using TailScale, we can also better monitor the different servers and make sure that they are all healthy.

In order to install TailScale on a Ubuntu machine, follow [this guide](https://tailscale.com/download/linux). Once you're asked to sign in, select GitHub as the authentication provider and go for "multi-user tailnet".

# Configuring SSH
## Change port to 4840
Every Unipept machine is configured such that it is accessible over SSH at port 4840 (instead of the default 22). Update the default SSH config by opening the file `/etc/ssh/sshd_config`, uncomment the line that starts with `Port` and set it to `4840`. Restart SSH by executing `sudo systemctl restart ssh`.

## Add public key of Unipept members to SSH config
In order for us to easily access a Unipept server, we are going to add the public key of each Unipept member to the `authorized_keys` file of the SSH config:

* Open `~/.ssh/authorized_keys` in a text editor: `sudo nano ~/.ssh/authorized_keys`. 
* Add a line with the public key of each user that is allowed to access this server.
* Save and close the file. Restart SSH: `sudo systemctl restart ssh`.

## Disable remote password login
Once the public key of all users that are allowed to access the Unipept server has been added, we need to disable remote password login in order to keep our server safe:

* Open `/etc/ssh/sshd_config` and make changes in the file such that the following options are set:
```
PasswordAuthentication no
ChallengeResponseAuthentication no
UsePAM no
```
* Restart SSH: `sudo systemctl restart ssh`.