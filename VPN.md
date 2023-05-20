OpenVPN is a full-featured SSL VPN (virtual private network). It implements OSI layer 2 or 3 secure network extension using the SSL/TLS protocol. It is an open source software and distributed under the GNU GPL. A VPN allows you to connect to the Internet securely using an unsecured public network such as a public Wi-Fi network at the airport or hotel.

This works similarly to a proxy server, because the client machine is not connected directly to the server that we want to communicate to, instead there is an intermediate server (proxy / VPN server) that is the one who is actually connecting to the requested service. 

The difference is that in a proxy server communication has not got extra encryption, but in a VPN the information interchanged between the VPN server and the client is completely cyphered point to point, so any listener located between these two nodes can not know where are we connecting and what are we doing.

Of course though, the VPN server surfs the Internet as any other machine would, so from the VPN server to the actual requested server the information is not extra encrypted by the VPN. And even though application protocols have encryption, the ISP after the VPN server can know where we are connecting since we are using the public IP of the requested server. 

The default port of openVPN is 1194.

## Server

I am using many guides and different sources of knowledge in this part, mainly [this one](https://www.cyberciti.biz/faq/howto-setup-openvpn-server-on-ubuntu-linux-14-04-or-16-04-lts/), which is based in [this](https://github.com/angristan/openvpn-install) GitHub project. In order to follow it first we need to download a script to configure our VPN based on a set of questions. Grab the script and execute it by using:

```bash
wget https://git.io/vpn -O openvpn-install.sh
sudo chmod +x openvpn-install.sh
sudo bash openvpn-install.sh
```

You need to run the script as root and have the TUN module enabled. I did not worry about this last thing and it went fine though.

The first time you run it, you'll have to follow the assistant and answer a few questions to set up your VPN server.

It will ask for the public IP / hostname of our server. We will write our dDNS hostname Sensible#2.

It will ask for protocol and we will choose number 1, UDP.

We will set the port used to the one that we configured the forwarding: Sensible#5

It will ask for the DNS server for the client. We need to choose the current system resolvers, so we are the ones solving the DNS, and there are no leaks. You can choose another provider, it will work, but this provider will know which web pages are you visiting. The traffic is encrypted, but the DNS queries are not. If you want to use custom DNS rules, you way use the resolver in the router at `192.168.155.1`.

It will also ask for a name of the first client. So you can add the first client right away. 

When OpenVPN is installed, you can run the script again, and you will get the choice to:
* Add a client
* Remove a client
* Uninstall OpenVPN

Rerun the script to generate as much entries as users you will need connecting to your VPN. 

In the home of the root directory `/root/*.ovpn` you will have `.ovpn` files. These are the client configuration files. Download them from your server and connect using your favorite OpenVPN client. 

Now the VPN server is installed and can be easily modified to add and remove authorized users from it using the openvpn script. 

You can see the added configuration in:

```bash
sudo systemctl status openvpn-iptables.service
sudo more /etc/openvpn/server/server.conf
```

Remember to edit the configuration in `/etc/openvpn/server/server.conf` and change:

```
Verb 3
```

to:

```
Verb 0
```

So we do not leave any information on the VPN server.  

Also if we want to access other LAN machines when we are connected to the VPN as if we are in the same LAN we need to add to the `server.conf` file the following lines to add a route with the subnet of the remote network to `/etc/openvpn/server.conf` and restart openvpn:

```
# In /etc/openvpn/server/server.conf if server's LAN is 192.168.0.0/24 add
push "route 192.168.0.0 255.255.255.0" 
```

Also, to allow clients of the VPN to access each other we need to add to `/etc/openvpn/server.conf` the following and restart the server. I did not do this though, but can be interesting for sharing files in a easy and safe way between two machines:

```
# In /etc/openvpn/server/server.conf add
client-to-client
```

To control the service you can use:
* To stop: `sudo systemctl stop openvpn-server@server.service`
* To start: sudo systemctl start openvpn-server@server.service
* To restart: `sudo systemctl restart openvpn-server@server.service`
* To see status: `sudo systemctl status openvpn-server@server.service`

The VPN server will listen to port Sensible#5 on the server. This connection has to be forwarded to the VPN server. In this case because we are using an external tool, we can not (easily) modify the ports so we will use the same internal LAN port to receive the incoming VPN requests. Also, it does not make sense having two ways of attacking a VPN depending on if you are or not inside the LAN, since you are using VPN to actually connect to a machine as if you are on the same LAN as it, because of that you will never attack the VPN from inside the LAN. 


| Service | WAN port | LAN port |
| ------------- | ------------- | ------------- |
| VPN | Sensible#5 / UDP | Sensible#5 / UDP |


| Origin machine | VPN attackable in |
| ------------- | ------------- |
| Outside of LAN (WAN) | Sensible#2:Sensible#5 |


Also, because of our new way of connecting to our home LAN we could delete the port forwarding rule of SSH from our router in order to hide our SSH service from the outside world and only connect to it when using our VPN, since without this rule SSH would only be attackable if we are on the same LAN. We will keep things like this but also now notice that there is a new way of connecting to our SSH service from outside of our LAN, now with two layers of security, the SSL security that comes with SSH in the application layer and the TLS that comes with the VPN in the network layer:

| Service | With VPN access |
| ------------- | ------------- |
| SSH | Sensible#2:Sensible#6 TCP |

We found that openvpn can have trouble if we are using the default IP direction and network that come with the router 192.168.1.x or 192.168.0.x that is why we went into the router and in the configuration of the DHCP we changed our net to be 192.168.155.x, wo we will not run into any trouble when we connect from outside using the VPN.


## Client
### Linux

Copy the `*.ovpn` configuration file for each client that you add with the script from the `$HOME` folder of the client machine by using internet access or a simple USB stick. For example we can use SSH:

```bash
scp root@dst-server.ddns.net: /etc/openvpn/client.ovpn
```

Or copy it manually if we can transfer the file in [another way](https://github.com/AleixMT/home-server/wiki/File-Transmissions)

```
sudo cp client.ovpn /etc/openvpn/client.conf
```

You also need to install openVPN on the client machine:

```bash
sudo apt install openvpn
```

To connect to the VPN using the generated `.ovpn` file for the client from the CLI:

```bash
sudo openvpn --client --config /etc/openvpn/client.conf
```

Your Linux system will automatically connect when computer restarts using `/etc/init.d/openvpn` script:

```bash
sudo /etc/init.d/openvpn start
```

For systemd based system, use the following command:

```bash
sudo systemctl start openvpn@client
```

### Test the OpenVPN connectivity on Linux desktop:

You have to be outside of your network or it will not work.

```bash
#Ping to OpenVPN server gateway using the ping command
ping 10.8.0.1 
#Make sure routing setup using the ip command
ip route get 10.8.0.1
#Make sure your public IP set to OpenVPN server
ip route 
dig TXT +short o-o.myaddr.l.google.com @ns1.google.com
```

Also you may encounter a problem that you can not resolve DNS. To solve it in Ubuntu you can follow [this askubuntu answer](https://askubuntu.com/questions/1032476/ubuntu-18-04-no-dns-resolution-when-connected-to-openvpn). 

To follow it we just need to uncomment the line that contains:

```
#net.ipv4.ip_forward
```

in `/etc/sysctl.conf` and uncomment it by deleting the ‘#’.

Notice that this configuration is kind of a security risk for the client for unknown reasons to me.


## Android
Install the app OpenVPN Connect from [here](https://play.google.com/store/apps/details?id=net.openvpn.openvpn&hl=en). 
Add a new user using the script and use the `*.ovpn` generated file to set up the configuration for the connection.