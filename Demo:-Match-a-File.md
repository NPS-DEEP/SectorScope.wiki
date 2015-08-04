In this demo, we match block hashes in a media image with a source file.  We will perform the following steps:

1. Create a blacklist database from a mock blacklist source.
1. Scan for blacklist matches in a media image.
1. View matches and information about the matched source.

# Required Resources
* The *block_match* toolset and the tools that the *block_match* toolset require, please see [[Installing NPS-block_match]].
* The mock video file that will be used as the "blacklist" source, from [here](http://digitalcorpora.org/downloads/hashdb/demo/mock_video.mp4).
* The mock media image containing part of the mock video, but with much of the video redacted, from [here](http://digitalcorpora.org/downloads/hashdb/demo/mock_video_redacted_image).

# Steps
1. For convenience, please put the `mock_video.mp4` and `mock_video_redacted_image` files together in a new working directory.
1. Open a command window and change directory to your new working directory.
1. Create the blacklist hash block database containing the hash blocks from the mock "blacklist" source file `mock_video.mp4`, naming the Repository `mock demo`:

        be_import.py demo_video.mp4 be_imported -r "mock demo"

1. Scan `mock_video_redacted_image` for matches in newly created database `be_imported/hashdb.hdb`:

        be_scan.py demo_video_redacted_image be_imported/hashdb.hdb be_scanned

1. View the results created in directory `be_scanned` using *block_match_viewer*:

        block_match_viewer.py be_imported

# Steps (using Autopsy-hashdb)
1. Follow steps 1, 2, and 3 above to create the blacklist database.
1. If not already installed, install the Autopsy-hashdb module into Autopsy as described in https://github.com/NPS-DEEP/Autopsy-hashdb/wiki/Installing-Autopsy-hashdb.
1. In Autopsy, open a Case and in step 1 of Add Data Source select the `mock_video_redacted_image` data source.
1. In step 2 of Add Data Source, enable the `Block Hash Blacklist` scanner.
1. Also in step 2 of Add Data Source, click on `Block Hash Blacklist` to open its configuration window and for `Path to block hash database` enter the full path to the `be_imported/hashdb.hdb` database.  Autopsy will remember this setting.  Click `Next` and then click `Finish`.
1. When processing completes, click on `Reports` in the tree on the left to show the Reports table.  In the Reports table, click on the `Block Hash Blacklist` cell to open the Block Match Viewer.

