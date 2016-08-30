# Deploying a cluster on Microsoft Azure

This wiki is currently empty, check back later. In the mean time please read the associated readmes:

* [AmbariKave-azure](https://github.com/KaveIO/AmbariKave-azure) 
* [AmbariKave-azure-templates](https://github.com/KaveIO/AmbariKave-azure-templates) 

# Three different deployment styles

Deployment on Azure can be done in three different ways, deployment is described elsewhere

* **Manual** deploy. The user provisions and configures all machines, and installs KAVE as if it were any other cluster, see [Installing AmbariKave](Detailed-Guides-AmbariKave)
* **Marketplace** deploy: The user clicks a button on the Azure marketplace and the provisioning of a fixed/static set machines with fixed/static configuration is performed with minimal user intervention see [AmbariKave-azure](https://github.com/KaveIO/AmbariKave-azure) and links to be provided in the future
* **Template** deploy: the user chooses from a list of clusters, sizes, and configurations, clicks a deployment link on github and then this set of machines and configurations is deployed with minimal intervention from the user. See [AmbariKave-azure-templates](https://github.com/KaveIO/AmbariKave-azure-templates)

**Marketplace deployment**

This deployment method is the classic _one click install_ via the [Azure Marketplace](https://azure.microsoft.com/en-us/marketplace/).

The user goes through a wizard filling a few details in an the deployment is launched: when the status on the portal is green, so successful, then the user will be able to connect to the cluster, using SSH, VNC or RDP.

Tip: it may take a few minutes for the system to be actually ready after the deployment success is displayed by Azure - eg it could be the case you connect with VNC but the screen stays black. Just wait a couple of minutes and connect again :)