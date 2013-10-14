## Python Environment
`pkg_add -r py27-distribute`

`rehash`

`easy_install eventlet`

`easy_install iso8601`

## bsd-cloudinit-installer
`fetch https://raw.github.com/pellaeon/bsd-cloudinit-installer/master/installer.sh`
`chmod +x installer.sh`
`./installer.sh`

## VIRTIO
Change `ada0` to `vtbd0` in `/etc/fstab`

## Shrinking disks