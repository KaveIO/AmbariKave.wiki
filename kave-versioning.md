KAVE gathers together a plethora of existing software, each have their own version convention.

![](https://github.com/KaveIO/AmbariKave/raw/master/Figs/VersionSchema.png)

KAVE also has a versioning convention, described in the readme: https://github.com/KaveIO/AmbariKave#versioning-system

# Version Hierarchy

Ambari Version -> HDP Version -> KAVE version

* **Ambari**: The Apache Ambari community edits, tags, packages, and releases Ambari. Ambari is an installer for hadoop and related components, including a semi-automated way of installing via blueprints, and a human-instigated way via a web interface. Ambari releases are given version numbers looking something like "2.2.0.1" . If installing KAVE with our installer, we will have picked a compatible version of ambari for you, but there are several ways of installing KAVE. It can also be installed upon an pre-installed ambari.
* **HDP stack**: Each ambari release contains different software stacks operating independently. These are versioned line "2.4". So each ambari can potentially install many different software stacks. If installing KAVE with our installer, we will have picked a compatible HDP stack for you, but there are several ways of installing KAVE. It can also be installed upon an pre-installed ambari.
* **KAVE version**: In principle the KAVE extensions can be added to almost any ambari stack and a big list of compatible ambari versions, but it is unlikely for the end user to experiment with this. If installing KAVE with our installer, we will have picked a compatible ambari and HDP stack for you, but there are several ways of installing KAVE. 

This can get confusing, because at the time of writing all the version numbers of these three things sat in the 2.X range. But the version of Ambari, HDP and KAVE are in principle only loosely coupled and the two important numbers are the HDP stack and the KAVE version.

Starting at the kave 2.2-Beta release we have made the name of our stack reflect this important relationship.
