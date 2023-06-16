Follow these steps to manually deploy a new version of the Unipept web application. These steps assume that the Apache2 webserver has been installed and configured to serve static files from the `~/web/dist` directory. If this is not the case, check [this page](https://github.com/unipept/unipept/wiki/unipept-web-server-configuration) for a guide on how to install and properly configure Apache2 for Unipept.

1. Connect to [unipeptweb.ugent.be](https://github.com/unipept/unipept/wiki#unipeptweb) using SSH (or the machine which you want to use for serving the Unipept Web files).
2. Check if the [unipept repository](https://github.com/unipept/unipept) is available locally on the machine. If not, clone it such that it is available in the directory `~/unipept`.
3. Traverse into the repositories directory using `cd unipept`.
4. Pull the latest changes from the development branch `git checkout develop && git pull`.
5. Install the latest NPM dependencies: `npm install`.
6. Build the latest version of the web application `npm run build`. This will take a few minutes. The generated files will appear in the `dist` directory.
7. Go back to the home folder and check that the `~/web` folder is present and copy the `unipept/dist`-folder into this directory using `cp -r ~/unipept/dist ~/web`. After this step, the directory `~/web/dist` should exist and should contain at least the `app.js` and `index.html` files.
8. Restart the apache web server: `sudo service apache2 restart`.
