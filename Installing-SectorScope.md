This page provides a brief summary of how to install SectorScope.  For detailed information, please see the *SectorScope* [Users Manual](http://digitalcorpora.org/downloads/sectorscope/sectorscope_um.pdf).
# Install SectorScope
* Windows users may download and run the Windows installer from [[http://digitalcorpora.org/downloads/sectorscope/]].
* Linux and Mac users may download the *SectorScope* Python files from the `.zip` file from [[http://digitalcorpora.org/downloads/sectorscope/]].

# Install Requisite Software
* Python2.7 or Python3, please see [[https://www.python.org/downloads/]].
* *hashdb* from [[http://digitalcorpora.org/downloads/hashdb/]], please see [[https://github.com/simsong/hashdb/wiki/Installing-hashdb]].
* **TSK**: To support media image annotations, please install TSK executables and libraries from [[http://www.sleuthkit.org/sleuthkit/download.php]] and set your `PATH` variable to include the installed `bin` directory.
* **Autopsy**: If you would like to run *SectorScope* from *Autopsy*, please also install *Autopsy*, [[http://www.sleuthkit.org/autopsy]].
* **bulk_extractor**: Until the Autopsy module is updated to use *hashdb*, it requires *bulk_extractor* compiled to use *hashdb*, please see section *Compiling bulk_extractor to include hashdb* at [[https://github.com/NPS-DEEP/hashdb/wiki/Installing-hashdb]].

# Developers
* **SectorScope** is available on GitHub:

        git clone https://github.com/NPS-DEEP/NPS-SectorScope.git
