```bash
cd /opt
wget https://github.com/c0m4r/kula/releases/download/0.7.5/kula-0.7.5-amd64.tar.gz
tar -xvf kula-0.7.5-amd64.tar.gz
adduser -DS kula
addgroup kula
cp kula /usr/bin/
mkdir -p /etc/kula /var/lib/kula
chown kula:kula /etc/kula /var/lib/kula /usr/bin/kula
cp config.example.yaml /etc/kula/config.yaml
cp init/openrc/kula /etc/init.d/
rc-update add kula
rc-service kula start
```