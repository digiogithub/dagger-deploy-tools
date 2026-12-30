# Node.js project builds with Dagger

This code need [Dagger Engine installed](https://docs.dagger.io/quickstart/cli/) and Docker

## Generating build files

Run in terminal, the code build will be exported to `./exported` folder

```
dagger call buildBackend --source=. export --path=./exported
```

Export build file as tgz

```
dagger call export-tgz --source=. export --path=./archive.tgz
```

## Example for deploying node backend

Please run this command in the same folder of source project

```
dagger -m github.com/digiogithub/dagger-deploy-tools/node call deploy-backend \
    --source=. --essh-config /path/esshconfig.lua \
    --aws-credentials /path/aws_credentials \
    --ssh-key /path/ssh_key \
    --hostname thehostname

```

### Number of releases kept in the server

Use `--keep-releases` to choose how many releases are kept:

```
dagger -m github.com/digiogithub/dagger-deploy-tools/node call deploy-backend \
    ... \
    --keep-releases 2
```

The value is sent as the third argument of the `deploy:extract` task, so the essh configuration has to use it:

```
capze --keep "${ESSH_TASK_ARGS_3:-5}" $ESSH_TASK_ARGS_2/extracted $ESSH_TASK_ARGS_2/deployed
```

Without the option no argument is sent and the task uses its own default.
