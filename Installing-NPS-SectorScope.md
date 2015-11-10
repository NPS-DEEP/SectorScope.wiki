# Install NPS-SectorScope
### Windows Users
* Please navigate to the latest Windows installer at https://github.com/NPS-DEEP/NPS-SectorScope/tree/master/install/download and click on the `.exe` Windows installer so that the `View Raw` selection appears.  Click on `View Raw` to download and save the Windows installer.
* Run the downloaded Windows Installer to install the *NPS-SectorScope* tools and to set the system PATH variable so that these tools can be found.

### Linux/Mac Users
* Please navigate to https://github.com/NPS-DEEP/NPS-SectorScope/tree/master/install/download and click on the latest `.zip` file available.  Click on `View Raw` to download and save the `.zip` file.
* Unzip the downloaded `.zip` file to extract the *NPS-SectorScope* tools.
* Copy these unzipped files to a directory where you can run them or set your `PATH` variable to find them.  For example create directory `local/bin` in your home directory and copy the files there.  Then add this text to your $HOME/.bash file and then close and reopen your command window so that these tools can be found:

        # User specific aliases and functions
        PATH=$HOME/local/bin:$PATH

# Install Requisite Tools
*NPS-SectorScope* requires *bulk_extractor*, *hashdb*, and *Python*.  Please download and install these tools and Python:
* **hashdb** v2.0.1 or newer from [[http://digitalcorpora.org/downloads/hashdb/]], please see [[https://github.com/simsong/hashdb/wiki/Installing-hashdb]].
* **bulk_extractor** v1.5.5 or newer from [[http://digitalcorpora.org/downloads/bulk_extractor/]], please see [[https://github.com/simsong/bulk_extractor/wiki/Installing-bulk_extractor]].
* **Python**, please see [[https://www.python.org/downloads/]].  *SectorScope* is compatible with Python2.7 and Python3.
* **TSK**: To support media image annotations, please install TSK executables and libraries from [[http://www.sleuthkit.org/sleuthkit/download.php]] and set your `PATH` variable to include the installed `bin` directory.
* **Autopsy**: If you would like to run *SectorScope* from *Autopsy*, please also install *Autopsy*, [[http://www.sleuthkit.org/autopsy]].

# Install the **SectorScope** Autopsy plug-in module
The **SectorScope** Windows installer installs the requisite `.nbm` Autopsy plug-in module onto the desktop.
Please follow these steps to install this module:

1. Open Autopsy.  From the Autopsy menu, select `Tools | Plugins`.
1. Open the `Downloaded` tab and click the `Add Plugins...` button.
1. From the `Add Plugins` window, navigate to the `.nbm` module file that was installed onto the desktop, and open it.
1. Click `Install` and follow the wizard.
Please note that it may be difficult to replace an old module of NPS-Autopsy-hashdb already installed in Autopsy.  If the error `Some plugins require plugin org.jdesktop.beansbinding to be installed` appears, it may be necessary to uninstall and reinstall Autopsy.

# Configure the SectorScope Autopsy Plug-in Module
The path to the hashdb database must be configured:

1. Start a new case, `File | New Case...`, fill in the Case Information fields, and click `Next`.
1. Fill in Case Information and click `Finish`.
1. For Add Data Source (1 of 3), put in a media image for Autopsy to process and click `Next`.
1. For Add Data Source (2 of 3), select checkboxes as desired, then click on `NPS-SectorScope` text to configure the path to your hashdb database to scan against.  Currently a file chooser is not available, so please type in the full path, for example: `C:\Users\me\my_hashdb.hdb`.  Click `Next`.
1. For Add Data Source (3 of 3) click `Finish`.  When the NPS-SectorScope module begins processing, Autopsy will display "NPS-SectorScope ..." as bulk_extractor runs, which may take up to several hours.  Unfortunately, bulk_extractor progress is not currently indicated.  For diagnostics: please see text in the generated `bulk_extractor\report.xml` file and in the generated log file and try running the bulk_extractor scanner directly from SectorScope.

# Developers
* **NPS-SectorScope** is available on GitHub:

        git clone https://github.com/NPS-DEEP/NPS-SectorScope.git
