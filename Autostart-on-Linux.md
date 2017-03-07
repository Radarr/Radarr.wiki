## Systemd

Most modern Linux distributions have switched to systemd, which involves a simple service file which gets enabled and started.

### Service File
Be sure to change the `User`, `Group` and path for both `mono` and `Radarr.exe` to match your installation. The file should be named `radarr.service` and the best place for it is `/etc/systemd/system/`. Alternative locations like `/usr/lib/systemd/system/` and `/lib/systemd/system/` may depend on the distribution used.

```
[Unit]
Description=Radarr Daemon
After=syslog.target network.target

[Service]
User=user
Group=group

Type=simple
ExecStart=/usr/bin/mono /usr/lib/radarr/Radarr.exe -nobrowser
TimeoutStopSec=20
KillMode=process
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

### Enable and Start Radarr
    systemctl enable radarr.service
    systemctl start radarr.service

### Check Radarr Status
    $ sudo systemctl status radarr
    ● radarr.service - Radarr Service
       Loaded: loaded (/usr/lib/systemd/system/radarr.service; enabled; vendor preset: disabled)
       Active: active (running) since Tue 2017-03-07 10:23:44 PST; 5min ago
     Main PID: 19978 (mono)
        Tasks: 16 (limit: 4915)
       Memory: 114.6M
          CPU: 9.331s
       CGroup: /system.slice/radarr.service
               └─19978 /usr/bin/mono --debug /usr/lib/radarr/Radarr.exe -nobrowser -data=/var/lib/radarr
    Mar 07 10:23:44 apollo systemd[1]: Started Radarr Service.


If Radarr does not restart after an update, add the following to your systemd service unit:

    ExecStop=-/usr/bin/mono /tmp/radarr_update/Radarr.Update.exe "ps aux | grep Radarr | grep -v grep | awk '{ print $2 }'" /tmp/radarr_update /opt/Radarr/Radarr.exe

## Upstart
Using Upstart allows for more advanced features, such as start/stop and automatic restart if it crashes.

### Radarr Upstart File
The upstart file should be saved as `/etc/init/radarr.conf`.

```bash
description "Upstart Script to run Radarr as a service on Ubuntu/Debian based systems, as well as others"

#Set user and group for the process
setuid user
setgid group

# Install directory
env DIR=/opt/Radarr

start on runlevel [2345]
stop on runlevel [016]

respawn

exec mono --debug $DIR/Radarr.exe
```

### Start Radarr
    sudo start radarr


## LSB init-script (Debian/Ubuntu)

### Init File
The init.d file should be saved as `/etc/init.d/radarr`

```bash	

    #!/bin/bash
     
    ### BEGIN INIT INFO
    # Provides:          radarr
    # Required-Start:    $local_fs $network $remote_fs
    # Required-Stop:     $local_fs $network $remote_fs
    # Default-Start:     2 3 4 5
    # Default-Stop:      0 1 6
    # Short-Description: radarr
    # Description:       Radarr
    ### END INIT INFO
     
    . /lib/lsb/init-functions
     
    #set -e
     
    NAME=radarr
    DESC="Radarr"
    MONO=$(which mono)
     
    DAEMON=/opt/radarr/Radarr.exe
    DAEMONOPTS=""
     
    PIDDIR=/var/run/${NAME}
    PIDFILE=${PIDDIR}/${NAME}.pid
     
    RUNASUSER=user
    RUNASGROUP=group
    RUNAS=$RUNASUSER:$RUNASGROUP

    DATADIR=/home/$RUNASUSER/
     
    if ! [ -r ${DAEMON} ]; then echo "Can't read: ${DAEMON}" 2>&1; exit 1; fi
    if ! [ -x ${MONO} ]; then echo "Not executable: ${MONO}" 2>&1; exit 1; fi
    if ! [ -d ${DATADIR} ]; then echo "No such directory: ${DATADIR}" 2>&1; exit 1; fi
     
    if [ ! -d ${PIDDIR} ]; then
            mkdir -p ${PIDDIR}; chown ${RUNASUSER}:root ${PIDDIR}; chmod 0750 ${PIDDIR};
    fi
     
    do_start() {
            RETVAL=1
            if [ -e ${PIDFILE} ]; then
                    if ! kill -0 $(cat ${PIDFILE}) &> /dev/null; then
                            rm -f $PIDFILE
                    fi
            fi
     
            log_daemon_msg "Starting ${DESC}" "${NAME}"
            if pgrep -f "^${MONO} ${DAEMON}" > /dev/null 2>&1; then
                    log_progress_msg "(already running?)"
            else
                    start-stop-daemon -q -d ${DATADIR} -c $RUNAS --start --background --make-pidfile --pidfile $PIDFILE --exec $MONO -- $DAEMON $DAEMON_OPTS
                    RETVAL=$?
            fi
            log_end_msg $RETVAL
    }
    do_stop() {
            RETVAL=1
            log_daemon_msg "Stopping ${DESC}" "${NAME}"
            if ! pgrep -f "^${MONO} ${DAEMON}" > /dev/null 2>&1; then
                    log_progress_msg "(not running?)"
            else
                    start-stop-daemon -q --stop --pidfile $PIDFILE --retry 15
                    RETVAL=$?
            fi
            log_end_msg $RETVAL
     
    }
     
    case "$1" in
      start)
            do_start
       ;;
      stop)
            do_stop
       ;;
     
      status)
            status_of_proc -p $PIDFILE $DAEMON $NAME && exit 0 || exit $?
       ;;
     
      restart|force-reload)
            do_stop;
            do_start;
       ;;
      *)
            N=/etc/init.d/$NAME
            echo "Usage: $0 {start|stop|status|restart|force-reload}" >&2
            exit 1
       ;;
    esac
     
    exit 0
```

### Make init.d script executable
`sudo chmod +x /etc/init.d/radarr`

### Run insserv
`sudo insserv -v radarr`

Note: May need to run `sudo ln -s /usr/lib/insserv/insserv /sbin/insserv` first if insserv is not found.

## Start init.d script
`sudo /etc/init.d/radarr start`

Note: The script by default runs as root. I suggest adding an radarr user (`useradd -m -d /var/lib/radarr --gid nogroup radarr`) and adjusting the script so that RUNASUSER=radarr & RUNASGROUP=nogroup.

## FreeBSD/FreeNAS
https://raw.github.com/tofagerl/freedrone/master/nzbdrone

## Supervisor

```
[program:Radarr]
command=/usr/bin/mono --verbose /path/to/Radarr.exe -nobrowser
autostart=true
autorestart=true
stderr_logfile=/var/log/supervisor/radarr.err.log
stdout_logfile=/var/log/supervisor/radarr.out.log
user=<username>
```