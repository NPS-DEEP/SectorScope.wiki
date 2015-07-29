The *block_match* tools are run from the command prompt.  Usage for each tool is shown.

#### block_match_viewer
    usage: block_match_viewer.py [-h] be_dir
    
    View associations between scanned hashes and their sources for the
    bulk_extractor directory at path 'be_dir'.

    positional arguments:
      be_dir      path to the bulk_extractor directory

    optional arguments:
      -h, --help  show this help message and exit

#### be_scan
    usage: be_scan.py [-h] [-p BLOCK_SIZE] [-a SECTOR_SIZE]
                      image hashdb_dir be_dir

    Scan media image 'image' for block hashes matching hashes in the hashdb
    database at 'hashdb_dir' and put the output in new bulk_extractor directory
    'be_dir'.

    positional arguments:
      image                 path to the media image
      hashdb_dir            path to the hashdb directory
      be_dir                path to the new bulk_extractor directory to be created

    optional arguments:
      -h, --help            show this help message and exit
      -p BLOCK_SIZE, --block_size BLOCK_SIZE
                            partition size of blocks to hash, default=512
      -a SECTOR_SIZE, --sector_size SECTOR_SIZE
                            aligned sector boundary to scan along, default=512

#### be_import
    usage: be_import.py [-h] [-p BLOCK_SIZE] [-a SECTOR_SIZE] [-r REPOSITORY_NAME]
                        source_dir be_dir

    Import block hashes recursively from files under directory 'source_dir' into
    hash database hashdb.hdb under new bulk_extractor directory 'be_dir'.

    positional arguments:
      source_dir            path to the source directory
      be_dir                path to the new bulk_extractor directory to be created

    optional arguments:
      -h, --help            show this help message and exit
      -p BLOCK_SIZE, --block_size BLOCK_SIZE
                            partition size of blocks to hash, default=512
      -a SECTOR_SIZE, --sector_size SECTOR_SIZE
                            aligned sector boundary to scan along, default=512
      -r REPOSITORY_NAME, --repository_name REPOSITORY_NAME
                            repository name, defaults to the full path to the
                            'source_dir' source directory provided
