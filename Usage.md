Options and input stacks must be specified on the command line, or through environment variables:
```html
docker-maintenance [<<options>>] [--] <<stacks>>
```

## General options

| Command-line         | Environment             | Description                                                                                              | Local | Container |
| -------------------- | ----------------------- | -------------------------------------------------------------------------------------------------------- | ----- | --------- |
| `--dry`, `--dry-run` |                         | Dry run (does nothing, only logging)                                                                     | ✓     | ✓         |
| `--fork`,            |                         | Forcefully spawn a new [maintenance container](https://github.com/cav94mat/docker-maintenance/issues/6). | ✓     | ✓         |
| `--no-fork`          |                         | Suppress the automatic spawning of a new maintenance container.                                          | ✓     | ✓         |
| `--no-recurse`,      |                         | Do not recurse (default behavior).                                                                       | ✓     | ✓         |
| `--recurse`,         |                         | Recursively search for stacks in subdirectories.                                                         | ✓     | ✓         |
| `--recurse-one`,     |                         | Search for stacks in the first level of subdirectories.                                                  | ✓     | ✓         |
|                      | `$DEBUG`                | If set, enables verbose logging and debug checkpoints.                                                   | ✓     | ✓         |
|                      | `$MAINTENANCE_LOG`      | If set, enables logging to file and specifies the path to use.                                           | ✓     | ✓         |
|                      | `$MAINTENANCE_LOG_ANSI` | If set, enables logging to file (incl. ANSI escapes) and specifies the path to use.                      | ✓     | ✓         |
|                      | `$ON_SCHEDULE`          | If set, specifies the cron expression to use for scheduled maintenances.                                 |       | ✓         |
|                      | `$ON_START`             | If set, triggers the maintenance when the container is started.                                          |       | ✓         |

> ⚠ Options specified last override the behavior of preceding ones:  
>> For instance, `--fork --no-fork` results in `--no-fork` taking over.

## Workflow options
Through these options, it's possible to customize the [workflow](Home):

| Command-line            | Description                                                     |
| ----------------------- | --------------------------------------------------------------- |
| * `--run-pre <script>`  | Specify the pre-maintenance script(s).                          |
| `--no-pull`             | Disable automatic image pull/update.                            |
| `--no-sideload`         | Disable automatic image sideloading from ./docker-sideload.tar. |
| `--no-build`            | Disable automatic image re-building.'                           |
| * `--run <script>`      | Specify the maintenance script(s).                              |
| `--no-up`               | Disable automatic stack re-creation.'                           |
| * `--run-post <script>` | Specify the post-maintenance script(s).                         |
| `--clean`               | Run `docker system prune -af` at the end'                       |
| `--clean-dangling`      | Run `docker system prune -f` at the end'                        |
> \* Options `--run`, `--run-pre`, `--run-post` can be specified multiple times. 

## Tooling options
Through these options it's possible to customize the way the underlying commands are invoked.

| Environment variable | Description                                                               |
| -------------------- | ------------------------------------------------------------------------- |
| `$COMPOSE_BIN`       | Command to run for `docker-compose`.                                      |
| `$COMPOSE_FILE`      | Name of the stack file (`docker-compose.yml`).                            |
| `$DOCKER_BIN`        | Command to run for `docker`.                                              |
| `$DOCKER_SOCK`       | Path to the docker socket. If unset, it's calculated from `$DOCKER_HOST`. |