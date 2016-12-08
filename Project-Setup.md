1. Install java 1.7 if you don't already have it
1. Clone profile-service and profile-hub from GitHub
1. Create an IntelliJ project from existing source for each
1. Create the following directory structure:
```
/data/profile-hub/config
/data/profile-hub/private-images
/data/profile-hub/staged-images
/data/profile-hub/temp

/data/profile-service/config
/data/profile-service/snapshots
```
1. Copy the profile-hub [template config file](https://github.com/AtlasOfLivingAustralia/ala-install/blob/master/ansible/roles/profile-hub/templates/profile-hub-config.properties) to ```/data/profile-hub/config``` and fill in the variable values
1. Copy the profile-service [template config file](https://github.com/AtlasOfLivingAustralia/ala-install/blob/master/ansible/roles/profile-service/templates/profile-service-config.properties) to ```/data/profile-service/config``` and fill in the variable values
1. Install MongoDB 3.4
1. Install Elastic Search [1.7.2](https://www.elastic.co/downloads/past-releases/elasticsearch-1-7-2)
  1. [Install Elastic Search](https://www.elastic.co/guide/en/elasticsearch/reference/1.7/_installation.html)
  1. Read this: https://www.elastic.co/guide/en/elasticsearch/guide/current/index.html
  1. Change the cluster name for ES
    1. [es_install_dir]/conf/elasticsearch.yml
    1. Uncomment cluster.name
    1. Change to something unique
    1. Change the value elasticSearch.cluster.name (in the profile-service config file) to match the unique value you provided to Elasticsearch
1. Install the name index
  1. Download the latest names index file from  http://biocache.ala.org.au/archives/nameindexes/  (At the time of writing this was the latest one 20160811/namematching-20160811.tgz)
  1. Unzip it to ```/data/lucene/[filename]```
    1. Change the ```name.index.location``` property of the profile-service config file to match the directory path
1. Change profile-service to run on a different port 
  1. In IntelliJ, edit the runtime configuration and add ``` -Dgrails.server.port.http=8081``` to the command line (change 8081 to whatever you want)
1. Run both profile-hub and profile-service
1. http://localhost:8080/profile-hub
1. Follow the steps [here](https://github.com/AtlasOfLivingAustralia/profile-hub/wiki/Testing) to set up your environment to run the unit tests
1. Follow the steps [here](https://github.com/AtlasOfLivingAustralia/profile-hub/wiki/PDF-Reports) to set up your environment to modify the Jasper Reports files
1. Once the application is running, follow these steps to import some sample data:
  1. Log in with an ALA Admin user
  1. Create a new collection
  1. Copy the GUID from the URL
  1. In a terminal, go to the root of the profile-service project
  1. Run the following (you may need to change paths/ports to suit your environment):
```
groovy scripts/FOAImport.groovy -f ../profile-hub/data/sample -p http://localhost:8008/profile-service -o [guid]
```

***
Note that the actual port for the command above is 8008, that is a special connector created on development that will allow an unlimited post size
***



## Sandbox integration

Profiles supports the use of a dedicated Sandbox instance to provide private occurrence data for collections ('private' in the sense that it is only visible through the Profiles application, not through any other ALA systems). See the Sandbox Integration wiki page for more info.

If you need to make changes to the sandbox integration, then you will need to install and run the sandbox infrastructure. You have 2 options here:

1. Run everything locally
1. Run sandbox on a VM

Option 1 is the most complicated, as you will need to install and configure Sandbox, SOLR, biocache-service and Cassandra. If you want to do that, then you're on your own.

Option 2 is the simplest approach, but has a couple of drawbacks, the main one being that file uploads won't be possible unless your VM and local workstation can share a data directory.

1. Run a local VM (use Vagrant/Virtual Box as per the ala-install instructions).
  1. Give it 8GB of memory - 4 is not enough to run all the sandbox stuff
1. Run the ```sandbox.yml``` playbook from ala-install, using the ```ala-install/ansible/inventories/vagrant/profiles-vagrant``` inventory
1. Change the ```sandbox.base.url=``` property of the profile-hub-config.properties file to ```profiles.vagrant1.ala.org.au/sandbox```

At the time of writing, the sandbox did not include the CORS plugin, so you might need to deal with cross-origin errors.