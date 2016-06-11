This makes _The Lounge_ available under https://yourdomain.net/irc/.  
Your installation of _The Lounge_ must be configured to bind to host `127.0.0.1`, port `9000`

You must also enable `reverseProxy` option to use the correct header passed from the front end server using the `X-Forwarded-For` header.

## nginx

Here is a configuration for nginx as a reverse proxy for _The Lounge_:

```nginx
location /irc/ {
	proxy_pass http://localhost:9000/;
	proxy_http_version 1.1;
	proxy_set_header Connection "upgrade";
	proxy_set_header Upgrade $http_upgrade;
	proxy_set_header X-Forwarded-For $remote_addr;
}
```

## Apache

```apache
RewriteEngine On
RewriteCond %{REQUEST_URI}  ^/irc/socket.io        [NC]
RewriteCond %{QUERY_STRING} transport=websocket    [NC]
RewriteRule /(.*)           ws://localhost:9000/$1 [P,L]

ProxyVia On
ProxyRequests Off
ProxyPass /irc/ http://localhost:9000/
ProxyPassReverse /irc/ http://localhost:9000/
ProxyPreserveHost on
```

## Caddy
```
proxy /irc/ http://localhost:9000 {
	proxy_header X-Forwarded-For {remote}
	without /irc/
	websocket
}
```