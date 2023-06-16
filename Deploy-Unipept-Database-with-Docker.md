This guide describes how an instance of the Unipept Database can be deployed using the pre-built Unipept Database [docker image](https://github.com/unipept/docker-images/tree/main/unipept-database). Make sure that Docker is installed and running on your system. For more information on how to install Docker, we refer you to [this guide](https://docs.docker.com/engine/install/).

We will be using the [pre-created](https://github.com/unipept/docker-images/blob/main/examples/simple-database/docker-compose.yml) `docker-compose` configuration file that contains all required configuration values to start a new database instance, which makes this process actually very simple.

1. Start by cloning the Unipept [`docker-images`](https://github.com/unipept/docker-images) repository by running `git clone https://github.com/unipept/docker-images.git`.
2. Navigate to the newly created repository and open the directory `examples/simple-database`: `cd docker-images/examples/simple-database`.
3. Open the `docker-compose.yml` file in your favourite text editor (for example `nano -c docker-compose.yml`).
4. Adjust the configuration where necessary. The following properties should always be adjusted:
    * **`DB_TYPES`**: Should be one of `swissprot`, `trembl` or the combination `swissprot,trembl`. This property indicates which UniProtKB database sources should be used for the construction of the database.
    * **`DB_SOURCES`**: This field should contain a comma-delimited list of URLs where the raw UniProtKB database files can be downloaded. These URLs are typically used:
        * **SwissProt**: `https://ftp.expasy.org/databases/uniprot/current_release/knowledgebase/complete/uniprot_sprot.xml.gz`
        * **TrEMBL**: `https://ftp.expasy.org/databases/uniprot/current_release/knowledgebase/complete/uniprot_trembl.xml.gz`
    * **Database files storage**: Adjust the `source` key directly above the `target: /var/lib/mysql` line to a directory on your local machine where the MySQL data files used by the container can be stored. These files are persistent and should not be removed and depending on the selected source can take up to 2TiB of space.
    * **Database index storage**: Adjust the `source` key directly above the `target: /index` line to a directory on your local machine where a temporary database index can be stored. This index will take up to 200GiB of space and can be removed once the database is running.
    * **Database temp files**: Adjust the `source` key directly above the `target: /tmp` line to a directory on your local machine where temporary database construction files can be stored. These files will take up to 1TiB of space and can be removed once the database is running.
* Start the container by running `docker compose -d up`. A running instance of the Unipept Database will now be available on port `3306`.