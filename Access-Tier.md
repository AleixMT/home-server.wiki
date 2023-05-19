### Server side summary features in this tier
- Filesystems automounted using `fstab` with a folder containing the mount point with the correct permissions to be accessed from the processes that will use that filesystem.
- Static LAN IP for the machines in LAN
- Dynamic DNS for the router
- Wake on LAN + port forwarding of wake on LAN ports
- Deactivate UI
- passwordless SSH access, restricted to public key infrastructure validation + port forwarding of SSH ports

### Client side summary features in this tier
1 public key for each device
- Android: Termux + key generation +  wake on lan 
- Windows: gitbash + key generation + wake on lan 
- Linux: key generation + wake on lan 

In the end you'll have a remotely server that can be switched on or shutdown and that you can connect to to retrieve files using the terminal.

