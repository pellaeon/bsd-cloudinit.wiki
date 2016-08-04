# Jenkins host

Only tested on FreeBSD 10.2

## Packages
    pkg install bash

# Jenkins

## Plugins
- [Multiple SCMs Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Multiple+SCMs+Plugin)
- [GitHub pull request builder plugin](https://wiki.jenkins-ci.org/display/JENKINS/Github+pull+request+builder+plugin)
- [AnsiColor Plugin](https://wiki.jenkins-ci.org/display/JENKINS/AnsiColor+Plugin)

## Config
- Job concurrency should be set to 1. Otherwise parts of the script may interfere with each other.

## Job structure

We need 2 matrix jobs in order to monitor 2 different repos. The configurations for the build is identical.

- bsd-cloudinit (folder)
  - bsd-cloudinit image build matrix (checks out bsd-cloudinit)
  - bsd-cloudinit-installer image build matrix (checks out bsd-cloudinit-installer)

OpenStack RC file is stored as "Secret file" in "bsd-cloudinit (folder) > Configuration > Credentials".