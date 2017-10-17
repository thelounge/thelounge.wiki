This makes _The Lounge_ available under https://yourdomain.net/irc/.  
Your installation of _The Lounge_ must be configured to bind to host `127.0.0.1`, port `9000`

You must also enable `reverseProxy` option to use the correct header passed from the front end server using the `X-Forwarded-For` header.

## nginx

Here is a configuration for nginx as a reverse proxy for _The Lounge_:

```nginx
location /irc/ {
	proxy_pass http://127.0.0.1:9000/;
	proxy_http_version 1.1;
	proxy_set_header Connection "upgrade";
	proxy_set_header Upgrade $http_upgrade;
	proxy_set_header X-Forwarded-For $remote_addr;

	# by default nginx times out connections in one minute
	proxy_read_timeout 1d;
}
```

## Apache

Enable the necessary modules `a2enmod rewrite`, `a2enmod proxy` and `a2enmod proxy_wstunnel`

```apache
RewriteEngine On
RewriteCond %{REQUEST_URI}  ^/irc/socket.io        [NC]
RewriteCond %{QUERY_STRING} transport=websocket    [NC]
RewriteRule /irc/(.*)           ws://127.0.0.1:9000/$1 [P,L]

ProxyVia On
ProxyRequests Off
ProxyPass /irc/ http://127.0.0.1:9000/
ProxyPassReverse /irc/ http://127.0.0.1:9000/
ProxyPreserveHost on

# by default apache times out connections in one minute
ProxyTimeout 86400
```

## Caddy
```
proxy /irc/ http://127.0.0.1:9000 {
	header_upstream X-Forwarded-For {remote}
	without /irc/
	websocket
}
```

## Haproxy
This makes _The Lounge_ available under https://thelounge.yourdomain.net.
```
frontend  main
    bind *:1000
    acl thelounge_site   hdr(host)  thelounge.yourdomain.net
    use_backend thelounge       if thelounge_site

backend thelounge
    server      thelounge 127.0.0.1:9000
```

## Cloudflare
Following page rules need to be added if you wish to use Cloudflare DNS for The Lounge:
```
Rocket Loader = off
Browser Cache TTL = 4 hours
Disable Apps
```