## Keyrock Identity Management
Keyrock is a mature generic enabler that together with PEP Proxy provides authentication and authorization to users and their applications. The main entities regarding Keyrock are as follows:
* Users: members or owners (manage the organization)
* Applications: acts as clients for the users. The applications use OAuth 2.0 tokens to authenticate users and themselves

In this tutorial we discuss: 
* How to register an application
* How to manage roles and permissions
* How to create OAuth2 token
* How to manage organizations

## Installation
We assume that the SSRP is hosted on Amazon EC2 cloud infrastructure. 

### Prepare the virtual machine instance

* Run a virual machine. We used Ubuntu 16.04 LTS (We intially tested PEP Proxy on Ubuntu 18.04.1 LTS; however, we couldn't succssfuly run Keyrock Idm due to isses with Node.js and npm)

* Attach block storage and prepare, and mount it :
 - sudo mkfs -t ext4 /dev/xvdb
 - sudo mkdir /hdd1
 - sudo cp /etc/fstab /etc/fstab.orig
 - sudo vi /etc/fstab
 - In the fstab file add the line: /dev/xvdb	/hdd1	ext4	defaults,nofail	0 0
 - sudo mount -a (is no error, everything is OK!)

### Install node.js 
* sudo apt-get update
* sudo apt-get install gcc g++ make
* curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash - (Stable version, check here: https://nodejs.org/en/download/)
* sudo apt-get install -y nodejs
* sudo apt-get install -y build-essential
* sudo apt-get install npm
* sudo npm install forever -g

### Install MySQL (latest)
* sudo apt update
* sudo apt install mysql-server
* sudo mysql -u <username> -p <password on the next line>
* Create a new user: 
> CREATE USER 'your_username'@'localhost' IDENTIFIED BY 'your_password';

> GRANT ALL PRIVILEGES ON \*.\* TO '<username>'@'localhost' WITH GRANT OPTION;
* exit
* Test of the MySQL service is running: systemctl status mysql.service. If the service is not running, try: `sudo systemctl start mysql`

### Download and install Keyrock

* cd /hdd1
* git clone https://github.com/ging/fiware-idm.git
* cd fiware-idm/
* npm install


Build and Install Keyrock
* sudo apt-get install python python-dev git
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
 // `sudo npm start` 
* forever start bin/www

###  Test the server
* Edit `forever status`
* The server listens on port 3000/3443 and can be accessed via the Webbrowser

### Use Keyrock
![Keyrock UI](https://github.com/kamra/SSiO/blob/master/keyrock.png)

The above figure shows the Keyrock GUI after the user has registered himself/herself. From this GUI, the user can register applications. For example, here we register "Room Monitoring App." Each app is Internet facing and has a URL and a port number where it is hosted. Consider the figure below where we try to register our application. 

As can be observed from the figure, each application is associated with OAuth2 Credentials consisting of Client ID and Client Secret. These credentials are used for authentication of the user and the app. Each application also needs to register with the PEP Proxy that manages authentication and authorization of all the requests regarding the application. The users can also consider IoT sensors. 

![](https://github.com/kamra/SSiO/blob/master/keyrock_configuration.png)

Once the application is registerd with its PEP Proxy and the IoT sensors, the users can begin to store and retrieve data from the SSRP in a secure manner.

## References
1. MySQL Installation Guide, https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-18-04 [ONLINE], access date: 25 Sept. 2018.
2. Uninstall npm guide, http://amcositsupport.blogspot.com/2016/07/to-completely-uninstall-node-js-from.html, access date: 3 Oct. 2018. 

