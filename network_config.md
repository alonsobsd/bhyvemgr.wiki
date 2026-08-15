# Network configuration
bhyvemgr can use two kind of network settings: *Quick network configuration* or *Optimal network configuration*. Choose one of them accord to your own needs. I recommend second one because it permits a complete network management of virtual machines.

## Quick network configuration
If you want use bhyve without many network features, you can create a bridge and add your ethernet interface to it. Keep in mind that you will need a DHCP/DHCPv6 server, SLAAC or a router with prefix delegation activated in your network environment if you want the virtual machine's network configuration to be assigned automatically. Otherwise, you'll need to manually configure the network settings for each virtual machine.

Add the following lines to your **/etc/rc.conf** file:

```sh
cloned_interfaces="bridge0"
ifconfig_bridge0_name="bhyve0"
ifconfig_bhyve0="addm em0 up"
ifconfig_bhyve0_descr="bhyve manager bridge"
```

If you want activate IPv6 support, add the following line:

```sh
ifconfig_em0_ipv6="inet6 accept_rtadv auto_linklocal"
```

Also you can set an IPv4 address when a virtual machine is created from a cloud image compatible with cloud-init or nuageinit. Don't forget add your subnet to bhyvemgr configuration.

<img width="780" height="224" alt="image" src="https://github.com/user-attachments/assets/a0cf358d-af5d-4600-bdb8-f885f806a4a5" />

If you set your subnet in bhyvemgr configuration, Static IPv4 settings section will be fulfil with some of your subnet data. They can be edited accord to your needs.

<img width="745" height="782" alt="image" src="https://github.com/user-attachments/assets/dd4e130d-243a-4a79-9429-bf98650c0828" />

Bhyvemgr add each tap/vtnet interface to **bhyve0** bridge when a virtual machine is started. The same way it deletes and removes tap interface when a virtual machine is stopped.

## Optimal network configuration
On another hand, if you want use bhyve with a better network features (DHCPD and DNS features) including NAT support, you need configure some additional services like dnsmasq and packet filter. Create a bridge and assign an IPv4 address to it. This will be used like a gateway by each virtual machine. A subnet **10.0.0.0/24** will be used in this guide.

```sh
# ee /etc/rc.conf
```
```sh
gateway_enable="YES"
cloned_interfaces="bridge0"
ifconfig_bridge0_name="bhyve0"
ifconfig_bhyve0="inet 10.0.0.1 netmask 255.255.255.0"
ifconfig_bhyve0_descr="bhyve manager bridge"
```

If you want include IPv6 support we need to a IPv6 address (Unique Local Address) and some other configuration to your bridge interface. The best way to calculate a bhyve0 IPv6 address is from **Bhyve Manager Settings** window.

<img width="781" height="219" alt="image" src="https://github.com/user-attachments/assets/173cc490-931d-4902-8e65-e017afb1fb6d" />

You need two things to calcule bhyve0 IPv6 Address: **bhyve0 MAC Adresss** and an **IPv6 prefix**. Keep in mind the IPv6 prefix will also be used in your Dnsmasq configuration later. 

**IPv6 prefix** can be generated or calculated from **Bhyve Manager Settings** and this value must be saved to bhyvemgr configuration file because it is used to calculate virtual machines IPv6 address of each first network interface.

**bhyve0 MAC Address** can be obtained from **ifconfig bhyve0** output.

```sh
# ifconfig bhyve0 | grep ether
	ether 38:7c:fc:00:c6:11
```

In this guide, I will use **fd4d:39f0:0d6b:0001::** as IPv6 prefix and **38:7c:fc:00:c6:11** as bhyve0 MAC Address. Bhyvemgr will calculate **fd4d:39f0:0d6b:0001:3a7c:fcff:fe00:c611** (EUI-64 format) with these two values and it must be used as **bhyve0 IPv6 Address** into **/etc/rc.conf** file.

Add the following lines to your **/etc/rc.conf** file:

```sh
ifconfig_bhyve0_ipv6="inet6 fd4d:39f0:0d6b:0001:3a7c:fcff:fe00:c611 prefixlen 64 autoconf accept_rtadv auto_linklocal"
```

The bhyve0 IPv6 address **fd4d:39f0:0d6b:0001:3a7c:fcff:fe00:c611** will also be used in your Dnsmasq configuration file.

### Dnsmasq

Dnsmasq is used for bring DHCP, Router Advertisements and DNS features to our virtual machine network environment. bhyvemgr will add *dhcp-host* and *host-record* entries to dnsmasq configuration (IPv4 address, IPv6 address resolution, MAC and VM name) when a virtual machine is created.

Create some dnsmasq directories for store virtual machine config files. In this sample, I am using **acm** like my bhyvemgr user

```sh
# install -d -m 770 -o root -g wheel /usr/local/etc/dnsmasq.d
# install -d -m 770 -o acm /usr/local/etc/dnsmasq.d/bhyvemgr
```

Or since bhyvemgr v2.0.0

```console
# install -d -m 755 -o root -g wheel /usr/local/etc/dnsmasq.d
# install -d -m 775 /usr/local/etc/dnsmasq.d/bhyvemgr-dhcp
# install -d -m 775 /usr/local/etc/dnsmasq.d/bhyvemgr-host
# chown root:bhyvemgrd /usr/local/etc/dnsmasq.d/bhyvemgr-dhcp
# chown root:bhyvemgrd /usr/local/etc/dnsmasq.d/bhyvemgr-host
```

The following is the minimal dnsmasq configuration required.

```sh
# ee /usr/local/etc/dnsmasq.conf
```
```sh

# General configuration

port=53
domain-needed
no-resolv
except-interface=lo0
bind-interfaces
local-service
dhcp-authoritative
domain=bsd.lan
server=1.1.1.1
server=1.0.0.1
interface=bhyve0

# IPv4 configuration

dhcp-range=10.0.0.0,static,255.255.255.0,5m
dhcp-option=option:router,10.0.0.1
dhcp-option=option:dns-server,10.0.0.1

# IPv6 configuration

enable-ra
dhcp-range=fd4d:39f0:0d6b:0001::,slaac,64,5m
dhcp-option=option6:dns-server,[fd4d:39f0:0d6b:0001:3a7c:fcff:fe00:c611]

# Load configuration files from bhyvemgr directory

conf-dir=/usr/local/etc/dnsmasq.d/bhyvemgr/,*.conf
```
Since bhyvemgr v2.0.0, replace the last line with the following

```
dhcp-hostsdir=/usr/local/etc/dnsmasq.d/bhyvemgr-dhcp/
hostsdir=/usr/local/etc/dnsmasq.d/bhyvemgr-host/
```

Add the IP address **10.0.0.1** to the **/etc/resolv.conf** file if you want each virtual machine name or subdomain (e.g., **fbsd15x64** or **fbsd15x64.bsd.lan**) to be resolved from the FreeBSD host.

```sh
# ee /etc/resolv.conf
```
```sh
nameserver 10.0.0.1
```
Don't forget to add the following line to your **/etc/rc.conf** file:

```sh
dnsmasq_enable="YES"
```
### PF configuration

PF is used to bring packets filter and NAT features to our local environment. In this guide **em0** is used like a local interface and **10.0.0.0/24** subnet for virtual machines. **10.0.0.1** is the ip address used by **bhyve0** bridge and this is where dnsmasq is listening. Change it according your own needs. Take a look at the following PF configuration sample:

```sh
# ee /etc/pf.conf
```
```sh
ext_if="em0"

tcp_services={ ssh, http, https, ntp, domain}
udp_services={ ntp, domain }
ksm_service="1688"

set block-policy return
scrub in on $ext_if all fragment reassemble
set skip on lo

nat on $ext_if from 10.0.0.0/24 to any -> ($ext_if:0)

block in all
pass out quick keep state
antispoof for $ext_if inet

pass in inet proto icmp all icmp-type echoreq
pass out inet proto icmp all icmp-type echoreq

pass in inet proto tcp from 10.0.0.0/24 to any port $tcp_services flags S/SA keep state
pass in inet proto udp from 10.0.0.0/24 to any port $udp_services
pass in inet proto tcp from 10.0.0.0/24 to any port $ksm_service flags S/SA keep state
pass in inet proto tcp from 10.0.0.1 to any port bootps flags S/SA keep state
pass in inet proto tcp from 10.0.0.1 to any port bootpc flags S/SA keep state

pass in quick on bhyve0 proto udp from port bootpc to port bootps keep state
pass out quick on bhyve0 proto udp from port bootps to port bootps keep state

pass in quick on bhyve0 proto icmp6
pass in quick on bhyve0 proto udp from any port dhcpv6-client to any port dhcpv6-server
pass out quick on bhyve0 proto udp from any port dhcpv6-server to any port dhcpv6-client
```
Since version 1.13.0, bhyvemgr can management PF/NAT rules. Enable this new features from General settings

<img width="786" height="122" alt="image" src="https://github.com/user-attachments/assets/7403b18c-92f5-4224-9bed-0ea1aa697304" /><br/>

<img width="811" height="564" alt="image" src="https://github.com/user-attachments/assets/09159ed3-45ac-46de-83b0-6acbc53fb17c" />

If you choose this way to management PF/NAT rules, use the following optimal PF configuration:

```sh
# ee /etc/pf.conf
```

```sh
ext_if="em0"
bridge_if="bhyve0"

set block-policy return
scrub in on $ext_if all fragment reassemble
set skip on lo

# bhyvemgr nat and rdr anchors
nat-anchor "bhyvemgr-nat/*"
rdr-anchor "bhyvemgr-rdr/*"

block in all
pass out quick on $ext_if
# Uncomment the following rule if you want that traffic pass to virtual machines
# when redirect rules are defined. It avoids add an income rule for each redirect
# rule using PF rules admin of bhyvemgr
# pass out quick on $bridge_if
antispoof for $ext_if inet

# bhyvemgr rules anchors
anchor "bhyvemgr-in/*"
anchor "bhyvemgr-out/*"

# icmp/icmp6
pass in on $ext_if proto { icmp icmp6 } from any to ($ext_if)
pass out on $ext_if proto { icmp icmp6 } from any to any

pass in on $bridge_if proto { icmp icmp6 } from any to any
pass out on $bridge_if proto { icmp icmp6 } from any to any

# slaac
pass in quick on $bridge_if proto udp from any port dhcpv6-client to any port dhcpv6-server
pass out quick on $bridge_if proto udp from any port dhcpv6-server to any port dhcpv6-client

# dhcp server
pass in quick on $bridge_if proto udp from port bootpc to port bootps
pass out quick on $bridge_if proto udp from port bootps to port bootps
```
Modify this file based on your own needs but don't forget keep bhyvemgr anchors.When everything is done, active PF/NAT support for each virtual machine from Modify virtual machine info option.

<img width="629" height="317" alt="image" src="https://github.com/user-attachments/assets/a4ac716f-2ead-43ed-b740-356d4cd9828b" />

And then define your rules from PF Rules option

<img width="832" height="698" alt="image" src="https://github.com/user-attachments/assets/2874c9ab-64f9-4074-9f62-aedbaae44294" /><br/>

<img width="789" height="515" alt="image" src="https://github.com/user-attachments/assets/374ce213-2ecd-4437-b492-3ea3b291bde6" />



Don't forget to add the following line to your **/etc/rc.conf** file:

```sh
pf_enable="YES"
```

With this optimal configuration, bhyvemgr will add an entry for each virtual machine to dnsmasq. dnsmasq will then use this data to automatically assign network configuration. It will also provide DNS service to resolve each virtual machine's name or subdomain. Virtual machine traffic will be managed by packet filter (PF) rules.
