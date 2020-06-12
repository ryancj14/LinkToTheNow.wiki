# Ubuntu 16.04 Virtual Machine
This VM took a long time to set up and often has issues come up. This is where I will record the errors, settings, and guides for my ubuntu 16.04 virtual machine.

***
***

If your VM stops in the middle of a restart with this on the screen: 
```
/dev/sda1: UNEXPECTED INCONSISTENCY: run fsck manually
```
type in:
```
fsck /dev/sda1
```
and type in `y` whenever it says `Fix<y>?`

***
***

The network wasn’t working - Solution:
Go to Mac’s system settings > Network to see what the current IP address is.

Go into the VM settings > Network > Options (bottom right corner) 


 Go to the IPv4 Settings tab and make sure that both the gateway and DNS Servers info matches the mac’s IP address. If not, change it. Also, make sure the address matches the ip addr given when you query ip addr in the vm terminal. (I think. If the command isn’t working, then you are out of luck, I guess...)

Also, go to the setting of the virtual machine (from VMware Fusion itself) and make sure that under ‘Network Adapter’, the option ‘Share with my Mac’ is the one checked.
 
 
Because I woke up and ssh was not working:


Use ‘hostname -I’ command to see IP address
 
 
 
 
 
More instructions that could be of help if the previous instructions aren’t helping:
This page is for running Ubuntu 16.04 VM's inside VMWare - it may or may not apply to other versions of Ubuntu or other VM tools.
Understanding Your Network Connections and Interfaces
Executing:
ip addr

will print out the network interfaces and their addresses that are active and operational in your Linux installation. Here is a typical result:
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: ens33: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 00:0c:29:6a:a9:9a brd ff:ff:ff:ff:ff:ff
    inet 192.168.52.140/24 brd 192.168.52.255 scope global ens33
       valid_lft forever preferred_lft forever
    inet6 fe80::20c:29ff:fe6a:a99a/64 scope link 
       valid_lft forever preferred_lft forever

The interface ens33 is the interface used to get out and has the address 192.168.52.140. Interface lo is just the local loopback and will not get you connected to anything outside your machine (it will always be there).

 
### Network Is Not Available
This is a problem that occurs from time to time - you go to use the network and you can't get through. So, you do a "ip addr" and it only shows one network interface like this:
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever

A reboot always seems to fix it.
