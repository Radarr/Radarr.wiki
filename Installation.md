### Debian/Ubuntu ###

Install requirements:

    apt update && apt install libmono-cil-dev curl mediainfo

Change to the install directory. In this case, /opt.

    cd /opt

Get the latest tar link from https://github.com/Radarr/Radarr/releases and pull it to the install directory with wget.

    wget https://github.com/Radarr/Radarr/releases/download/v0.2.0.99/Radarr.develop.0.2.0.99.linux.tar.gz

Extract the tar file.

    tar -xvzf Radarr.develop.0.2.0.99.linux.tar.gz

### Arch Linux ###
Available in AUR:

    https://aur.archlinux.org/packages/radarr/

# Autostart systemd

Create the service file.

    touch /usr/lib/systemd/system/radarr.service

Open with nano or an editor of your choice.

    nano /usr/lib/systemd/system/radarr.service

Paste this and change user/group to whatever user you want to run the service.

```
[Unit]
Description=Radarr Daemon
After=syslog.target network.target

[Service]
User=<service username>
Group=<service group>

Type=simple
ExecStart=/usr/bin/mono /opt/Radarr/Radarr.exe -nobrowser
TimeoutStopSec=20
KillMode=process
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Create the symlink.

    systemctl enable radarr.service

Start the service.

    service radarr start

Confirm the service is running.

    service radarr status

Navigate to http://ipaddress:7878