# The interfaces

## Always integrated at all times

Within KAVE it is our idea to integrate existing open source tools within the environment so that users of the system can use whichever tools they are familiar with. It is also meant to help people learn about these new tools, to allow them to experiment with them and discover new and easier/more efficient ways to work collaboratively.

## Different types of user

![](https://raw.githubusercontent.com/wiki/KaveIO/AmbariKave/img/Admin.png)

Different types of people, with different goals and different backgrounds have different expectations from any system. Modularity and flexibility is the key to provide a common system with multiple entry points to try and make as broad a spectrum of users happy.

- **user-mindset** : wants primarily to use the tools provided in a painless way, usually through some sort of gui or web interface, with no troubleshooting required or complex setup. 
- **programmer-mindset**: loves troubleshooting and solving complex problems by programming their way out of it, usually through some low-level editor, command-line tool or editor or IDE. Will want a command-line interface and programming environment.
- **external consumers**: seeking a beautiful clean responsive interface delivering them exactly what they asked for, no more and no less, usually they will not want to program or investigate anything or do any troubleshooting. Usually this is achieved with a bespoke external dashboard.
- **administrators**: need a wide variety of power tools to tweak and interact with the system, but do not need some fancy interface but need complete systems control

There are a lot of different ways to interface with the tools we provide.

## The linux command line

![](https://raw.githubusercontent.com/wiki/KaveIO/AmbariKave/img/Command.png)

This is the most important interface for administrators, programmers and certain other users of the system. The linux command line is incredibly powerful and incredibly complex. Most data scientists, engineers, and all administrators will usually first go to the command line and be familiar already with what to do there.

Example common tasks:
- shell scripts
- spark jobs
- exploring data with hive
- starting ETL processes
- light data manipulation
- copying data around

Within KAVE a linux command line will provide you with these tools most of the time, some via KaveToolbox.

## A linux desktop

![](https://raw.githubusercontent.com/wiki/KaveIO/AmbariKave/img/Desktop.png)

Just as your windows machine has a desktop, so can your linux machine. Users familiar with running virtual machines locally or having been using linux for a while will attest to this. Some tasks are easier for some people in a GUI. 

Example common tasks:
- multitasking: keeping many different windows open
- IDE: an integrated development enviroment is very good practise for any sort of software development, including data science exploration. Something like pycharm eclipse or netbeans are very popular
- visualization: running custom data visualization libraries

Running a remote desktop can also improve your robustness to remote working, since if the connection drops your processes will continue uninterrupted without anything special needing to be done, and you can pick up where you left off instantly.

The KaveToolboxGate service creates a remote desktop.

![](https://raw.githubusercontent.com/wiki/KaveIO/AmbariKave/img/Vnc_complete.png)

## Web interfaces interface

There are several different types of web interfaces within KAVE, a user could in principle be granted access via whitelisting and HBAC to one or many of these directly or through a tunnel to the KAVE.

![](https://raw.githubusercontent.com/wiki/KaveIO/AmbariKave/img/webapps.png)

## An IPython notebook

Python is a very popular language for data science, and the ipython notebook supplies a fantastic interface to working with python in the browser, combining the best of scripting and interactive python together.

![](https://ipython.org/ipython-doc/3/_images/notebook_specgram.png)

Within an ipython notebook a user may expect to connect directly to spark, hive, run machine learning in ROOT or R or SciPy. There are many examples available in KaveToolbox.

To start an ipython notebook, a data scientist will type:

```
ipython notebook
```

on the command line, and then connect to the endpoint that is printed out by the script. If multiple different users wish to use the same machine, but keep their notebooks independent, we provide a method for that with the ProtectNotebooks.sh script of the KAVE. A sys admin can:

1. Create a certificate, place the certificate in a place that any user can read
2. Run the ProtectNotebooks.sh script

Then all users trying to crate ipython notebooks will be asked for their system password, all notebooks will operate on different separate unique user-specific ports, with user-specific urls, and all communicate over https with a fqdn. A user starting up an ipython notebook will type:

```
$ ipython notebook
password: .....
```

And be told the endpoint to connect to in the print out of the script.

## Gitlab

The data science team will almost certainly want to share code between them, and the git version control system is a great way to manage that. This is the central hub from where the team collaborates with each other on code and data science and is part of a mature software development environment and an enjoyable data exploration environment.

![](http://d2.alternativeto.net/dist/s/gitlab_535069_full.png?format=jpg&width=1600&height=1600&mode=min&upscale=false)

## A custom external dashboard

The usual endpoint for an analysis within a kave is some sort of transformed data insights. One way to publish this data to an endpoint is to wrap it up and send it to some client in a batchwise way or over email, or with a powerpoint presentation. However another way would be to provide a rest interface to the data making use of the components of the lambda stack. Analysis results are sent to mongodb, a restapi running in wildfly/jboss sends output to a web front end dashboard, external and controlled separately.

<img src="https://raw.githubusercontent.com/wiki/KaveIO/AmbariKave/img/KAVE%20drawing.png" width=400/>

## The FreeIPA web interface

Administrators can either use the command line to add/remove users/groups/permissions, or they can use the fantastic FreeIPA admin web interface within the cluster.

![](https://www.freeipa.org/images/5/56/Ipa-dnszone-show.png)

## The Ambari web interface

Cluster administrators typically control services and configurations through the ambari web application.

![](https://acom.azurecomcdn.net/80C57D/cdn/mediahandler/docarticles/dpsmedia-prod/azure.microsoft.com/en-us/documentation/articles/hdinsight-hadoop-manage-ambari/20160816064407/alerts.png)

The ambari web interface has a dual purpose, users can be granted access to specific "views" to submit hive queries directly, or otherwise interact with HDP components in the KAVE.