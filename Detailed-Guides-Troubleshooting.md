# Troubleshooters guide

Welcome to the known list of bugs, the known intricate parts of installation, and also to the help with troubleshooting failures.

This guide is intended for people who already have problems and who want to see if we've also encoutered them. You can also always contact us over email, by first registering as a Beta-tester, and then sending a mail to the dev team. See http://beta.kave.io

If you're not trying to troubleshoot an install, go back to the [main page](Home).

# Failures when installing services with Ambari

Should an install fail, it will be reported through the ambari web interface. From there you can find the stdout and stderr which occurs during the failure. The following common problems may occur for you:

1. No internet access, wget times out or yum reports no mirrors found. Solution, temporarily give your nodes internet access.
2. Package conflicts during yum install. If you do not have a blank centos image, for example, if you already have some other version of nagios or ganglia or perl installed, then the installation may fail with errors talking about inconsistent packages. You must take a more flavorless image to start off with, or try uninstalling/yum eraseing components, but this can be dangerous. Discuss with a qualified linux sys admin.

# Fixing problems with FreeIPA keytabs

If your local keytabs are not generated correctly during FreeIPA install/Kerberization, this would result in errors like such:

![](https://github.com/KaveIO/AmbariKave/raw/master/Figs/freeipa-error.png)

This can be resolved by throwing away the problematic keytab on the given machine and regenerating it. This procedure looks something like this:

```
   rm /etc/security/keytabs/hdfs.headless.keytab
   kinit admin
   ipa-getkeytab  -s ambari.kave.io -p  hdfs/nno-001.kave.io -k /etc/security/keytabs/hdfs.headless.keytab
```

# Eliminate the repeated requests for authorization in gnome / vnc:

"Authorisation is required to set the network proxy used for downloading packages"

The PackageKit of gnome is trying to check for updates periodically, but this doesn't make sense for most users. Turn off the package kit in your gnome-session-properties as shown:

![](https://github.com/KaveIO/AmbariKave/raw/master/Figs/GnomeProblem.jpg)

# Users added in FreeIPA not permitted in services

Often when you have just added a new user in FreeIPA it takes time for user caches to be updated on all the nodes.

You can invalidate and eliminate caching if needed for quicker testing.

```sh
sss_cache -U
sss_cache -E
sed -i 's/cache_credentials = False/cache_credentials = True/g' /etc/sssd/sssd.conf
service sssd restart
```