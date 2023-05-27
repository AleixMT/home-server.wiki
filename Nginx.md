Now that we are starting to add applications into our server, you can notice how most of them use an unencrypted connection by using HTTP protocol in a certain port. 

If we would like to allow direct access from the Internet to our web services, we will need to create a port forwarding rule for each application. That is actually very inconvenient since we need to create a new rule in the router for each application, and it also represents a security risk having so many open ports. 

In our case we do not want to allow direct access from the Internet to our web services, because we have an intermediate VPN, but in our case we can use a reverse proxy to map DNS hostnames to IPs and ports, so we can forget which ports are using our services and instead use DNS hostnames that the reverse proxy maps to certain ports.

This means that instead of accessing `http://localhost:9117/` to access Jackett we may use `jackett.lan.net`.

## Installing nginx as a service
### Mapping rules

To implement a Reverse web proxy we will use the web server nginx:
```bash
sudo apt install nginx -y

```

And type 

```bash
sudo nano /etc/nginx/sites-available/default

```

To add the following content to this file. You can also remove the content that was already present.

```
server {                                                                                                 
        listen 80;                                                                                       
        server_name router.lan.net;                                                                          
                                                                                                         
        location / {                                                                                     
         proxy_pass "http://192.168.0.1";                                                                
        }                                                                                                
}

server {                                                                                                 
        listen 80;                                                                                       
        server_name transmission.lan.net;                                                                    
                                                                                                         
        location / {                                                                                     
         proxy_pass "http://127.0.0.1:9096";                                                             
        }                                                                                                
}                                                                                                        
                                                                                                         
server {                                                                                                 
        listen 80;                                                                                       
        server_name sonarr.lan.net;                                                                          

        location / {
         proxy_pass "http://127.0.0.1:8989";
        }
}

server {
        listen 80;
        server_name jackett.lan.net;

        location / {
         proxy_pass "http://127.0.0.1:9117";
        }
}

server {
        listen 80;
        server_name homer.lan.net;

        location / {
         proxy_pass "http://127.0.0.1:8080";
        }
}

```
Then restart nginx to load changes:

```
sudo systemctl restart nginx

```

Generally, you can manage nginx with:
```bash
sudo systemctl status nginx
sudo systemctl stop nginx
sudo systemctl start nginx
sudo nano /etc/nginx/sites-available/default
```

To make nginx start on boot:
```bash
sudo systemctl enable nginx
```

### Steam Cache behind reverse web proxy

If you followed previously the instructions in the Steam cache section, you will notice that the service will fail due to a binding problem because port 80 is already binded by another application, which is the Steam cache. We thought that we could change the default ports 80 and 430 of the lancache, but it seems that lancache [has to use these ports](https://www.reddit.com/r/lanparty/comments/gcd6wm/lancache_docker_on_the_same_computer_as_nginx/). Then we have a problem because on the same machine there are actually two services that need to use these default ports: nginx and the Steam LAN cache. 


This is not yet fixed and it seems that we need a virtual IP to our docker container running LAN cache, or it can not listen to port 80, the same that nginx uses. 

### DNS configuration

In order to allow nginx to do the reverse proxy remap, we need to configure hostnames to map to the IPs where our services are located. If we are using the same machine just use localhost IP `127.0.0.1`.

### Local DNS hostnames

The easiest way is editing the `/etc/hosts` file and adding your custom hostnames. The problem of course, is that these hostnames will only be seen from the local machine, and we actually want that the rest of machines in the LAN are capable of resolving our custom hostnames too:
```bash 
sudo nano /etc/hosts

```

Then add your custom hostnames that will point to your server by using nginx:

```
127.0.0.1	router.lan.net
127.0.0.1	transmission.lan.net
127.0.0.1	sonarr.lan.net
127.0.0.1	jackett.lan.net
127.0.0.1	homer.lan.net
…

```

### LAN DNS hostnames

Use the LAN cache DNS that we configured in previous steps to set up your custom LAN hostnames. The custom DNS hostnames can be added in `/root/custom.db`:

```bash
sudo nano /root/custom.db

```

You can see an example of the content of this file in the LAN cache section. 

## Installing nginx as a docker container



## Client 
Check from other machines that your hostnames resolve to the IP of the server. Then, with niginx now active the hostnames have to resolve directly to the IP and port of the service you chose in nginx, so you can type in a web browser transmission.lan.net and you should see the transmission web interface, even from other machines.


