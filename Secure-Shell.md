SSH is a service to access a remote machine and the evolution of the famous service `telnet`. The default port to receive SSH connections is port 22, but we will change that for security reasons.

Since the SSH service will be attackable from the Internet, it has to be only accessible via public key authentication method so it cannot be virtually attacked by brute-force attacks, which passwords authentication methods are weak to.


## Server

First we need to install SSH server + config with the customizer by: 

```bash
git clone https://github.com/AleixMT/Linux-Auto-Customizer
cd Linux-Auto-Customizer
sudo bash src/core/install.sh -o -v openssh-server

```

This will install an SSH server that:
* Is listening to port 3297.
* Only accessible with public key authentication.
* Disabled graphical tunneling, 
* Disabled TCP redirection
* Disabled root login.
* Allowed only the user that originally uses sudo to call the customizer.
* Other restrictions regarding number of connections and sessions.

Config lines set in customizer installation:

```
# Change default port for SSH server to listen
Port 3297 
# Verbose on logs
LogLevel VERBOSE
# Time allowed for a successful connection  
LoginGraceTime 60 
# Do not allow root user to log in
PermitRootLogin no  
# Deactivate password logins
PasswordAuthentication no  
# Uses a backend for extra challenges in authentication
ChallengeResponseAuthentication no  
# Can be used to exploit vulnerabilities
AllowTcpForwarding no  
# Can be used to tunnel graphical sessions but can be used as vulnerability
X11Forwarding no  
# Allowed 2 unauthenticated connections to the server, 100 % chance of dropping with more than 2 connections, 3 simultaneous sessions allowed
MaxStartups 2:100:3  
# Allow these users to access the ssh server
AllowUsers  
# Time that the server will wait before sending a null paint to keep the connection alive
ClientAliveInterval 300  
# Maximum number of keep-alive sent to client before dropping
ClientAliveCountMax 0  
# Used to accept login by public keys infrastructure
PubkeyAuthentication yes  
# Allow authentication with RSA key generation algorithm
RSAAuthentication yes  

```

You may check the `AllowedUsers` field in the SSH server file configuration in `/etc/ssh/config_sshd` so it coincides with the user account you are trying to log in to. 

In Fedora Linux you would need to give permission to bind `sshd` to a different port:

```bash
sudo semanage port -a -t ssh_port_t -p tcp Sensible#6

```

To check result

```bash
sudo semanage port -l | grep ssh

```

In Fedora Linux you would need to deactivate the firewall if you dont want any trouble:

```bash
sudo systemctl stop firewalld
sudo systemctl disable firewalld

```

## Client

There are many [guides](https://help.ubuntu.com/community/SSH/OpenSSH/Keys#keys-with-specific-commands) to append a client machine to the list of allowed clients in the host machine. Here we present two methods that can be used depending if you have SSH password access to the server or not.

The first command is to generate our rsa 4096 bit asymmetric keys in our client machine:

```bash
# Generate keys
ssh-keygen -t rsa -b 4096  

```

This will generate our public and private key in  `~/.ssh/id_rsa.pub` and `~/.ssh/id_rsa`, respectively; but before it will prompt for a password, which is a password to symmetrically cipher our private key so we will have to introduce this password every time we would have to use our private key to cipher, like when we are connecting to the SSH server. Note that this password is used locally and is not transmitted through the Internet. This ensures that our server is not compromised even if someone steals a client machine, because the client’s private key to access the server is ciphered, so they would have to break this encryption to access to the private key of the client in order to connect to our server, which will give us more than enough time to revoke that certificate and forbid access from those compromised clients and certificates. You may do that by deleting the public key of the client from the `~/.ssh/authorized_keys` of the server.


### SSH server with password login

This command is to transfer the key to a SSH server protected by password (not with our configuration) from a client machine:

```bash
# Transfer public key to host, only if hosts accepts connection with passwords
ssh-copy-id <username>@<host>

```

### SSH server with no password login (physical access to server)

From a client machine, if you only have physical access to the server because password authentication is turned off you will find that the second command returns you an error, so what you have to do to fulfill this second step is append the public key of the client in `~/.ssh/id_rsa.pub` of the client, generated in the first step, to the host computer into its authorized SSH keys in `~/.ssh/authorized_keys` in the server. We may use a USB memory or an Internet cloud to transfer our `id_rsa.pub` file to the server.

To do so, after generating the keys in the client and copying the public key `~/.ssh/id_rsa.pub` to the server type in a terminal:

```bash
# First backup authorized_keys
cp ~/.ssh/authorized_keys ~/.ssh/authorized_keys.bak  
# Append key of a new authorized client to the authorized_keys
cat id_rsa.pub >> /home/your_user_to_connect_without_passwrd/.ssh/authorized_keys  
# Restart ssh service to see the effects
sudo systemctl restart sshd
```
