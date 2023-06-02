So you're selfhosting something and put it on the Internet. whether you're following [my guide on skirting your ISP](https://github.com/barkwoofdog/howtowithdog/wiki/Hosting-Your-Own-Server-&-Bypassing-Your-ISP-with--Wireguard) or you are using your own Public IP you will need some protections on your host for your services. One of the best solutions in my humble opinion is [Fail2Ban](https://www.fail2ban.org/wiki/index.php/Main_Page) 
_____
## What Does It Do?
Fail2Ban when configured to will search through log files for your services to find failed authorization attempts and automatically put system firewall rules in place to block that specific violator from any further attempts to access that service.

Fail2Ban out of the box can be configured to protect services like `apache` `ssh` and even `Counter Strike 1.6` as it has filters that already exist for those services. Filter is just a fancy word for RegEx designed to locate failed auth attempts. You can find a list of these filters inside `/etc/fail2ban/filter.d/` after it is installed. We'll talk more about setting up these protections in a little bit. 

## Installation
Fail2Ban is likely already packaged for your distribution, and therefore is pretty simple to install and get set up. As always, be sure to update your repos and upgrade your system before you install new software

```bash
sudo apt update && sudo apt upgrade -y
```
OR
```bash
sudo dnf upgrade
```

### Debian Systems
```bash
sudo apt install fail2ban
```

### Redhat Systems
```bash
sudo dnf install fail2ban
```

Once installed, you should have a new directory at `/etc/fail2ban/` that contains the configuration files for the Fail2Ban Daemon.

## Configuration
First off, let's move into the Fail2Ban directory with a quick `cd /etc/fail2ban` and then we can list the contents to see what we are working with. You can use `ls` `ll` or your favorite list command to see what's going on.
The following is the *expected* output of `ls` after a fresh installation of Fail2Ban

```bash
action.d  fail2ban.conf  fail2ban.d  filter.d  jail.conf  jail.d paths-arch.conf  paths-common.conf  paths-debian.conf  paths-opensuse.conf
```

the file of note here is `jail.conf` it contains default configurations for jails (active protections by Fail2Ban) as well as examples. Consider it to be like a tutorial for Fail2Ban. You will see inside this file that you can configure how many attempts and IP gets before it is Banned, the amount of time it is Banned, and even configurations for mailing you when an IP is Banned. I strongly recommend reading up inside this file, however there are other great ones out there (this one included /s) that you can read up on to get a bit of a TDLR on how to use Fail2Ban.
***DO NOT EDIT `jail.conf`*** it contains default configurations for parameters you have not overridden, and can be changed by updating the Fail2Ban package!

Our options are to place files into `/etc/fail2ban/jail.d` or create one overarching file in the root of `/etc/fail2ban/` named `jail.local`

In this little guide we're just going to do a simple jail for ssh, and show how to add one for another service (in this case, [Nextcloud](https://nextcloud.com/)) 

### SSH Jail
first off, let's create a local jail file by using `touch jail.local` inside of the `/etc/fail2ban/` directory you can then edit it with your favorite text editor. here is an example ssh daemon jail. Values inside of it will be explained after.

**`/etc/fail2ban/jail.local`**
```bash
[sshd]
enabled = true
port = ssh
filter = sshd
logpath = /var/log/auth.log
maxretry = 3
findtime = 7200
bantime = 86400
ignoreip = 10.10.10.10
```

Let's discuss this file Line-by-Line

#### [sshd]
this is the header and the parameters following it define what this jail will do with violations, and other parameters for Fail2Ban to follow. In this case I want SSH secured, so I put `sshd` for the ssh daemon

#### enabled
True or False. Can this jail take action or not?

#### port
pretty self explanatory. With common ports usually you can just enter the name of the service.
`22` or `ssh` would do the same thing

#### filter
What file inside of `/etc/fail2ban/filter.d/` should this jail use as its regex filter?
the `sshd` filter comes out of the box with the Fail2Ban software

#### logpath
Which file should Fail2Ban apply the filter to in order to find violations to take action on?

#### maxretry
How many violations can occur within `findtime` before Fail2Ban takes action on that individual violator?

#### findtime
The first time an IP violates the rules set in Fail2Ban, a timer starts. This is that timer. If the Violator fails authentication (or whatever you set in your filter) more than `maxretry` inside of `findtime` then an action will be taken by Fail2Ban. This value is set in econds.
EX: my `findtime` is set to `60` and my `maxretry` is set to `2` If Host 185.66.5.12 fails authentication when using SSH, then the timer starts. 15 seconds later they fail again. Because that was within the time limit, Fail2Ban takes action on that host, and puts a firewall rule in place to block it.

#### bantime
How much time (in seconds) will the action taken on a host be enforced? in this example file this time is set to `86400` which is an entire day

#### ignoreip
Say you don't want the rules to apply to certain IP addresses. Enter those inside of this value.


## Start Your Jail
assuming your system runs SystemD (which is a very safe assumption) you can use the following commands

enable fail2ban starting on system boot
```bash
sudo systemctl enable fail2ban
```

start the fail2ban service immediately
```bash
sudo systemctl start fail2ban
```

see if the service started and if it is healthy
```bash
sudo systemctl status fail2ban
```
![](https://github.com/barkwoofdog/howtowithdog/blob/main/images/servstat.png)

## A Few Commands
While using `systemctl` can show you the status of Fail2Ban as a whole, it doesn't show us exactly what is going on in our Jail that we just configured. In the following section I'll show 
you a few commands that are very helpful inside of Fail2Ban

[Official Fail2Ban Command Page](https://www.fail2ban.org/wiki/index.php/Commands)

First off, you invoke all of the commands I am about to show you by using the following format
```bash
fail2ban-client <COMMAND>
```
or if you would like to drop into an interactive prompt, such as with `sftp` or `nslookup`
```bash
fail2ban-client -i
```

Let's see the status of our SSHD jail.

```bash
fail2ban-client status sshd
```

Running the above command without `sshd` will show you how many jails you have running, as well as what the names of those jails are
You will see something like this (maybe not too much like it since this server has been running a while!)

![jailstats](https://github.com/barkwoofdog/howtowithdog/blob/main/images/jailstat.png)

restart the specified jail
```bash
fail2ban-client reload <jail>
```

Unban an IP from a specific jail
```bash
fail2ban-client set <jail> unbanip <address>
```

These are just a few examples. You have many options inside of the command line to control the overall Fail2Ban server, and its jails

## Adding a Jail for another Service (Nextcloud)
Just a heads up here, I am using Nextclouds own documentation here because they have been so gracious as to provide it. The main point of this section is to show you how to add jails. 
[Nextcloud Security](https://docs.nextcloud.com/server/19/admin_manual/installation/harden_server.html#setup-fail2ban)

You first need to create the filter for the Nextcloud log file. Remember that filters are just files that contain RegEx values that allow Fail2Ban to identify bad authentication attempts.

Run `touch /etc/fail2ban/filter.d/nextcloud.conf` and then edit that file. The following is the regex inside of `nextcloud.conf`

`/etc/fail2ban/filter.d/nextcloud.conf`
```bash
[Definition]
_groupsre = (?:(?:,?\s*"\w+":(?:"[^"]+"|\w+))*)
failregex = ^\{%(_groupsre)s,?\s*"remoteAddr":"<HOST>"%(_groupsre)s,?\s*"message":"Login failed:
            ^\{%(_groupsre)s,?\s*"remoteAddr":"<HOST>"%(_groupsre)s,?\s*"message":"Trusted domain error.
datepattern = ,?\s*"time"\s*:\s*"%%Y-%%m-%%d[T ]%%H:%%M:%%S(%%z)?"
```

After you save this file, head to back to the `jail.local` file that we created and add the following lines to it
You could also create a file named `nextcloud.local` inside of `jail.d`

`/etc/fail2ban/jail.local`
```bash
[nextcloud]
backend = auto
enabled = true
port = <your nextcloud ports, usually 80 or 443>
protocol = tcp
filter = nextcloud
maxretry = 3
bantime = 86400
findtime = 43200
logpath = /path/to/data/directory/nextcloud.log
```

Please note that you will need to located the Nextcloud data directory in order for this to work properly. If you are using a Docker container with a bind mount, head to that directory and follow the remaining structure to find the `nextcloud.log` file.

once you have done all this, run
```bash
systemctl restart fail2ban
```

you can check if your nextcloud jail has started by running
```bash
fail2ban-client status nextcloud
```

Confirm good results and you are good to go! Many other services offer their own Fail2Ban filter files as it is a very popular piece of software. Have Fun!