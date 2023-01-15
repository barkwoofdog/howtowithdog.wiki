# Prerequisites 

Wireguard must be installed using  
`sudo apt install wireguard`  
This should install Wireguard and the wg-quick utility.

Along with this, the system must be allowed to forward traffic. Configure this by using  
`sudo nano /etc/sysctl.conf`

Make the following change 

![uncomment this line](https://github.com/barkwoofdog/howtowithdog/blob/main/images/wireguard/wgconfig/2-sysctl-uncomment.png)

Commit these changes by running the following  
`sudo sysctl -p`  
`sudo sysctl --system`

These changes should now be applied. A quick restart can show if these have been saved.


## Wireguard on the Forwarding Host / VPS