[[images/solr-config.png]]

This component holds all the necessary configuration files that are needed to operate a Solr server. 

There are two directories, each for one Solr core. The core that is visible to the outer world is the 'online core'. It contains the standard Solr configuration files and another component which consists of modifications for Solr. Those modifications are a project of their own. For more information about it, refer to https://github.com/subugoe/fwb-solr-mods.

The importer uploads the Solr XML files into the import core