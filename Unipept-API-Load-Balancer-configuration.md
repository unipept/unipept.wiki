Since Unipept has multiple API-servers that are handling client's requests, we have set up a separate load balancer that spreads all requests that it receives over the different servers. HAProxy is a software package that is handling all of this for us and the full configuration of this load balancer can be found in this document.

# HAProxy configuration
The configuration file for HAProxy can be found in `/etc/haproxy/haproxy.cfg` and looks like this. An explanation for each of the different non-standard configuration options is provided in comments in this file.

```HAProxy
global
	log /dev/log	local0
	log /dev/log	local1 notice
	chroot /var/lib/haproxy
	stats socket /run/haproxy/admin.sock mode 660 level admin
	stats timeout 30s
	user haproxy
	group haproxy
	daemon

	# Default SSL material locations
	ca-base /etc/ssl/certs
	crt-base /etc/ssl/private

	# See: https://ssl-config.mozilla.org/#server=haproxy&server-version=2.0.3&config=intermediate
        ssl-default-bind-ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384
        ssl-default-bind-ciphersuites TLS_AES_128_GCM_SHA256:TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256
        ssl-default-bind-options ssl-min-ver TLSv1.2 no-tls-tickets

# These values are defaults that are taken over by all frontend and backend sections below. These can 
# still be overriden if they are specified again in one of the frontend and backend blocks.
defaults
	log	global
	mode	http
	option	httplog
	option	dontlognull
        # The time that HAProxy waits for a TCP connection to the backend to be established.
        timeout connect 5s
        # This setting measures inactivity during a period that we expect the client to be speaking.
        timeout client  5s
        # This setting measures inactivity during a period that we expect the backend server to be 
        # speaking.
        timeout server  1800s
	errorfile 400 /etc/haproxy/errors/400.http
	errorfile 403 /etc/haproxy/errors/403.http
	errorfile 408 /etc/haproxy/errors/408.http
	errorfile 500 /etc/haproxy/errors/500.http
	errorfile 502 /etc/haproxy/errors/502.http
	errorfile 503 /etc/haproxy/errors/503.http
	errorfile 504 /etc/haproxy/errors/504.http

frontend stats
	mode http
	bind *:8084
	stats enable
	stats uri /stats
	stats refresh 10s
	stats admin if LOCALHOST

frontend handlers
	mode http
        # Allow HAProxy to load balance normal HTTP-requests
	bind *:80
        # Allow HAProxy to load balance secure HTTPS-requests
        # HTTP2 is enabled and is preferred (alpn indicates that HTTP2 is preferred over HTTP1.1)
	bind *:443 ssl crt /etc/ssl/unipeptapi.ugent.be/unipeptapi.ugent.be.pem alpn h2,http1.1
        # Keep track of the last 100k HTTP-requests and from which ipv6 address they originated.
        # The records in this table are automatically removed after 120s (expire 120s)
        # By setting http_req_rate(60s) we are telling HAProxy to count the amount of requests made by
        # each IP-address in the last 60s.
	stick-table type ipv6 size 100k expire 120s store http_req_rate(60s)
        # Sticky counter in which the sticky table requests are stored
	http-request track-sc0 src

	# Allow 5000 requests per minute from a client. If more requests are mode, respond with a status
        # 429 (Too Many Requests) error.
	# http-request deny deny_status 429 if { sc_http_req_rate(0) gt 5000 }

        # Automatically redirect traffic to https if it came from http. This is disabled for the API 
        # for performance reasons since some clients don't want to use HTTPS
	# redirect scheme https code 301 if !{ ssl_fc }

	acl letsencrypt-acl path_beg /.well-known/acme-challenge/
	use_backend letsencrypt if letsencrypt-acl

        # Redirect all traffic from clients to the handlers in the "handlers" backend
	default_backend handlers

backend letsencrypt
	server letsencrypt 127.0.0.1:8888

backend handlers
        # GZIP responses from the backend servers before sending them to clients.
	filter compression
	compression algo gzip
        # Always send new requests to the backend handler that is currently handling the least amount 
        # of connections.
	balance leastconn
	mode http
        # Check if a backend server is still healthy by periodically contacting a specific endpoint.
	option httpchk
        # The metadata endpoint does use the database and is very lightweight, making it an ideal 
        # candidate to use for the HTTP check method. This way we check if both apache and mysql 
        # are still functioning on the handler.
	http-check send meth GET uri /private_api/metadata.json

        # List of the different backend servers that are available for handling Unipept API-requests.
	server node1 patty.ugent.be:80 check maxconn 100
	#server node2 rick.ugent.be:80 check maxconn 100
```

# Logging and monitoring server status
In order to check the amount of requests that are being made to the Unipept API, which endpoints are the most popular and how many server resources are being consumed, we have set up a system that automatically analyses and summarizes HAProxy logs and sends information to a data collection server.

