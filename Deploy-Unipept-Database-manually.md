Instead of using one of the pre-built Docker images to set up a running Unipept Database container, you can also do this process manually. Follow the steps below to set up the Unipept Database on a Linux-machine. This guide has been tested on a machine running Ubuntu 22.04.

Make sure that MySQL is properly installed and configured on your machine. For instructions on how to setup MySQL and prepare your system for the Unipept Database, follow [the Unipept Database configuration guide](https://github.com/unipept/unipept/wiki/Unipept-API-Server-configuration#installing-mysql-and-preparing-for-the-unipept-database).

# Generate Unipept Database files

1. First, make sure that all of the dependencies required to construct the Unipept Database are installed on your machine. This is a list of all such dependencies. If one of these is missing, you can install it by running `sudo apt install -y xxx` (and replace xxx with the missing dependency / dependencies):
    * default-jdk
    * git
    * dos2unix
    * maven
    * make
    * wget
    * unzip
    * expect
    * gawk
    * binutils
    * gcc
    * libssl-dev
    * uuid-runtime
    * pv
    * nodejs
    * pigz
    * parallel
    * curl
    * screen
2. Then, continue by cloning the [`unipept-database` repository](https://github.com/unipept/unipept-database) by running `git clone https://github.com/unipept/unipept-database.git`.
3. Create the following three directories somewhere on your local machine and remember the associated paths:
    * **`INDEX_DIR`**: A directory that can be used to temporarily store the Unipept Database index files. These files can be up to 200GiB in size and can be removed once the database has been constructed.
    * **`TMP_DIR`**: A temporary directory (can be `/tmp`) that will be used to temporarily hold large sets of data. The files in this directory can grow up to 1TiB in size and will be removed once the database construction is finished.
    * **`DB_DIR`**: The directory in which the generated database files will be stored (`.tsv.gz` files). These files will, later on, be imported into the database.
4. Now, start a screen session (such that you can run the database construction process in the background) by running `screen`.
5. Start the actual database construction process by navigating to the correct directory `cd ~/unipept-database/scripts` and running the `build_database.sh` script: `./build_database.sh -i INDEX_DIR -d TMP_DIR database swissprot,trembl https://ftp.expasy.org/databases/uniprot/current_release/knowledgebase/complete/uniprot_sprot.xml.gz,https://ftp.expasy.org/databases/uniprot/current_release/knowledgebase/complete/uniprot_trembl.xml.gz DB_DIR`. Replace `INDEX_DIR`, `TMP_DIR` and `DB_DIR` with the paths of the directories you created before.

This construction process will take a few days to complete. You can leave the screen session by pressing `CTRL+A` followed by `CTRL+D`. To check on the process while it's running, execute `screen -r`.

# Import Unipept Database files into MySQL
Now that all of the required database table files have been generated, you need to import these into a new MySQL database by following these steps.

1. First, navigate to the directory in the `unipept-database` repository that contains SQL schema-files for the database: `cd ~/unipept-database/schemas`.
2. Create a new database: `mysql -u "USER" -p "PASSWORD" < structure_no_index.sql`. Replace USER and PASSWORD with the user and password of your MySQL instance respectively.
3. Go back to the `scripts` directory: `cd ~/unipept-database/scripts` and run `./load.sh DB_DIR`, again replacing `DB_DIR` with the path of the database directory that contains the generated files from step 5 above. This step will take some time to complete.
4. Now, initiate the database indices which will drastically speed up the API requests that are handled by this server later on by executing `./index.sh`.

After following these steps, you should be presented with a running MySQL database instance that can connected with the Unipept API software.