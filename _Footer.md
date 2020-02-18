## How to connect to a RPi2 using your Debian computer and an RJ45 cable ?

First, you can learn more about "interfaces" tapping `man interfaces` in a terminal.
You should also check your Ethernet interface's name using `ip addr` or `ifconfig` (very useful command, you might need to add "sudo" in front of it). It should be eth0, enp4s0f2 or something that starts with an "e"...

You'll also get your IP addresses (IPv4 or/and IPv6) and other information.

## Step 1

Now what you want to do is to set both your computer and your RPi2 on the same network. First, connect them using your RJ45 cable.

## Step 2

Now you need to change the content of "/etc/network/interfaces" on your devices. You can open it with vim by tapping `vim /etc/network/interfaces`. Once open, add the following lines (replacing eth0 or eth1 with your Ethernet interface's name):

**Example using IPv4**

>auto eth0
>
>iface eth0 inet dhcp
>
>iface eth0 inet static
>  
>    address 192.168.1.2/24
>    
>    gateway 192.168.1.1


**Example using IPv6**

> allow-hotplug eth1 
>
> iface eth1 inet6 auto
>
> iface eth1 inet6 static
>
>     address fec0:0:0:1::2/64
>
>     gateway fec0:0:0:1::1

## Step 3

Once you've done that, you've gained control of your device's logical address using your Ethernet interface.
Do the same on your other device, changing address with something like:

>(...)
>
>iface eth0 inet dhcp
>
>    address 192.168.1.3/24
>
>    gateway 192.168.1.1
>
>(...)

Once both your devices are on the same network (192.168.1.1), connect from one of your device tapping `ssh device_name@static_ip_of_the_other_device` and it should work !

You may need to use one of the following commands to reset your configuration:
`sudo service networking restart`
`sudo service networking reload`
`sudo ifup eth0`

Notes:

_"iface" stands for "interface"_

_"auto eth0" means that eth0 is brought up at boot or when tapping "ifup eth0"_

_"allow-hotplug eth1" means that eth1 is brought up whenever the network hardware is detected_

_"dhcp" stands for Dynamic Host Configuration Protocol, learn more online !_

_"inet auto" uses SLAAC (StaticLess Address Auto Configuration), a kind of DHCP for IPv6_

_easier solution might exist https://danielmiessler.com/study/manually-set-ip-linux/_