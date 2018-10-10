### Windows ###

* Download the desired [release](https://github.com/Radarr/Radarr/releases) and extract the *.zip* anywhere.
* Run `Radarr.exe` as Administrator, once (this gives Radarr network access).
* Create a new folder called `Bin` in `C:\ProgramData\Radarr\`
* Copy the contents of the *.zip* into the `C:\ProgramData\Radarr\Bin` folder.
* Run `ServiceInstall.exe` from `C:\ProgramData\Radarr\Bin`.

Radarr is now installed as a service set to auto start, check that it is running by opening <http://localhost:7878> in your browser. If the web-ui opens and works, installation is complete. If it doesn't, open the Services tab in Task Manager, find Radarr, right click and choose "Start"

Don't forget to use UNC paths like `\\Server\Share` instead of mapped network drives like `M:\Movies`.


### macOS ###

* Install [Homebrew](https://brew.sh)
* Install latest mono frameworks: brew install mono
* Download release to desired folder (cd to that folder then run this command): curl -L -O $( curl -s https://api.github.com/repos/Radarr/Radarr/releases | grep linux.tar.gz | grep browser_download_url | head -1 | cut -d \" -f 4 )
* Expand the file: tar -xvzf Radarr.develop.*.linux.tar.gz
* Remove the archive: rm Radarr.develop.*.linux.tar.gz
* Move into the new directory: cd Radarr
* Start with: mono Radarr.exe
* Optionally use screen, cd into the Radarr directory, use "screen", then "ls" to verify the directory, then "mono Radarr.exe", control+A+d to detach from the screen.


### Debian / Ubuntu ###

Install dependencies:

    apt update && apt install libmono-cil-dev curl mediainfo

Now proceed to [Manually Install Radarr](/Radarr/Radarr/wiki/Installation#manually-install-radarr) or use [Install on Debian 8 and Ubuntu 16.04](http://www.htpcguides.com/install-radarr-on-debian-8-jessie/).

If you are on Ubuntu 16.04 or earlier, you should also update your mediainfo to the latest using [the official releases](https://mediaarea.net/en/MediaInfo/Download/Ubuntu).

### Ubuntu / Automated PlexGuide Installer ###

NOTE: PlexGuide Installs Docker on your Machine

1. Install PlexGuide from [https://plexguide.com](https://plexguide.com) - [GITHUB](https://github.com/Admin9705/PlexGuide.com-The-Awesome-Plex-Server) on a Clean UB16/UB18 machine
2. Select "Program Suite Installer"
3. Type either radarr, radarr4k ,or radarrhdr
4. Radarr will install in under 15 seconds
5. Follow screen instructions on how to access (example radarr - radarr.domain.com, ipv4:7878, domain:7878)

![](https://plexguide.com/news/wp-content/uploads/2018/08/Snip20180824_87.png)

### Fedora / CentOS ###

Install dependencies (Fedora):

    dnf install mono-core mono-devel mono-locale-extras curl mediainfo

Install dependencies (Centos):
   
    yum install mono-core mono-devel mono-locale-extras curl mediainfo -y

Now proceed to [Manually Install Radarr](/Radarr/Radarr/wiki/Installation#manually-install-radarr).

### Arch Linux ###

[Radarr AUR package](https://aur.archlinux.org/packages/radarr/)

    aurman -S radarr

### Manually Install Radarr ###

Download and extract the latest [release](https://github.com/Radarr/Radarr/releases) from github, changing the url below to match.

    cd /opt
    curl -L -O $( curl -s https://api.github.com/repos/Radarr/Radarr/releases | grep linux.tar.gz | grep browser_download_url | head -1 | cut -d \" -f 4 )
    tar -xvzf Radarr.develop.*.linux.tar.gz

To run Radarr on startup, follow [this Wiki article](https://github.com/Radarr/Radarr/wiki/Autostart-on-Linux) relevent to your Distro.

### FreeBSD Jail
Radarr is in FreeBSDs ports, so if you do not need the latest release, installing it can be achieved by a simple
```bash
pkg install radarr
```
(It comes with an rc-script).

Otherwise, you can install it manually. Before starting, find the latest *.linux.tar.gz* [release](https://github.com/Radarr/Radarr/releases) to use below. The example URL will *not* work.

**FreeNAS 11.1 or newer users** need to do the manual install for jails and must run `pkg lock sqlite3` before starting install.

```bash
pkg update && pkg upgrade
pkg install mono mediainfo sqlite3
#needed this to stop error:Could not find libgdiplus. Cannot test if image is corrupt.: Couldn't load GDIPlus library
pkg install libgdiplus

cd /usr/local/
fetch https://github.com/Radarr/Radarr/releases/download/latest/Radarr.develop.latest.linux.tar.gz
tar -zxvf Radarr.develop.*.linux.tar.gz
rm Radarr.*.linux.tar.gz
echo "/usr/local/bin/mono /usr/local/Radarr/Radarr.exe" > /etc/rc.d/radarr
chmod 555 /etc/rc.d/radarr
#this is needed for updates within Radarr
ln -s /usr/local/bin/mono /bin

restart your jail
use your browser and navigate to jail_ip:7878
```

An alternative rc.d script for FreeBSD jails is listed below which allows you to change the user radarr runs as. Create /etc/rc.d/radarr or /usr/local/etc/rc.d/radarr and paste the following into it:

```
#!/bin/sh
#
# $FreeBSD$
#

# PROVIDE: radarr
# REQUIRE: LOGIN
# KEYWORD: shutdown

# Add the following lines to /etc/rc.conf to enable radarr:
# radarr_enable="YES"

. /etc/rc.subr

name="radarr"
rcvar=radarr_enable

load_rc_config $name

: ${radarr_enable="NO"}
: ${radarr_user:="media"}
: ${radarr_group:="media"}
: ${radarr_data_dir:="/var/db/radarr"}

procname="/usr/local/bin/mono"
command="/usr/sbin/daemon"
command_args="${procname} /usr/local/share/Radarr/Radarr.exe --data=${radarr_data_dir}"

start_precmd="export XDG_CONFIG_HOME=${radarr_data_dir}"

run_rc_command "$1"
```
### Manually Update Radarr From Within Jail ###

```bash
# workaround for sqlite "fdatasync" error that occurs on recent versions (> 3.18?) of sqlite3 
pkg lock sqlite3
pkg update && pkg upgrade
```

if you've happened to upgrade without locking sqlite then check `/var/cache/pkg/sqlite-XXXX` for the 3.18 and force install over it.
```bash
pkg install -f /var/cache/pkg/<sqlite-pkg-name>.tgz
pkg lock sqlite3
```