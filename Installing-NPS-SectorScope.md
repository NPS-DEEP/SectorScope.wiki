# Install NPS-SectorScope
### Windows Users
* Please navigate to the latest Windows installer at https://github.com/NPS-DEEP/NPS-SectorScope/blob/master/dist/download and click on the `.exe` Windows installer so that the `View Raw` selection appears.  Click on `View Raw` to download and save the Windows installer.
* Run the downloaded Windows Installer to install the *NPS-SectorScope* tools and to set the system PATH variable so that these tools can be found.

### Linux/Mac Users
* Please navigate to https://github.com/NPS-DEEP/NPS-SectorScope/blob/master/dist/download and click on the latest `.zip` file available.  Click on `View Raw` to download and save the `.zip` file.
* Unzip the downloaded `.zip` file to extract the *NPS-SectorScope* tools.
* Copy these unzipped files to a directory where you can run them or set your `PATH` variable to find them.  For example create directory `local/bin` in your home directory and copy the files there.  Then add this text to your $HOME/.bash file and then close and reopen your command window so that these tools can be found:

        # User specific aliases and functions
        PATH=$HOME/local/bin:$PATH

# Install Requisite Tools
*NPS-SectorScope* requires *bulk_extractor*, *hashdb*, and *Python3*.  Please download and install these tools and Python:
* **hashdb** v2.0.1 or newer from [[http://digitalcorpora.org/downloads/hashdb/]], please see [[https://github.com/simsong/hashdb/wiki/Installing-hashdb]].
* **bulk_extractor** v1.5.5 or newer from [[http://digitalcorpora.org/downloads/bulk_extractor/]], please see [[https://github.com/simsong/bulk_extractor/wiki/Installing-bulk_extractor]].
* **Python 3**, please see [[https://www.python.org/downloads/]].  On Windows systems, Python 3 must be the default Python environment.  You may verify this by typing `python` at the command prompt and observing that Python version 3 is found.

# Developers
* **NPS-SectorScope** is available on GitHub:

        git clone https://github.com/NPS-DEEP/NPS-SectorScope.git
