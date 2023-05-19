In the DHCP config of the router, set up a static rule of IP resolution for the server using its physical MAC address and the LAN IP you want to use for your server(s).

Now we have a static address in our LAN reserved for our server, so our router can now always know where to send the package that we want to forward and is easily findable in the same LAN. 

Now we may also assign a static IP to the different machines in our LAN such as the other clients and devices. It can be interesting for managing but this is really optional. 

| Device name | LAN IP address | MAC address |
| ------------- | ------------- | ------------- |
| router  | 192.168.155.1  | E0:60:66:7C:31:AE |
| dstserver | 192.168.155.155 | 18:31:BF:B6:1D:83 |
| Galaxy-S8 | 192.168.155.156 | 30:07:4D:DF:58:03 |
| DESKTOP-192LCRA | 192.168.155.157 | 7C:2A:31:4E:F8:D8 |
| Nintendo 3DS | 192.168.0.159 | CC:9E:00:EF:E4:47 |
