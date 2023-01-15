#Why Do This?

The reason we are generating SSH keys is because we want to authenticate to the host solely through SSH. Since we are hosting this on the Public Internet it will be getting hammered by scanners and brute force attempts constantly. Having a secure SSH key and only allowing SSH key authentication eliminates a lot of those problems. 

## Generating Keys on Windows

in the Windows Terminal (which by the way the actual Windows Terminal and WSL are great) we can generate our SSH keys to access our remote host. We want to generate our keys. Run the following. You can use really any encryption algorithm that you want to. Windows uses OpenSSH just like *nix hosts so feel free to check the manual for the following command
`ssh-keygen -t rsa -b 4096`  
You should be met with something like this

![](https://github.com/barkwoofdog/howtowithdog/blob/main/images/wireguard/ssh-setup/9-key-genned-ONLOCAL.png)

this key can be found in the `.ssh\` directory inside your Windows user folder. while you can just copy and paste for adding the key, let's do it the fancy way.

run the following substituting as needed. You can use the root or the user that you created. Be sure to be in the .ssh directory, or specify the file location of the public key.  
`scp yourkey.pub user@remotehost:`

This file will be added to the home directory of wherever you chose.

## Configuring Remote Host