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
