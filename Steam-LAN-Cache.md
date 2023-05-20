This is a software that allows us to cache downloads from different sites, in our case we are going to do it to cache games that we download from Steam. This will work by making your computer resolve steam.com and your desired hostnames to the IP of our home server instead of the IP of `steam.com`. This will make sure that when we need a steam game, our home server will be the one giving us the download and not the actual servers of steam. The thing is, that the things that we download for a second time will already be in the cache, and thus the download is happening in the LAN and does not involve an Internet server. This speeds up the download time significantly. 

Notice that I have not made this feature fully working since a DNS custom server is involved. You can skip this part if you are not interested.

For this you have to use resolve DNS of `steam.com` to your own computer. You can do that if your router offers that functionality, but mine does not, at least in the user mode since I do not have admin access to the router (as usual in routers of telephone companies). 

Because of that we will need to use a DNS resolver such as LAN-DNS cache that luckily comes with the Steam LAN cache that we are going to install. This will set up the cache and a custom DNS server that clients must point to to use the cache.

If you have a vendor that offers you a router with more DNS options, you can:
* Modify the primary DNS server of the router to point to the IP address where we have our DNS server, this will make that all the clients in your LAN will always try to use your cache for serving DNS, and then the cache will be used by all the clients transparently, with no additional configuration in the clients. 
* Set up your own DNS rules in the router so the domains `steam.com` and others point to your home server. 

We will use the [software monolithic](https://lancache.net/docs/containers/monolithic/) and [LAN cache](https://lancache.net/docs/containers/dns/) to build our steam content cache.

## Server
### Previous setup

I am following [this youtube video on how to set a LAN home server](https://www.youtube.com/watch?v=cSi-NOlomLc&t=1516s).

First of all, install docker following [this](https://github.com/AleixMT/home-server/wiki/Docker).

We also need to clone the clone lancache repository as in stated [in their quickstart](https://lancache.net/docs/) into the drive that we want to use as LAN cache and take a look into its .env file because we need to set our own IP addresses and configuration, particularly, I set `CACHE_DISK_SIZE` to the size in MegaBytes of the Drive used for the cache, changed the `UPSTREAM_DNS` to `1.1.1.1` because it is faster and also set `DNS_BIND_IP` and `LANCACHE_IP` to the IP of my home server `192.168.0.155`. Also, you probably need to modify the file docker-compose.yml in order to make the services start on boot:

```
git clone https://github.com/lancachenet/docker-compose/ lancache
cd lancache
nano .env  # Set up common variables

```

In the .env file you need to set up the IP and other network configuration, these are the important:

```
# Where we serve lancache content (0.0.0.0 means all interfaces, even the VPN interface)
LANCACHE_IP=0.0.0.0
# Where we serve lancache DNS content (0.0.0.0 means all interfaces, even the VPN interface)
DNS_BIND_IP=0.0.0.0
# Where we will redirect DNS petitions if we can not solve it in our cache
UPSTREAM_DNS=1.1.1.1
# Place where we will store the cache, by default in the folder lancache in the same cloned repository
CACHE_ROOT=./lancache
# Maximum size of cache, select a slightly smaller number than the actual space you have left.
CACHE_DISK_SIZE=460000m
```

Also, you can remove the option to have the LAN cache always on.
```
nano docker-compose.yaml  # Optionally uncomment restart: unless-stopped

```

After that we can create an admin user to our samba shares and put there our lancache in a new disk, so we do not need to access SSH to empty the cache if it is needed, we can directly connect to the admin account of the samba share to do so.

In `/etc/samba/smb.conf`:

```
[admin]
   path = /samba/admin
   browseable = yes
   writeable = yes
   read only = no
   force create mode = 0660
   force directory mode = 2770
   valid users = admin @admins

```

In `/etc/fstab` (if we want to use a whole drive / partition for our cache)

```
# LAN_CACHE
UUID=b6329ff9-404f-4c04-91fa-b3849a427cda    /samba/admin/lancache    ext4    auto,nofail,noatime,rw,user    0    0
Adding our own DNS name system in the cache

```

Now we must go back to the `docker-compose.yaml` file, and add the lines:

```
    volumes:
      - /root/custom.db:/etc/bind/cache/custom.db

```

into the lancache-dns configuration, under the tag `dns`. This will mount a file in this path that can be filled with BIND definitions to add new hostnames to our LAN, apparently. 

We need to add to the file new entries with the following format:

```
notes.<your domain>        A       10.0.0.230

```
In our case we will add a hostname for our router, an alias for our server so our global hostname can be resolved locally when we are on the LAN or the VPN. We can also add other DNS for all the machines / services that you desire from your net. Make sure they have a static IP via DHCP assigned in previous steps, though. 

```
router.lan.net        A       192.168.0.1
Sensible#2       A       192.168.0.155
dst-server.lan.net       A       192.168.0.155
server.lan.net        A        192.168.0.155
phone.lan.net        A        192.168.0.156
laptop.lan.net        A        192.168.0.157
3ds.lan.net        A        192.168.0.159

jackett.lan.net       A       192.168.0.155
sonarr.lan.net       A       192.168.0.155
transmission.lan.net       A       192.168.0.155
homer.lan.net        A        192l.168.0.155

```

Now we have new hostnames for our network. 

### Installation

Then apply changes to Samba, mount file systems in `/etc/fstab` and install LAN cache by:

```bash
sudo systemctl restart smbd
sudo mount -av 
cd lancache
sudo docker-compose up -d

```

After this our LAN cache is already up and running. We can see the logs by using:

```bash
sudo docker container ls  # Obtain the DOCKER_ID
sudo docker exec -it DOCKER_ID tail -f /data/logs/access.log
```