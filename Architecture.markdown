This page is intended for developers of AmbariKave. For users, return to [Home](Home).

This page introduces the architecture of AmbariKave, how this fits into Ambari and other services.

The AmbariKave is effectively a plugin on Ambari. There is a lot to write here but we will fill it in along the way.


## The architecture of Ambari
 * [Ambari architecture](https://issues.apache.org/jira/secure/attachment/12559939/Ambari_Architecture.pdf)
 * [Ambari configuration](architecture_ambari_configuration)

## The architecture of AmbariKave
I'll start with the practical bits and pieces since we are not 100% sure about this yet.

### Practical approach
Ambari has a plugin system which separates its components in *stacks* and *services*.

     A stack is a collection of services.

Both stacks and services are implemented in an extendible way. We will extend Ambari by adding:

#### A stack which extends the latest Hortonworks Data Platform (HDP)
This in is in contrast with adding our own KAVE stack. Currently it is not possible in Ambari to extend different stacks. However within a stack extension is possible. Our goal is to build further from the HDP stack so we now have the choice if we either duplicate the entire HDP stack or piggyback on the HDP stack and treat KAVE as a 'more extended version' of the HDP stack. Currently we've chosen the piggyback solution since its seems to be easier however we might divert from this later on and make a cleaner setup

#### A service per KAVE specific tool we want
We are going to include a lot of different tools. So we are fully relying on the service model Ambari offers. Our main focus is on getting this up and running. The first services we are adding are the services to be completely self supporting in software development and hosting a lambda stack.

#### A method of patching an installed Ambari
When stack and service installations are made the somehow need to be contained in the Ambari platform itself. We've identified two approaches for this: building our on Ambari with the stacks included or patching a live installation by inserting our code code in the correct places. The last approach might sound a bit fragile however the Ambari code seems quite sturdy and this proved to be a huge time saver.
So our current approach is as follows: The Ambari server is installed through a remote repository. We will not be touching this. The way we add our *stacks* is by copying our code from the src folder into the Ambari resources folder:

 * /var/lib/ambari-server/resources **This is only tested on centos6**

After rebooting the ambari-server the content of this folder is synced to all ambari-clients and the newly patched stack is available for installation.

#### A method for installing the new services
Ambari offers an web-interface which allows for easy installation however what we are doing here is pushing the limits of what it currently supports. This is expected to get better in the near future however we aren't there yet. Currently we are force the directly talk with the underlying REST interface of the Ambari server. We've create a small commandline tool which helps us do this. Check *bin/service.sh* this, however, is not a permanent solution. All installations should be doable either by blueprints or the web interface.

#### A method of provisioning and deploying an complete KAVE on various backend systems
Currently we rely on AWS for providing resources to run our clusters. This is perfect for development but not the only place we need to be running this. We'll be extending this to support multiple back ends.

### Project layout - Implementing a new service
Its quite tricky to give a full insight in the entire project layout since there are quite some dimensions to cover. Necessity based the first thing we want to look at is what is needed to create a new service in our piggyback stack.

* /bin/
* /src/
  * /HDP/
    * /2.1.KAVE/
    * /2.2.KAVE/
      * /repos/
      * /services/
        * /GITLAB/
        * /OPENLDAP/
        * **YOUR_NEW_SERVICE**
 * /deployment/

Everything which is need for a service installation should be placed in a folder at the specified location. From there we can have a look at what should be in this folder. Most information about doing this properly can learned by either looking a previous service definition, a service definition in /var/lib/ambari-server/resources/, or by looking at the documentation of Ambari itself (links provided below).

 * src/HDP/2.2.KAVE/services/YOUR_NEW_SERVICE/
   * /configuration/
     * your_new_service.xml
   * /package/
     * /scripts/
       * your_new_service_component.py
       * params.py
     * /templates/
       * your_new_service_component.conf.j2
   * /metainfo.xml

This would be an example of a standard layout. Of course more files can be added which will make sense in some cases but the portrayed files cover most cases.

#### /metainfo.xml
Whenever you look at a service: start with this file. This is the glue between the different parts and tells your how everything fits together. It contains the names, the description and what the various components of the service are. If your service can do more than install, start, stop or configure this is the place to define this.

#### /configuration/your_new_service.xml
This file (or more specifically this folder) contains the configuration templates for this service. It is important to note that the file name is very important. The file name determines the namespace of all the configuration parameters. The configuration parameters you define here can be filled in by a blueprint, through the bin/service.sh script or through the web interface. Later on these parameters should be interpreted in the params.py script.
It is not uncommon to have multiple files in this configuration folder. If your service consists of multiple components logical separation can be achieved by creating multiple files here.

#### /package/scripts/your_new_service_component.py
For each component in the service you're defining we would expect a new new python file in this location (this expected but not a hard rule). The files here are referenced by the metainfo.xml. All component management python scripts are expected to extend Script from the Ambari resource_management library. This will wrap the CLI interaction and allow you to just focus on the practical bits.

/package/scripts/params.py
While this file technically is not a requirement we will always create this out of convention. In this file the parameters provided by configuration, defined in /configuration/your_new_service.xml are interpreted and placed in variables. This file can be imported in any /package/scripts/your_new_service_component.py when parameters are necessary.

Usually the config is interpreted in this location. The Ambari configuration systems is quite interesting and should be handled as a separate topic.

{code:python}
from resource_management import *
config = Script.get_config()
{code}


hostname = config["hostname"]

#### /package/templates/your_new_service.conf.j2
Most services need some configuration files of some sort. These could be fully generated from python however this becomes far easier by using templates. The templates are interpreted by the Jinja2 templating engine <b>http://jinja.pocoo.org/docs/dev/</b>.



### Research links:

 * Ambari confluence
   * [How to build a new service](https://cwiki.apache.org/confluence/pages/viewpage.action?pageId=38571133)
   * [How to actually add the service without mysteriously dying](https://cwiki.apache.org/confluence/display/AMBARI/Adding+a+New+Service+to+an+Existing+Cluster)
 * Ambari Jira
   * https://issues.apache.org/jira/browse/AMBARI-2819
 * Ambari Source code
   * [API manual](https://github.com/apache/ambari/blob/trunk/ambari-server/docs/api/v1/index.md)
   * [Jinja2 templating engine](http://jinja.pocoo.org/docs/dev/)
 * Public libraries
   * [python ambariclient](https://github.com/jimbobhickville/python-ambariclient)




