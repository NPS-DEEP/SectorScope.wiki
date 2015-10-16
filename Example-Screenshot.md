# Main Window
Here is an example screenshot of the *SectorScope* visualization tool. [[https://raw.githubusercontent.com/NPS-DEEP/NPS-SectorScope/master/doc/sectorscope_um/screenshots/SectorScope_main.png]]

Here are some comments about this view:
* The top-middle part of the view shows that the Block Match Viewer is displaying block matches in the 1GiB disk image `jo-favorites-usb-2009-12-11.E01` matching source files in hashdb image `kitty_blacklist.hdb`.  These files may be obtained as described in the [Kitty Blacklist Demo](https://github.com/NPS-DEEP/Autopsy-hashdb/wiki/Kitty-Blacklist-Demo).
* The **Filters** section at the top-left show:
  * There is no filtering applied to duplicate hashes.  For example if this value were 20, then block hash values that are cited from more than 20 sources would be filtered, meaning that these matches would not show up in the **Filtered matches removed** view and would show up in the **Filtered matches only** view.
  * Flagged blocks are marked as filtered.  You can turn off this filtering by turning off the checkmark.  The *bulk_extractor* *hashdb* scanner automatically flags blocks that are considered low entropy when hashes are imported.
* The middle-left portion of the viewer shows the **Image Match Histogram**.
  * Three histogram views are shown:
    * **All matches** shows a histogram of matches across the media image.
    * **Filtered matches removed** shows matches with filtered matches removed.
    * **Filtered matches only** shows the histogram of filtered matches.  Adjust filtering to adjust these histograms.
  * The vertical bar in the **Image Match Histogram** shows that an image offset has been selected, in this case, 0x03200000 hexadecimal or 52428800 decimal byte offset in the media image.  The raw bytes of this offset is shown below in the **Image Hex View**.
  * Zoom in all the way to individual sectors or zoom out to the whole media image view by moving the cursor over your desired zoom point and rolling the mouse wheel to your desired resolution.  Move the mouse to the right or left to change the zoom point.  The leftmost and rightmost sector offsets are shown just below the histogram window.
* The bottom-left portion of the viewer shows the **Image Hex View**.  Click on a a point in the histogram view to select a media image sector and its raw hex bytes will be shown here.  Also, the block hash will be shown.  If the block hash is matched by a source, you may filter the selected hash:
  * Click Add to filter the hash.  You may turn off all other filters to see where in the disk image that a particular hash resides.
  * Click Remove to remove the hash from the filter.

* The right side of the viewer shows **Matched Sources**.  This consists of a list of every source in the database that had hash blocks that matched the media image scanned.
  * Each source is shown in a row describing the following:
    * The source index, with a checkbox.  Select the checkbox to filter the associated source.
    * **%Match** The percent of sectors that the source has that were found in the media image.
    * **#Match** The number of sectors that the source has that were found in the media image.
    * **Size** The size, in bytes, of the source file.
    * **Repository** The repository name assigned to the source.
    * **File** The filename of the source.
  * Press the **Clear All** button to clear all source filters selected.  Press the **Select All** button to select them all.  Click on individual source checkboxes to filter individual sources.  For example turn off all filters except one source filter to see where in the media image that all hashes associated with a source are located.

### A note on filters
There are several filter types and they may be used by themselves or in combination with others:
* **Max Same Hashes** filters filter duplicate hashes.
* **Filter Flagged Blocks** filters hashes that have been flagged by the *bulk_extractor* *hashdb* scanner as having low entropy.
* **Block Hash Filters** filter hashes that have been selected individually.
* **Source Filters** filter hashes associated with specific sources.




