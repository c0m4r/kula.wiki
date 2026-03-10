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