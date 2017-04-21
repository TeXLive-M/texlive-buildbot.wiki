# Notes about setup of different platforms

See http://ar.to/notes/buildbot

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
# buildslave create-slave -r . build.contextgarden.net:9989 openbsd6.0-amd64 pass
chown -R _buildslave /var/buildslave
```

```
# see /etc/rc.d/buildslave
rcctl enable buildslave
rcctl start buildslave
```