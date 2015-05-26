This page is intended for developers of AmbariKave. For users, return to [Home](Home).

This page introduces concepts seen on aws, and goes through how we can use them/do use them in different stages of our development/testing. In most cases, start from [AWS-Dev](AWS-Dev) instead of here, and refer to here where needed.

# AWS, terms and discussions

Our AWS account can be reached through: https://kpmg-ta.signin.aws.amazon.com/console

Maarten Hoekstra has admin rights on the user database, when you are added you can create/administrate each machine separately as you need.

This page follows the following layout:

* General thoughts an introduction
* Specific tasks through AWS

We explain how to perform certain tasks both through the web interface, and on the aws CLI, most tasks are supposed to be possible eventually through automated deployment scripts, but we are not quite there yet.

## Intro: Amazon cli tips

awscli is a really great tool, and it communicates back to you in JSON format which makes it pretty nice to work with inside python

It is in itself a full python library, so in principle it should be possible to import and use parts of it to build your own python applications on top. For now we use it on the command line, or with python interfaces to the command line.


## Intro: VPC or EC2?

* *VPC:* Virtual Private Cloud, comes with an additional overhead http://aws.amazon.com/vpc/pricing/, but enables fixed internal IPs and greater flexibility in choosing an instance type, also allows for single-tenant machines.
* *EC2:* Elastic Cloud Computing, the 'older'  way of doing things on amazon, with older machine specs

The main procedural difference is described on: http://docs.aws.amazon.com/cli/latest/reference/ec2/run-instances.html

## Intro: Tutorial resources

Mostly trying to follow this tutorial/user-guide:

* http://www.youtube.com/watch?v=JPFoDnjR8e8
* http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html

## Intro: Automated tasks via shell scripts

We want to be able to automatically:

1. Up a single machine on amazon with the KaveToolbox. This is possible with deploy_one_centos_instance.py and add_toolbox.py. It takes two minutes to create the instance and around 15 to install the toolbox
2. Add toolbox to a random machine for which you have the ssh keys. Very possible with add_toolbox.py, there are even different deployment modes for this.
3. Up a complete cluster on amazon, and configure gateway machines/admin machines/toolboxes. This is possible with up_aws_cluster.py and it uses a json file describing the cluster. It takes around 5 minutes to create all instances, and around 20 to configure and install the toolbox.
4. Deploy ambari on a remote cluster with a given configuration. This is work in progress.

For more details see: [issue #15](https://github.com/DataAnalyticsOrganization/AmbariKave/issues/15) and [deployment readme](../tree/master/deployment/)


## Pre-requisite: Create/download/convert a private key for putty

1. login to the amazon account above.
2. Navigate to EC2, Network&Security, key pairs. you may need to contact your EC2 group admin (Maarten)
3. Create, will download a key pair, save locally, follow tutorial here: http://www.youtube.com/watch?v=JPFoDnjR8e8

## Pre-requisite: Installing/configuring amazon cli

Following:

* http://aws.amazon.com/cli/
* http://docs.aws.amazon.com/cli/latest/userguide/installing.html
* http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html

Installs through pip, if you have anaconda via the kave you'll need to do this:
```
ssh root@localhost
source /opt/KaveToolbox/scripts/KaveEnv.sh
conda update conda
pip install awscli
exit
```

* Get Maarten to add/tell you about your secret key combination for accessing aws, using IAM
* aws configure
* region eu-west-1 (for ireland) or ap-northeast-1 for tokyo.

## Example: Up one machine into existing ECS group with existing keypairs on the command line

(or use automated shell script)

* http://docs.aws.amazon.com/cli/latest/userguide/cli-ec2-launch.html
* aws ec2 run-instances --image-id ami-xxxxxxxx --count 1 --instance-type t1.micro --key-name MyKeyPair --security-groups MySecurityGroup
* Centos6 is ami-42718735 (EC2) or ami-30ff5c47 (VPC), key pair created above, security group created above
* this returns you a json from which you can get whatever you want ...

* name the instance:
* aws ec2 describe-instances
* aws ec2 create-tags --tags Key=Name,Value=Centos6-test4 --resources i-XXXXXXX

* ssh -i ~/.ssh/somekeyfile root@some-ip echo "Hello world"

(or use automated shell script)

## Tutorial: convert a key back to use on linux ssh

* http://askubuntu.com/questions/284276/how-can-connect-server-using-ppk-key-file
* scp it to the linux machine you want to use to connect, and chmod it to 600


## Tutorial: Creating security group

1. login to the amazon account above.
2. Navigate to EC2, Network&Security, security groups (OR) VPC, network&Security, Security groups
3. Create a new group (Assign to EC2 or VPC). One rule per port or port range, separate ips with commas, ips can also create IP ranges, of the form 192.168.0.1/32. The final /32 means all 32 bits specify the ip, /24, would accept any final three digits... etc.
4. Add the same security group to itself if you want the machines to see each other.

# Tutorial: Creating one EC2 CentOS6 instance through the web interface:

(or use automated shell script)

1. login to the amazon account above.
2. Go here: https://aws.amazon.com/marketplace/ordering?productId=f4325b48-37b0-405a-9847-236c64622e3e&ref_=dtl_psb_continue&region=eu-west-1
3. Select the region of IRELAND
4. Select an instance type, see here: http://aws.amazon.com/ec2/instance-types/ http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-types.html . <ol>
<li>Unfortunately the standard ec2 only has a few not-perfect instance types, if we move to vpc, this would be better</li>
<li> choose the cheapest which meets your requirements, don't forget to shut it down later</li>
</ol>
<table>
<tr><th>~$ pcm</th><th>type</th><th>CPUs</th><td>RAM</th><th>Disk / GB</th><th>Comment</th></tr>
<tr><td>15</td><td>t1.micro</td><td>1</td><td>&lt;1</td><td>0</td><td>really tiny machine, almost free, use for tests only. 1 slow CPU, &lt;> 1GB ram, EBS HDD. NB, data on this HDD will be lost as soon as the machine is stopped (that's what it says anyway), this machine hasn't got enough memory to install root :S</td></tr>
<tr><td>35</td><td>m1.small</td><td>1</td><td>2</td><td>160 HDD</td><td>Minimum requirements for root and data analysis (too much disk space)</td></tr>
<tr><td>70</td><td>m1.medium</td><td>2</td><td>4</td><td>410 HDD</td><td>waay too much disk space</td></tr>
<tr><td>90</td><td>c3.large</td><td>2</td><td>4</td><td>32 SSD</td><td>good for an actual live gateway machine</td></tr>
<tr><td>110</td><td>m3.large</td><td>2</td><td>8</td><td>32 SSD</td><td>More RAM if required</td></tr>
<tr><td>130</td><td>m1.large</td><td>4</td><td>8</td><td>800 HDD</td><td>A "desktop replacement"</td></tr>
<tr><td>170</td><td>c3.xlarge</td><td>4</td><td>8</td><td>80 SSD</td><td>compute optimized for very heavy CPU tasks</td></tr>
</table>

5. Select your key-pair
6. Click on launch now
7. Follow link to aws console, and from here copy down the ip address of your machine

(or use automated shell script)

## Tutorial: Creating one VPC Centos6.5 from the web interface

(or use automated shell script)

1. login to the amazon account above.
2. click here: https://aws.amazon.com/marketplace/ordering/ref=dtl_psb_continue?ie=UTF8&productId=74e73035-3435-48d6-88e0-89cc02ad83ee&region=us-east-1
3. Ensure Ireland is selected in the top-right of the browser window
4. Make sure you select your vpc, subnet, security keys
5. Choose an instance type: http://aws.amazon.com/ec2/instance-types/ http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-types.html . <ol>
<li> choose the cheapest which meets your requirements, don't forget to shut it down later</li>
</ol>
<table>
<tr><th>~$ pcm</th><th>type</th><th>CPUs</th><td>RAM</th><th>Disk / GB</th><th>Comment</th></tr>
<tr><td>15</td><td>t2.micro</td><td>1</td><td>1</td><td>0</td><td>really tiny machine, almost free, use for tests only. 1 slow CPU, &lt;> 1GB ram, EBS HDD. NB, data on this HDD will be lost as soon as the machine is stopped (that's what it says anyway), this machine hasn't got enough memory to install root :S</td></tr>
<tr><td>20</td><td>t2.small</td><td>1</td><td>2</td><td>0</td><td>Minimum requirements for root and data analysis</td></tr>
<tr><td>40</td><td>t2.medium</td><td>2</td><td>4</td><td>0</td><td>Reasonable machine so long as dedicated storage is not required</td></tr>
<tr><td>90</td><td>c3.large</td><td>2</td><td>4</td><td>32 SSD</td><td>good for an actual live gateway machine</td></tr>
<tr><td>110</td><td>m3.large</td><td>2</td><td>8</td><td>32 SSD</td><td>More RAM if required</td></tr>
<tr><td>170</td><td>c3.xlarge</td><td>4</td><td>8</td><td>80 SSD</td><td>compute optimized for very heavy CPU tasks</td></tr>
</table>

(or use automated shell script)

## Tutorial: Configuring CentOS instance over ssh

(or use automated shell script)

The instance is now created, first test access with putty, using the key you generated above.
1. root@ipaddress

you will need to modify some settings to be able to access it over non-default ports (e.g. :443):

* http://www.cyberciti.biz/faq/redhat-install-semanage-selinux-command-rpm/
* https://major.io/2013/05/14/changing-your-ssh-servers-port-from-the-default-is-it-worth-it/
* http://www.howtoforge.com/forums/showthread.php?t=47365
* http://www.crypt.gen.nz/selinux/disable_selinux.html
* http://marcofalchi.blogspot.nl/2013/05/centos-64-redhat-64-fedora-18-change.html

SE linux prevents you from setting port 443 to sshd, so first you have to change that...

1. yum -y install policycoreutils-python
2. yum -y install emacs
3. Follow instructions here: http://marcofalchi.blogspot.nl/2013/05/centos-64-redhat-64-fedora-18-change.html

4.  sudo emacs /etc/ssh/sshd_config
6. Add the following lines
```
GatewayPorts clientspecified
```
7. /etc/init.d/sshd restart

Next we should add some packages and groups so that this is a usable machine...

1. yum -y groupinstall "Desktop" "Desktop Platform" "X Window System" "Fonts"
2. yum -y install tigervnc-server
3. Add "someusernamedude" with https://www.digitalocean.com/community/tutorials/how-to-add-and-delete-users-on-ubuntu-12-04-and-centos-6

Log off, log in again as your non-root user add the KaveToolbox:

https://github.com/DataAnalyticsOrganization/KaveToolbox

(or use automated shell script)

## Tutorial: Creating a new EBS volume and attaching it to a Centos instance through the CLI

(or use automated shell script)

http://docs.aws.amazon.com/cli/latest/reference/ec2/create-volume.html

http://docs.aws.amazon.com/cli/latest/reference/ec2/attach-volume.html

http://www.hsuconsulting.com/mount-ebs-volume-to-amazon-ec2-instance/

http://xmodulo.com/how-to-run-fdisk-in-non-interactive-batch-mode.html

* Find availability zone for the instance you want to add to
* Size is in GB, aws ec2 create-volume --size 8 --availability-zone eu-west-1a, returns the volume-id in the json
* name the volume aws ec2 create-tags --tags Key=Name,Value=test-volume --resources vol-58614e5f
* Find instance ID for the instance you want to add it to
* find attached volumes of that instance already {Reservations][0][Instances][0]["BlockDeviceMappings"][...]{DeviceName and VolumeId}
* attach the new volume, aws ec2 attach-volume --volume-id vol-58614e5f --instance-id i-fc666719 --device /dev/sda2
* wait until it is attached aws ec2 describe-volumes --volume vol-58614e5f, [Volumes][0][Attachments][0]["state"]==attached
* format, create file system and mount
* fdisk -l (lines that start with Disk and contain /dev/ ) (n,p,1,1,{enter},{enter}t,1,83,w)
* mkfs.ext4 -b 4096 /dev/xvdb1
* echo "/dev/xvdb1               /opt                     ext4    defaults        1 1" >> /etc/fstab
* mkdir /opt
* mount /opt

(or use automated shell script)