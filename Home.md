Site Overview:
The website source
https://github.com/bkellman/MetabolicTasksSite
The website it was adapted from (if you are wondering where the extra stuff is coming from)
https://github.com/DBMI/PinAPL-Py-site
Tool source (please request access from bkellman@eng.ucsd.edu)
https://github.com/bkellman/CellFie

Laravel is a PHP framework which uses a "model–view–controller" architecture.
>Views (pages)
- Basic views ~/resources/views
- meta views ~/resources/views/layouts
> Models (artisan managed database)
- migrations to build and manage the database: ~/database/migrations
- get/set functions to update and query the database: ~/app/Run.php
> Controller
- unittests
- posts controllers: ~/app/http/controllers/runcontrolers.php
> Bash and matlab code: ~/app/scripts
> Routing:
- access page X and what to do there: ~/routes/web.php
- where the "/FAIR" request should go. Then it can point to a view in resources/views which queries the SQL database for the FAIR metadata. But that would require setting up a new migration. Not sure if that's easier or harder: Fair API: http://18.220.156.186:8089/docs/#/default
> Storage:
- runs data and uploaded data stored in ~/storage
- matlab models are stored in ~/resources/libraries/
> Setup
- the ~/setup folder has all the guts of the site: servers and whatnot
setup.sh is the initial run which initializes and installs everything
restart.sh restarts the upload server, sql and apache after I restart my computer
> Repo locations
- web user "www-data"
- web MATLAB instance: /var/www/MATLAB/R2018a/*
- cellfie core code: /var/www/MATLAB/lib/MetTasks
from https://github.com/bkellman/cellfie
- cobratoolbox: /var/www/MATLAB/lib/cobratoolbox
from https://github.com/opencobra/cobratoolbox
- website directory: /var/www/cellfie-site/
- dev website: /var/www/cellfie-dev/
- note that the .env object is different between the website and dev site to avoid supervisor/worker conflicts

![cellfie data flow](https://user-images.githubusercontent.com/41807470/43554323-8e636738-95a8-11e8-8355-ecb549e1f03d.png)


