## docker-compose.yml (Xray + Nginx + letsencrypt)
```
version: "2" 
services:
  xray: 
    image: frainzy1477/xmanager:latest
    volumes:
      - /etc/Xray/:/etc/Xray/
    restart: always
    
  nginx:
    image: frainzy1477/nginx:latest
    container_name: nginx_reverse_proxy
    restart: always
    ports:
      - 80:80
      - 443:443
    environment:
      - VIRTUAL_HOST=tld.com 
      - LETSENCRYPT_HOST=tld.com 
    volumes:
      - .acme:/etc/acme.sh
      - ./conf/vhost.d:/etc/nginx/vhost.d/:rw
      - ./conf/vhost.d/:/etc/nginx/conf.d/:rw
      - ./html/:/usr/share/nginx/html
      - ./conf/certs:/etc/nginx/certs:ro
      - /var/run/docker.sock:/tmp/docker.sock:ro
    labels:
      - "com.github.jrcs.letsencrypt_nginx_proxy_companion.docker_gen=true"
      
  letsencrypt:
    image: nginxproxy/acme-companion
    container_name: letsencrypt_certs
    volumes_from:
      - nginx_reverse_proxy
    environment:
      - DEFAULT_EMAIL=xxx@protonmail.com  
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./conf/certs:/etc/nginx/certs:rw
    restart: always


```

## config.yml (Xray)
```
Log:
  Level: info                                                   # Log level: none, error, warning, info, debug
  AccessPath: #/etc/Xray/access.Log                             # Access log path
  ErrorPath: #/etc/Xray/error.log                               # Error log path
DnsConfigPath: /etc/Xray/dns.json                               # https://xtls.github.io/config/base/dns/
RouteConfigPath: # /etc/Xray/route.json                         # https://xtls.github.io/config/base/route/
OutboundConfigPath: # /etc/Xray/outbound.json                   # https://xtls.github.io/config/base/outbound/
ConnetionConfig:                                                # By customizing the relevant configuration released by the ConnetionConfig connection, the memory usage can be optimized to a certain extent
  Handshake: 15                                                 # Handshake time limit when the connection is established. The unit is seconds. The default value is 4. When the inbound proxy processes a new connection, if the time used in the handshake phase exceeds this time, the connection is terminated.
  ConnIdle: 300                                                 # Reducing ConnIdle may be able to optimize the memory usage when the number of connections is high, but it will lead to higher user connection delays.
  UplinkOnly: 0                                                 # In the HTTP browsing scenario, you can set UplinkOnly
  DownlinkOnly: 0                                               # Set DownlinkOnly to 0 to improve the efficiency of connection closing and reduce memory usage.
  BufferSize: 64                                                # Reducing BufferSize can optimize memory usage, but it may cause CPU usage to rise。
Nodes:  
  -
    ApiConfig:
      ApiHost: "https://www.xx.com"                              # WebAPI Address 
      ApiKey: "xxx"                                              # WebAPI Key
      NodeID: 2                                                  # Node ID
      Timeout: 60                                                # Query Node info timeout
      DeviceLimit: 0                                             # Local settings will replace remote settings, 0 means disable
      RuleListPath:                                              # /etc/Xray/rulelist #Path to local rulelist file
    ControllerConfig:
      SendIP: 0.0.0.0                                            # IP address you want to send pacakage
      UpdatePeriodic: 60                                         # Time to update the nodeinfo, how many sec.
      EnableDNS: true                                            # Use custom DNS config, Please ensure that you set the dns.json well
      DisableUploadTraffic: false                                # Disable Upload traffic stats to panel 
      DisableGetRule: false                                      # Disable Get rule from panel
      DisableIVCheck:  false                                     # Disable Shadowsoocks IVCheck
      DNSType: AsIs                                              # AsIs, UseIP, UseIPv4, UseIPv6, DNS strategy
      EnableFallback: false                                      # Only support for Trojan and Vless
      FallBackConfigs:                                           # Support multiple fallbacks
        -
          SNI:                                                   # TLS SNI(Server Name Indication), Empty for any
          Path:                                                  # HTTP PATH, Empty for any
          Dest: 80                                               # Required, Destination of fallback, check https://xtls.github.io/config/fallback/ for details.
          ProxyProtocolVer: 0                                    # Send PROXY protocol version, 0 for dsable
      CertConfig:
        CertMode: none                                           # none, file, http, dns
        CertDomain: "tld.com"                                    # Domain to cert
        CertFile: /etc/Xray/tld.com.crt                          # SSL CERT path 
        KeyFile: /etc/Xray/tld.com.key                           # SSL KEY PATH 
        Email: xxx@gmail.com                                     # Email for SSL authorization
        Provider: cloudflare                                     # https://go-acme.github.io/lego/dns/
        DNSEnv: 
          CLOUDFLARE_EMAIL:                                      # Cloudflare email
          CLOUDFLARE_API_KEY:                                    # Cloudflare global api key
```

## Nginx conf (websocket)
```
server {
    listen       443 ssl http2;   # 443 -> xray listen port ipv4 / Xray监听端口
    listen       [::]:443 ssl http2; # 443 -> xray listen port ipv6 / Xray监听端口
    server_name  tld.com;  # Your Domain # (XManager)节点地址,必须域名
    root         /usr/share/nginx/html;

    ssl_certificate "/etc/nginx/certs/tld.com.crt";  #证书地址
    ssl_certificate_key "/etc/nginx/certs/tld.com.key"; #秘钥地址
    ssl_protocols     TLSv1 TLSv1.1 TLSv1.2 TLSv1.3;
    ssl_session_cache shared:SSL:1m;
    ssl_session_timeout  10m;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    location /web {  # /web -> # 与 Xray(XManager)配置中的 path 保持一致
      	if ($http_upgrade != "websocket") {
          	return 404;
        }
      	proxy_redirect off;
      	proxy_pass http://127.0.0.1:8800; #Xray配置监听ip 127.0.0.1 :Xray端口 比如：8888
      	proxy_http_version 1.1;
      	proxy_set_header Upgrade $http_upgrade;
      	proxy_set_header Connection "upgrade";
      	proxy_set_header Host $host;
      	proxy_set_header X-Real-IP $remote_addr;
      	proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }			
}
	
```
## Nginx conf (grpc)

```
server {
    listen       443 ssl http2;   # 443 -> xray listen port ipv4 / Xray监听端口
    listen       [::]:443 ssl http2; # 443 -> xray listen port ipv6 / Xray监听端口
    server_name  tld.com;  # Your Domain # (XManager)节点地址,必须域名
    root         /usr/share/nginx/html;

    ssl_certificate "/etc/nginx/certs/tld.com.crt";  #证书地址
    ssl_certificate_key "/etc/nginx/certs/tld.com.key"; #秘钥地址
    ssl_protocols     TLSv1 TLSv1.1 TLSv1.2 TLSv1.3;
    ssl_session_cache shared:SSL:1m;
    ssl_session_timeout  10m;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    location / { 
        grpc_pass grpc://127.0.0.1:8888; #Xray配置监听ip 127.0.0.1 :Xray端口 比如：8888
        grpc_connect_timeout 60s;
        grpc_read_timeout 720m;
        grpc_send_timeout 720m;
        grpc_set_header X-Real-IP $remote_addr;
        grpc_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }			
}
	
```