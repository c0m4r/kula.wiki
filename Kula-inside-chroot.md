# Using Alpine Linux mini root filesystem

## Prepare chroot

```bash
kula_cleanup() {
  sudo umount -l kula-alpine/proc
  sudo umount -l kula-alpine/dev
  unalias rm
  if [ $(ls -1 kula-alpine/dev | wc -l) -eq 0 ]; then rm -rfv kula-alpine/dev ; fi
  if [ $(ls -1 kula-alpine/proc | wc -l) -eq 0 ]; then rm -rfv kula-alpine/proc ; fi
  if [ $(mount | grep kula-alpine | wc -l) -eq 0 ]; then sudo rm -rf kula-alpine && echo done ; else echo "umount first" ; fi
}
if [ -d "kula-alpine/dev" ] || [ -d "kula-alpine/proc" ]; then
  echo "already exists, do a cleanup first" ; kula_cleanup
else
  if [ ! -e alpine-minirootfs-3.23.3-x86_64.tar.gz ]; then wget https://dl-cdn.alpinelinux.org/alpine/v3.23/releases/x86_64/alpine-minirootfs-3.23.3-x86_64.tar.gz ; fi
  mkdir kula-alpine
  tar -C kula-alpine -xvf alpine-minirootfs-3.23.3-x86_64.tar.gz
  alias rm='echo not yet'
  sudo mount -t proc none kula-alpine/proc
  sudo mount -o bind /dev kula-alpine/dev
  cp /etc/resolv.conf kula-alpine/etc/
  sudo chroot kula-alpine /bin/sh
fi
```

## Inside chroot

```bash
export PATH="/bin:/usr/bin"
cd /opt
mkdir kula
wget https://github.com/c0m4r/kula/releases/download/0.18.8/kula-0.18.8-amd64.tar.gz
echo "45ce3a6a06be92caec938d6d01884da0d81f1092ee9741c73b4ee03566411316 kula-0.18.8-amd64.tar.gz" | sha256sum -c || rm -f kula-0.18.8-amd64.tar.gz
tar -xvf kula-0.18.8-amd64.tar.gz
cd kula
chmod +x kula
./kula
```

## Build from source

```bash
export PATH="/root/go/bin:/bin:/usr/bin:/sbin:/usr/sbin"
cd /opt
apk add bash git go
git clone https://github.com/c0m4r/kula.git kula_source
cd kula_source
GO_VER=$(grep ^go go.mod | awk '{print $2}')
go install golang.org/dl/go${GO_VER}@latest
# build via alias
alias go='go${GO_VER}'
go download
go get -u ./...
CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -buildvcs=false -o kula ./cmd/kula/
# or build via symlink
ln -s /root/go/bin/go${GO_VER} /root/go/bin/go
./addons/build.sh
# check
go install golang.org/x/vuln/cmd/govulncheck@latest
cd /root/go
wget -O- -nv https://golangci-lint.run/install.sh | sh -s v2.11.3
cd -
./addons/check.sh

```

## Remove chroot / Cleanup

```bash
sudo umount -l kula-alpine/proc
sudo umount -l kula-alpine/dev
unalias rm
if [ $(ls -1 kula-alpine/dev | wc -l) -eq 0 ]; then rm -rfv kula-alpine/dev ; fi
if [ $(ls -1 kula-alpine/proc | wc -l) -eq 0 ]; then rm -rfv kula-alpine/proc ; fi
if [ $(mount | grep kula-alpine | wc -l) -eq 0 ]; then sudo rm -rf kula-alpine && echo done ; else echo "umount first" ; fi
```