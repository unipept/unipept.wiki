This document describes the workflow that's required to completely update the Unipept database to the next major UniProt version. These steps are specifically designed for Rick (the main production server), but should also easily be applicable to the other servers.

1. First, start a new database build using the scripts in [this repository](https://github.com/unipept/make-database) (`unipept/make-database`). This step is usually started on the HPC, since it can take quite some time and requires a lot of memory that's not available locally. A set of `.tsv.gz` files should have been created once the build process is finished.

2. The resulting data files are mounted in the `/media/datapept` folder on the Unipept servers (Rick, Morty and Mycroft). Check this directory and make sure that the expected files are present in the folder of the corresponding UniProt version (denoted by date of release).

3. Open a SSH-connection to rick and navigate to the folder `~/make-database/database`.

4. Run `mysql -uusername -ppassword` (replace `username` and `password` with the correct values) and make sure that there are at least two different databases: `unipept` and `unipept2`. `unipept` is the current version of the database that's being served by the server. `unipept2` is another database that's used to import the latest UniProt data. By importing the newest data in a separate database, we can ensure a very limited downtime of the server. 

5. Run `mysql -uusername -ppassword < structure_no_index.sql` to import the latest 

An automatic script, `swap_databases.sql` performs the switch to the most recent database version automatically, keeping a backup of the current database version (we can very easily switch back to the previous version if something goes wrong). This script performs the following steps:

    * Rename database `unipept` (containing data from the previous UniProt release) to `unipept_3`
    * Rename database `unipept_2` (containing data from the newest UniProt release) to `unipept`.
    * Rename database `unipept_3` to `unipept_2`.

The database has now been updated to the latest version and can easily be rolled back in case something seems to be wrong.
