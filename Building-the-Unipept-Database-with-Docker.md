Docker containers for both the Unipept application and the Unipept web services are available. These containers aid the development process for Unipept and avoid the need for configuring the Unipept database manually. This wiki describes the process of starting the database container and how this container works.

_Note that only the SwissProt-database will be built by using this container._

# Starting the Unipept database container
All Docker-containers provided by Unipept live in the `.devcontainer` folder in the Unipept repository root. If you decide to start the database container and *don't* want an application container to be started with it, you should use the `docker-compose.yml`- file in the `.devcontainer/unipept-db` folder. Navigate to this folder and simply type `docker-compose up`, all necessary files will be downloaded and executed automatically.

# Avoid rebuilding the container on multiple machines
The database container mounts the `.devcontainer/unipept-db/tables` folder as a volume at startup. If all necessary `*.tsv.gz` files for the database to be built are present, these will not be redownloaded and reanalyzed. This way, you can build these files on one machine and copy them over to other machines. This also means that if, for some reason, you delete the database container and these files are still present, you don't need to reanalyze the chosen UniProt-flavour.

# How does this container work?
All raw data is produced during the build-step of the database container. This data is stored as `*.tsv.gz` files in the `tables`-volume. An SQL-script that initiates the database structure is copied to a special folder, called the entrypoint. All *.sql or *.sh files that are found in this folder are automatically executed at first run of the container. This initiating SQL-script is set to be executed first after the container starts. A second script that decompresses the produced `*.tsv.gz` files is started second and fills the database with all required data. This step should take about 5 minutes on a modern computer.