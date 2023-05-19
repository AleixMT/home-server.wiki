To be able to reach your home server behind a router executing a NAT you need to specify rules of port forwarding in order to tell the router that information received on a certain public port of the router has to be forwarded to a certain machine and port of our internal network. The machine will be identified by the static LAN IP configured in the steps before. The LAN port(s) where the server will receive the forwarded packages has to be specified too. Because of that, if the public port(s) and LAN port(s) of a port forwarding rule are different, to reach our services we will need to attack our server to different ports depending if we are or not in the same LAN.

The operation of adding a new port forwarding rule is commonly known as “opening ports”, since we are allowing packages received in the router to reach clients behind the router NAT.

Now we are going to list all the ports that are forwarded in our router to a port of an inner machine of our LAN.

Public attackable ports to LAN ports:

| Service | Public port | LAN IP / port
| ------------- | ------------- | ------------- |
| SSH  | Sensible#3 / TCP | 192.168.0.155:3297 / TCP |
| WoL | Sensible#4 / UDP | 192.168.0.255(brd):9 / UDP |
| VPN | Sensible#5 / UDP | 192.168.0.155:3207 / UDP |


* Configured by special rule, not IP forward (because of broadcast destiny).

The router will drop all the received unrelated packages except the ones that you specify in these rules, so now when the router receives a package in the public port(s) that we choose it will be sent to our desired LAN machine to a certain specified port(s).