SectorScope v0.7.0-Alpha2 is compatible with hashdb v3.0-Alpha-8.

### Added:
* *SectorScope* accepts uncompressed recursion paths such as `500-zip-80`.  *SectorScope* adds these matches to the histogram bar containing the media offset, in this example, byte offset `500`.  *SectorScope* shows sources from uncompressed content as files with a recursion path name appended, for example `myfile-500-zip`.
* Low and high entropy filters are added.
* Byte alignment is removed as this is a *hashdb* property, not a *SectorScope* property.  Users now work with Sectors.
* A switch is added to disable auto-Y-axis histogram bar scaling.  By disabling scaling, users can spot matches in bars that would otherwise appear empty.
* The Open window allows the user to specify alternate paths to the media image and to the hash database.  This allows users to be able to open scans after required files have been moved.
* Performance when loading a scan database is improved because JSON scan data provided by *hashdb* is now more hierarchical.
* The version numbers of *SectorScope* and *hashdb* are now available via the new Information button.
* A Users Manual is now available.

### Bugs/Limitations
* The histogram bar thumb wheel zoom function may not work on Windows systems.
* The GUI is sluggish.  The GUI needs to be redesigned so that actions that take time are performed on alternate threads.

### Proposed future work
We expect to replace the existing GUI, which is based on the Tkinter package, with PyQT to enable a more professional look and feel.
