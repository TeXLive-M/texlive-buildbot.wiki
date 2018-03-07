# Notes about setup of different platforms

See http://ar.to/notes/buildbot

systemd: [1](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/System_Administrators_Guide/sect-Managing_Services_with_systemd-Unit_Files.html) [2](https://falstaff.agner.ch/2015/01/16/starting-buildbot-using-systemd-service-unit/)

## Debian

### Setting up the buildbot

```
sudo apt-get install buildbot-slave
cd /var/lib/buildbot/slaves/
sudo -u buildbot buildslave create-slave -r texlive build.contextgarden.net:9989 slavename pass
# suboptimal
sudo -u buildbot buildslave start /var/lib/buildbot/slaves/texlive
```

Uncomment `use-commit-times = yes` from
```
/var/lib/buildbot/.subversion/config
```

### Packages

```
buildbot-slave
```

```
libx11-dev libxmu-dev libfontconfig1-dev libxaw7-dev
```

### Using Systemd

* https://falstaff.agner.ch/2015/01/16/starting-buildbot-using-systemd-service-unit/
* http://twistedmatrix.com/documents/13.2.0/core/howto/systemd.html

```
$ cat /etc/systemd/system/buildbot-slave-texlive.service
```
```
[Unit]
Description=BuildBot slave for TeX Live
After=network.target

[Service]
User=buildbot
Group=buildbot
Restart=always

#Environment="PATH=..."
WorkingDirectory=/var/lib/buildbot/slaves/texlive
ExecStart=/usr/bin/twistd \
	--no_save \
	--nodaemon \
	--pidfile= \
	--python=buildbot.tac

[Install]
WantedBy=multi-user.target
```

* reload configuration: `sudo systemctl daemon-reload`
* enable the service: `sudo systemctl enable buildbot-slave-texlive`
* start the buildslave: `sudo systemctl start buildbot-slave-texlive`
* ask about status: `systemctl status buildbot-slave-texlive`
* see logs: `sudo journalctl -u buildbot-slave-texlive`

## FreeBSD

Installed:
* pkg
* sudo
* bash
* rsync
* subversion
* gmake
* gtar
* ca_root_nss
* fontconfig
* wget
* iconv
* xorg-minimal
* libX11, libXaw

### Setting up the buildbot
install
py-virtualenv

```
pw groupadd buildbot -g 1001
pw useradd buildbot -g 1001 -u 1001 -d /home/buildbot -c Buildbot -s /usr/sbin/nologin
sudo mkdir /home/buildbot
sudo chown buildbot:buildbot /home/buildbot
passwd buildbot

cd ~buildbot
sudo virtualenv /home/buildbot/virtualenv
source /home/buildbot/virtualenv/bin/activate
#sudo pip install incremental # may be necessary?
sudo pip install buildbot-slave
sudo -u buildbot buildslave create-slave -r texlive build.contextgarden.net:9989 pragma-freebsd-amd64 passwordhere
sudo -u buildbot buildslave start texlive
```

Note that the system provides `buildbot-worker` but it is too new.

```bash
$ sudo pkg update
$ sudo pkg upgrade
$ pkg search buildbot
$ sudo pkg install buildbot-worker
$ pkg info -l buildbot-worker
```


```
/home/buildbot - default directory for slaves
/usr/local/etc/rc.d/buildslave - configuration
```

Ask which library provides a package
```
pkg which /usr/local/include/X11/Xlib.h
```

### pkg usage and upgrade

* https://wiki.freebsd.org/PkgPrimer
* https://www.freebsd.org/releases/11.1R/installation.html#upgrade

## OpenBSD

### Setting up the buildbot

The system already provides two packages: `py-buildbot` and `py-buildslave`.

```bash
$ pkg_info -Q buildslave
py-buildslave-0.8.12p2
$ sudo pkg_add py-buildslave-0.8.12p2
```

(To uninstall a package: `pkg_delete py-buildslave-0.8.12p2`)

```
cd /var/buildslave
# buildslave create-slave -r . build.contextgarden.net:9989 slavename pass
chown -R _buildslave /var/buildslave
```

```
# see /etc/rc.d/buildslave
rcctl enable buildslave
rcctl start buildslave
```

Uncomment `use-commit-times = yes` from
```
/var/buildslave/.subversion/config
```

### Packages

various:
```
gmake gtar subversion wget
```

for wget:
```
gperf-3.0.4p0
```

for TL:
```
texinfo-6.1
```

C++11:
```
g++-4.9.3p9
gcc-4.9.3p9
```

### Compilers

```
CC=egcc
CXX=eg++
```

## MSYS2

* https://github.com/Alexpux/MSYS2-packages/issues/832
```
pacman -S base-devel --needed
# select diffutils
```