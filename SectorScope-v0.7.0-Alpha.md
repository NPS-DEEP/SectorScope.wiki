SectorScope v0.7.0-Alpha-1 is compatible with hashdb v3.0-Alpha-7.

### Added:
* Low and high entropy filters are added.
* Byte alignment is removed as this is a *hashdb* property, not a *SectorScope* property.  Users now work with Sectors.
* A switch is added to disable auto-Y-axis histogram bar scaling.  By disabling scaling, users can spot matches in bars that would otherwise appear empty.
* The Open window allows the user to specify alternate paths to the media image and to the hash database.  This allows users to be able to open scans after required files have been moved.
* Performance when loading a scan database is improved because JSON scan data provided by *hashdb* is now more hierarchical.
* The version numbers of *SectorScope* and *hashdb* are now available via the new Information button.
* A Users Manual is now available.

### To Do:
* The Autopsy plug-in module needs tested.
* The Autopsy plug-in module should be reworked to scan for matching block hashes using *hashdb* instead of *bulk_extractor*.  A concern is that some users might want the module to not scan but to allow another module that runs bulk_extractor to perform the scan.
