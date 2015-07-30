# Overview
Stuff stuff stuff

# Purpose
Allowing for secure connections [VPN w/ TLS]

# Installation
```shell
sudo apt-get install openvpn bridge-utils
sudo apt-get install easy-rsa
cp /usr/share/easy-rsa/* /usr/share/openvpn/
#####
#Look into sed to edit line where KEY_SIZE is added
####
sudo sed -i 's/export KEY_SIZE=2048/export KEY_SIZE=4096/g'
./clean-all
source ./vars
# change build-ca: remove interact add pass
./pkitool --pass --initca
./build-dh [Takes a while, so run it in background or another terminal!]
./pkitool --pass --server [name]

# do for each userl
./pkitool --pass Dude 

# Additional Notes
Additional Notes on test configurations for server/client [.conf files] and forwarding of IPv4 Traffic:

Forwarding traffic via VPN:

echo 1 > /proc/sys/net/ipv4/ip_forward
edit : /etc/sysctl.conf
uncomment "net.ipv4.ip_forward = 1" to make it permanent
uncomment "net.ipv6.blahblah = 1" to enable ipv6 forwarding?

iptables -A FORWARD -i eth0 -o tun0 -m state --state ESTABLISHED,RELATED, -j ACCEPT
iptables -A FORWARD -s 10.9.8.0/24 -o eth0 -j ACCEPT  [We may have to change the address block]
iptables -t nat -A POSTROUTING -s 10.9.8.0/24 -o eth0 -j MASQUERADE [same thing, address block ^^]


In client:

ip route add VPNSERVER_IP via LOCALGATEWAY_IP dev eth0 proto static
ip route change default via 10.9.8.5 dev tun0 proto static    //change ip and tunnel based on what you used and ensure for routable IP [different block]



Establishing the connections:
	
Made server.conf: [I added comments to each line to add a brief description... may not be detailed]
	
	port 1194                               # can be any port.. just have to possible change forwarding rules
	proto udp                               # we could use tcp but most vpn's do udp
	dev tun0                                # tunnel device [name it anything]
	
	ca /usr/share/easy-rsa/ca.crt           # location to ca cert [can be publicly disclosed]
	cert /usr/share/easy-rsa/keys/myser.crt # location to the server cert. [public]
	key /usr/share/easy-rsa/keys/myser.key  # Key associated with myser.crt [private]
	dh /usr/share/easy-rsa/keys/dh4096.pem  # DH file for TLS/SSL Encryption [private]
	
	server 10.9.8.0 255.255.255.0           # Local ip/subnet mask that you want to use with tunnel [tun0], can be anything
	ifconfig-pool-persist ipp.txt           # Allow for persist sessions in the ipv4 pool
	
	keepalive 10 20                         # keep-alive
	auth-nocahce                            # Do not store the passwords in memory!
	
	comp-lzo                                # Compression! Must be enabled on both client/server
	persist-key                             # Persist the Key
	persist-tun                             # Persist the tunnel
	
	status log/openvpn-status.log           # Logs for server [can be located anywhere] *Ensure you make the directory and starting openvpn-status.log file!*
	
	verb 3                                  # Verbose 3 [1-5] 
	
Made client.conf: [Same as server.conf, added comments but not very detailed on what all the options do]

	client                                  # What are you? Client/Server
	dev tun0                                # Tunnel [can be called anything]
	port 1194                               # Port going out of 
	proto udp                               # Protocol UDP

	remote 45.55.86.82 1194                 # remote [SERVER_IP] [SERVER_PORT]
	nobind                                  # Don't bind the session

	ca ca.crt                               # Location to CA cert [public]
	cert Dude3.crt                          # Location to user's cert [public]
	key Dude3.key                           # Location to user's key mapped to cert [private]

	remote-cert-tls server                  # Disallows for MITM attacks by verifying you are connecting to the right server 
	auth-nocache                            # Do not store the passwords in memory!

	comp-lzo                                # Compression! Must be enabled on both client/server
	persist-key                             # Persist Key
	persist-tun                             # Persist Tunnel

	verb 3                                  # Verbose 3 [1-5]
 
I stood up 3 linux boxes [OpenVPN Server and 2 clients] then I setup the server with the instructions above and generated 2 client's cert/keys. I then made the rules on the server for Forwarding IPv4 traffic across to eth0. Then i started the openvpn server with the server.conf file [a lot of trial and error...]. I then connected to the server with the client.conf files [once again, a lot of trial and error]. I successfully connected both clients to the VPN Server and was forwarding traffic to google.com! 

TODO:
 Complete the Server/Client template .conf files [Ensure client is getting the correct options to not break the main connection from client >> aggregator]
 Build autogen script for user's cert's/key's.
 Do we want an intermediate CA?
 Web service / program to run on aggregator to retrieve certificates? 
 Set up virtual NIC [see instructions below!]
 etc..






IPTables Script: (a lot)
Below is my IPTABLES configuration.  This is a script that you can run from the command line as root to execute.

echo '--------PicketFence IPTables Configuration--------'

#----Variables----#
WAN_IF=eth0
LAN_IF=eth1 [name of the 2nd/virtual nic]
VPN_IF=tun0
LAN_NET=192.168.xxx.0/yy
VPN_NET=192.168.zzz.0/aa
LAN_SERVER_IP=192.168.xxx.1
LAN_BCAST_IP=192.168.xxx.31
VPN_BCAST_IP=192.168.zzz.15

UPNP_BCAST=239.255.255.250/32

LIMIT=1/minute
LIMIT_BURST=5
FLIMIT_BURST=1
FLIMIT=6/hour
#-----------------#

# Reset and configure default policies to DROP!
echo 'Resetting IPtables...'
iptables -F
iptables -F INPUT
iptables -F OUTPUT
iptables -F FORWARD
iptables -F -t nat
iptables -F -t mangle
iptables -X
iptables -Z

iptables -P INPUT DROP
iptables -P OUTPUT DROP
iptables -P FORWARD DROP

#
# LOOPBACK: Allow loopback interface
#
echo 'Configuring Loopback Rules'
iptables -A OUTPUT -o lo -j ACCEPT
iptables -A INPUT -i lo -j ACCEPT

#
# VPN Net: Allow Tun0 Interface
#
echo 'Configuring VPN Rules'
iptables -A OUTPUT -o $VPN_IF -d $VPN_NET -j ACCEPT
iptables -A INPUT -i $VPN_IF -s $VPN_NET -j ACCEPT
iptables -A FORWARD -i $VPN_IF -o $LAN_IF -s $VPN_NET -d $LAN_NET -j ACCEPT
iptables -A FORWARD -i $LAN_IF -o $VPN_IF -s $LAN_NET -d $VPN_NET -j ACCEPT

#
# WAN: Allow PicketFence to connect to the WAN with limitations
#
echo 'Configuring WAN Rules'
iptables -A OUTPUT -o $WAN_IF -j ACCEPT

# Inbound SSH allowed
iptables -A INPUT -i $WAN_IF -p tcp --dport 22 -m limit --limit $FLIMIT --limit-burst $FLIMIT_BURST \
        -j LOG --log-level 4 --log-prefix "IPTables - WAN ACCEPT: "
iptables -A INPUT -i $WAN_IF -p tcp --dport 22 \
-m state --state NEW -j ACCEPT

# Inbound OpenVPN allowed
iptables -A INPUT -i $WAN_IF -p udp --dport 1944 -m limit --limit $FLIMIT --limit-burst $FLIMIT_BURST \
        -j LOG --log-level 4 --log-prefix "IPTables - WAN ACCEPT: "
iptables -A INPUT -i $WAN_IF -p udp --dport 1944 \
-m state --state NEW -j ACCEPT

# Allow established & related connections to return through...
iptables -A INPUT -i $WAN_IF -m state --state ESTABLISHED,RELATED -j ACCEPT

#
# LAN: Allow PicketFence to connect to the LAN with restrictions
#
# -- Allow PicketFence to connect outward to anyone on the LAN --
echo 'Configuring LAN Rules'
iptables -A OUTPUT -o $LAN_IF -d $LAN_NET -j ACCEPT

# -- Allow PicketFence to receive SSH, HTTP/S, Proxy, DHCP, NTP, Splunk requests --
iptables -A INPUT -i $LAN_IF -s $LAN_NET -d $LAN_SERVER_IP -p tcp -m multiport --dports 22,53,3128,3129,3130,8000,8089 \
-m state --state NEW -j ACCEPT
iptables -A INPUT -i $LAN_IF -s $LAN_NET -d $LAN_SERVER_IP -p udp -m multiport --dports 53,67,68,123,1944 \
-m state --state NEW -j ACCEPT

# -- Allow Picketfence to receive anything that is the product of an established or related connection to the above --
iptables -A INPUT -i $LAN_IF -s $LAN_NET -d $LAN_SERVER_IP -m state --state ESTABLISHED,RELATED -j ACCEPT

# -- Allow PicketFence to receive Ping requests & replies over LAN --
iptables -A INPUT -i $LAN_IF -s $LAN_NET -p icmp --icmp-type echo-request -j ACCEPT
iptables -A INPUT -i $LAN_IF -s $LAN_NET -p icmp --icmp-type echo-reply -j ACCEPT

# -- Log & Reject anything else! --
iptables -A INPUT -i $LAN_IF -d $LAN_SERVER_IP -m limit --limit $LIMIT --limit-burst $LIMIT_BURST \
-j LOG --log-level 5 --log-prefix "IPTables - LAN REJECT: "

iptables -A INPUT -i $VPN_IF -d $LAN_SERVER_IP -m limit --limit $LIMIT --limit-burst $LIMIT_BURST \
-j LOG --log-level 5 --log-prefix "IPTables - VPN REJECT: "

# -- The below is to send reject messages that fool port scanners -- 
iptables -A INPUT -p tcp -i $LAN_IF -d $LAN_SERVER_IP -j REJECT --reject-with tcp-reset
iptables -A INPUT -p udp -i $LAN_IF -d $LAN_SERVER_IP -j REJECT --reject-with icmp-port-unreachable

#
# NAT Configuration
#
echo 'Setting up NAT'
# -- Setup Masquerading --
iptables -A POSTROUTING -t nat -o $WAN_IF -s $LAN_NET -d 0/0 -j MASQUERADE
iptables -A POSTROUTING -t nat -o $WAN_IF -s $VPN_NET -d 0/0 -j MASQUERADE

# -- Forward *only* ESTABLISHED inbound to the WAN --
iptables -A FORWARD -i $LAN_IF -o $WAN_IF -s $LAN_NET -m limit --limit $LIMIT --limit-burst $LIMIT_BURST \
-j LOG --log-level 5 --log-prefix "IPTables - LAN FORWARD: "
iptables -A FORWARD -t filter -i $LAN_IF -o $WAN_IF -s $LAN_NET -j ACCEPT 

iptables -A FORWARD -i $VPN_IF -o $WAN_IF -s $VPN_NET -m limit --limit $LIMIT --limit-burst $LIMIT_BURST \
-j LOG --log-level 5 --log-prefix "IPTables - VPN FORWARD: "
iptables -A FORWARD -t filter -i $VPN_IF -o $WAN_IF -s $VPN_NET -j ACCEPT

iptables -A FORWARD -t filter -o $LAN_IF -i $WAN_IF -d $LAN_NET -m state --state ESTABLISHED -j ACCEPT
iptables -A FORWARD -t filter -o $VPN_IF -i $WAN_IF -d $VPN_NET -m state --state ESTABLISHED -j ACCEPT

echo 'Configuring Transparent Proxy Port Forwarding'
# -- Transparently redirect HTTP Port 80,8000,8008,8009,8080,8081,8090,8118,8123 to 3129 for transparent proxying! --
# -- ** Oh - and don't transparently route things on the internal net ** -- 
iptables -t nat -A PREROUTING -i $LAN_IF ! -d $LAN_NET -p tcp -m multiport \
--dports 80,8000,8008,8009,8080,8081,8090,8118,8123 -j REDIRECT \
--to-port 3129

iptables -t nat -A PREROUTING -i $VPN_IF ! -d $LAN_NET -p tcp -m multiport \
--dports 80,8000,8008,8009,8080,8081,8090,8118,8123 -j DNAT \
--to $LAN_SERVER_IP:3129

# -- Transparently redirect HTTPS Port 443, 8443 to 3130 for proxying! --
iptables -t nat -A PREROUTING -i $LAN_IF ! -d $LAN_NET -p tcp -m multiport \
--dports 443,8443 -j REDIRECT \
--to-port 3130

iptables -t nat -A PREROUTING -i $VPN_IF ! -d $LAN_NET -p tcp -m multiport \
--dports 443,8443 -j DNAT \
--to $LAN_SERVER_IP:3130

#
# Drop *noisy* stuff that is normal
#
echo 'Dropping noisy stuff'
iptables -A INPUT -i $WAN_IF -p udp --sport bootps -j DROP

#
# Log WAN stuff that doesn't match built-in chains
#
echo 'Configuring Logging Rules'
iptables -A INPUT -i $WAN_IF -m limit --limit $LIMIT --limit-burst $LIMIT_BURST \
        -j LOG --log-level 4 --log-prefix "IPTables - WAN DROP: "
iptables -A OUTPUT -o $WAN_IF -m limit --limit $LIMIT --limit-burst $LIMIT_BURST \
-j LOG --log-level 4 --log-prefix "IPTables - WAN DROP: "

#
# Drop stuff from the outside! 
#
echo 'Configuring Default Drop Rules'
iptables -A INPUT -i $WAN_IF -j DROP
iptables -A OUTPUT -o $WAN_IF -j DROP
iptables -A FORWARD -i $WAN_IF -j DROP
iptables -A FORWARD -o $WAN_IF -j DROP

echo '--------*end* PicketFence IPTables Configuration--------'

-----For Use in Test Environment only!-----
To set up a virtual NIC:
  nano /etc/network/interfaces
  # Add the following
    auto eth0:1
    allow-hotplug eth0:1  **(do we need this line? research some more)**
    iface eth0:1 inet static **(What other specifiers do we put rather than inet? or is inet the only one?)**
    address 192.168.1.248  (Sample ip, change as you wish)
    netmask 255.255.255.0  (Sample netmask, change as you wish)
    gateway 192.168.1.254  (Sample gateway, change as you wish)
-----*end* For Use in Test Environment only!-----
```
# Setting up iPhone
1. Download the OpenVPN application on your iPhone device
2. On your (possibly Mac) computer grab the following files: client.ovpn,client.crt,client.key by running this command in the terminal (replacing necessary directories and usernames).
```
scp client@10.0.91.141:/SomeDir/\{client.ovpn,client.crt,client.key\} /some/other/dir
```
3. Open iTunes
4. Select iPhone device
5. Open the "Apps" tab
6. Scroll to the OpenVPN application
7. Add all the files you just grabbed
8. Sync your device