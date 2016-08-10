This wiki page is for KaveBears, developers of the KAVE toolkit itself. It lists the steps needed to be able to develop within our team. A developer in this sense is someone who modifies the AmbariKave code itself and contributes to this project. Persons working on top of existing KAVEs or developing solutions on top of KAVE don't need to read any of this.

# Onboarding checklist

1. Git username added to the repos
2. AWS access including secret key/identifier
3. Familiar with the wiki and projects in general
4. Development environment established (local or remote, see below)
5. Invited to necessary meetings/standups/evaluations
6. Development environment tested including remote desktop/ssh/vnc options
7. ssh key added to git server (https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/ : do not add to agent, do not add a password, test with ssh -T git@git-server)
8. ssh keypair configured on amazon (https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/ : do not add to agent, do not add a password)

# The development environment eventual requirements

The following aspects must exist somewhere and be integrated in some way:

1. Graphical programming environment which can be shared through conference software
2. A linux (Centos or Ubuntu) system with access to the whole internet out over at least port 22
3. Provision of favorite IDE and surrounding tools as required by developer
4. Git client (might be integrated in IDE)
5. Firefox and foxyproxy available somewhere
5. awscli installation/configuration on linux system

# Development Environment options

There are five options in increasing order of the power the local user has over the local system:

1. Locked Windows
2. Slightly open windows
3. Open windows
4. Restricted linux client
5. Linux with little/no restriction

## *Scenario 1: "Locked windows"*

Windows thin client with no admin permissions and cannot install either putty or vnc or no port 22 access

* Create amazon workstation
* install putty and vnc on amazon workstation
* deploy linux workstation (aws) [NewDevMachine](NewDevMachine)
* add favorite IDE to linux workstation (eclipse?)
* install amazon workspace client on windows thin client https://clients.amazonworkspaces.com/ The client connection must allow TCP and UDP connections on port 4172, along with TCP connections on port 443
* hop through the amazon windows workstation onto your remote linux workstation and use either one of them as your baseline development machine

## *Scenario 2: "Slightly Open Windows"*

Windows client with some admin permissions, putty/vnc install allowed and port 22 allowed, but no virtual machine allowed

* install putty and vnc on windows client
* deploy linux workstation (aws [NewDevMachine](NewDevMachine) or local infrastructure), add to putty
* add favorite IDE to linux workstation (eclipse?)
* use your remote linux workstation as the baseline development machine

## *Scenario 3: "Open Windows"*

Windows client with virtual machine capability, and port 22 allowed

* Install any linux flavor of vm
* add favorite IDE to linux vm (eclipse?)
* use your vm as the baseline development machine
* install putty, winscp, vnc and firefox with foxyproxy onto windows client to simplify cross-platform work.

## *Scenario 4: Restricted linux client*

Linux machine with port 22 not permitted

* deploy linux workstation [NewDevMachine](NewDevMachine) listening on port 443, add ssh alias to bashrc
* install corkscrew, firefox with foxyproxy, all IDE components and awscli onto client

## *Scenario 5: Linux with little/no restrictions*

No problem, just use it.


# Howto: Use VNC over ssh?

## *Get a full desktop experience: VNC*

VNC stands for Virtual Network Computing and is a simple way of getting a linux remote desktop in the KAVE.

You can connect to vnc from your windows machine, even on the ITS network, and it's pretty fast and elegent. Also it's open-source and free.

Also, what's great about vnc is that your session doesn't die when your ssh get's disconnected. Everything you were working on will still be going on in the background. You can also have several vnc sessions open to several KAVEs at the same time, without the dynamic port-forwarding interferring with your work, since you can run your browser on the gateway itself!

## -Why Desktop?

We are trying to imagine a secure KAVE where data, analysis, even software never needs to be transferred to anywhere else.

Also, V in KAVE stands for Visualization, which is not possible without X, and some remote desktop system

## -What am I doing?

You are going to edit your putty session and start a vnc server at your favourite KAVE.

## -Prerequisites:

   * You need an existing tested ssh connection to an existing KAVE.
   * A VNC client installed on your local system (tight VNC, for example)
   * Choose a number between 00 and 99, this is especially for you, to choose your server on the gateway
   * Find out your monitor resolution (say 1028x980) and remember what that is with 70 subtracted from the vertical (1028x910).
   * You'll need the gateway on the linux end to have pre-installed X, gnome, and tigervnc (CentOs6). This is automatic with KaveToolbox installation

## -Putty configuration:

   * Load your previous ssh connection and save it with a better name. Then edit the X11 Tunnels to include Source Port: 59XX, Destination port: 127.0.0.1:59XX, where XX is your "favourite number"

![](../../AmbariKave/raw/master/Figs/Vnc1.png)

   * Save the new configuration.

## -Host configuration:

   * Run a vncserver on the HOST machine
      * In the opened session type something like type &gt; =vncserver :XX= where XX is the display number you'd like to use, you can also specify your geometry here.
      * The first time you run it, it will ask you for a password, and maybe also set up your xauths file

<img alt="vnc2.png" height="316" src="../../AmbariKave/raw/master/Figs/vnc2.png" title="Vnc2.png" width="511" />

## -Client configuration

   * Start tight vnc
   * Run your client viewer to connect to localhost:XX where XX is the port that you forwarded to in the previous step
<img alt="vnc3.png" height="308" src="../../AmbariKave/raw/master/Figs/vnc3.png" title="vnc3.png" width="436" />

   * enter the password you specified and... wooot!

<img alt="Vnc_complete.png" height="463" src="../../AmbariKave/raw/master/Figs/Vnc_complete.png" title="Vnc_complete.png" width="579" />

-----------------------------------------------