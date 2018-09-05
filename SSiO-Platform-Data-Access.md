# Goal: Retrieve data from SSiO Platfrom
## 1. Download the application server
Download the source code for the application sever from [https://github.com/kamra/SSR-oauth2-example.git](https://github.com/kamra/SSR-oauth2-example.git) as zip file. After downloading  the zip file extract it.

## 2. Install the application server
Open a terminal and navigate to the extracted folder, named “SSR-oauth2-example-master”.  Run the following command this will download the necessary library files for running the application.

`npm install`

## Configure the application server
In this step, one will configure the application server, which will be used in OAuth-based authentication process.

Rename the "config.js.template" in the “SSR-oauth2-example-master” folder as  
config.js.  Open the config.js file with your favorite text editor and edit the following lines.

`   config.idmURL = '';
    config.client_id = '';
    config.client_secret = '';
`
as 
`   config.idmURL = 'http://130.240.134.128:9000';
    config.client_id = '21ee5a0d7e064ab6aeec39c3cba06314';
    config.client_secret = 'd4c27360e81143d7bfb12201434441ed';
`
##  Start the application server
Open a terminal and change directory to “SSR-oauth2-example-master”. Start the application server using following command from the terminal. 

		`
node server
`	

The last line of the output should be following.
Server listen in port 9090. Connect to localhost


