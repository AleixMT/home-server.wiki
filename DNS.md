We want to have DNS for two reasons:
- Access our services easily, avoiding the usage of the IP addresses
- Needed to build a reverse proxy with nginx in the next steps

We have many options to add our custom DNS records. From easier to implement and more useful to more difficult to implement and less useful:
- Add our custom DNS records in the router if your router accepts this option. Only a few routers have this option. This is the easier and most useful solution since you do not need extra hardware and also all clients that connect to your network will have your custom DNS records without additional coniguration.
- Build your own DNS server in your network and make the DHCP of the router set the DNS server of the connecting clients to the IP address of your custom DNS server. You can build your DNS server in the server or you can use another machine for this sole purpose, such as a raspberry pi. Of course this option assumes that you can modify this condiguration from the DHCP of your router. This may not be available on all routers and particularly some routers have this configuration, but it is behind an admin password that clients usually do not have access to. 
- Build your own DNS server in your network and make all the clients manually point to your DNS server. This means that configuration is transparent. You may use this if you can not access the DHCP option in your router.
- If you do not have access to this option in your router or you do not want to implement your DNS server, you can simply add records to the `/etc/hosts` file. This file is used locally to solve DNS queries and takes precedence before any other way to resolve the query. The problem with this configuration are two:
  * **Configuration is not transparent**: Each client must edit its `/etc/hosts` file when connecting to our network to access the custom DNS records.
  * **Not portable**: Not all clients can easily access this file such as Android users or embedded devices.

We will explain the second option. We will build our own DNS service in our server. We had access to the option of the DHCP to set the DNS server thanks to obtaining the admin password of our router. 

We will install DNSmasq on our Fedora. We will use [this](https://www.techrepublic.com/article/how-to-configure-dnsmasq-on-fedora-desktop-and-server/) tutorial.

We start by installing DNSmasq:
```bash
sudo dnf install dnsmasq
```

Then, We configure DNSmasq by creating an unprivileged user:
```bash
sudo groupadd -r dnsmasq
sudo useradd -r -g dnsmasq dnsmasq
```

Then we create the DNSmasq configuration:
```bash
sudo rm -f /etc/dnsmasq.conf
sudo nano /etc/dnsmasq.conf
```
Add this to the file:
```
listen-address=127.0.0.1
port=53
bind-interfaces
user=dnsmasq
group=dnsmasq
pid-file=/var/run/dnsmasq.pid
domain-needed
bogus-priv
no-hosts
dns-forward-max=150
cache-size=1000
no-negcache
neg-ttl=3600
resolv-file=/etc/resolv.dnsmasq
no-poll

host-record=router.lan,192.168.155.1
host-record=server.lan,192.168.155.155
```

Notice that we also added some DNS custom records at the bottom.

Edit the file `/etc/resolv.dnsmasq` and add:
```
nameserver 8.8.4.4
ânameserver 8.8.8.8
```
Save and close that file.

Finally, in the `/etc/resolv.conf` file, make sure the only line is:
```
nameserver 127.0.0.1
```

You can test the configuration with:
```bash
sudo dnsmasq --test
```

You should see no errors. That being the case, start up dnsmasq with the command:
```bash
sudo systemctl start dnsmasq
```

Probably you will see an error because of address already in use. This is because Linux systems usually have their own DNS service. I used [this answer](https://askubuntu.com/questions/191226/dnsmasq-failed-to-create-listening-socket-for-port-53-address-already-in-use). Usually this is systemd-resolved. You can stop it by typing:
```bash
sudo systemctl stop systemd-resolved
sudo systemctl disable systemd-resolved
sudo systemctl mask systemd-resolved
sudo update-rc.d systemd-resolved disable  # This does not work
```

To undo what you did:
```bash
sudo systemctl unmask systemd-resolved
sudo systemctl enable systemd-resolved
sudo systemctl start systemd-resolved
sudo update-rc.d systemd-resolved defaults  # This does not work
```

Finally, we’ll enable dnsmasq at boot with the command:
```bash
sudo systemctl enable dnsmasq
```

If you still have problems you can use:
```bash
killall dnsmasq  # To kill instances of dnsmasq
sudo netstat -tulpn  # To see which ports are being listened
```

## Clients

### Windows
Go to the properties of your network. Then go to "edit configuration of the adapter". There select IPv4 and click on properties button.

On the bottom of the Window you may find a bullet that lets you configure the primary and secondary DNS servers.

### Linux
Go to `/etc/resolv.conf` and write `nameserver 192.168.155.155` to use our server as DNS server.

### Android
In the advanced properties of the network you may have the option to select manually your DNS servers.
