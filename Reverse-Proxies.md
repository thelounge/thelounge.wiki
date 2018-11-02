Your installation of _The Lounge_ must be configured to bind to host `127.0.0.1`, port `9000`

You must also enable `reverseProxy` option to use the correct header passed from the front end server using the `X-Forwarded-For` header.

## nginx

This makes _The Lounge_ available under https://yourdomain.net/irc/:

```nginx
location ^~ /irc/ {
	proxy_pass http://127.0.0.1:9000/;
	proxy_http_version 1.1;
	proxy_set_header Connection "upgrade";
	proxy_set_header Upgrade $http_upgrade;
	proxy_set_header X-Forwarded-For $remote_addr;

	# by default nginx times out connections in one minute
	proxy_read_timeout 1d;
}
```

If you don't have GZIP compression already configured in nginx, add this configuration to compress proxied files:
```nginx
gzip on;
gzip_vary on;
gzip_proxied any;
gzip_comp_level 5;
gzip_min_length 1000;
gzip_types application/javascript image/svg+xml text/css text/plain;
```

## Apache

First, enable the necessary modules `a2enmod rewrite`, `a2enmod proxy`, `a2enmod proxy_http` and `a2enmod proxy_wstunnel`.

This makes _The Lounge_ available under https://yourdomain.net/irc/:

```apache
RewriteEngine On
RewriteRule ^/irc$ /irc/ [R]
RewriteCond %{REQUEST_URI}  ^/irc/socket.io        [NC]
RewriteCond %{QUERY_STRING} transport=websocket    [NC]
RewriteRule /irc/(.*)           ws://127.0.0.1:9000/$1 [P,L]

ProxyVia On
ProxyRequests Off
ProxyPass /irc/ http://127.0.0.1:9000/
ProxyPassReverse /irc/ http://127.0.0.1:9000/

# by default apache times out connections in one minute
ProxyTimeout 86400
```

This makes _The Lounge_ available under https://thelounge.yourdomain.net/:

```apache
RewriteEngine On
RewriteCond %{REQUEST_URI}  ^/socket.io        [NC]
RewriteCond %{QUERY_STRING} transport=websocket    [NC]
RewriteRule (.*)           ws://127.0.0.1:9000/$1 [P,L]

ProxyVia On
ProxyRequests Off
ProxyPass / http://127.0.0.1:9000/
ProxyPassReverse / http://127.0.0.1:9000/

# by default apache times out connections in one minute
ProxyTimeout 86400
```

## Caddy
This makes _The Lounge_ available under https://yourdomain.net/irc/:
```
proxy /irc/ http://127.0.0.1:9000 {
	header_upstream X-Forwarded-For {remote}
	without /irc/
	websocket
}
```

## Haproxy
This makes _The Lounge_ available under https://thelounge.yourdomain.net/:
```
frontend  main
    bind *:1000
    acl thelounge_site   hdr(host)  thelounge.yourdomain.net
    use_backend thelounge       if thelounge_site

backend thelounge
    server      thelounge 127.0.0.1:9000
```

## Cloudflare
Following [page rules](https://support.cloudflare.com/hc/en-us/articles/218411427) need to be set if you wish to use Cloudflare for The Lounge:

* `Rocket Loader` set to `Off`
* `Disable Apps`

## HTTPS with Redbird and LetsEncypt

Lounge has 2 problems with HTTPS. 
1) Lounge wont redirect http to https, mydomain.com will result "not found" page.
2) Lounge cant change certs when they expire, requires reboot to accept new certs.

Redbird fixes those problems. Your host must listen HTTP port(80) and HTTPS port(443). If you use home router, you need to open and foward to your lounge machine. On linux, first 1024 ports require root privileges to open. Good practice is to foward port 80 to 8080 and 443 to 8443. Run lounge HTTPS disabled, on port 9000. Test if it runs correctly on LAN.

Install redbird.
```
npm install redbird
```
make a proxy.js file 

```
var redbird = require('redbird')({
    port: 8080, // Port to listen HTTP connections
    letsencrypt: {
        path: __dirname + '/certs/', //certs will be saved, updated and archived there
        port: 9999 // Port for letsencrypt challenges, use if default port 3000 is not available
    },
    ssl: {
		port: 8443, //Port to listen HTTPS connections
		redirectPort : 443,// required to redirect https://mydomain.com instead of https://mydomain.com:8443
	}

});

redbird.register('domain.com', 'http://192.168.1.2:9000', {
    // Use LAN ip address, 127.0.0.1 can be invalid address
    ssl: {
        letsencrypt: {
            email: 'mail@domain.com', // must be a host with MX record, good to use valid email address
            production: true, // WARNING: Only use very first time running redbird and on production
        }      
    }
});

```
run it with 'node proxy.js'
If all went well, you can see lounge when you type domain.com on browser.

If you got some problems, change 'production: false' when you do next test. Certs are cached and it should use generated certs on next runs, but if it fails to generate correct certs, you need to use 'production: true' to generate them. If you got some invalid certs, there should be certs directory where you run the 'node proxy.js' script and inside you should delete your domain certs AND certs in archive directory. After that, redbird should generate new certs. 

## Microsoft IIS with URL Rewrite
Create a virtual directory in IIS called `irc`. Within that virtual directory, create a web.config file with the following content:

```
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <system.webServer>
        <directoryBrowse enabled="false" />
        <rewrite>
            <rules>
                <rule name="IRC Inbound Rule" stopProcessing="true">
                    <match url="(.*)" />
                    <action type="Rewrite" url="http://127.0.0.1:9000/{R:1}" />
                </rule>
            </rules>
        </rewrite>
    </system.webServer>
</configuration>
```
You can access The Lounge via http://yourdomain.net/irc/.
