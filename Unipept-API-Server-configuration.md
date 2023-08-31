This document serves as a guide for setting up a Unipept API server from scratch. All the steps and configurations in this guide have been tested on a machine running Ubuntu 22.04. All of Unipept's API VM's have more-or-less the same disk layout:

* **OS-partition** mounted on `/`: typically a small partition of around 32GiB that keeps track of the OS and some configuration files. This partition can easily be snapshotted for backups since it does not hold the data required for the Unipept API itself.
* **Data-partition** mounted on `/mnt/data`: a big partition of 4TiB that is meant to keep track of the MySQL-database files themselves.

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

# Installing MariaDB and preparing for the Unipept Database
**1. Install MariaDB Server**

Follow [this guide](https://www.digitalocean.com/community/tutorials/how-to-install-mariadb-on-ubuntu-22-04) by DigitalOcean on how to install MariaDB server on a machine running Ubuntu. Make sure to use the username `root` for the MySQL root user and run through the `mysql_secure_installation` script such that the server is only accessible from the localhost and that anonymous access is disabled.

**2. Move database files to data partition**

Since MySQL will use the small OS-partition to store the database files by default and Unipept requires a lot of storage space, we have to point MySQL to a folder on the big data partition where it should store the database files instead.

* First, stop MySQL to ensure data integrity: `sudo systemctl stop mysql`.
* Copy the data files that MySQL has already generated so far: `sudo rsync -av /var/lib/mysql /mnt/data`.
* Rename the old data directory such that the files can be reset in case something goes wrong further down the line: `sudo mv /var/lib/mysql /var/lib/mysql.bak`.
* Update the MySQL server configuration such that it points to the new data directory location: `sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
` and update the property `datadir` to `datadir=/mnt/data/mysql`.
* Configure AppArmor such that it allows MySQL to access the new directory: `sudo nano /etc/apparmor.d/tunables/alias` and update the following alias rule: 
```
alias /var/lib/mysql/ -> /mnt/data/mysql/,
```
* Restart apparmor: `sudo systemctl restart apparmor`.
* Now, we also need to restart MySQL but due to some issues with checks in MySQL's startup script, we have to make some more adjustments. Follow [this step](https://www.digitalocean.com/community/tutorials/how-to-move-a-mysql-data-directory-to-a-new-location-on-ubuntu-20-04#step-4-restarting-mysql) in the DigitalOcean guide on how to overcome this problem.
* Finally, restart MySQL: `sudo systemctl restart mysql`.

**3. Change MySQL temporary storage directory**

While loading and inserting all of the Unipept data into the MySQL database, MySQL will also produce a lot of temporary files that need enough space. Since, by default, the `/tmp` folder is used that is part of the small OS-partition of the VM, MySQL will crash. During this step, we will create a new temporary directory on the big data partition for MySQL and configure MySQL such that it uses this folder for temporary files:

* First, stop MySQL: `sudo systemctl stop mysql`.
* Create a new directory that can be used for the temporary files in `/mnt/data`: `sudo mkdir -p /mnt/data/tmp`.
* Change ownership of this directory to the mysql user: `sudo chown mysql:mysql /mnt/data/tmp`.
* Allow MySQL to access this directory in AppArmor: `sudo nano -c /etc/apparmor.d/usr.sbin.mysqld` and add these lines such that they are inside of the `/usr/sbin/mysqld {`-block:
```
# Allow custom temp file
  /mnt/data/tmp r,
  /mnt/data/tmp/** rw,
```
* Restart AppArmor to make sure the changes are in effect: `sudo systemctl restart apparmor`.
* Now, update MySQL's config file such that it points to the new temp directory: `sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf` and update the following line:
```
tmpdir          = /mnt/data/tmp
```
* Restart MySQL: `sudo systemctl start mysql`.

**4. Optimize MySQL settings for Unipept**

Finally, we are going to update some more of the default MySQL server settings such that they are optimal for Unipept's use case:

* Edit the server config file: `/etc/mysql/mysql.conf.d/mysqld.cnf`
* Paste these lines in the config file and save:
```INI
innodb_buffer_pool_size  = 160G
innodb_buffer_pool_instances = 6
innodb_file_per_table
innodb_read_io_threads  = 64
innodb_write_io_threads = 64
```
* Restart MySQL: `sudo systemctl restart mysql`

# Setting up Passenger and Apache2 for the Unipept API
The next big step in setting up a new Unipept API server consists of installing the Apache2 web server software and Passenger. Passenger is a server application that runs on top of Apache2 and takes care of executing Ruby-on-Rails projects.

**1. Install Apache2 and Passenger**

* In order to install Apache2, run `sudo apt install apache2`. After this command completes, check that Apache2 is running by opening the server's IP-address in a web browser (for example: patty.ugent.be).
* Then, install Passenger by following the instructions in [this guide](https://www.phusionpassenger.com/docs/advanced_guides/install_and_upgrade/standalone/install/oss/jammy.html).
* Install the Passenger module for Apache2: `passenger-install-apache2-module`.
* Install some Apache2 extensions that are required later on:
    * `sudo a2enmod headers`
    * `sudo a2enmod expires`
* Restart Apache2: `sudo systemctl restart apache2`

**2. Install RVM (Ruby Version Manager)**

* Before we can deploy the Unipept API, we need to install Ruby and Rails. RVM is a little utility that helps us to install different versions of Ruby at the same time and easily keep them up-to-date. Follow the instructions [here](https://rvm.io/rvm/install) to install and set-up RVM on your system. Do not use the Ubuntu-specific packages, but rather follow the guide for general Linux-based systems.
* Once RVM is properly installed, install Ruby 3.1.2 (or whatever Ruby version is specified by Unipept) by running `rvm install ruby-3.1.2`.
* Install some extra dependencies required by Unipept: 
    * `sudo apt-get install libmysqlclient-dev`

**3. Deploy the Unipept API**

We are going to use Capistrano to deploy the Unipept API package on the remote server:
* Open the Unipept API repository on your local machine in a terminal.
* Deploy the code to the new API-server by running `cap prod deploy server=patty.ugent.be`. Replace `patty.ugent.be` with the server address to which you want to deploy the latest version of the Unipept API.

**4. Configure Passenger**

* Open the Apache2 config file for the Unipept virtual host: `sudo nano /etc/apache2/sites-enabled/000-default.conf` and edit it such that it looks like this example config:

```ApacheConf
<VirtualHost *:80>
        # The ServerName directive sets the request scheme, hostname and port that
        # the server uses to identify itself. This is used when creating
        # redirection URLs. In the context of virtual hosts, the ServerName
        # specifies what hostname must appear in the request's Host: header to
        # match this virtual host. For the default virtual host (this file) this
        # value is not decisive as it is used as a last resort host regardless.
        # However, you must set it for any further virtual host explicitly.
        #ServerName www.example.com

        ServerName patty.ugent.be

        ServerAdmin unipept@ugent.be
        DocumentRoot /home/unipept/rails/current/public

        PassengerMaxPoolSize 20
        PassengerMinInstances 10
        PassengerPreStart http://patty.ugent.be

        Protocols h2 http/1.1

        <Directory /home/unipept/rails/current/public>
            Options +ExecCGI +FollowSymLinks -MultiViews
            AddHandler cgi-script .cgi
            AllowOverride all
            Require all granted
            Allow from all
        </Directory>

        # production only
        # The Expires* directives requires the Apache module `mod_expires` to be enabled.
        <Location ~ "/assets/[^w].*">
            # Use of ETag is discouraged when Last-Modified is present
            Header unset ETag
            FileETag None
            # RFC says only cache for 1 year
            ExpiresActive On
            ExpiresDefault "access plus 1 year"
        </Location>


        ErrorLog ${APACHE_LOG_DIR}/error.log

        # Possible values include: debug, info, notice, warn, error, crit,
        # alert, emerg.
        LogLevel warn

        CustomLog ${APACHE_LOG_DIR}/access.log combined

        # For most configuration files from conf-available/, which are
        # enabled or disabled at a global level, it is possible to
        # include a line for only one particular virtual host. For example the
        # following line enables the CGI configuration for this host only
        # after it has been globally disabled with "a2disconf".
        #Include conf-available/serve-cgi-bin.conf
</VirtualHost>
```

* Save the file, close the editor and restart apache2: `sudo systemctl restart apache2`.
* Make sure that the correct permissions are set for the home directory: `chmod -R +x ~`.

# Known issues / problems

**Issues with different versions of strscan**

Sometimes a different version of the default gem `strscan` is installed on the system, which causes Passenger to crash on startup. In order to resolve this issue, go to the project folder (`cd ~/rails/current`) and run `gem install strscan -v 3.0.4`.