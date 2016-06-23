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
1. Install MongoDB
1. Install Elastic Search 1.7.2
  1. Install Elastic Search (https://www.elastic.co/guide/en/elasticsearch/reference/1.7/setup.html)
  1. Read this: https://www.elastic.co/guide/en/elasticsearch/guide/current/index.html
  1. Change the cluster name for ES
    1. [es_install_dir]/conf/elasticsearch.yml
    1. Uncomment cluster.name
    1. Change to something unique
    1. Change the value elasticSearch.cluster.name (in the profile-service config file) to match the unique value you provided to Elasticsearch
1. Install the name index
  1. Download this file: http://s3.amazonaws.com/ala-nameindexes/20140610/namematching.tgz
  1. Unzip it to ```/data/lucene/namematching13```
    1. Change the ```name.index.location``` property of the profile-service config file if you want to put this somewhere else.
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
groovy scripts/FOAImport.groovy -f ../profile-hub/data/sample -p http://localhost:8081/profile-service -o [guid]
```
