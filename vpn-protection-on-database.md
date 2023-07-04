+ Method 1
  - since they are protected by a private subnet in the vpc, normally you need vpn to access it from local.
env: go to data account, create an ec2 with the same subnet and vpc as rds, enable ssh and public ip address, and whitelist its ip in rds security group inbound rules.
+ Method 2
  - [How to Install & Connect OpenVPN Client on Ubuntu](https://tecadmin.net/install-openvpn-client-on-ubuntu/)