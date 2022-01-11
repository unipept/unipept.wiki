This guide describes how we set up a new virtual machine that's responsible for equally balancing the load of multiple API-servers. We decided to use Nginx and configure it to act as a proper load balancer.

# Specs for the load balancer VM
* CPU: 2 cores
* RAM: 4GiB
* Storage: 60GiB

# Ubuntu 20.04 LTS
We chose to use Ubuntu 20.04 LTS as the operating system for our virtual machine. When installing the new VM through the VMWare Sphere Client, simply select Ubuntu 20.04 and we are done.

# Installing Nginx
In order to install nginx, simply run the following commands in the terminal:

```bash
sudo apt update
sudo apt install nginx
```

After the installation is complete, start the web server by running `sudo service nginx start`.

# Configuring Nginx as a load balancer
After successful installation of Nginx, we need to properly configure it so that it acts as a load balancer. Therefor, create a new file `load-balancer` (`/etc/nginx/conf.d/load-balancer.conf`) which contains the information required for nginx to act as load balancer:

```
# This directive contains the servers to which the traffic should be balanced.
# Each of these servers is thus capable of fulfilling the performed API requests.
upstream backend {
	least_conn;

	server mycroft.ugent.be max_fails=1 fail_timeout=90s;
	server rick.ugent.be max_fails=1 fail_timeout=90s;
}

# All traffic to port 80 is accepted by this server and passed to the upstream.
server {
	listen 80;

	location / {
		proxy_pass http://backend;
	}
}


server {
	listen 443 ssl http2;
	server_name unipeptapi.ugent.be;
	ssl_certificate /etc/letsencrypt/live/unipeptapi.ugent.be/fullchain.pem;
	ssl_certificate_key /etc/letsencrypt/live/unipeptapi.ugent.be/privkey.pem;
	ssl_protocols TLSv1 TLSv1.1 TLSv1.2;

	location / {
		proxy_pass http://backend;
	}
}
```

After this file has been saved, restart the server by running `sudo service nginx restart`.

We chose the `least_conn` load balancing method which directs new requests to the server with the least active connections at that time. We decided to chose this method since some requests can take a very long time to execute (more than 30 seconds if advanced missed cleavage handling is enabled). It could happen that all of these "hard" requests are directed to the same server, causing congestion on this one, while all "easy" requests are directed to the other one. This problem is alleviated by choosing for the `least_conn` method (in comparison to `round_robin`).

Unipept provides 2 different API servers at this point in time, but we can easily add more servers by adding their connection details to the `backend` directive in the configuration file above.

If we decide to update the underlying Unipept database of the API servers, we can easily do this without causing any downtime. We can direct all traffic to server A while server B is being upgraded. Once server B is up-to-date, we redirect all traffic to B and update server A.