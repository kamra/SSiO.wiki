### Installation

Requirements: Tomact 7, Mongodb 2.6.2,Java 7

* Install Java
Run the following command from terminal
sudo add-apt-repository ppa:openjdk-r/ppa  
sudo apt-get update   
sudo apt-get install openjdk-7-jdk  

* Install Tomcat 7
sudo apt-get install tomcat7
sudo apt-get install tomcat7-docs tomcat7-admin tomcat7-examples

* Configure Tomcat 7
Open the following file
/etc/tomcat7/tomcat-users.xml
add following line before </tomcat-users> set proper password for the password field
<user username="admin" password="15LTU@ltu" roles="manager-gui,admin-gui"/>

* Tomcat SSL configuration

sudo openssl req -newkey tomcat:2048 -nodes -keyout /etc/ssl/tomcat/kiruna.key -x509 -days 365 -out /etc/ssl/tomcat/kiruna.crt

* Install MongoDB
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv 7F0CEB10  
echo 'deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen' | sudo tee /etc/apt/sources.list.d/mongodb.list  
sudo apt-get install mongodb-org=2.6.2 mongodb-org-server=2.6.2 mongodb-org-shell=2.6.2 mongodb-org-mongos=2.6.2 mongodb-org-tools=2.6.2  

### Run SSR Gateway
* Upload Jars to Tomcat and run

Type following url:
http://<ipaddress>:8080/
and click on  “manager webapp” and deploy the following jar files using “WAR file to deploy”
- se.ltu.ssr.webapp.jar
- LORAInterface.jar




