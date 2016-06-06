Here is a configuration for nginx as a reverse proxy for _The Lounge_:

```
map $http_upgrade $connection_upgrade {
	default upgrade;
	'' close;
}

upstream thelounge {
	server localhost:9000;
}

server {
	listen 80 default_server;
	listen [::]:80 default_server;

	server_name yourdomain.net www.yourdomain.net;

	return 301 https://$server_name$request_uri;
}

server {
	listen 443 ssl default_server;
	listen [::]:443 ssl default_server;

	ssl_certificate     /etc/nginx/cert/yourdomain.net.crt;
	ssl_certificate_key /etc/nginx/cert/yourdomain.net.key;

	ssl_session_cache shared:SSL:4m;
	ssl_session_timeout 60m;

	ssl_prefer_server_ciphers on;
	ssl_ciphers ECDH+AESGCM:ECDH+AES256:ECDH+AES128:DH+3DES:!ADH:!AECDH:!MD5;

	ssl_dhparam /etc/nginx/cert/dhparam.pem;

	root /var/www/html;

	index index.html index.htm index.nginx-debian.html;

	server_name yourdomain.net www.yourdomain.net;

	location / {
		try_files $uri $uri/ =404;
	}

	location /irc/ {
		proxy_pass http://thelounge/;
		proxy_http_version 1.1;
		proxy_set_header Upgrade $http_upgrade;
		proxy_set_header Connection $connection_upgrade;
	}
}
```

This makes _The Lounge_ available under https://yourdomain.net/irc/, redirecting any http requests to https.

Prerequisites:
* SSL certificate (concatenated with all necessary intermediate certificates) in `/etc/nginx/cert/yourdomain.net.crt`
* Private key for the above cert in `/etc/nginx/cert/yourdomain.net.key`
* Diffie Hellman parameters in `/etc/nginx/cert/dhparam.pem`
* All of those files must be readable by nginx
* Your installation of _The Lounge_ must be configured to bind to host `127.0.0.1`, port `9000`

