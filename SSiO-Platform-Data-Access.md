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

`node server`

The last line of the output should be following.
Server listen in port 9090. Connect to localhost

Now the application server is ready for OAuth based authentication process.

## Get Token for query
In this step, one will get the OAuth access token, which will be later used for  
getting open data from the SSRP.

Open a browser and type http://localhost:9090 and Click “Log in with SSRP   
Account” button. After successful authentication one will get the OAuth access    
token. Output should look like this:
`Successfully authenticated. 
Your oauth access_token: oseNoVJooyFACMpSBRoQwVkvBBFBQb
`
Now one have to use the text `oseNoVJooyFACMpSBRoQwVkvBBFBQb` from the above line as OAuth access token for querying SSiO for sensor data in the next step.

## Query for sensor data
or this step, we are going two use two environmental sensors named, 
EnvironmentalSensor_S2 and EnvironmentalSensor_S3. Both this sensors measure 
the amount of N02, PM10, and PM2.5 in the air. One is going to query the SSRP to 
get the last measured values of the above-mentioned data using the OAuth access token received in the previous step.  

One can query SSRP using the “Restlet Client” chrome extension or curl command from terminal.,
![Rsponse](https://github.com/kamra/SSiO/blob/master/request.jpg?raw=true)

In the above picture, fill up the blue bubbles according the following.

Blue Bubble 1: Select POST.
Blue Bubble 2: Schema http://130.240.134.128:3000/v1/queryContext .
Blue Bubble 3: Put Content-Type.
Blue Bubble 4: Put application/json.
Blue Bubble 5: Put X-Auth-Token. (click the “Add header” button to add more)
Blue Bubble 6: Put OAuth token from the previous step.
Blue Bubble 7:  Put the following text 
{"entities": [
{"id": "EnvironmentalSensor_S2",
   			  "type": "sensor",
   			 "isPattern": false}]
 }


After filling up the fields click send button. The output should be following. Inside the 
body box under attributes the measurement of N02, PM10, PM2.5 are shown.

![Response](https://github.com/kamra/SSiO/blob/master/response.jpg?raw=true)

Curl command will be used to query the SSRP platform for the data from sensor 
EnvironmentalSensor_S2 and EnvironmentalSensor_S2. 

Curl Command for getting the data of EnvironmentalSensor_S2 is given below. 
Before using the following command change the bold text with the OAuth access token one has received in previous step. 

`curl -i \
     -H "Content-Type: application/json" \
     -H "X-Auth-Token: oseNoVJooyFACMpSBRoQwVkvBBFBQb" \
     -X POST -d '{"entities": [{"id": "EnvironmentalSensor_S2","type": "sensor","isPattern": false}]} ' \
     http://130.240.134.128:3000/v1/queryContext

`
Curl Command for getting the data of EnvironmentalSensor_S3 is given below. 
Before using the following command change the bold text with the OAuth access token one has received in the previous step.

`curl -i \
     -H "Content-Type: application/json" \
     -H "X-Auth-Token: oseNoVJooyFACMpSBRoQwVkvBBFBQb" \
     -X POST -d '{"entities": [{"id": "EnvironmentalSensor_S3","type": "sensor","isPattern": false}]} ' \
    http://130.240.134.128:3000/v1/queryContext
` 




