## Configuring Your SSH config File on Windows

As stated previously, Windows utilizes OpenSSH. This means that you can input a configuration file much like you would on *nix systems. I included a [sample configuration file](https://raw.githubusercontent.com/barkwoofdog/howtowithdog/main/wireguardISPfiles/config) for you to download and add to your user folders `.ssh\` directory. Here is a quick rundown of the variables.

`host` this is the name you give the connection. so if i name it "dog" any time I enter `ssh dog` it will utilize the parameters for this connection.  
`HostName` This can be the FQDN or the IP address of the connection  
`IdentityFile` the private key for the connection. should match the public key we added to the Forwarding Host  
`IdentitiesOnly` utilize only the identity file for this connection. No passwords.

## Redhat-Like Configuration Notes

This section is not as well thought out as the guide. I use a Fedora host as my personal VPN. The host also utilizes pihole so that I have adblocking on the go. In the configuration of this here are a few notes that I took in order to get this working. No promises it will be great!

I included a [sample sshd config file](https://raw.githubusercontent.com/barkwoofdog/howtowithdog/main/wireguardISPfiles/redhat-sshdconfig) due to my lack of good notes, so copying that should get the expected results.  
The notes I have say that one of the only things i had to do was comment out the `usePAM` value and modify the `.ssh/` directory in my home directory to 0700 and the `authorized_keys` file to `0600`

Along with this are a few changes you need to make to firewalld. Firewalld plays a lot nicer with forwarding than iptables does. The following commands should produce good results.

`firewall-cmd --permanent --zone public --add-masquerade`  
`firewall-cmd --permanent --zone public --add-port=wgListenPort/udp`  
`firewall-cmd --reload`

## A Few Fun Wireguard Things

### MotD message

A simple little display of your tunnels status on MotD displaying.  
Add [this file](https://raw.githubusercontent.com/barkwoofdog/howtowithdog/main/wireguardISPfiles/tunnelStatus-motd.sh) to the `/etc/update-motd.d/` directory and be sure to make it executable with `chmod +x 40-tunnelstatus.sh` Remember, the MotD update goes in order of the directory, so changing the number in the filename to something higher or lower will make it display higher or lower in the MotD.

### DNS & Wireguard

You can change what DNS service your Wireguard interface will use by adding `DNS = 8.8.8.8` under the Interface definition in the Interface configuration file found within the `/etc/wireguard/` directory. You will also need to make sure that resolv.conf is installed on the system. This means that you can even run Unbound on your host and use your own DNS service!


