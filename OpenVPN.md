# Overview
Stuff stuff stuff

# Purpose
Allowing for secure connections [VPN w/ TLS]

# Installation
```shell
sudo apt-get install openvpn bridge-utils
apt-get install easy-rsa
cd /usr/share/easy-rsa
#####
#Look into sed to edit line where KEY_SIZE is added
####
sudo sed -i 's/export KEY_SIZE=2048/export KEY_SIZE=4096/g' 
vars source ./vars
# change build-ca: remove interact add pass
sudo ./clean-all
./pkitool --pass --initca
#add password (should be user)
./build-dh [Takes a while, so run it in background]
## 
# sed -ir 
### figure out how to distribute password
./pkitool --pass --server [name]
# do for each userl
./pkitool --pass Dude 



# Additional Notes
Additional Notes on test configurations for server/client [.conf files] and forwarding of IPv4 Traffic:

Forwarding traffic via VPN:

echo 1 > /proc/sys/net/ipv4/ip_forward

edit : /etc/sysctl.conf
uncomment "net.ipv4.ip_forward = 1" to make it permanent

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
 Complete the Server/Client template .conf files [I am pretty sure we are aiming for a lot more options in these files to ensure a bridged connection and such]
 Build autogen script for user's cert's/key's.
 Do we want an intermediate CA?
 More research on bridging and forwarding of traffic
 etc..
```