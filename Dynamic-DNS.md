We will create a dynamic DNS that always points to your public IP of your router with a free dDNS provider, such as no-ip.

### Create account and hostname
Create an account and remember user and password, which will be used later. The username is sensible information and the password is secret information

| user | password |
| ------------- | ------------- |
| Sensible#1  | Secret#1  |

Create a new hostname of type A:

![image](https://github.com/AleixMT/home-server/assets/23342150/5303c7ec-084d-4f0a-a00a-f3752c69d833)

From this step we will obtain a DNS name that always translate to the WAN gateway of the router. This hostname is not a secret, but can be considered sensible information since it is a way to identify our public IP address.

| machine | hostname |
| ------------- | ------------- |
| Server machine  | Sensible#2  |

### Set up dDNS in our router
Then set the dDNS config in your router if you have such config. This config pointing to your dDNS name with your no-ip account credentials so it can be used in write mode to update the public IP address of your router when it changes. Now you can send packages to your router world-wide, even though right now with the default configuration in the router the packages will be dropped since we do not have any port forwarding rule.

![image](https://github.com/AleixMT/home-server/assets/23342150/cf80deb5-bf10-4686-a1d8-28d96f7c6f58)

### Test configuration

Now we are going to check if our configuration works.

In a terminal, use the `ping` command to our hostname Sensible#2 to see if the hostname is translated to the correct IP. 

`ping Sensible#2`

<img width="256" alt="unnamed" src="https://github.com/AleixMT/home-server/assets/23342150/53d746f9-bd4c-49df-bb22-9d550e58fa5f">

And you have to see the IP that is going to be translated for our hostname. 

Notice that some PCs or routers do not allow pings, so maybe you have no response from the server. The important thing is that our hostname resolves to the public IP of our router. We can check the public IP of the router by visiting sites like [this](https://www.cual-es-mi-ip.net/):

Notice how the IP displayed in the web is the same as in the ping window.

![unnamed (1)](https://github.com/AleixMT/home-server/assets/23342150/008b2675-a251-4ed6-bd43-146d6304c537)

