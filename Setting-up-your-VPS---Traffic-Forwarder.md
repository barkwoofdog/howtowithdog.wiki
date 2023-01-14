# First Things First

I am going to assume that you have already set up your VPS. My personal recommendation is Digital Ocean, but I like Linode as well.
You can go ahead and attach your Domain Name (if you have one) to the IP you are handed out if you'd like. 

You can connect to your host by using the following in a terminal  
`ssh root@yourVPSIP`  
so for example: `ssh root@15.16.17.18`  
You should be prompted to enter any password you set. Since this guide will cover setting up SSH keys I am going to assume you are not using them yet.

Once you are in, do the thing you should always do when connecting to a new system and update!  
`sudo apt update && sudo apt upgrade -y`

## Setting Up a New User

Initially root will be the only user account on the system, but we will go ahead and configure a new user to fall in line with some security best practices. 



