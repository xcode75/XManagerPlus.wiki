### Nginx安装
```


CentOS：
----------------------
 yum update
 yum install -y nginx

Ubuntu/Debian:
---------------------
 apt update
 apt install nginx

```

### Vmess / Vless WS+NGINX+TLS+CDN
```
server {
        listen       443 ssl http2; #NGINX (XManager)监听端口443
        listen       [::]:443 ssl http2; #NGINX (XManager)监听端口443
        server_name  us.xx.com;  # (XManager)节点地址,必须域名
        root         /usr/share/nginx/html;

        ssl_certificate "/etc/Xray/cert/certificates/us.xx.com.crt";  #证书地址
        ssl_certificate_key "/etc/Xray/cert/certificates/us.xx.com.key"; #秘钥地址
        ssl_protocols         TLSv1 TLSv1.1 TLSv1.2;
        ssl_session_cache shared:SSL:1m;
        ssl_session_timeout  10m;
        ssl_ciphers HIGH:!aNULL:!MD5;
        ssl_prefer_server_ciphers on;

        location /xray {  # 与 Xray(XManager)配置中的 path 保持一致
      		if ($http_upgrade != "websocket") { # WebSocket协商失败时返回404
          		return 404;
        	}
      		proxy_redirect off;
      		proxy_pass http://127.0.0.1:8888;  #Xray配置监听ip 127.0.0.1 Xray(XManager)连接端口 比如：8888
      		proxy_http_version 1.1;
      		proxy_set_header Upgrade $http_upgrade;
      		proxy_set_header Connection "upgrade";
			
			#获取真实ip
      		proxy_set_header Host $host;
      		proxy_set_header X-Real-IP $remote_addr;
      		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }			
}

```

### Vmess/Vless GRPC+NGINX+TLS+CDN
```
server {
        listen       443 ssl http2;  #NGINX (XManager)监听端口443
        listen       [::]:443 ssl http2; #NGINX (XManager)监听端口443
        server_name  us.xx.com;  # (XManager)节点地址,必须域名
        root         /usr/share/nginx/html;

        ssl_certificate "/etc/Xray/cert/certificates/us.xx.com.crt"; #证书地址
        ssl_certificate_key "/etc/Xray/cert/certificates/us.xx.com.key"; #秘钥地址
        ssl_protocols         TLSv1 TLSv1.1 TLSv1.2;
        ssl_session_cache shared:SSL:1m;
        ssl_session_timeout  10m;
        ssl_ciphers HIGH:!aNULL:!MD5;
        ssl_prefer_server_ciphers on;

        location /xray {  # 与Xray(XManager)配置中的  GRPC服务名称
            grpc_pass grpc://127.0.0.1:8888; #Xray配置监听ip 127.0.0.1 Xray(XManager)连接端口 比如：8888
            grpc_connect_timeout 60s;
            grpc_read_timeout 720m;
            grpc_send_timeout 720m;
			
			#获取真实ip
            grpc_set_header X-Real-IP $remote_addr;
            grpc_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }			
    }
```