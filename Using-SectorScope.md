# Starting *SectorScope*
Start *SectorScope* in one of the following ways:
* Click the SectorScope launcher (available soon).
* Type `sectorscope.py` at the command prompt.  Use parameters to start with an opened project (`-o`, more available soon).
* In *Autopsy*, click the SectorScope property.

# Menu Controls
[[https://raw.githubusercontent.com/NPS-DEEP/NPS-SectorScope/master/doc/sectorscope_um/screenshots/menu_controls.png]]

* Open new project by providing a *bulk_extractor* scan directory.
* View properties about an opened project.
* Import a directory of files into a new *hashdb* database.
* Scan a media image for matches in a *hashdb* database.
* Toggle the offset value view between hexadecimal, decimal, or sector number.

# Highlighting Hashes and Sources
[[https://raw.githubusercontent.com/NPS-DEEP/NPS-SectorScope/master/doc/sectorscope_um/screenshots/highlight_controls.png]]
* `+H` Select a range and highlight hashes in this range.
* `+S` Select a range and highlight all sources containing hashes in this range.
* `-H` Un-highlight all highlighted hashes.
* `-S` Un-highlight all sources.

# Ignoring Duplicates, Low Entropy, Hashes, and Sources
[[https://raw.githubusercontent.com/NPS-DEEP/NPS-SectorScope/master/doc/sectorscope_um/screenshots/ignore_controls.png]]
* `Max Duplicate Hashes` Ignore hashes matched from more than a maximum number of sources.
* `Auto-filter` Ignore hashes if they have been flagged as potentially non-probative based on experimental entropy calculations.
* `+H` Select a range and ignore hashes in this range.
* `+S` Select a range and ignore all sources containing hashes in this range.
* `-H` Stop ignoring all ignored hashes.
* `-S` Stop ignoring all ignored sources.

# Histogram
[[https://raw.githubusercontent.com/NPS-DEEP/NPS-SectorScope/master/doc/sectorscope_um/screenshots/bar.png]]
The histogram view shows the frequency of hash matches at given offsets in the media image.
Frequency is distributed across about 300 buckets and is graphed as vertical bars.
Bars are colored blue.  If hashes are ignored, a blue tick is shown indicating frequency, instead of a bar.
Highlighted bars are colored green.
When selecting a range, the range is shaded light blue.

Use the mouse to navigate:

* Move the mouse to hover over a bar.
* Click and drag to select a range.  Click to unselect a range.
* Right-click and drag to pan.
* Roll the wheel to zoom in and out.

# Histogram Controls
[[https://raw.githubusercontent.com/NPS-DEEP/NPS-SectorScope/master/doc/sectorscope_um/screenshots/bar_controls.png]]

* Zoom to full scale.
* Zoom to range selection.
* Show a hex dump of a region within a range selection.
* Manage annotations about regions of the image such as volume metadata, associated filenames, etc, this capability is currently not implemented and is expected to be incrementally introduced.
* Increase or decrease the vertical scale by a factor of ten to rescale tall or short bars.

# Histogram Annotation
[[https://raw.githubusercontent.com/NPS-DEEP/NPS-SectorScope/master/doc/sectorscope_um/screenshots/bar_annotation.png]]
* `Bar width` The amount of the media image that one bar spans.
* `Bar matches` The amount of matches under the bar that the cursor is hovering over.  Three values are shown: total matches, highlighted matches (h), and ignored matches (i).
* `Range` The amount of the media image that the selected range spans.
* The first and last offset across the histogram is shown.
* The horizontal scale is shown, indicating the number of hash matches required to reach that height.

# Source Table
[[https://raw.githubusercontent.com/NPS-DEEP/NPS-SectorScope/master/doc/sectorscope_um/screenshots/sources_excerpt.png]]
Here are some properties of the source table:

* If a range is selected, only sources with hashes in that range are shown.  Otherwise, all hashes are shown.
* If all hashes of a source are ignored, that source will not be shown.
* Click on a source row to highlight that source.  Click again to un-highlight it.

Source rows contain the following information:

* The source ID, an internal index *hashdb* uses to reference a given source.
* `%Match` The percent of this source that was matched by the scan.
* `#Match` The number of matches matched by the scan.
* `#M(h)` The number of matches that are highlighted.
* `Size` The size of the source file matched.
* `Repository Name` The Repository name given to the source imported.
* `Filename` The filename given to the source imported.


* I