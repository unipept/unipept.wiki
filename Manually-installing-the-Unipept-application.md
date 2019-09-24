This installation guide documents the process of running the Unipept web application on a Ubuntu 18.04 LTS machine, but should also be applicable to other system configurations.

1. First, clone the Unipept repository by executing `git clone https://github.com/unipept/unipept`. Then, open the newly created directory by running `cd unipept`.
2. Install nodejs and npm by running `sudo apt-get install -y nodejs npm`. Yarn is also required and can be installed using npm: `sudo npm install -g yarn`.
3. Install Ruby using RVM (= Ruby Version Manager) and the guide provided [here](https://rvm.io/rvm/install). Choose for Ruby v2.6 when asked.
4. Some applications need to be installed before you are able to install the required Ruby gems. On most systems, you will first need to install mysql-client and imagemagick. Both can be installed by running `sudo apt-get install -y libmysqlclient-dev imagemagick libmagickwand-dev`
4. Now run `gem install bundler && bundle install` to start installing all required Ruby gems (rails will automatically installed by performing this command).
5. Run `yarn install` to start installing all JavaScript-packages that are required by Unipept.
6. If all went well, you should now be able to run `./bin/server` from the root of the Unipept repository. After a few minutes, Unipept should be available on `http://localhost:5000`.
