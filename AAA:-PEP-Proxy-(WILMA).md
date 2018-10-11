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

The figure above shows that when the PEP Proxy receives a request from a user, it extracts an  access_token from the HTTP header (X-Auth-Token) and sends a request to the Keyrock Idm for validation. The URL of the Keyrock server is set in "idm_host" field of the config file.

If the validation success, PEP Proxy will redirect the request to the backend service (Orion Broker) configured in the config file.

### 2. Authorization
PEP Proxy only supports the authorization of an application after a user and their corresponding application is configured in the Keyrock Idm. Please ensure that first the user and his/her application is registered with Keyrock. 

![](https://github.com/kamra/SSiO/blob/master/authorization.png)

The figure above shows the PEP Proxy checks if the access_token included in the request corresponds to an authenticated user in Keyrock Idm. If the validation is successful the response includes the user information for that application. In this information is included the list of roles that the user has in the application. And PEP Proxy checks with 
Keyrock whether the user has the permissions to access the resource of the request. This takes into account the HTTP verb and the path of the request.

## Installation

We assume that the SSRP is hosted on Amazon EC2 cloud infrastructure. 

### Prepare the virtual machine instance
* Run a virual machine. We used Ubuntu 16.04 LTS (We intially tested PEP Proxy on Ubuntu 18.04.1 LTS; however, we couldn't succssfuly run PEP Proxy due to isses with Node.js and npm)
* Attach block storage and prepare, and mount it :
 - sudo mkfs -t ext4 /dev/xvdb
 - sudo mkdir /hdd1
 - sudo cp /etc/fstab /etc/fstab.orig
 - sudo vi /etc/fstab
 - In the fstab file add the line: /dev/xvdb	/hdd1	ext4	defaults,nofail	0 0
 - sudo mount -a (is no error, everything is OK!)

### Install node.js 
* sudo apt-get install gcc g++ make
* curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
* sudo apt-get install -y nodejs

### Build and Install PEP Proxy
* Goto /hdd1
* git clone https://github.com/ging/fiware-pep-proxy.git
* cd fiware-pep-proxy/
* npm install
* Duplicate config.template in config.js and configure idm and app host as follows:

> config.idm = {
        host: 'localhost',
        port: 3443,
        ssl: true
}

> config.app = {
        host: '18.197.199.85', //URL or IP address of Context Broker (Orion)
        port: '1026',
        ssl: false // Use true if the app server listens in https
}

A complete configuration file can be found here: [config.js](https://github.com/kamra/SSiO/blob/master/pep_proxy_config.js)

### Run PEP Proxy

`sudo node server`

When PEP Proxy server starts, the output will look like this:

> 2018-10-11 10:45:52.789  - INFO: Server - Starting PEP proxy in port 80. IdM authentication ...
> 2018-10-11 10:45:52.846  - INFO: Server - Success authenticating PEP proxy. Proxy Auth-token:  75d0a06d-8451-4f27-8062-ac530b4d41a0

## References
1. MySQL Installation Guide, https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-18-04 [ONLINE], access date: 25 Sept. 2018.
2. Uninstall npm guide, http://amcositsupport.blogspot.com/2016/07/to-completely-uninstall-node-js-from.html, access date: 3 Oct. 2018. 



