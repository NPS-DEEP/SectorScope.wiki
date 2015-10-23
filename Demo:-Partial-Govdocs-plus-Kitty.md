This demo provides instructions for setting up a sample dataset for use with SectorScope.

Please download the following:

* Image: `jo-scan-12-10.E01` from http://digitalcorpora.org/corpora/scenarios/2009-m57-patents/drives-redacted/jo-2009-12-10.E01
* The "partial govdocs plus kitty" *hashdb* database from http://digitalcorpora.org/downloads/hashdb/demo/partial_govdoc_plus_kitty.zip

Unzip the `.zip` file to `govdoc_partial_plus_kitty.hdb`.

Run *SectorScope*.

Scan for matches in the image:

* From *SectorScope*, start the scan: click the *gear* button to scan the media image.  Fill in the fields:
    * media image: `jo-2009-12-10.E01`
    * hashdb database directory: `govdoc_partial_plus_kitty.hdb`.
    * bulk_extractor output directory: path to the SectorScope project that will be created during the scan.

When the scan is done, click the *folder* button and open the newly scanned output.
