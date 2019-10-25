# Notes about setup of different platforms

See http://ar.to/notes/buildbot

systemd: [1](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/System_Administrators_Guide/sect-Managing_Services_with_systemd-Unit_Files.html) [2](https://falstaff.agner.ch/2015/01/16/starting-buildbot-using-systemd-service-unit/)

## Debian

### Setting up the buildbot

```
sudo apt-get install buildbot-worker
cd /var/lib/buildbot/workers/
sudo -u buildbot buildbot-worker create-worker -r texlive build.contextgarden.net:9989 workername pass
# suboptimal
sudo -u buildbot buildbot-worker start /var/lib/buildbot/workers/texlive
```

Uncomment `use-commit-times = yes` from
```
/var/lib/buildbot/.subversion/config
```

### Packages

```
buildbot-worker
```

```
libx11-dev libxmu-dev libfontconfig1-dev libxaw7-dev
```

### Using Systemd

* https://falstaff.agner.ch/2015/01/16/starting-buildbot-using-systemd-service-unit/
* http://twistedmatrix.com/documents/13.2.0/core/howto/systemd.html

```
$ cat /etc/systemd/system/buildbot-worker-texlive.service
```
```
[Unit]
Description=BuildBot worker for TeX Live
After=network.target

[Service]
User=buildbot
Group=buildbot
Restart=always

WorkingDirectory=/var/lib/buildbot/workers/texlive
#Environment="PATH=..."
ExecStart=/usr/bin/twistd3 \
	--nodaemon \
	--pidfile=twistd.pid \
	--python=buildbot.tac

[Install]
WantedBy=multi-user.target
```

* reload configuration: `sudo systemctl daemon-reload`
* enable the service: `sudo systemctl enable buildbot-worker-texlive`
* start the buildslave: `sudo systemctl start buildbot-worker-texlive`
* ask about status: `systemctl status buildbot-worker-texlive`
* see logs: `sudo journalctl -u buildbot-worker-texlive`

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

### service

```
sudo service buildbot_slave start
```

```
cat /usr/local/etc/rc.d/buildbot_slave

#!/bin/sh

buildbot_slave_profiles="texlive"
#
buildbot_slave_texlive_enable="YES"
buildbot_slave_texlive_basedir="/home/buildbot/texlive"
buildbot_slave_texlive_uid="buildbot"
buildbot_slave_texlive_gid="buildbot"

. /etc/rc.subr

export PATH=${PATH}:/usr/local/bin
export HOME=/home/buildbot

name=buildbot_slave
desc="Buildbot Buildworker"
rcvar=buildbot_slave_enable

load_rc_config ${name}

# These are just the defaults, they might get overriden for a specific profile.
eval ": \${${name}_enable:=\"NO\"}"
eval ": \${${name}_flags:=\"\"}"
eval ": \${${name}_uid:=\"buildbot\"}"
eval ": \${${name}_gid:=\"buildbot\"}"
eval ": \${${name}_basedir:=\"/usr/local/etc/${name}\"}"

command="/home/buildbot/virtualenv/bin/twistd"
command_interpreter="/home/buildbot/virtualenv/bin/python2.7"
pidfile="${buildbot_slave_basedir}/twistd.pid"

	# A specific profile is specified in the command
	if [ -n "$2" ]; then
		profile="$2"
		# Override defaults with profile-specific values
		if [ -n "${buildbot_slave_profiles}" ]; then
			eval buildbot_slave_enable="\${buildbot_slave_${profile}_enable:-${buildbot_slave_enable}}"
			eval buildbot_slave_flags="\${buildbot_slave_${profile}_flags:-${buildbot_slave_flags}}"
			eval buildbot_slave_uid="\${buildbot_slave_${profile}_uid:-${buildbot_slave_uid}}"
			eval buildbot_slave_gid="\${buildbot_slave_${profile}_gid:-${buildbot_slave_gid}}"
			eval buildbot_slave_basedir="\${buildbot_slave_${profile}_basedir:-${buildbot_slave_basedir}}"
			eval pidfile="\${buildbot_slave_${profile}_basedir:-${buildbot_slave_basedir}}/twistd.pid"
		else
			echo "/usr/local/etc/rc.d/${name}: extra argument ignored"
		fi
	# A specific profile is not in the command
	else
		# Check if any profiles are defined
		if [ -n "$1" -a -n "${buildbot_slave_profiles}" ]; then
			# Loop through them
			for profile in ${buildbot_slave_profiles}; do
				eval _enable="\${buildbot_slave_${profile}_enable}"
				case "${_enable:-${buildbot_slave_enable}}" in
				[Nn][Oo]|[Ff][Aa][Ll][Ss][Ee]|[Oo][Ff][Ff]|0)
					continue
					;;
				[Yy][Ee][Ss]|[Tt][Rr][Uu][Ee]|[Oo][Nn]|1)
					;;
				*)
					if test -z "$_enable"; then
						_var=buildbot_slave_enable
					else
						_var=buildbot_slave_"${profile}"_enable
					fi
					warn "Bad value" \
					    "'${_enable:-${buildbot_slave_enable}}'" \
					    "for ${_var}. " \
					    "Profile ${profile} skipped."
					continue
					;;
				esac
				echo "===> ${name} profile: ${profile}"
				if /usr/local/etc/rc.d/${name} $1 ${profile}; then
					success="${profile} ${success:-}"
				else
					failed="${profile} (${retcode}) ${failed:-}"
				fi
			done
			# Exit so that non-profile rc.d is not started when there are profiles
			exit 0
		fi
	fi

# run_rc_command would send ${name}_flags as parameters to $command (daemon)
# This ensures they are actually passed to fcgiwrap instead.
actual_buildbot_slave_flags="${buildbot_slave_flags}"
buildbot_slave_flags=""
command_args="--uid=${buildbot_slave_uid} --gid=${buildbot_slave_gid} --pidfile=${pidfile} --python=${buildbot_slave_basedir}/buildbot.tac ${actual_buildbot_slave_flags}"
run_rc_command "$1"
```

### misc

Ask which library provides a file
```
pkg which /usr/local/include/X11/Xlib.h
```

### pkg usage and upgrade

* https://wiki.freebsd.org/PkgPrimer
* https://www.freebsd.org/releases/12.0R/installation.html#upgrade

```
pkg upgrade
freebsd-update fetch
freebsd-update install
```

## OpenBSD

### Setting up the buildbot

The system already provides two packages: `py-buildbot` and `py-buildslave`.

```bash
$ pkg_info -Q buildslave
py-buildslave-0.8.12p2
$ sudo pkg_add py-buildslave-0.8.12p2

# on newer systems
$ sudo pkg_add buildbot-worker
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

# see /etc/rc.d/buildbot_worker
rcctl enable buildbot_worker
rcctl start buildbot_worker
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

### Updates
```
# update
pkg_add -u
# apply security patches
syspatch
```

## macOS

Install the buildbot worker via MacPorts:
```
sudo port install buildbot-worker
mkdir -p /opt/buildbot/workers/texlive
sudo chown -R buildbot:buildbot /opt/buildbot
cd /opt/buildbot/workers/texlive
sudo -u buildbot buildbot-worker create-worker -r . build.contextgarden.net:9989 slavename pass
```

Read the installation notes:
```
$ port notes buildbot-worker
buildbot-worker has the following notes:
  An example launchd plist file is available in /opt/local/share/buildbot-worker. After you have created your build slave, copy the plist to /Library/LaunchDaemons (as root) and edit the
  WorkingDirectory field as needed. Then instruct launchd to run it with:
  
  sudo launchctl load -w /Library/LaunchDaemons/your.plist.name
```

and then:
```
$ cat /Library/LaunchDaemons/org.macports.buildworker.texlive.plist 
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>Disabled</key>
	<true/>
	<key>EnvironmentVariables</key>
	<dict>
		<key>PATH</key>
		<string>/opt/local/bin:/usr/local/bin:/sbin:/usr/sbin:/bin:/usr/bin</string>
	</dict>
	<key>Label</key>
	<string>org.macports.buildworker.texlive</string>
	<key>ProgramArguments</key>
	<array>
		<string>/opt/local/bin/twistd-3.7</string>
		<string>--nodaemon</string>
		<string>--no_save</string>
		<string>--python=buildbot.tac</string>
		<string>--pidfile=buildslave.pid</string>
	</array>
	<key>RunAtLoad</key>
	<true/>
	<key>UserName</key>
	<string>buildbot</string>
	<key>WorkingDirectory</key>
	<string>/opt/buildbot/workers/texlive</string>
	<key>KeepAlive</key>
	<dict>
		<key>SuccessfulExit</key>
		<false/>
	</dict>
</dict>
</plist>
```

```
sudo launchctl load -w /Library/LaunchDaemons/org.macports.buildworker.texlive.plist
sudo launchctl start org.macports.buildworker.texlive
```

## MSYS2

* https://github.com/Alexpux/MSYS2-packages/issues/832
```
pacman -S base-devel --needed
# select diffutils
```