## Where is nuxeo.conf?
The Nuxeo configuration is built a little differently in the Docker image.  You’ll find the default configuration for your instance in `./conf`, including core.conf and system.conf.  You can even add  a new file here as long as it ends with `.conf`, such as `insight.conf` to include setup for Nuxeo Insight.  Once you have added or changed the configuration, you must run nx new to rebuild the image’s version of nuxeo.conf.  If the value is added/changed in a new Nuxeo release, run nx rebuild followed by nx new to get the latest and greatest changes.

There are a couple of `examples` that allow you to configure debug and mail configurations.  The examples are not enabled by default.  Copy the configuration files to `conf` and edit as needed to enable these features.

## How do I add a new nuxeo.conf value to the image?
Edit the file `./conf/system.conf` with your favorite editor.  Then edit or add configuration values for your instance.  The configuration will be picked up the next time the container is started.  If you already have a Nuxeo container running, use `nx new` to remove the old configuration and start up a new container.

## How do I update the Nuxeo configuration once I’ve already started the Nuxeo image?
Edit one of the files in `./conf/` and use `nx new` to refresh the configuration.

## What order are configuration files (.conf) appended to nuxeo.conf?
Configuration files are appended to `nuxeo.conf` once they have been sorted alphanumerically.  For example, if I had 3 files named `zebra.conf` `0_insight.conf` and `apple.conf`, they would be appended in the order: `0_insight.conf`, `apple.conf`, `zebra.conf`.  Anything in `zebra.conf` would override matching configuration values in any other file, including the default `nuxeo.conf`.

## How do I add a Nuxeo Marketplace package to my image?
Edit your `.env` file with `nxenv` and add the package name to `NUXEO_PACKAGES`. Then run `nx new` to update your image with the new package(s). If you need to add SNAPSHOT packages (e.g. from nuxeo-sandbox) see "How do I add a custom ZIP package to my image?"

## How do I get an updated version of Nuxeo (hotfixes, version release)?
You will need to re-pull and re-build from Nuxeo.  You can use `nx rebuild` to update your image to the latest working version.  This command runs `nx pull` followed by `nx build` to make sure your customizations and built are up to date.

## How do I add a custom ZIP package to my image?
There are two ways to add a ZIP package.  You can add them to the image at build time, or deploy them at runtime.

### Option 1: Add at Build Time

Copy the package ZIP file to `${COMPOSE_DIR}/init/` and modify the `${COMPOSE_DIR}/Dockerfile` to manually add the package with the `install-packages.sh` script (instructions are included in the `Dockerfile`).  Once added, rebuild your Nuxeo image with `nx build` and `nx start` it up.

### Option 2: Add at Runtime

Create a directory named “nuxeo_packages” under `${COMPOSE_DIR}`.  Then add a volume (around line 22 of docker-compose.yml) that maps the “nuxeo_packages” directory to “/opt/nuxeo/packages” inside the container (example below).

```yml
  - "./nuxeo_packages:/opt/nuxeo/packages"
```
 Any ZIP / package that you copy to `${COMPOSE_DIR}/nuxeo_packages` will now be available for installation inside the container. Then, edit the environment `${COMPOSE_DIR}/.env` (run `nxenv`) to add your custom ZIP package:

```
NUXEO_PACKAGES=/opt/nuxeo/packages/mypackage.zip
```

Finally, run `nx new` to rebuild your container, which will install the new package.

## Where can I find nuxeoctl?
You probably don’t need to use `nuxeoctl` at all.  Make sure you’re updating the `${COMPOSE_DIR}/.env` file with the packages you’d like to use.  If, in the case you do need to use `nuxeoctl`, start a shell with Nuxeo: `nxbash` 
The command will start a Bash shell inside the Nuxeo container where you can run nuxeoctl commands.

## How do I use Nuxeo CLI `sync`?

As of release `2.0.0` you can run `nuxeo sync configure` to set up the sync.

For prior versions, you need to map `nuxeo.war` from the container to a local folder. Edit the `docker-compose.yml` file and add this line to the `volumes` section for `nuxeo`:

```
      - ./nuxeo_war:/opt/nuxeo/server/nxserver/nuxeo.war:rw
```

This will mount the local folder `nuxeo_war` as the `nuxeo.war` folder in the container. You can then use `nuxeo_war` in your `nuxeo sync` command as the `--dest` folder.

---

Next: [[I'm having a problem|Troubleshooting]]