This document serves as a guide for setting up a Unipept API server from scratch. All the steps and configurations in this guide have been tested on a machine running Ubuntu 22.04. All of Unipept's API VM's have more-or-less the same disk layout:

* **OS-partition** mounted on `/`: typically a small partition of around 32GiB that keeps track of the OS and some configuration files. This partition can easily be snapshotted for backups since it does not hold the data required for the Unipept API itself.
* **Data-partition** mounted on `/mnt/data`: a big partition of 4TiB that is meant to keep track of the Unipept database files.

In order to properly configure the API VMs, you should checkout the information and steps below. Please also refer to the information described in [this guide](General-server-configuration) for some general tips and tricks for setting up a new Unipept server.

# Format and mount data partition
First, we have to make sure that the big data partition that can be used by MySQL is formatted and mounted in the appropriate location.

* Run `lsblk` in a terminal to check which disk devices are available and keep track of the name of the disk with 4TiB of storage space. This is typically `/dev/sdb` or something similar.
* Format this disk with the `ext4` file system: `sudo mkfs -t ext4 /dev/sdb`.
* Make a new folder that can be used as the mountpoint of the data partition in the next step: `sudo mkdir -p /mnt/data`.
* Mount this disk by adding a new entry to the `/etc/fstab` file: `sudo nano -c /etc/fstab`. This entry typically looks like this: 
```
/dev/sdb /mnt/data ext4 defaults 0 1
```
* Remount all disks: `sudo mount -a`.

# Setup logrotate
The API-servers require the `logrotate` utility in order to keep the size of the logs under control and automatically archive old logs every night.

**Install logrotate from apt**
```sh
sudo apt install logrotate
```

**Create a new configuration for logrotate**

Run `sudo nano -c /etc/logrotate.d/unipept-api` and add the following contents to this file:

```
/var/log/unipept-api/api.log /var/log/unipept-api/api_error.log {
    daily
    rotate 30
    compress
    missingok
    notifempty
    copytruncate
}
```

**Check the logrotate timer in systemd**

Check that a logrotate timer has been made that automatically triggers at midnight. 
This timer lives in `/lib/systemd/system/logrotate.timer`  and `/lib/systemd/system/logrotate.service`. 
These are normally installed on the system by default.

That's it! The server is fully configured and ready to start running an instance of the Unipept API server.

# Install Rust and Cargo
Most Unipept tools require Rust and Cargo to be installed.
Follow the [official installation guide](https://doc.rust-lang.org/cargo/getting-started/installation.html) for Ubuntu in order to set these up on the servers.