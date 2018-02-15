[[images/overview.png]]

The FWB importer consists of three parts. The Solr importer component contains the User Interface (UI) and the general importing logic (see also the documentation at https://github.com/subugoe/solr-importer/wiki). At runtime, it finds the FWB plugin component and uses it mainly to process FWB-specific files. The Solr config component contains the complete configuration needed to create a compatible Solr server. The FWB plugin does not have a real dependency on it, but rather uses the same definitions, like for example the same Schema field names defined there. This is the reason why the arrow is dashed.

