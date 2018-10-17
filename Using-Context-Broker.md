###Installation Guide

##Requirements
* CentOS
* MongoDB (ver. greater than 3.4)
* Packages: libstdc++, boost-thread, boost-filesystem, gnutls, libgcrypt, libcurl, openssl, logrotate and libuuid

Let's try and install Orion Context Broker

* export LC_ALL=C 
* sudo yum install make cmake gcc-c++ scons boost-devel libcurl-devel gnutls-devel libgcrypt-devel openssl-devel libuuid-devel cyrus-sasl-devel wget
* wget https://github.com/mongodb/mongo-cxx-driver/archive/legacy-1.1.2.tar.gz
* tar xfvz legacy-1.1.2.tar.gz
* cd mongo-cxx-driver-legacy-1.1.2/

* sudo wget -P /etc/yum.repos.d/ https://nexus.lab.fiware.org/repository/raw/public/repositories/el/7/x86_64/fiware-release.repo
* sudo yum install contextBroker 
* sudo /etc/init.d/contextBroker start
 