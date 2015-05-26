This page is intended for developers of AmbariKave. For users, return to [Home](Home).

This page discusses how to edit configuration files, but most often we would start with an example service rather than reading all this.

# Architecture Ambari Configuration

## Working with the config object
Within the service definitions there is a need to work with the configuration so to get a handle on this you'll usually use a configuration object for this. Regrettably this isn't really documented so we exploring what is in this thing.

```python
from resource_management import *

config = Script.get_config()
```

We found out a couple of basic things

### config['configurations']
This contains the configurations of the various services.



### config['clusterHostInfo']
The clusterHostInfo config apears to be a hard coded list which can be used to find where other services in the cluster are. All items here return a list even if there is only ever one Host Component expected.

This configuration section allows for the following
```python
# fetch all the hostnames of the hosts having a NAMENODE component installed
namenode_hosts = config['clusterHostInfo']['namenode_host']

# There should only be one namenode installed so lets fetch that one
namenode = namenode_hosts[0]
```

The following hardcoded keys are available

| Key                       | Host Components       |
| ------------------------- | --------------------- |
| namenode_host             | NAMENODE              |
| jtnode_host               | JOBTRACKER            |
| snamenode_host            | SECONDARY_NAMENODE    |
| rm_host                   | RESOURCEMANAGER       |
| nm_hosts                  | NODEMANAGER           |
| hs_host                   | HISTORYSERVER         |
| journalnode_hosts         | JOURNALNODE           |
| zkfc_hosts                | ZKFC                  |
| zookeeper_hosts           | ZOOKEEPER_SERVER      |
| flume_hosts               | FLUME_HANDLER         |
| hbase_master_hosts        | HBASE_MASTER          |
| hbase_rs_hosts            | HBASE_REGIONSERVER    |
| hive_server_host          | HIVE_SERVER           |
| hive_metastore_host       | HIVE_METASTORE        |
| oozie_server              | OOZIE_SERVER          |
| webhcat_server_host       | WEBHCAT_SERVER        |
| hive_mysql_host           | MYSQL_SERVER          |
| dashboard_host            | DASHBOARD             |
| ganglia_server_host       | GANGLIA_SERVER        |
| slave_hosts               | DATANODE              |
| mapred_tt_hosts           | TASKTRACKER           |
| hbase_rs_hosts            | HBASE_REGIONSERVER    |
| kdc_host                  | KERBEROS_SERVER       |
| kerberos_adminclient_host | KERBEROS_ADMIN_CLIENT |

And specially for the decommissioned host components there are additional keys

| Key                       | Host Components       |
| ------------------------- | --------------------- |
| decom_dn_hosts            | DATANODE              |
| decom_tt_hosts            | TASKTRACKER           |
| decom_nm_hosts            | NODEMANAGER           |
| decom_hbase_rs_hosts      | HBASE_REGIONSERVER    |


### config['commandParams']
Unknown what this does

### config['hostLevelParams']
Unknown what this does


