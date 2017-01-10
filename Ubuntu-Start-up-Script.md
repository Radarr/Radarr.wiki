`administrator@app01:~$ cat /etc/init/radarr.conf`
```
description "Upstart Script to run Radarr as a service on Ubuntu/Debian based systems"

#Set username for the process.
setuid administrator
setgid administrator

#Install directory.
env DIR=/opt/radarr

#Data directory.
env DATA=/home/administrator/.config/radarr

start on runlevel [2345]
stop on runlevel [016]

respawn

exec mono --debug $DIR/Radarr.exe --data=$DATA
```