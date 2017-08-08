<table><td><img src="https://github.com/KaveIO/AmbariKave/raw/master/src/KAVE/services/KAVELANDING/package/scripts/KAVE-logo-thin.png" width="150"></td><td><h1>KPMG Analytics and Visualization Environment</h1><p><a href="http://beta.kave.io">http://beta.kave.io</a><p>Welcome to the wiki page for KAVE</td></table>



## Who are you?

* I am an **implementer** I need to know how these tools can fit together<ul><li> 
==> [Show me some examples](Detailed-Guides-Examples)</li></ul>
* I am a **data scientist**, what tools does KAVE give _me_? <ul><li>
==> [See the Core Analytics Tools](#the-components)</li></ul>
* I am **hands-on**, what will the interfaces be like? <ul><li>
==> [See the Interfaces](Detailed-Guides-Interfaces)</li></ul>
* I am a **software engineer**, what tools does KAVE give _me_?<ul><li>
==> [See the Development Line](#the-components)</li></ul>
* I am a **data architect** or **data engineer**, what tools does KAVE give _me_? <ul><li>
==> [See the Lambda Stack](#the-components)</li></ul>
* I am a **sys admin**, I want to _install_ KAVE. <ul><li>
==> [See Install Guide](Detailed-Guides-AmbariKave)</li></ul>
* I am in **network and information security**, tell me what controls are in place! <ul><li>
==> [See: access, security and privacy](Access-Security-and-Privacy)</li></ul>
* I am a **business expert**, or executive, _explain KAVE to me_. <ul><li>
==> Keep reading below!</li></ul>

----------------------------------------------------

### The KAVE is modular, you can pick and choose your components from a complete toolkit, looking like:

![](https://raw.githubusercontent.com/wiki/KaveIO/AmbariKave/img/Components.png)

The KAVE combines the power of a Lambda Stack, with a development and core analysis tools.

The KAVE is an extension of [Apache Ambari](https://ambari.apache.org/). The versioning diagram can be seen below:


![](https://github.com/KaveIO/AmbariKave/raw/master/Figs/VersionSchema.png)
(read more here about [Kave Versioning](kave-versioning))

--------------------------------------------------

### Introduction: If you were asked to design the future of data science, how would you do it? 

[![Connecting to KAVE](https://raw.githubusercontent.com/wiki/KaveIO/AmbariKave/img/YTKAVE.png)](https://youtu.be/_9Od1y_Xq_I "Introduction to KAVE")

Perhaps you would build a skilled team comprising:

* big-data experts, scientists and statisticians from the world-renowned physics laboratory and big data powerhouse of CERN, 
* adding enterprise programmers with a computational science background, 
* adding data architects working with existing commercial datasets and platforms
* inserting the business knowhow of commerce by bringing together sector experts in Finance, Healthcare, Public Sector and Retail, 
* heading the team with the UvA professor of Big Data Ecosystems, 
* and bringing them underneath the umbrella of a globally distributed organization of thousands of support staff like KPMG.


**Q:** What happens when you do that?
**A:** You get the KAVE

## The Core Working Principles

* Zero data leaks
* Multi-dimensional Scalability
* Flexibility for Analysts
* Evolves with you as you need it
* The best of the best open-source software

## The Installer:

* For your entire cluster? Or a single-node Hadoop? Choose [AmbariKave](Detailed-Guides#AmbariKave)
* For your single laptop? Or your single workstation? Or your single VM? Choose [KaveToolbox](Detailed-Guides#kavetoolbox)


## Access, Security and Privacy

* We favor a model where the data sent to your KAVE is carefully considered a-priori and all analysts then have access to all of the data stored there. 
* Network, privacy, user rights and security are discussed in [Access and Security](Access-Security-and-Privacy)
* Access through ssh necessitates a local ssh client. PuTTy can be used for this purpose. See [Accessing your KAVE](Access-Security-and-Privacy#accessing-your-kave)

## The Components

<table width=100%><tr width=100%><th width=27%> Core Analytics Tools </th><th width=46%> Data: HDP / Lambda Stack </th><th width=27%>Development Line CI</th></tr>
<tr><td><ul>
<li> <a href="Detailed-Guides#hive">HIVE SQL</a> </li>
<li> <a href="Detailed-Guides#spark">Spark</a> </li>
<li> <a href="Detailed-Guides#kavetoolbox">KaveToolbox</a> </li>
<li> <a href="http://eskapade.kave.io/">Eskapade</a> </li>
<li> <a href="Detailed-Guides#ipython">IPython</a> </li>
<li> <a href="Detailed-Guides#root">ROOT</a> </li>
<li> <a href="Detailed-Guides#r">R</a> </li>
</ul></td><td><ul>
<li> <a href="Detailed-Guides#what-is-a-lambda-stack">What is it?</a> </li>
<li> <a href="Detailed-Guides#storm-for-realtime-processing">Storm: realtime</a> </li>
<li> <a href="Detailed-Guides#hadoop-for-storage-and-batch-processing">Hadoop: storage/batch</a> </li>
<li> <a href="Detailed-Guides#mongodb-the-intermediate-database">MongoDB intermediate database</a> </li>
<li> <a href="Detailed-Guides#jboss-the-results-server">JBOSS: rest api/frontend server</a> </li>
<li> <a href="Detailed-Guides#spark">Spark: realtime processing/analytics</a> </li>
</ul></td><td><ul>
<li> <a href="Detailed-Guides#what-do-you-need-a-development-line-for">What's is it?</a> </li>
<li> <a href="Detailed-Guides#jenkins-continuous-integration-testing-automatically-build-and-distribute-your-code-within-your-kave">Jenkins CI</a> </li>
<li> <a href="Detailed-Guides#archiva-store-and-distribute-your-jar-files">Archiva: Jar repo</a> </li>
<li> <a href="Detailed-Guides#sonarqube-perform-static-code-analysis-to-measure-your-code-quality">Sonar QC</a> </li>
</ul></td>
</tr></table>

![](https://raw.githubusercontent.com/wiki/KaveIO/AmbariKave/img/Components.png)

<table width=100%><tr><th width=45%> Collaboration Tools </th><th width=10%> Misc </th><th width=45%> Management, Security, Access</th></tr>
<tr><td width=45%><ul>
<li> <a href="Detailed-Guides#twiki-collaborate-on-documentation-and-user-experiences">TWiki: Living Documentation Collaboration</a> </li>
<li> <a href="Detailed-Guides#gitlab-collaborate-on-your-code-through-git">GitLab: Code collaboration and version control</a> </li>
</ul></td>
<td width=10%><ul>
<li> <a href="Detailed-Guides#apache">Apache webserver</a> </li>
</ul></td>
<td width=45%><ul>
<li> <a href="Detailed-Guides#freeipa">FreeIPA</a> </li>
<li> <a href="Detailed-Guides#kavelanding">KaveLanding internal service discovery page</a> </li>
<li> <a href="Detailed-Guides#gateway-how-your-analysts-access-your-kave">Gateway: Analyst interface</a> </li>
</ul></td>
</tr></table>

# Accessing your KAVE

Accessing KAVE is covered in the video tutorial here: https://www.youtube.com/watch?v=eBgr2wXjOZw

[![Connecting to KAVE](https://raw.githubusercontent.com/wiki/KaveIO/AmbariKave/img/AccessYT.png)](https://youtu.be/eBgr2wXjOZw "Connecting to KAVE")

Or see the beginning of the text guide here: [Accessing your KAVE](Access-Security-and-Privacy#accessing-your-kave)

# Licensing of KAVE

* **Software:** http://opensource.org/licenses/Apache-2.0 (c) KPMG Advisory N.V. 2016 (unless otherwise stated)
* **Documentation:** http://creativecommons.org/licenses/by/4.0/ where not covered by above (c) KPMG Advisory N.V. 2016 (unless otherwise stated)
* **Branding:** original images, the KAVE logo, and the name "KAVE": distributed under (c) KPMG Advisory N.V. 2016 with both http://creativecommons.org/licenses/by-nd/4.0/ and http://creativecommons.org/licenses/by-nc-sa/4.0/ (unless otherwise stated)

In principle this permits _free and open usage of the software for any purpose_, free and open use of the documentation for any purpose, and restricts slightly the modification of our imagery to prevent third parties unduly profiting from rebranding their products under the same imagery without correct attribution.

These details are repeated in the LICENSE and NOTICE files held with the software and distributed with the product.

# Licensing of bundled components

KAVE gathers together a toolkit of pre-existing third-party open-source software components. These software components are governed by their own licences which KAVE installer does not modify or supersede, please consult the originating authors. These components altogether have a mixture of the following licences: Apache 2.0, GPL 2.0, AGPL and LGPL, ZPL, MIT, PSF, BSD and some BSD-like simple licences. For scipy and ipython see: http://docs.continuum.io/anaconda/licenses.html .