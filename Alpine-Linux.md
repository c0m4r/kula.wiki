## Installation

```bash
cd /opt
wget https://github.com/c0m4r/kula/releases/download/0.22.0/kula-0.22.0-amd64.tar.gz
echo "5faada3a6a187b7f850c0556cd4e3dc0b6df56ddfb9c9a460b3cccd12e35405d kula-0.22.0-amd64.tar.gz" | sha256sum -c && tar -xvf kula-0.22.0-amd64.tar.gz
cd kula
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

## ISO @ qemu env prequiresities

```bash
sudo pacman -S --needed qemu-system-x86 qemu-desktop
wget https://dl-cdn.alpinelinux.org/alpine/v3.23/releases/x86_64/alpine-standard-3.23.3-x86_64.iso
echo "966d6bf4d4c79958d43abde84a3e5bbeb4f8c757c164a49d3ec8432be6d36f16 alpine-standard-3.23.3-x86_64.iso" | sha256sum -c || rm -f alpine-standard-3.23.3-x86_64.iso
qemu-system-x86_64 \
    -cdrom alpine-standard-3.23.3-x86_64.iso \
    -m 512 -boot d --enable-kvm \
    -netdev user,id=net0 -device virtio-net-pci,netdev=net0
```

### Inside ISO

```bash
echo "http://dl-cdn.alpinelinux.org/alpine/v3.23/main" >> /etc/apk/repositories
echo "http://dl-cdn.alpinelinux.org/alpine/v3.23/community" >> /etc/apk/repositories
setup-interfaces
ip link set eth0 up
udhcpc
apk update
apk add git curl wget bash
```