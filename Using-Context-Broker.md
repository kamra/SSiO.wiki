###Installation Guide

##Requirements
* CentOS
* MongoDB (ver. greater than 3.4)
* Packages: libstdc++, boost-thread, boost-filesystem, gnutls, libgcrypt, libcurl, openssl, logrotate and libuuid

Install MongoDB
* Create and edit the repositoy file: /etc/yum.repos.d/mongodb-org-4.0.repo
* Enter the following details:
> [ mongodb-org-4.0]<br/>
> name=MongoDB Repository<br/>
> baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/4.0/x86_64/<br/>
> gpgcheck=0<br/>
> enabled=1<br/>
> gpgkey=https://www.mongodb.org/static/pgp/server-4.0.asc<br/>
* sudo yum install -y mongodb-org-4.0.3 mongodb-org-server-4.0.3 mongodb-org-shell-4.0.3 mongodb-org-mongos-4.0.3 mongodb-org-tools-4.0.3
* Change the MongoDB configuation file (/etc/mongo.cnf) to enable remote access
* In the network interfaces tag, set the bindIP flag as: bindIp: 0.0.0.0. 

Run and check the MongoDB service
* > sudo service mongod start
* > sudo service mongod status
* Use netstat to verify that the MongoDB service is available to the outside world using MongoDB service:
 > netstat -tulpn
* The output should look like: 0 0.0.0.0:27017. Port 27017 is the default port used by MongoDB.

Now let's try and install the Orion Context Broker

* > export LC_ALL=C 
* > sudo yum install make cmake gcc-c++ scons boost-devel libcurl-devel gnutls-devel libgcrypt-devel openssl-devel libuuid-devel cyrus-sasl-devel wget
* > sudo wget -P /etc/yum.repos.d/ https://nexus.lab.fiware.org/repository/raw/public/repositories/el/7/x86_64/fiware-release.repo
* > sudo yum install contextBroker

Run and check the  Orion Context Broker service
* >  sudo service contextBroker start or sudo /etc/init.d/contextBroker start 
* >  sudo service contextBroker status or  sudo /etc/init.d/contextBroker start
* Use netstat to verify that the ContextBroker service is available to the outside world using command:
 > netstat -tulpn
* The output should look like: 0 0.0.0.0:1026. Port 1026 is the defualt port of used by ContextBroker. You can change it in the ContextBroker configuration file: `/etc/sysconfig/contextBroker`




 