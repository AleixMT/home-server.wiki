Samba is a protocol for sharing files in a network. It uses port 445 by default to receive incoming transmissions. It is also available in many platforms, including Windows.

## Samba Server
### Samba global config

The first thing that we need to know is that the Samba server will only be attackable from inside of the LAN or, equivallenty, when connected to the VPN. This is to avoid opening any port in the router, so the Samba share is either behind the NAT or behind the VPN authentication and not easily accessible from the Internet.

In this case we will be using this Digital Ocean tutorial to [set up a Samba share for an organization](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-samba-share-for-a-small-organization-on-ubuntu-16-04). The first thing we need to do is update the system and install samba with our package manager:

```bash
sudo apt-get update && sudo apt-get install samba

```

Then we stop Samba NetBIOS server because we will not need it for our purposes:

```bash
sudo systemctl stop nmbd.service
sudo systemctl disable nmbd.service

```

Also, to avoid security risks while we are setting up Samba, stop the service:

```bash
sudo systemctl stop smbd.service

```

Samba’s file configuration is located in `/etc/samba/smb.conf` make a backup copy of it and edit the file using `sudo` permissions.

```bash
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.bak
sudo nano /etc/samba/smb.conf

```

We now need to define configuration for our server, in the global section, and configuration for the shares, in the share section. 

In the global section we will define a standalone server of Samba which is the server that shares files, we will bind to the interface that we will receive the packets from, and will disable NetBIOS config because we are not using it. We should keep the default port in this case, because this service is not directly exposed to the Internet and because it will ease the configuration on the client side.

Also I discovered a bug that makes the server refuse connection when connecting from a VPN if you are using the interfaces option. That is why I also added the interface of the VPN, and it seemed to solve the issue. This bug could be solved by restarting Samba, and then you could access samba shares from the VPN, but of course it was not acceptable entering into a SSH connection to restart the samba service every time we boot the server.

```
[global]
        server string = samba_arbitrary_server_name
        server role = standalone server
        interfaces = lo your_network_interface (enp3s0) your_VPN_network_interface(tun0)  # this gives problems
        bind interfaces only = yes  #  this  gives problems
        disable netbios = yes
        smb ports = 445
        log file = /var/log/samba/smb.log
        max log size = 10000

```

To know our interfaces we can use:

```bash
ip link

```

To test our config files syntax we can use:

```bash
testparm

```

To install and control in Fedora we can use:

```bash
sudo dnf install samba
sudo systemctl enable smb
Configuring users and shares

```

Now we may add new users to the server, which will be the users that will access the different shares with different restrictions. We can apply some granularity and give a private share to each user, define an admin account that can access all the shares and a sambashare group that contains the common shares.

Create the samba directory root and set it to sambashare group:

```
sudo groupadd sambashare
sudo mkdir /srv/sambashare/
sudo chown :sambashare /srv/sambashare/

```

Create an user for each share with its own directory and set its permissions and add and enable the user in samba:

```
sudo mkdir /srv/samba/USERNAME
sudo adduser --home /srv/samba/USERNAME --no-create-home --shell /usr/sbin/nologin --ingroup sambashare USERNAME
sudo chown USERNAME:sambashare /srv/samba/USERNAME/
sudo chmod 2770 /srv/samba/USERNAME/
sudo smbpasswd -a USERNAME
sudo smbpasswd -e USERNAME

```

We will set the users bigdata, elbondur, media, workspace, shared and pr0n, each for a certain purpose. For each user we will need to set a password for its user account of the system (which presumably we will not use since we can not even log into these user accounts with su) and also a password for the Samba server. You can keep it the same for simplicity.

For the admin account and the everyone’s share then:

```bash
sudo mkdir /srv/samba/everyone
sudo adduser --home /srv/samba/everyone --no-create-home --shell /usr/sbin/nologin --ingroup sambashare admin

sudo chown admin:sambashare /srv/sambashare/everyone/
sudo chmod 2770 /srv/sambashare/everyone/
sudo smbpasswd -a admin
sudo smbpasswd -e admin
sudo groupadd admins
sudo usermod -G admins admin

```

In fedora, to add an user:
```bash
sudo adduser -b /srv/samba/everyone --no-create-home --shell /usr/sbin/nologin --gid sambashare admin -N

```

With this configuration we can add and remove users from the admins group to delete and add new admins.

We now may add the shares for every user and the common user folder.

```
[elbondur]
   path = /samba/elbondur
   browseable = yes
   writeable = yes
   read only = no
   force create mode = 0660
   force directory mode = 2770
   valid users = elbondur @admins


[media]
   path = /samba/media
   browseable = yes
   writeable = yes
   read only = no
   force create mode = 0660
   force directory mode = 2770
   valid users = media @admins


[bigdata]
   path = /samba/bigdata
   browseable = yes
   writeable = yes
   read only = no
   force create mode = 0660
   force directory mode = 2770
   valid users = bigdata @admins


[pr0n]
   path = /samba/pr0n
   browseable = yes
   writeable = yes
   read only = no
   force create mode = 0660
   force directory mode = 2770
   valid users = pr0n @admins

[shared]
   path = /samba/shared
   browseable = yes
   writeable = yes
   read only = no
   force create mode = 0660
   force directory mode = 2770
   valid users = shared @admins

[everyone]
   path = /samba/everyone
   browseable = yes
   read only = no
   force create mode = 0660
   force directory mode = 2770
   valid users = @sambashare @admins

```

We should check with `testparm` if everything is okay before launching our server:

```bash
sudo systemctl start smbd.service

```

### Mount partitions into shares

We may want to mount some disks into our shares in order to fill it with our files and data. To do so we can add a folder to one of our shares and mount there the disk that we want. You can see what disks are present using the command:

```bash
sudo fdisk -l

```

For example, to mount a NTFS partition located in `/dev/sda1` into elbondur Samba share:

```bash
# Create mount point
sudo mkdir /samba/elbondur/disk
sudo chown -R elbondur:sambashare /samba/elbondur # This may not work entirely because of read-only file system if you are using dual-boot
# Mount the NTFS device into the folder disk, in the “elbondur” share
sudo mount -t ntfs -o nls=utf8,umask=0222 /dev/sda1 /samba/elbondur/disk

```

After that you should be able to access your partition from your samba share.


Service
With VPN access
Samba
192.168.0.155:445 UDP ?

| Service | With VPN access |
| ------------- | ------------- |
| Samba| 192.168.155.155:445 UDP (?) |


### Mount partitions into shares permanently

You may also want to mount your partitions on boot time. The problem is that maybe you are using removable drives that can or can not be present on boot time, and thus give an error in boot time, which is critical. What we have to do is mount the drives permanently in /etc/fstab but with the nofail flag after the auto flag as described in [this askUbuntu question](https://askubuntu.com/questions/14365/mount-an-external-drive-at-boot-time-only-if-it-is-plugged-in). 

To see the different drives available with its UUID, which you will need to mount permanently on boot you can use the `blkid` command.

You should also know about the [difference between the UUID and the PARTUUID](https://askubuntu.com/questions/1268154/is-it-better-to-use-uuid-or-partuuid-to-automount-hdd-with-fstab), because you may want to use that instead of the UUID. 

With the necessary data we add our configuration to `/etc/fstab`:

```
# SHARED_DATA
UUID=46CEE52101451CEA                     /samba/shared/disk      ntfs    auto,nofail,noatime,rw,user    0    0
# BIG_DATA
UUID=7084B89484B85E72                     /samba/bigdata/disk     ntfs    auto,nofail,noatime,rw,user    0    0
# DAT
UUID=7E6C5DD36C5D86B5                     /samba/pr0n/disk        ntfs    auto,nofail,noatime,rw,user    0    0
# EL_BON_DUR
UUID=ACB440F4B440C316                     /samba/elbondur/disk    ntfs    auto,nofail,noatime,rw,user    0    0
# LA_BONA_MEDIA
UUID=DE82FD3882FD15AD                     /samba/media/disk       ntfs    auto,nofail,noatime,rw,user    0    0

```

To debug the configuration we just introduced you can use:

```bash
sudo mount -fav

```

Note that actually the `-f` flag gave me error for the NTFS drives

To actually apply the config in `/etc/fstab` to mount the drives that we configured you can also use: 

```bash
sudo mount -av

```

## Samba client
Samba can be used from many platforms and in a variety of ways.

### Android (total commander)

Download [Total Commander from the Google Play Store](https://play.google.com/store/apps/details?id=com.ghisler.android.TotalCommander&hl=en&gl=US). Also you will need to install the [LAN plugin of Total Commander](https://play.google.com/store/apps/details?id=com.ghisler.tcplugins.LAN&hl=en&gl=US) to connect to a Samba server.

Then on the home page of Total Commander add a new LAN server. You will need to use the LAN IP of the server. The port will not be asked, but anyway it is the default one. You will be asked also for the user name and its password. You can leave the default options and leave checked the options to use the master password and to use SMBv2, which is the current version of the Samba protocol. 

Add a server for each user and check that you can access their file systems regarding its actual permissions in the server, for example, that each user can access its own share and the everyone share, and that the admin can access all shares.  


### Android (Kodi)

You can download kodi in many different platforms in the regular ways, such as the Google Play Store on Google, and installer for Windows or Linux. Kodi is basically an open-source media streaming client. You can add sources to it locally, but in this case we will use our Samba share to add contents to it. To do so, go to any content tab, such as movies, and tap / click on add sources. Then, select add a network location then tap on add SMB or Windows Network and then add the credentials and data needed for entering to one of our users accounts. 

You will see your device's contents in kodi’s player and you can stream to your clients just by browsing the filesystem.


### Windows

On Windows Samba can be used natively in the file explorer. Go to This PC → Computer tab → Add Network location → You will be prompted with the direction of the server with the format:

```
\\SERVER_HOSTNAME_OR_IP\SHARE_NAME

```

For example, in one of our cases, either from inside the LAN or connected via our VPN:

```
\\192.168.0.155\bigdata

```

And then we would be prompted in a window with the credentials to access that share.


### Linux

You can mount a remote folder with a file manager in a similar manner as what you do in Windows. But you can also use the terminal to connect to the Samba server and explore its data using only CLI like in this [tutorial](https://tldp.org/HOWTO/SMB-HOWTO-8.html).

To list the shares in a host:

```bash
smbclient -L HOSTNAME

```

Then you can connect the client to a certain share:

```bash
/usr/bin/smbclient \\zimmerman\public mypasswd  # Escape \

```

Then the Samba prompt will appear and you can manipulate that file system using the available commands.

It seems that you can also mount a samba partition using the smbmount command, but it did not work for me.


