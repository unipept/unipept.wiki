This guide describes how a new version of the Unipept Web application can be deployed on the Unipept servers. The web application communicates with the Unipept API for all processing and analyses of peptide data and, as such, does not need a very powerful machine. A machine that is capable of serving HTML- and JavaScript-files is sufficient.

# Manually deploying a new version of the web application.
Follow these steps to manually deploy a new version of the Unipept web application. These steps assume that the apache2 web server has been installed and configured to serve static files from the `~/web/dist` directory. 

1. Connect to [unipeptweb.ugent.be](https://github.com/unipept/unipept/wiki#unipeptweb) using SSH.
2. Check if the [unipept repository](https://github.com/unipept/unipept) is available locally on the machine. If not, clone it such that it is available in the directory `~/unipept`.
3. Traverse into the repositories directory using `cd unipept`.
4. Pull the latest changes from the development branch `git checkout develop && git pull`.
5. Install the latest NPM dependencies: `npm install`.
6. Build the latest version of the web application `npm run build`. This will take a few minutes. The generated files will appear in the `dist` directory.
7. Go back to the home folder and check that the `~/web` folder is present and copy the `unipept/dist`-folder into this directory using `cp -r ~/unipept/dist ~/web`. After this step, the directory `~/web/dist` should exist and should contain at least the `app.js` and `index.html` files.
8. Restart the apache web server: `sudo service apache2 restart`.

# Automatically deploying new versions of the web application
The Unipept web application can also be automatically deployed using a GitHub action. Right now, this action is automatically triggered when a new release of the application is published.