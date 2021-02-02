There are several types of commands that can be used with the Docker server.  Aliases have been created to make management of the services as easy as possible.

## Stack Lifecycle
The Docker Compose stack has a lifecycle to manage the associated services.  Generically, the lifecycle follows the pattern:

build → up → (stop, start, restart) → down

Once the stack is built, it can be brought to an ‘up' state, where all services are running.  Once the stack is ‘up’, it can be ‘stop’ped, ‘start’ed, or ‘restart’ed.  If you want to remove your services, you can use the ‘down’ command.  Additional services, such as ‘logs’ can be used to view the service logs.

The stack is configured so that all services will be restarted on reboot.