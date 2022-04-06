## docker-compose.yml (Xray + Websocket) 
```
version: "3" 
services:
  xrayr: 
    image: frainzy1477/xmanager:latest
    volumes:
      - /etc/Xray/:/etc/Xray/
    restart: always
    network_mode: host
    
  caddy:
    image: frainzy1477/caddy:latest
    restart: always
    ports:
      - 443:443
      - 80:80
    environment:
      - CERT_EMAIL=xxxx@outlook.com
      - XRAY_HOST=tld.com
      - XRAY_PORT=8443
      - XRAY_PATH=/
      - LISTEN_PORT=443
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - .caddy_data:/data  
      - .caddy_config:/config
      - ./html/:/srv
    network_mode: host
```

## Caddyfile (Xray + Websocket) 
```
{
  email {$CERT_EMAIL}
}
{$XRAY_HOST}:{$LISTEN_PORT} {
    root * /srv
    file_server
    encode gzip
    @websockets {
	path {$XRAY_PATH}
	header Connection *Upgrade*
	header Upgrade websocket
    }	
    reverse_proxy @websockets  localhost:{$XRAY_PORT} 
    {
	header_up Host {host}
	header_up X-Real-IP {remote_host}
	header_up X-Forwarded-For {remote_host}
	header_up X-Forwarded-Proto {scheme}
    }
    header {
        Strict-Transport-Security max-age=31536000;
        X-Content-Type-Options nosniff
        X-Frame-Options DENY
    }
}

```



## Caddyfile (Xray + http/2) 
```
{
  email {$CERT_EMAIL}
}
{$XRAY_HOST}:{$LISTEN_PORT} {
    root * /srv
    file_server
    encode gzip
    reverse_proxy {$XRAY_PATH} localhost:{$XRAY_PORT} 
    {
        transport http {
            versions h2c 2
        }
	header_up Host {host}
	header_up X-Real-IP {remote_host}
	header_up X-Forwarded-For {remote_host}
	header_up X-Forwarded-Proto {scheme}
    }
    header {
        Strict-Transport-Security max-age=31536000;
        X-Content-Type-Options nosniff
        X-Frame-Options DENY
    }	
}

```