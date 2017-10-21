1. edit mysql-asg.json 
[
  {
    "protocol": "icmp",
    "destination": "0.0.0.0/0",
    "type": 0,
    "code": 1
  },
  {
    "protocol": "tcp",
    "destination": "192.168.1.0/24",
    "ports": "3306",
    "log": true,
    "description": "Allow mysql connections to the nodes"
  }
]

2. create the security group from the json 

    cf create-security-group local-mysql mysql-asg.json

3. bind the security group to our organization:

    cf bind-security-group local-mysql cloudfoundry

4. restart the app if running

    cf restart robodev