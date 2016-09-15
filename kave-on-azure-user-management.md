# User management

When KoA is installed two basic users, `root` and the KAVE admin, are created. If you need to add more users to the cluster, follow this simple procedure to get a fully enabled cluster user:

* open the [FreeIPA](ArchitectureFreeIPA) webapp and login as the ipa admin, find the password in `/root/admin-password` on the node where the server is

* create and edit the new user - watch out for keyboard profiles and special characters, better double check or use an alphanum-only pass; edit to add it to the `hadoop` group; you may also give it the `allsudo` rule but please be careful as this gives administrative power to the newly created user

* login in Hue as the new user or alternatively as `root` to create a different one; if you chose for the latter, check the homedir creation box, otherwise make sure to create the HDFS home directory with the following command: `su hdfs -c "hadoop fs -mkdir /user/<USER>; hadoop fs -chown <USER>:<USER> /user/<USER>"`

* login on the gate as the new user and give `vncserver` - you will have to connect to the public gate hostname by using the specified slot number; additionally, `xrdp` may also be configured; you can read the hostname in the Azure page for the gateway node

* instruct the user to change his/her pass from Hue

* check out [here](Detailed-Guides-Interfaces#an-ipython-notebook) on how to setup an HTTPS iPython notebook - in KoA you just need to specify the `URL` variable of the setup shell script to be the public hostname of the gate as above, and make sure the Security Group firewall resource in Azure does not block the the randomly created notebook port
