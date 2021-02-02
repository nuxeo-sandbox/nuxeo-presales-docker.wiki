## How do I get the latest docker / docker-compose template?
The nuxeo-presales-docker is connected to the git repository.  Use `git pull` to retrieve the latest changes.

## Manual Setup
If you do not provide a studio project name or haven’t added nuxeo_presales user to the project before creating the instance, you may have to fix one or more settings in your configuration.

The first step is to check the `${COMPOSE_DIR}/.env` file to make sure that the settings are correctly defined.  Your Studio Project ID should be specified as `APPLICATION_NAME` and your Studio package should be included in `NUXEO_PACKAGES`.  The other properties should probably be fine.  If you’re unsure, check to make sure that the username and credentials are correct.  If you do not see `NUXEO_CLID` in this file, run the Generate CLID steps specified below.

Secondly, check your auto-generated configuration in `./conf/`.  Check system.conf to make sure that everything is correctly defined.

## Generate CLID
If you do not have a `NUXEO_CLID` definition in your `.env` file, run the following:
```
$ cd ${COMPOSE_DIR}

$ ./generate_clid.sh
```
If you see any errors from running the script, fix the `.env` file and re-run the script.  After the script runs, check the `.env` file again and you should now see a `NUXEO_CLID` entry.

## Important Directories
1. Compose home: the project directory created with the same name as your Nuxeo Studio identifier
 a. You’ll want to be in this directories to start/stop/restart the services - this is also defined as ${COMPOSE_DIR}
2. Configuration files:
  a. `.env` - contains the environment variables for the docker compose configuration
  b. `Dockerfile` - contains the build script for the docker image
  c. `./conf/` - contains various conf files that are appended to nuxeo.conf before startup