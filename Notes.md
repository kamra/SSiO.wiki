Installation

Amazon EC2
/Users/karan/Downloads/karanSSiO


1805_01 Usage Instructions for CentOS 7 (x86_64) - with Updates HVM
SSH to the instance and login as 'centos' using the key specified at launch. Additional information may be found at : http://wiki.centos.org/Cloud/AWS

MongoDb can run on a separate host

Working repositories? ( not sure

https://nexus.lab.fiware.org/service/rest/repository/browse/el/7/x86_64/release/

he default one worked ok today !



Install mongodb on ebs





curl ec2-18-184-8-126.eu-central-1.compute.amazonaws.com:1026/v2/entities -s -S --header 'Content-Type: application/json' \
    -X POST -d @- <<EOF
{
  "id": "1",
  "type": "Person",
  "features": {
    "value": 183,
    "type": "height"
  },
  "qualifications": {
    "value": "Ph.D.",
    "type": "degree"
  }
}
EOF


https://stackoverflow.com/questions/48721094/how-to-install-npm-and-nodejs-on-ubuntu



Context Broker Stuff!

### Drop all the databases 

### Use Case

### Using Context Broker

* There are five basic operations (verbs): **POST**, **PUT**, **PATCH**, **GET**, and **DELETE**

1. **POST:**
`curl localhost:1026/<operation_url> -s -S [headers]' -d @- <<EOF
 [payload]
 EOF`

2. **PUT:** 
`curl localhost:1026/<operation_url> -s -S [headers] -X PUT -d @- <<EOF
[payload]
EOF`

3. **PATCH:** 
`curl localhost:1026/<operation_url> -s -S [headers] -X PATCH -d @- <<EOF
[payload]
EOF`

4. **GET:** 
`curl localhost:1026/<operation_url> -s -S [headers]`

5. **DELETE:** 
`curl localhost:1026/<operation_url> -s -S [headers] -X DELETE`

**Headers for request and response**

1. **Request header **
`curl ... --header 'Accept: application/json' ...` **(Only JSON supported?)**

2. ** Response header**
`curl ... --header 'Content-Type: application/json' ...`**(Only JSON supported?)**

### Context Management

Consider the use case mentioned above. Let's create two cars (_entities_): Porche 911 and Ferrari F50. Each car or an _entity_ has some _attributes_ (context attributes). Let's say engine displacement in cc and color. To create the entities, we use the POST verb mentioned above. Let's create the first entity: 

> curl ec2-18-184-8-126.eu-central-1.compute.amazonaws.com:1026/v2/entities -s -S --HEADER 'content-type: application/json' \ -X POST -d @- <<EOF` 
> `{
> "id": Porshe 911",
> "type": "race car",
> "engine displacement (cc)": {"value": 3800, "type": "integer"},
> "color": {"value": "black", "type": "text"}
> }
> }
> EOF

Note that in this example, we have an **id** "Porshe 911" and **type** "race car". To describe the _entity_, we have context _attributes_ such as "engine displacement (cc)" and "color"; these context attributes can take the values 3800 and red, respectively. 
 
Note: No spaces and special characters are allowed in fields.


Keyrock Step

whereis nodejs
ln -s [the path of nodejs] /usr/bin/node 
sudo npm install
