###Installation Guide

##Requirements
* CentOS
* MongoDB (ver. greater than 3.4)
* Packages: libstdc++, boost-thread, boost-filesystem, gnutls, libgcrypt, libcurl, openssl, logrotate and libuuid

Install MongoDB
* Create and edit the repositoy file: /etc/yum.repos.d/mongodb-org-4.0.repo
`[mongodb-org-4.0]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/4.0/x86_64/
gpgcheck=0
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-4.0.asc`
* sudo yum install -y mongodb-org-4.0.3 mongodb-org-server-4.0.3 mongodb-org-shell-4.0.3 mongodb-org-mongos-4.0.3 mongodb-org-tools-4.0.3
* Change the MongoDB configuation file (/etc/mongo.cnf) to enable remote access
* In the network interfaces tag, set the bindIP flag as: bindIp: 0.0.0.0

Run and check the MongoDB service
* > sudo service mongod start
* > sudo service mongod status
* Use netstat to verify that the MongoDB service is available to the outside world using command:
 > sudo service mongod start



Let's try and install Orion Context Broker

* export LC_ALL=C 
* sudo yum install make cmake gcc-c++ scons boost-devel libcurl-devel gnutls-devel libgcrypt-devel openssl-devel libuuid-devel cyrus-sasl-devel wget
* wget https://github.com/mongodb/mongo-cxx-driver/archive/legacy-1.1.2.tar.gz
* tar xfvz legacy-1.1.2.tar.gz
* cd mongo-cxx-driver-legacy-1.1.2/

* sudo wget -P /etc/yum.repos.d/ https://nexus.lab.fiware.org/repository/raw/public/repositories/el/7/x86_64/fiware-release.repo
* sudo yum install contextBroker 
* sudo /etc/init.d/contextBroker start
 