### 一键脚本安装
```
配置文件路径：/etc/Xray 配置文件详见：配置文件说明

bash <(curl -Ls https://raw.githubusercontent.com/xcode75/Xray/master/install.sh)
```


###  Dorker一键脚本安装
```
配置文件路径：/etc/Xray 配置文件详见：配置文件说明

bash <(curl -Ls https://raw.githubusercontent.com/xcode75/XManager/dockerfiles/install.sh)

编辑 docker-compose.yml 以满足您的需求
```


### 申请acme ssl 证书文件
```
bash /root/.acme.sh/acme.sh --set-default-ca  --server  letsencrypt --issue -d uk.xxx.com --standalone --force

bash /root/.acme.sh/acme.sh --installcert -d uk.xxx.com --fullchainpath /etc/Xray/uk.xxx.com.crt --keypath /etc/Xray/uk.xxx.com.key
```

### 配置文件
config.yml

```
Log:
  Level: info
  AccessPath: #/etc/Xray/access.Log
  ErrorPath: #/etc/Xray/error.log
DnsConfigPath:  /etc/Xray/dns.json 
RouteConfigPath: # /etc/Xray/route.json 
OutboundConfigPath: # /etc/Xray/outbound.json 
ConnetionConfig:
  Handshake: 4 # Handshake time limit, Second
  ConnIdle: 300 # Connection idle time limit, Second
  UplinkOnly: 0 # Time limit when the connection downstream is closed, Second
  DownlinkOnly: 0 # Time limit when the connection is closed after the uplink is closed, Second
  BufferSize: 64 # The internal cache size of each connection, kB 
Nodes:

  -
    ApiConfig:
      ApiHost: "https://www.xx.com"
      ApiKey: "123"
      NodeID: 2 
      Timeout: 30  
      SpeedLimit: 0 # Local settings will replace remote settings, 0 means disable
      DeviceLimit: 0 # Local settings will replace remote settings, 0 means disable
      RuleListPath: #/etc/Xray/rulelist #Path to local rulelist file
    ControllerConfig:
      ListenIP: 0.0.0.0 # IP address you want to listen
      SendIP: 0.0.0.0 # IP address you want to send pacakage
      UpdatePeriodic: 60 # Time to update the nodeinfo, how many sec.
      EnableDNS: true # Use custom DNS config, Please ensure that you set the dns.json well
      DisableUploadTraffic: false      
      DisableGetRule: false      
      DNSType: AsIs # AsIs, UseIP, UseIPv4, UseIPv6, DNS strategy
      EnableProxyProtocol: false # Only works for WebSocket and TCP
      EnableFallback: false # Only support for Trojan and Vless
      FallBackConfigs:  # Support multiple fallbacks
        -
          SNI: # TLS SNI(Server Name Indication), Empty for any
          Path: # HTTP PATH, Empty for any
          Dest: 80 # Required, Destination of fallback, check https://xtls.github.io/config/fallback/ for details.
          ProxyProtocolVer: 0 # Send PROXY protocol version, 0 for dsable
      CertConfig:
        CertMode: file # Option about how to get certificate: none, file, http, dns. Choose "none" will forcedly disable the tls config.
        CertDomain: "uk1.xx.com" # Domain to cert
        CertFile: /etc/Xray/uk1.xx.com.crt
        KeyFile: /etc/Xray/uk1.xx.com.key

  -
    ApiConfig:
      ApiHost: "https://www.xx.com"
      ApiKey: "123"
      NodeID: 2 
      Timeout: 30  
      SpeedLimit: 0 # Local settings will replace remote settings, 0 means disable
      DeviceLimit: 0 # Local settings will replace remote settings, 0 means disable
      RuleListPath: #/etc/Xray/rulelist #Path to local rulelist file
    ControllerConfig:
      ListenIP: 0.0.0.0 # IP address you want to listen
      SendIP: 0.0.0.0 # IP address you want to send pacakage
      UpdatePeriodic: 60 # Time to update the nodeinfo, how many sec.
      EnableDNS: true # Use custom DNS config, Please ensure that you set the dns.json well
      DisableUploadTraffic: false      
      DisableGetRule: false      
      DNSType: AsIs # AsIs, UseIP, UseIPv4, UseIPv6, DNS strategy
      EnableProxyProtocol: false # Only works for WebSocket and TCP
      EnableFallback: false # Only support for Trojan and Vless
      FallBackConfigs:  # Support multiple fallbacks
        -
          SNI: # TLS SNI(Server Name Indication), Empty for any
          Path: # HTTP PATH, Empty for any
          Dest: 80 # Required, Destination of fallback, check https://xtls.github.io/config/fallback/ for details.
          ProxyProtocolVer: 0 # Send PROXY protocol version, 0 for dsable
      CertConfig:
        CertMode: file # Option about how to get certificate: none, file, http, dns. Choose "none" will forcedly disable the tls config.
        CertDomain: "uk1.xx.com" # Domain to cert
        CertFile: /etc/Xray/uk1.xx.com.crt
        KeyFile: /etc/Xray/uk1.xx.com.key

```
