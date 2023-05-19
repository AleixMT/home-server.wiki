### Minimum materials

* One machine with Linux, which will be our server. 
* (for WoL) Our machine server has to be connected to our router preferably using an Ethernet cable. It also needs a NIC and motherboard that supports WoL. You can check this by going to the BIOS of the server and see if it offers that option. Most modern motherboards (especially the ones that have an integrated NIC) have it. 
* (for testing) Another machine, which sometimes can be the same server, but we recommend another device, preferably a phone with mobile Internet / Wi-Fi, so we can test features inside and outside of the LAN easily. 
* LAN router which needs the following services built-in:
  - (assign static IP) DHCP
  - (allow broadcast unrelated packages into the network) WoL
  - (change the default ports of the applications and allow access from outside of the LAN) Port forwarding
  - (route packages from outside the LAN to our router) dDNS
  - (identify with static names machines in our LAN) DNS service custom rules

### Recommended materials
* For our server we will use a desktop PC with Fedora 36, with integrated NIC in the MB and WoL
* For our clients we will use:
  - Laptop PC with Windows 10
  - Mobile phone Samsung Galaxy S8 with Android 10, with mobile and Wi-Fi connectivity. 
* For our router we are using the default router that comes with a Vodafone ISP subscription; so I am not using any kind of special router, usually you will find more functionalities in other routers. Specifically, this router has all the minimum services except the DNS service custom rules
