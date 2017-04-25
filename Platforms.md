# Notes about setup of different platforms

See http://ar.to/notes/buildbot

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

## FreeBSD

### Setting up the buildbot

The system already provides two packages: `buildbot` and `buildbot-slave`.

```bash
$ sudo pkg update 
$ pkg search buildbot
$ sudo pkg install buildbot-slave
$ pkg info -l buildbot-slave
```


```
/usr/local/etc/buildslave - default directory for slaves
/usr/local/etc/rc.d/buildslave - configuration
```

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