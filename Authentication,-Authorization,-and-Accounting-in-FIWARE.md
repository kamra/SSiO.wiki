## PEP Proxy: WILMA

## Keyrock Identity Management
Aim: Represent a user via tokens, and to check authentication

* How to register an application
* How to manage roles and permissions
* How to create OAuth2 token
* How to manage organizations


* sudo mkfs -t ext4 /dev/xvdb
* sudo mkdir /hdd1
* sudo cp /etc/fstab /etc/fstab.orig
* sudo vi /etc/fstab
* In the fstab file add the line: /dev/xvdb	/hdd1	ext4	defaults,nofail	0 0
* sudo mount -a (is no error, everything is OK!)





Install MySql
* wget https://dev.mysql.com/get/mysql80-community-release-el7-1.noarch.rpm
* sudo rpm -ivh mysql80-community-release-el7-1.noarch.rpm
* sudo yum install mysql-server

Build and Install Keyrock
*
* sudo yum install python python-dev git
* git clone https://github.com/ging/fiware-idm.git

Build dependencies
* cd fiware-idm/
* npm install


