# Introduction

There are several types of commands that can be used with this Docker-based Nuxeo stack, as defined in the [Makefile](https://github.com/nuxeo-sandbox/nuxeo-presales-docker/blob/master/Makefile). Aliases have been created to make management of the services as easy as possible. The aliases are defined in [aliases.sh](https://github.com/nuxeo-sandbox/nuxeo-presales-docker/blob/master/aliases.sh).

# Stack Lifecycle

The Docker Compose stack has a lifecycle to manage the associated services. Generically, the lifecycle follows the pattern:

build → up → (stop, start, restart) → down

Once the stack is built, it can be brought to an `up` state, where all services are running. Once the stack is `up`, it can be `stop`ped, `start`ed, or `restart`ed. If you want to remove your services, you can use the `down` command. Additional commands, such as `logs` can be used to view the service logs.

The stack is configured so that all services will be restarted unless they were explicitly stopped.

# Command Aliases

The repository contains a set of convenient aliases that you can use to manage the stack. We suggest adding the aliases defined in `aliases.sh` to your local shell login script. Caution: please be aware that these aliases may override or conflict with existing programs on your machine (such as `mongo`).

## Stack Alias

The "stack" contains containers for Nuxeo Server, OpenSearch, MongoDB, and OpenSearch Dashboards. The services are named `nuxeo`, `opensearch`, `mongo`, and `dashboards`.

NB: the `stack` alias generally affects all services at once. E.g. `stack stop` stops all services. Most of the time we only want to mess with the `nuxeo` service, so you can use the `nx` alias instead (see [below](#nuxeo-service)).

* `stack up` - Build/create and start everything in the stack
* `stack start` - Start existing services in the stack
* `stack status` - Get the running status of the services in the stack. `mongo`, `opensearch`, and `dashboards` should all report “healthy”
* `stack logs` - Tail on all of the service logs; if you need a specific service, use one of the other service commands listed below
* `stack stop` - Stop all running services in the stack
* `stack restart` - Restart all services in the stack
* `stack down` - Remove all containers and networks
* CAUTION! `stack clean` - Remove all containers, all volumes, and all configuration; the nuclear option!
* `stack pull` - Pull the latest version of every image
* `stack build` - Build every image that has a build step
* `stack rebuild` - Force a from-scratch `--no-cache` rebuild of every layer

### Examples

This is where the magic happens: bringing up the entire stack with a single command:

```shell
stack up
```

This is an example of how to start a shell for a specific service - you must provide only one of `nuxeo`, `mongo`, `opensearch`, `dashboards` for the **SERVICE** argument. The **COMMAND** should be bash or whatever shell you want to run.

```shell
stack exec SERVICE={nuxeo|mongo|opensearch|dashboards} COMMAND=bash
```

## Individual Service Commands

In addition to the `stack` alias documented above, there are also service-specific aliases that act on a single container. Most of the targets (`up`, `down`, `build`, etc.) are the same. Additional commands are also available to retrieve Nuxeo logs, edit the environment / configuration, as well as open a bash shell.

### Nuxeo Service

The Nuxeo container service alias is `nx` and can be used to manage the container state. For example:

* `nx start` - start the Nuxeo container
* `nx stop` - stop the Nuxeo container
* `nx restart` - restart the Nuxeo container
* `nx down` - remove anything created by `up` (containers, networks, etc.)
* `nx build` - build the Nuxeo image; always reinstalls the Studio/Hyland packages (so Studio SNAPSHOT changes are picked up) while reusing any cached OS layers
* `nx pull` - pull the latest base image for the Nuxeo service
* `nx rebuild` - force a full `--no-cache` rebuild of every layer (incl. OS packages) on the same base image
* `nx logs` - display the Nuxeo container logs via Docker Compose
* `nxl` - display Nuxeo `server.log` via `tail`
* `nx rm` - Stops and deletes the Nuxeo container
* `nx new` - Does `rm` followed by `up`; use to take configuration changes into account
* `nxbash` - open `bash` in Nuxeo container

### Aliases for `nuxeoctl`

These aliases wrap various [`nuxeoctl`](https://doc.nuxeo.com/n/is7) commands. To be clear, they execute INSIDE the container.

* `nxctl-stop` - stops Nuxeo
* `nxctl-start` - starts Nuxeo
* `nxctl-restart` - restarts Nuxeo
* `nxctl-mp-list` - lists plugins
* `nxctl-showconf` - outputs all the configuration parameters and their values

### MongoDB Service

The MongoDB container service alias is `mongodb` and can be used to manage the container state. The alias for the mongo client is simply `mongo`. This alias will start a client shell from within the mongo container.

Start the mongo client: `mongo`

Lifecycle commands: `mongodb {start|stop|restart|down|rm|logs|pull}`

---

Next: [[Frequently Asked Questions|FAQ]]
