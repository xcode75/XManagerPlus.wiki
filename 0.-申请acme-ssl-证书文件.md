```
yum -y install socat curl wget git unzip

curl -sL https://get.acme.sh | bash

bash /root/.acme.sh/acme.sh --set-default-ca  --server  letsencrypt --issue -d uk.xxx.com --standalone --force

bash /root/.acme.sh/acme.sh --installcert -d uk.xxx.com --fullchainpath /etc/Xray/uk.xxx.com.crt --keypath /etc/Xray/uk.xxx.com.key
```