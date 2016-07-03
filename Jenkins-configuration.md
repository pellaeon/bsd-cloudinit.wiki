# Jenkins host

Only tested on FreeBSD 10.2

## Packages
    pkg install bash

# Jenkins

## Plugins
- [Multiple SCMs Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Multiple+SCMs+Plugin)

## Job structure

- bsd-cloudinit (folder)
  - bsd-cloudinit image build matrix (checks out bsd-cloudinit)
  - bsd-cloudinit-installer image build matrix (checks out bsd-cloudinit-installer)

OpenStack RC file is stored as "Secret file" in "bsd-cloudinit (folder) > Configuration > Credentials".