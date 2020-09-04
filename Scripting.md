You can use the `--run-pre`, `--run` and `--run-post` [options](Usage) in order to execute custom scripts respectively at the beginning, before the re-deployment, or at the end of the maintenance task of each stack.

Scripts are usually executable text files that in general follow the [template](https://github.com/cav94mat/docker-maintenance/blob/master/scripts/_template.sh). 

## Shebang
When using the containerized version of `cav94mat/docker-maintenance`, it is advisable to use the `#!/bin/dm-bash` shebang in order to prevent accidentally running the maintenance script outside the scope of a maintenance operation.

## Command line
The scripts are invoked with the path of the *docker-compose.yml* stack as the only positional argument, which is also supplied in the `$DM_STACK` variable, as described below.

## Variables
The following environment variables are set prior invoking each script:

| Variable        | Description                                                                                                                                                  |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `DM_STACK`      | The full path of the `docker-compose.yml` stack.                                                                                                             |
| `DM_STACK_DIR`  | The full path of the directory that contains the stack file.                                                                                                 |
| `DM_PULLED`     | Set to `1` if images were pulled successfully ([`--pull`](Usage)), `0` if errors occurred or empty if the task was skipped or hasn't started yet.               |
| `DM_SIDELOADED` | Set to `1` if local images were sideloaded successfully ([`--sideload`](Usage)), `0` if errors occurred or empty if the task was skipped or hasn't started yet. |
| `DM_BUILT`      | Set to `1` if local images were built successfully ([`--build`](Usage)), `0` if errors occurred or empty if the task was skipped or hasn't started yet.         |
| `DM_FORKING`    | Set to `1` if forking is requested, either manually ([`--fork`](Usage)) or automatically, `0` otherwise.                                                     |
| `DM_REDEPLOYED` | Set to `1` if the stack was re-deployed successfully ([`--up`](Usage)), `0` if errors occurred or empty if the task was skipped or hasn't started yet.          |

