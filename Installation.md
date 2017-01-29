### Debian/Ubuntu ###

Install requirements:

    apt update && apt install libmono-cil-dev curl mediainfo

Change to the install directory. In this case, /opt.

    cd /opt

Get the latest tar link from https://github.com/Radarr/Radarr/releases and pull it to the install directory with wget.

    wget https://github.com/Radarr/Radarr/releases/download/v0.2.0.99/Radarr.develop.0.2.0.99.linux.tar.gz

Extract the tar file.

    tar -xvzf Radarr.develop.0.2.0.99.linux.tar.gz

### Fedora ###

Install requirements:

    dnf install mono-core mono-devel mono-locale-extras curl mediainfo

Then follow the "Ubuntu/Debian instructions" and "Autostart systemd instructions" from there.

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

### **WINDOWS**

Create a new folder called Radarr in your desired installation location

`Default Location = C:\ProgramData\Radarr`

Place the contents of the .zip with in the folder.

`After extraction = C:\ProgramData\Radarr\Radarr` 

Rename the extracted folder to Bin

`Example = C:\ProgramData\Radarr\Bin`

Once this is done open the folder

`Run = ServiceInstall.exe`

Radarr should now be installed as a service and auto started, check it is running by Navigating to localhost:7878 if the Web-ui opens installation is complete, if nothing happens open task Manager.

`Click the services Tab and find Radarr, Right click and choose "Start"`

This should now be complete. 


