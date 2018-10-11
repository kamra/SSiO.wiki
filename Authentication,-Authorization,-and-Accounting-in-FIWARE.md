## PEP Proxy: WILMA
The PEP Proxy is a mature generic enabler of FIWARE. PEP Proxy supports authentication and authorization of Web-facing applications using OAuth2 and XACML protocols. The PEP Proxy also hides the [Orion Context Broker](https://github.com/kamra/SSiO/wiki/Using-Context-Broker) from the outside world by ensuring that only authenticated and authorized people and organizations have access to the functionalities provided by the [Orion Context Broker](https://github.com/kamra/SSiO/wiki/Using-Context-Broker). 

## How does it work?
Let's assume that we have a Web app that will store and retrieve data from the SSRP (via Orion Context Broker). The Web application will only allow stakeholders that have the authorization to access the SSRP.  The process of authorization is handled by the PEP Proxy as follows: 

1. Deploy a PEP Proxy on top of our back-end service (Orion Broker). Now the endpoint of your service is the endpoint of the PEP Proxy. The PEP Proxy will redirect the requests to the Orion Broker;
2. Register the Web application with Keyrock Idm;
3. With an OAuth2 library and the credentials obtained in the IdM for the Web application, implement an OAuth2 mechanism in our Web application. Thus, our users will be able to login in our application using their credentials;
4. When a user logs in in our application, IdM will generate an OAuth2 token that represents it. We have to save this OAuth2 token to include it in the requests to your back-end service (as an HTTP header); and
5. Send all the requests to PEP proxy that forwards them to the Orion Broker, provided that the authentication token is valid. If the authentication token is not valid, an error code will be generated.

PEP proxy WILMA needs Keyrock Identity Manager. So, please ensure that it is installed first.

Let's go through these steps in detail: 

### 1. Authentication
This is the first step where the Web application is authenticated by the Keyrock Idm. When PEP Proxy server starts it authenticates itself with Keyrock Idm (see how to add PEP Proxy server). The output will look like this:

> 2018-10-11 10:45:52.789  - INFO: Server - Starting PEP proxy in port 80. IdM authentication ...
> 2018-10-11 10:45:52.846  - INFO: Server - Success authenticating PEP proxy. Proxy Auth-token:  75d0a06d-8451-4f27-8062-ac530b4d41a0

![](https://github.com/kamra/SSiO/blob/master/authentication.png)

The figure above shows that when the PEP Proxy receive a request from a user, it extracts an  access_token from the HTTP header (X-Auth-Token) and sends a request to the Keyrock Idm for validation. The URL of the Keyrock server is set in "idm_host" field of the config file.

If the validation success, PEP Proxy will redirect the request to the backend service (Orion Broker) configured in the config file.

### Prepare the virtual machine instance
* sudo mkfs -t ext4 /dev/xvdb
* sudo mkdir /hdd1
* sudo cp /etc/fstab /etc/fstab.orig
* sudo vi /etc/fstab
* In the fstab file add the line: /dev/xvdb	/hdd1	ext4	defaults,nofail	0 0
* sudo mount -a (is no error, everything is OK!)

### Install node.js 
* sudo apt-get install gcc g++ make
* curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
* sudo apt-get install -y nodejs




## Keyrock Identity Management
Aim: Represent a user via tokens, and to check authentication

* How to register an application
* How to manage roles and permissions
* How to create OAuth2 token
* How to manage organizations

### Prepare the virtual machine instance
* sudo mkfs -t ext4 /dev/xvdb
* sudo mkdir /hdd1
* sudo cp /etc/fstab /etc/fstab.orig
* sudo vi /etc/fstab
* In the fstab file add the line: /dev/xvdb	/hdd1	ext4	defaults,nofail	0 0
* sudo mount -a (is no error, everything is OK!)

### Install node.js 
* sudo apt-get install gcc g++ make
* curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash - (Stable version, check here: https://nodejs.org/en/download/)
* sudo apt-get install -y nodejs
* sudo apt-get install -y build-essential

### Install MySQL (latest)
* sudo apt update
* sudo apt install mysql-server
* sudo mysql
* Create a new user: `CREATE USER 'your_username'@'localhost' IDENTIFIED BY 'your_password';`
*         GRANT ALL PRIVILEGES ON *.* TO 'sammy'@'localhost' WITH GRANT OPTION;
* exit
*Test of the MySQL service is running: systemctl status mysql.service. If the service is not running, try: `sudo systemctl start mysql`

### Download and install Keyrock

* cd /hdd1
* git clone https://github.com/ging/fiware-idm.git
* cd fiware-idm/
* npm install

### Install MySql

Build and Install Keyrock
*
* sudo yum install python python-dev git
* git clone https://github.com/ging/fiware-idm.git

### Build dependencies
* cd fiware-idm/
* npm install

### Configuration
* `cp config.js.template config.js`
* Configure database access credentials:
`config.database = {
    host: 'localhost',           // default: 'localhost'
    password: 'idm',             // default: 'idm'
    username: 'root',            // default: 'root'
    database: 'idm',             // default: 'idm'
    dialect: 'mysql'             // default: 'mysql'
}`
* Enable HTTPS request generation
`./generate_openssl_keys.sh`

* Create database, run migrations and seeders:
`npm run-script create_db`
`npm run-script migrate_db`
`npm run-script seed_db`

###  Start KeyRock server with admin credentials
`sudo npm start` 

###  Test the server
* Edit `forever status`
* The server listens on port 3000 and can be accessed via the Webbrowser

## References
1. MySQL Installation Guide, https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-18-04 [ONLINE], access date: 25 Sept. 2018.
2. Uninstall npm guide, http://amcositsupport.blogspot.com/2016/07/to-completely-uninstall-node-js-from.html, access date: 3 Oct. 2018. 



