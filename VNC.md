VNC allows you to display a virtual desktop environment of a machine. This is ideal for remote machines or machines that do not have a screen.

I personally have tried it and I do not like how the desktop environments are generated. Also all the information is not ciphered, so even though we can use our VPN it is still a not very good protocol. Also the configuration is kinda messy. I ended up having my PC desktop environment linked to the desktop environment of the VNC server.

### Server
Using [this tutorial on digital ocean](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-vnc-on-ubuntu-20-04) we can see that actually the configuration is quite simple.

Install tightvncserver by typing:

```bash
sudo apt install tightvncserver

```

First do a copy of `~/.vnc/xstartup` 

```bash
cp ~/.vnc/xstartup ~/.vnc/xstartup.bak

```

And then introduce this text into the file:

```bash
#!/bin/sh
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
export XKL_XMODMAP_DISABLE=1
export XDG_CURRENT_DESKTOP="GNOME-Flashback:GNOME"
export XDG_MENU_PREFIX="gnome-flashback-"

[ -x /etc/vnc/xstartup ] && exec /etc/vnc/xstartup
[ -r $HOME/.Xresources ] && xrdb $HOME/.Xresources
xsetroot -solid grey
vncconfig -iconic &

gnome-session --builtin --session=gnome-flashback-metacity --disable-acceleration-check --debug &

```

You can start an instance of the VNC Server with:

```
vncserver

```

You can list instances of the VNC server typing:

```
vncserver -list

```

You can kill instances of the service by typing:

```
vncserver -kill :1  # Instead of 1, we can use 2, 3 depending on the killed instance

```

### Deactivating graphical interface
Now that you have a VNC server the best you can do is deactivate the graphical interface so it does not load after booting, in order to make the server faster and with a faster wake-up time. To deactivate the graphical interface:

```bash
sudo systemctl disable gdm3

```

Then you will not load anything in the server screen, instead you may use SSH or VNC to access the server. If you want physical server access, after everything has been loaded (usually after the message announcing that the root file system is clean) what you need to do is press ctrl + alt + F2/3/4… in order to go to a console. Log in with your credentials and start the graphical interface by typing

```bash
sudo systemctl start gdm3

```

You can also stop the graphical interface by typing:

```
sudo systemctl stop gdm3

```

The VNC server will listen to port 5900 + `SESSION_ID` in the LAN interface. In the case of the first session it will be served on port 5900 + 1 = 5901.


## Service
| LAN Access | VPN Access |
| ------------- | ------------- |
| vnc://192.168.155.155 + SESSION_ID | vnc://192.168.0.155:5900 + SESSION_ID |

Making tightvnc a service and controlling it using systemctl

We gotta edit the file sudo nano `/etc/systemd/system/vncserver@.service` and introduce the next text; changing our own value of User, Group, WorkingDirectory, the username in the value of PIDFILE to match your username, the color depth (default to 24-bit) and resolution (default 1280x800)

```
[Unit]
Description=Start TightVNC server at startup
After=syslog.target network.target

[Service]
Type=forking
User=sammy
Group=sammy
WorkingDirectory=/home/sammy

PIDFile=/home/sammy/.vnc/%H:%i.pid
ExecStartPre=-/usr/bin/vncserver -kill :%i > /dev/null 2>&1
ExecStart=/usr/bin/vncserver -depth 24 -geometry 1920x1080 :%i
ExecStop=/usr/bin/vncserver -kill :%i

[Install]
WantedBy=multi-user.target

```

Reload unit service files:

```bash
sudo systemctl daemon-reload

```

And enable the new service. 

```bash
sudo systemctl enable vncserver@1.service

```

You can now manage it as another service with the usual commands:

```bash
sudo systemctl start vncserver@1
sudo systemctl stop vncserver@1
sudo systemctl restart vncserver@1
sudo systemctl status vncserver@1
sudo systemctl enable vncserver@1
sudo systemctl disable vncserver@1

```

## Client
### Android
In Android you can use the VNC client [VNC viewer](https://play.google.com/store/apps/details?id=com.realvnc.viewer.android&hl=en&gl=US) to open a VNC session from your VNC server.