PlexConnect launches two services by default:
1. DNS - intercepts DNS requests from ATV, routes `trailers` requests to the WebServer and the rest to a real DNS (`ip_pms=` parameter in `Settings.cfg`). This service requires port 53 (by default)
2. WebServer - receives `trailers` requests from ATV and processes them. This service requires ports 80 and 443 (by default)

If you install PlexConnect in a device where another service is listening to any of these ports, PlexConnect will not start with the default parameters. One possible (and simple) solution is to install a docker version of PlexConnect (such as https://hub.docker.com/r/izzno/plexconnect/) so that you don't have port conflicts, but there are other options:
### Port 53
A DNS server is already running. You have two options:
1. If you don't need this DNS service, then disable it (in Ubuntu check [this](http://www.ubuntugeek.com/how-to-disable-dnsmasq-in-ubuntu-12-04precise.html) for specific information about dnsmasq and how to disable it)
2. If you need it, then parametrize it to route `trailers.apple.com` and `atv.plexconnect` to the IP where PlexConnect is listening, and disable PlexConnect's DNS service (using the `enable_dnsserver = False` parameter in `Settings.cfg`)

### Ports 80 and 443
If a program is already using port 80 (or ports 80 and 443) there are three options:
1. Disable it
2. Run it on different ports
3. Run PlexConnect's WebService on different ports (such as 81/444) and establish reverse proxy rules

To identify which programs are using these ports you need to open a command line and give one of these commands:
- Windows `netstat`
- Linux, OSX and NAS `lsof -i -P`

These are likely candidates:
- WWW Publishing Service (Windows 10)
- Web server, including Internet sharing (OSX, Windows, Linux, NAS)
- IIS (Windows)
- Web management UI (NAS)
- Apache
- Nginx
- Skype

Some of these programs can be disabled, others (such as NAS web UI's) can be parametrized to use different ports, but when Apache or Ngingx are used it's often necessary to establish reverse proxy rules.

Here is a nginx .conf file that you can adapt:
```
    server {
        listen 443 ssl;
        listen [::]:443 ssl;

        server_name trailers.apple.com;

        ssl_certificate /usr/local/plexconnect/etc/certificates/trailers.pem;
        ssl_certificate_key /usr/local/plexconnect/etc/certificates/trailers.key;

        location / {
            proxy_set_header        Host                $host;
            proxy_set_header        X-Real-IP           $remote_addr;
            proxy_set_header        X-Forwarded-For     $proxy_add_x_forwarded_for;
            proxy_set_header        X-Forwarded-Proto   $scheme;
            proxy_intercept_errors  on;
            proxy_http_version      1.1;

            proxy_pass https://192.168.1.170:444;

        }
    }

    server {
        listen 80;
        listen [::]:80;

        server_name trailers.apple.com;

        location / {
            proxy_set_header        Host                $host;
            proxy_set_header        X-Real-IP           $remote_addr;
            proxy_set_header        X-Forwarded-For     $proxy_add_x_forwarded_for;
            proxy_set_header        X-Forwarded-Proto   $scheme;
            proxy_intercept_errors  on;
            proxy_http_version      1.1;

            proxy_pass http://192.168.1.170:81;

        }
    }
```
Here are two apache vhost.conf files that you can adapt:
```
<IfModule !proxy_module>
LoadModule proxy_module modules/mod_proxy.so
</IfModule>
<IfModule !proxy_http_module>
LoadModule proxy_http_module modules/mod_proxy_http.so
</IfModule>

NameVirtualHost *:80

<VirtualHost *:80>
    ServerName trailers.apple.com
    ProxyPreserveHost On
    AllowEncodedSlashes NoDecode
    ProxyPass / http://192.168.1.170:81/ nocanon
    ProxyPassReverse / http://192.168.1.170:81/
</VirtualHost>
```
```
<IfModule !proxy_module>
LoadModule proxy_module modules/mod_proxy.so
</IfModule>
<IfModule !proxy_http_module>
LoadModule proxy_http_module modules/mod_proxy_http.so
</IfModule>

NameVirtualHost *:443

<VirtualHost *:443>
    ServerName trailers.apple.com
    SSLEngine On
    SSLProxyEngine On
    SSLCertificateFile /usr/local/plexconnect/etc/certificates/trailers.cer
    SSLCertificateKeyFile /usr/local/plexconnect/etc/certificates/trailers.key
    ProxyRequests Off
    ProxyPreserveHost On
    ProxyPass / https://192.168.1.170:444/
    ProxyPassReverse / https://192.168.1.170:444/
</VirtualHost>
```

[Return to Install Guide] (https://github.com/iBaa/PlexConnect/wiki/Install-Guide)

© 2013 PlexConnect Team