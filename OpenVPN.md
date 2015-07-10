# Overview
Stuff stuff stuff
https://gist.github.com/hcooper/814247/

# Purpose
Allowing for secure connections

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
./build-ca
#add password (should be user)
./build-dh
## 
# sed -ir 
### figure out how to distribute password
./pkitool --pass --server [name]
# do for each userl
./pkitool --pass Dude 
```