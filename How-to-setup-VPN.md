## On Server

The objective is to leverage `dnsmasq` to assign fixed IP address for some machines.

### Setup virtual network interface (TAP device)

We name this virtual interface _tap_nonglam_ and bind it with network _192.168.10.0/24_

```
ip tuntap add tap_nonglam mode tap
ip link set tap_nonglam promisc on
ip addr add 192.168.10.1/24 dev tap_nonglam
link set dev tap_nonglam up
```

Enable [IP forwarding](http://www.ducea.com/2006/08/01/how-to-enable-ip-forwarding-in-linux/).

Setup NAT for this interface:

```
iptables -t nat -A POSTROUTING -s 192.168.10.0/24 -j SNAT --to-source [server_ip]
```

`[server_ip]` is the public IP of your server.

### Setup dnsmasq
Setup _dnsmasq_ to work on this interface only. Change these options in _/etc/dnsmasq.conf_

```
interface=tap_nonglam
bind-interfaces
dhcp-option=3
```

`dhcp-option=3` is to tell client machine not to overwrite its default route. If it does, it won't able to connect Internet!

### Setup vpnserver

Run these commands in _vpncmd_

```
HubCreate NongLam
BridgeCreate NongLam /DEVICE:tap_nonglam
Hub NongLam
UserCreate myuser
UserPasswordSet myuser
```

## On client machine


Run these commands in _vpncmd_

```
NicCreate nonglam
AccountCreate NongLam /NICNAME:nonglam /SERVER:[server_ip]:992 /HUB:NongLam /USERNAME:myuser
AccountPasswordSet NongLam /TYPE:standard
AccountConnect NongLam
```
Here we use port 992 because the server's port 433 may be occupied.

In terminal, let `dhclient` acquire IP address for the VPN interface:

```
sudo dhclient vpn_nonglam
```