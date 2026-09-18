```bash
cd /opt
wget https://github.com/c0m4r/kula/releases/download/0.20.1/kula-0.20.1-amd64.tar.gz
echo "2ac30eea63bf97d57db37e0cfaf058cfa5d9b6d48935785fe1876c9a0fbed4f8 kula-0.20.1-amd64.tar.gz" | sha256sum -c || rm -f kula-0.20.1-amd64.tar.gz
tar -xvf kula-0.20.1-amd64.tar.gz
cd kula
useradd kula
cp kula /usr/bin/
mkdir -p /etc/kula /var/lib/kula
chown kula:kula /etc/kula /var/lib/kula /usr/bin/kula
cp config.example.yaml /etc/kula/config.yaml
cp -r init/runit/kula /etc/sv/
ln -s /etc/sv/kula /var/service
sv up kula
sv start kula
ss -ltup | grep kula
```

## ISO @ qemu env prequiresities

```bash
sudo pacman -S --needed qemu-system-x86 qemu-desktop
wget https://repo-default.voidlinux.org/live/current/void-live-x86_64-20250202-base.iso
echo "0f7439f500740f62dd18972cae448cec7d8a85032c7eb8f1bf946100d9a92161 void-live-x86_64-20250202-base.iso" | sha256sum -c || rm -f void-live-x86_64-20250202-base.iso
qemu-system-x86_64 \
    -cdrom void-live-x86_64-20250202-base.iso \
    -m 2048 -boot d --enable-kvm \
    -netdev user,id=net0 -device virtio-net-pci,netdev=net0
```

### Inside ISO

```bash
bash
source /etc/skel/.bashrc
sleep 10
ip a s | grep glo || dhcpcd
xbps-install -y -u xbps
xbps-install -S wget
```