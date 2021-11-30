This guide describes how we set up a new virtual machine for the Unipept web application. This VM requires a specific set of tools that need to be installed in order to function. We will go over all of these tools in this guide and describe how each of them can easily be installed. Note that this VM is only responsible for handling the web application and none of the actual API requests to one of Unipept's services. No actual hard work is thus performed by this VM, the real work is handled by the API-servers.

## Specs for the web VM
* CPU: 2 cores
* RAM: 4GiB
* Storage: 100GiB

## Ubuntu 20.04 LTS
We chose to use Ubuntu 20.04 LTS as the operating system for our virtual machine. When installing the new VM through the VMWare Sphere Client, simply select Ubuntu 20.04 and we are done. 

## Ruby
Install Ruby using the Ruby Version Manager (RVM). Follow [this guide](https://rvm.io/rvm/install) in order to install the most recent version. We chose to use Ruby 2.7.1 as this is the most recent version that's supported by our application.

## Capistrano
Capistrano only requires RVM to be installed and SSH to be properly configured in order to work. Please take care of the following caveats in when setting up Capistrano:

* Make sure that your public / private key-pair (of your local machine, from which you want to start the deployment) is accepted by the remote server by adding your public key to `~/.ssh/authorized_keys`.
* If, for some reason, Capistrano does not seem to cope well with the installation location of your RVM, you need to create a symbolic link. In my case, RVM was installed in `/usr/share/rvm/bin/rvm`, but it kept referring to `~/.rvm/bin/rvm`. In order to overcome this issue, perform this command: `ln -s /usr/share/rvm/bin/rvm ~/.rvm/bin/rvm`. It does not help to change the `default_env` settings in Capistrano and set the path manually.
* Make sure that all required gems can be installed without issues. For ImageMagick and Mysql, please perform the first two commands first:
    * `sudo apt-get install libmagickcore-dev`
    * `sudo apt-get install libmysqlclient-dev`

## Apache2
In order to serve the content that's deployed by Capistrano, we also need to install a webserver. Apache2 is one of the most popular web servers in the world and perfectly suites our needs. Simply run `sudo apt install apache2`. Proper configuration for Apache will follow further on in this guide.

## Passenger
Our VM also requires an application server that knows how to execute and run Ruby-on-Rails projects. Passenger is the go-to solution in this case and can easily be installed by following [this guide](https://www.phusionpassenger.com/library/install/apache/install/oss/xenial/).

## Configuration of Passenger and Apache2
Apache needs to know that Passenger is installed and needs to be configured in order to properly work. Follow the steps [here](https://www.phusionpassenger.com/library/config/apache/intro.html).

## MySQL
The Unipept web application requires some sample data to be present in a MySQL database. Since all of the different processing endpoints are also part of the deployed web application, this database requires all the tables from the complete web application to be present. Follow [these steps](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-20-04) to properly set up the MySQL-server. Make sure to set up a `unipept` user for MySQL.

Download the [database setup](https://github.com/unipept/make-database/blob/master/database/misc/structure_no_index.sql) file from our GitHub-repository and run `sudo mysql < structure_no_index.sql` to initialise the empty database. Now, we also need to insert the sample data into the database. Download [this file](https://github.com/unipept/make-database/blob/master/database/misc/sample_data.sql) and run `sudo mysql unipept < sample_data.sql`.

## Securing the connection with Let's Encrypt
Simply follow [this great guide](https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-20-04) by DigitalOcean and install Certbot to automatically obtain a proper Let's Encrypt certificate.