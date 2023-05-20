To transfer files fastly between our server machine and our clients we can use a _Simple HTTP Server_ from Python3. This will turn on an HTTP server that will serve all the files in the `pwd` in the port 9000. 

From another machine in a browser we can type the IP of the machine executing the HTTP server and the port 9000 and we will be able to download the files directly. This can only work with machines in the same network or if there is some port forwarding rule to allow the allow access to a machine that is in another network. 

So, you type in the folder where you have the certificates to export:
```
python3 -m http.server
```

Then in the client machine go to MACHINE_IP:9000 in you browser an download the files from that `pwd`.