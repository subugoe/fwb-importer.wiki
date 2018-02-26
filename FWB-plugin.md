[[images/fwb-plugin.png]]

The FWB plugin contains the project-specific business logic needed for the FWB project. This logic is implemented inside of importer steps, which are combined by a config file as so-called 'beans' in Dependency Injection (DI) terminology.

The importer steps that are dashed are referenced here, but are actually defined in another component. The other ones are specifically made for the FWB project. 