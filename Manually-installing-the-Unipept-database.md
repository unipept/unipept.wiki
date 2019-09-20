This installation guide documents the process of installing Unipept on a Ubuntu 18.04 (LTS) machine, but should also be applicable for other system configurations. If possible, it is advised to use our Docker container for the Unipept database and application, but manual installation is also possible by following these steps:

**Requirements**
* Ruby 2.4 (and Rails)
* Rails
* MySQL server + client
* git
* curl
* Java
* make
* Maven

1. The very first step involves cloning the Unipept repository from GitHub (https://github.com/unipept/unipept) using `git clone https://github.com/unipept/unipept`.
2. Run `sudo mysql` to start the MySQL-client and execute the following commands (Replace with the desired username and password):
```
CREATE DATABASE unipept;
GRANT ALL PRIVILEGES ON *.* TO 'unipept'@'localhost' IDENTIFIED BY 'unipept'; 
quit
```
3. Move into the `backend/database` folder of the repository and execute following command `sudo mysql "unipept" < "structure_no_index.sql"`. The Unipept database structure should be present now.
4. Run `sudo apt-get install gawk` to install the correct version of Awk on Ubuntu (default mawk is outdated and does not work).
5. Move into the backend folder by going up one directory level and execute `nano configure`. Look for the line with `checkdep umgap` and comment it out.
6. Run `./configure` and answer the on-screen questions (press enter to use the default values). Enter `gawk` when given the following question `What's my gnu awk executable (e.g. awk, gawk)?`. It's recommended to only parse the Swissprot data on a home computer, as the trembl dataset is very large and takes weeks to process on a simple machine.
7. Now run `make` to begin downloading and parsing of all the Unipept data. This might take a while (about one hour).
8. Open the `load.sh` file and look for the following line `zcat $file | mysql  --local-infile=1 -uunipept -punipept $db`. Adjust this line so that the correct username and password for your mysql-server is being used (the `-u` and `-p`-parameters indicate the mysql username and password respectively).
9. Run the `load.sh` file by executing `./load.sh`. This could take about 5 - 10 minutes for SwissProt, depending on the hardware in your computer.
10. Execute `rm *.tsv.gz` to remove all temporary data files.
11. Again, run `sudo mysql` and perform the following commands:
```
use unipept;
INSERT INTO `unipept`.`users` (`id`, `username`, `admin`) VALUES (3, 'guest', 0);
quit;
```
12. Run the `index.sh` file to enable indexing on the Unipept database, which speed up queries.