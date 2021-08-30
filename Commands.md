There are several types of commands that can be used with the Docker server. Aliases have been created to make management of the services as easy as possible. When creating a new AWS instance, these aliases are stored in the `.profile` file of `ubuntu` user. Don't hesitate to look at it (you can also look for the file in this `nuxeo-presales-docker` repository of course)

## Stack Lifecycle
The Docker Compose stack has a lifecycle to manage the associated services.  Generically, the lifecycle follows the pattern:

build → up → (stop, start, restart) → down

Once the stack is built, it can be brought to an ‘up' state, where all services are running.  Once the stack is ‘up’, it can be ‘stop’ped, ‘start’ed, or ‘restart’ed.  If you want to remove your services, you can use the ‘down’ command.  Additional services, such as ‘logs’ can be used to view the service logs.

The stack is configured so that all services will be restarted on reboot.

## Command Aliases

The repository contains a set of convenient aliases that you can use to manage the stack.  We suggest adding the aliases defined in `alises.sh` to your local shell login script.  Caution: please be aware that these aliases may override or conflict with existing programs on your machine (such as `mongo`).  The following examples make use of the defined aliases.

### Stack Services

By default, the stack includes nuxeo, elasticsearch, mongodb, and kibana.  "Stack" operations will impact all of these containers.  Once the elasticsearch, mongo, and kibana services are brought up, it is usually not necessary to stop them.  In this case, use the `nx` command documented in the Nuxeo Service section to change the running state of the Nuxeo server.

#### Build/create and start everything in the stack

```shell
$ stack up
```

#### Start existing services in the stack

```shell
$ stack start
```

#### Get the running status of the services in the stack.  Mongo, ElasticSearch, and Kibana should all report “healthy”

```shell
$ stack status
```

#### Tail on all of the service logs.  If you need a specific service, use one of the other service commands listed below.

```shell
$ stack logs
```

#### Stop all running services in the stack

```shell
$ stack stop
```

#### Restart all stopped or running services in the stack

```shell
$ stack restart
```

#### Remove all running or stopped containers - intermediate containers will be removed **Use with Caution**

```shell
$ stack down
```

#### This is an example of how to start a shell for a specific service - you must provide only one of nuxeo, mongo, elasticsearch, kibana for the **SERVICE** argument. The **COMMAND** should be bash or whatever shell you want to run.

```shell
$ stack exec SERVICE={nuxeo|mongo|elasticsearch|kibana} COMMAND=bash
```

#### Remove all containers, all volumes, and all configuration

> USE WITH EXTREME CAUTION!
> THIS WILL REMOVE ALL DATA FROM YOUR LOCAL INSTANCE


```shell
$ stack clean
```

## Service Commands

In addition to the `stack` commands documented above, there are also service-specific commands that act on a single container.  Most of the targets (up, down, build, etc.) are the same.  Additional commands are also available to retrieve Nuxeo logs, edit the environment / configuration, as well as open a bash shell.

### Nuxeo Service

The Nuxeo container service prefix is `nx` and can be used to manage the container state.

Lifecycle commands: `$ nx {up|start|stop|restart|down|build|logs|pull}`
- `$ nx start` - start the Nuxeo container
- `$ nx stop` - stop the Nuxeo container
- `$ nx restart` - restart the Nuxeo container
- `$ nx down` - destroy the Nuxeo container
- `$ nx build` - build the Nuxeo container
- `$ nx logs` - display the Nuxeo container logs

Remove the Nuxeo container: `$ nx rm`

Rebuild the Nuxeo container with new/updated configuration: `$ nx new`

Access the Nuxeo container shell with `bash`: `$ nxbash`

Get Nuxeo logs: `$ nxl` (shortcut for `$ nx logs`)

Edit Nuxeo Environment (packages, etc): `$ nxenv`

Edit system configuration (nuxeo.conf): `$ nxconf`

**Aliases to `nuxeoctl`** (see [this page](https://doc.nuxeo.com/nxdoc/nuxeoctl-and-control-panel-usage/) for details):
- `$ nxctl-stop` stops Nuxeo
- `$ nxctl-start` starts Nuxeo
- `$ nxctl-restart` restarts Nuxeo
- `$ nxctl-mp-list` lists plugins
- `$ nxctl-showconf` outputs all the configuration paraeters and their values
- `$ nxctl-tail` is the exception to this list.? Not a `nuxeoctl` command, just tailing `server.log`.


### ElasticSearch Service

The ElasticSearch container service prefix is `es` and can be used to manage the container state.

Lifecycle commands: `$ es {start|stop|restart|down|rm|build|logs|pull}`

### Mongo Service

The Mongo container service prefix is `mongodb` and can be used to manage the container state.  The alias for the mongo client is simply `mongo`.  This alias will start a client shell from within the mongo container.

Start the mongo client: `$ mongo`

Lifecycle commands: `$ mongodb {start|stop|restart|down|rm|logs|pull}`

---

Next: [[Frequently Asked Questions|FAQ]]
