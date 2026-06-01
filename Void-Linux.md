```bash
cd /opt
wget https://github.com/c0m4r/kula/releases/download/0.17.3/kula-0.17.3-amd64.tar.gz
echo "464f5aa1c1b402cd167cf1695231d6cd4416b7593139f664c9a2112713976538 kula-0.17.3-amd64.tar.gz" | sha256sum -c || rm -f kula-0.17.3-amd64.tar.gz
tar -xvf kula-0.17.3-amd64.tar.gz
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