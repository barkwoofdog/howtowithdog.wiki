# Overview

The goal of this guide is to circumvent any ISP silliness whether it be CGNAT or a Dynamic IPv4 address by creating a secure tunnel between a remote vps server, and a machine in your home.
All you need are two machines running wireguard, a domain name (optional I suppose) and 5-8 bucks a month for the VPS, although you can find them cheaper elsewhere (like [low end stock](https://lowendstock.com/)) than the big providers like Linode, DO, and Vultr. 

I have found the most success with this on Digital Ocean. Vultr is another provider I have tried, and I'm not quite sure if it was something with my configuration, or how Vultr does their networking configuration. 

Wireguard is the protocol of choice here due to its quick standup, easy configuration, and also just because I wanted to learn it.
Wireguard utilizes public and private keys to set up tunnels, and it runs on any platform! Due to how we will configure the tunnel, you should be able to avoid ISP wackiness because your home server will be reaching out to the VPS or "Listener"
You won't even have to mess with port forwarding in this configuration!
I personally have been using this setup for over a year and the only problems I experienced were the ones I caused myself! 

Overall, I find this to be simple to set up, and effective. I hope it helps those that are in ISP purgatory, or just want a nice simple way to host their services to the public while concealing their home IP address. 

Below I included a simple topology, some helpful links, and in this repository I have a script that creates a wireguard config, inputs your generated private key, and a few other things

# Simple Topology
![simple diagram](https://github.com/barkwoofdog/howtowithdog/blob/main/images/wireguard/diagram.png)

## Assumptions

This guide assumes that you are using Ubuntu 20.04 (or newer) and iptables on both hosts. While it is not necessarily my Distro of choice, it's very popular and easy to work with. I will include some notes on a setup I tested with Fedora 36 in another section.

# Setting up your VPS / Traffic Forwarder
### [Setting Up a User](https://github.com/barkwoofdog/howtowithdog/wiki/Initial-Setup-on-Traffic-Forwarder)
### [Configuring SSH](https://github.com/barkwoofdog/howtowithdog/wiki/Configuring-SSH)
### [Extras](https://github.com/barkwoofdog/howtowithdog/wiki/Wireguard-Extras)


# Configuring Wireguard

### [Configuring Wireguard](https://github.com/barkwoofdog/howtowithdog/wiki/Configuring-Wireguard)
### [Extras](https://github.com/barkwoofdog/howtowithdog/wiki/Wireguard-Extras)