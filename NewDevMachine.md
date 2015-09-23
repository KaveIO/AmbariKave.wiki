* ./deploy_one_centos_instance.py XXXXX_dev_box c3.xlarge
* ./add_ebsvol_to_instance.py i-YYYYY
* ./add_ebsvol_to_instance.py i-YYYYY '{"Mount": "/home",   "Size" : 100, "Attach" : "/dev/sdc" }'
* ./add_toolbox.py i-YYYYY $AWSSECCONF --iid --workstation
* ssh ...
* useradd XXXXX
* passwd XXXXX
* visudo
* Assign elastic IP
* Add termination protection
* Modify standard VPC script to allow this IP
* Permit this IP through existing subnets/security groups
* Manually allow this IP through firewalls
* Pass the IP and username to the Developer, send the password if not already known in a separate email or over text.