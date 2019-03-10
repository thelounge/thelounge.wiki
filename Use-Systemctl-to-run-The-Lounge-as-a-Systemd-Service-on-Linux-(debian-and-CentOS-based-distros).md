**If you want to use a service on Debian, [install the official .deb package](https://thelounge.chat/docs/install-and-upgrade#debian-and-ubuntu-based-distributions) instead.**


----


### Use Systemctl to run The Lounge as a Systemd Service on Linux

> systemd is a system and service manager for Linux. systemd is compatible with SysV and LSB init scripts. It can work as a drop-in replacement for sysvinit. Systemd

REF: https://wiki.debian.org/systemd

In this guide I'm using Debian 8 and Centos 7. 

For a detailed guide on how To Use Systemctl, visit this link: [How To Use Systemctl to Manage Systemd Services and Units](https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units)

1: 
* For debian -> Create the file: `/etc/systemd/system/thelounge.service`
* For CentOS -> Create the file: `/usr/lib/systemd/system/thelounge.service`  

2: Copy and paste this content in to the new thelounge.service file:
```
[Unit]
Description=The Lounge IRC client
After=thelounge.service

[Service]
Type=simple
WorkingDirectory=/home/USER
ExecStart=/usr/bin/thelounge start
User=USER
Group=GROUP
Restart=on-failure
RestartSec=5
StartLimitInterval=60s
StartLimitBurst=3

[Install]
WantedBy=default.target
```
**Note for Ubuntu 18.04 LTS users installing TheLounge with `yarn global add thelounge`**
When installing Thelounge this way, TheLounge binary is placed in `/usr/local/bin/` instead `/usr/bin/` so you need to make your systemd script like this
```
[Unit]
Description=The Lounge IRC client
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
WorkingDirectory=/home/USER
ExecStart=/usr/local/bin/thelounge start
User=USER
Group=GROUP
Restart=on-failure
RestartSec=5
StartLimitInterval=60s
StartLimitBurst=3

[Install]
WantedBy=multi-user.target
```
Remember to change user and group.

**## NOTE: This will only work as of version 2.2.2**

If you for some reason want to run on older versions, change `ExecStart=/usr/bin/thelounge start` to `ExecStart=/usr/bin/lounge`

See release notes: https://github.com/thelounge/lounge/releases/tag/v2.2.2

3: Reload systemd to see the new unit `systemctl daemon-reload`

4: Enable the service with the command: `systemctl enable thelounge.service`

5: Start the service with the command: `systemctl start thelounge.service`

6: Check if the service is running: `systemctl status -l thelounge`

If all went well, you should see something like this:
```
root@debian:/# systemctl status -l thelounge
● thelounge.service - The Lounge IRC client
   Loaded: loaded (/etc/systemd/system/thelounge.service; enabled)
   Active: active (running) since ti. 2017-03-14 23:07:35 CET; 34min ago
 Main PID: 13399 (node)
   CGroup: /system.slice/thelounge.service
           └─13399 node /usr/bin/lounge start

mars 14 23:07:35 debian systemd[1]: Started The Lounge IRC client.
mars 14 23:07:35 debian lounge[13399]: 2017-03-14 22:07:35 [INFO] Starting identd server on port 113
mars 14 23:07:35 debian lounge[13399]: 2017-03-14 22:07:35 [INFO] The Lounge v2.2.2 is now running using node 6.10.0 on linux (x64)
mars 14 23:07:35 debian lounge[13399]: 2017-03-14 22:07:35 [INFO] Configuration file: /root/.lounge/config.js
mars 14 23:07:35 debian lounge[13399]: 2017-03-14 22:07:35 [INFO] Available on http://192.168.x.x:9000/ in private mode
mars 14 23:07:35 debian lounge[13399]: 2017-03-14 22:07:35 [INFO] Press Ctrl-C to stop
mars 14 23:07:35 debian lounge[13399]: 2017-03-14 22:07:35 [INFO] User xxxxxxx loaded
```

To stop the service, type: `systemctl stop thelounge` and to restart: `systemctl restart thelounge`

You now have a service which starts automatically at boot, and to easily start and stop The Lounge!

Enjoy! :+1:

NOTE2: lounge.deb package can be located at the bottom of the [latest release](https://github.com/thelounge/lounge/releases/latest) to add this automatically.