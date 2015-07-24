# Main Window
Here is an example screenshot of the _Block Match Viewer_ tool.![Screenshot of tool](https://github.com/NPS-DEEP/block_match/blob/master/doc/viewer_um/screenshots/block_match_viewer_main.png)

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
  * The vertical bar in the **Image Match Histogram** shows a 

* The bottom-left portion shows a hexadecimal view of 



