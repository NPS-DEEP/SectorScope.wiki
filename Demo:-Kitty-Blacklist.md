In this demo we use Autopsy and hashdb to determine if a media image contains fragments of data by matching block hashes in an image against block hashes in a block hash database.  This demo consists of two steps:
* **Database building**: We build a kitty blacklist database using `KittyMaterial` files described [here](http://digitalcorpora.org/corpora/scenarios/m57-patents-scenario) as the source for the block hash blacklist.
* **Media scanning**:  We then search for block hash matches from media images in the M57-Patents collection.

This demo requires that the Block Hash Blacklist ingest module be installed in Autopsy, please see [[Installing NPS-Autopsy-hashdb]].
# Build the Block Hash Blacklist Database
Create the Kitty block hash blacklist by importing block hashes from Kitty files:

1. Download the Kitty Blacklist files from [[http://digitalcorpora.org/corpora/scenarios/2009-m57-patents/KittyMaterial/]] into new directory `KittyMaterial`.
1. Import the Kitty block hashes from the files in `KittyMaterial` using the *be_import* tool from the *block_match* toolset:

        be_import.py -r Kitty KittyMaterial be_kitty_imported

1. Move the newly created database from `be_kitty_imported/hashdb.hdb` to `kitty_blacklist.hdb`.

Downloading the Kitty Blacklist files takes a lot of space.  As a convenience, you may download and import the Kitty block hash DFXML file instead:

1. Download `kitty_512.dfxml` from http://digitalcorpora.org/downloads/hashdb/demo/.
1. Create the `kitty_blacklist.hdb` database to hold the Kitty block hashes.  Use the `-p` option to specify a block size of 512:

        hashdb create kitty_blacklist.hdb -p 512

1. Import the Kitty block hash DFXML file

        hashdb import kitty_blacklist.hdb kitty_blacklist_512.dfxml

# Scan for Matches
1. Download desired media images from [[http://digitalcorpora.org/corpora/scenarios/2009-m57-patents/drives-redacted/]], In this demo, download [[http://digitalcorpora.org/corpora/scenarios/2009-m57-patents/drives-redacted/jo-favorites-usb-2009-12-11.E01]].
1. Start Autopsy and select `Add Data Source` if this window is not already open.
1. In `Add Data Source` Step 1, select the path to media image `jo-favorites-usb-2009-12-11.E01` and click `Next`.
1. In `Add Data Source` Step 2, configure ingest modules, select the `Block Hash Blacklist` ingest module and type in the full path to the `kitty_blacklist.hdb` block hash blacklist database (file chooser capability is not available yet).  Deselect other modules as desired.  Click `Next`.  Autopsy will remember these settings.
1. In `Add Data Source` Step 3, click `finish`.
1. When processing completes, click on `Reports` in the tree on the left to show the Reports table.  In the Reports table, click on the `Block Hash Blacklist` cell to open the Block Match Viewer.