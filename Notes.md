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
