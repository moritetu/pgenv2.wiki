# Constructing Replication

pgenv2 helps you to construct replication environment for testing or development and so on.

## Setting up a cluster

For setting up your cluster, you can use `cluster setup` command. In the following example, a set of a primary server and a synchronous standby server is created.

```bash
pgenv cluster -D mydir setup --sync-standby standby primary
```

If setting up has done successfully, you will be able to see the following cluster status with `cluster status` command.

```bash
$ pgenv cluster -D mycluster status
[Cluster Servers]
# Primary server
primary:24312       pg_ctl: server is running (PID: 1118)

# Synchronous standby servers
standby:24313       pg_ctl: server is running (PID: 1217)

# Asynchronous standby servers

[Replication Graph]
primary -> standby 
  standby ->
```

## Starting/Stopping cluster

You can start your cluster with `cluster start` command. `start` command with `-a` option starts all instances in your cluster.

```bash
$ pgenv cluster -D mycluster start -a
```

And also stop it with `cluster stop` command. `stop` command with `-a` option stops all instances in your cluster.

```bash
$ pgenv cluster -D mycluster stop -a
```

## Attaching/Detaching nodes

After setting up your cluster, you can attach nodes to your cluster or detach nodes from it.

**Attaching nodes:**

```bash
$ pgenv cluster -D mycluster ctrl --attach --fork-off primary standby2
```

You can create a new standby node with `pg_basebackup` command , and start it.

```bash
$ pgenv cluster -D mycluster start standby2
```

Then check your cluster status.

```bash
pgenv cluster -D mycluster status
[Cluster Servers]
# Primary server
primary:24312       pg_ctl: server is running (PID: 1517)

# Synchronous standby servers
standby:24313       pg_ctl: server is running (PID: 1537)

# Asynchronous standby servers
standby2:24314      pg_ctl: server is running (PID: 1713)

[Replication Graph]
standby2 -> 
primary -> standby standby2 
  standby -> 
```

**Detaching nodes:**

Here is a example to detach standby2 node.

```bash
$ pgenv cluster -D mycluster ctrl --detach standby2
```

Then check your cluster status.

```bash
$ pgenv cluster -D mycluster status
[Cluster Servers]
# Primary server
primary:24312       pg_ctl: server is running (PID: 1517)

# Synchronous standby servers
standby:24313       pg_ctl: server is running (PID: 1537)

# Asynchronous standby servers
standby2:24314      pg_ctl: no server running

[Replication Graph]
standby2 -> 
primary -> standby 
  standby -> 
```

## Tailing logs

You can watch logs of all instances with `tail` command. This is useful for watching state of instances in your cluster.

```bash
$ pgenv cluster -D mycluster tail -f -a
```

## Cluster information

The setting about your cluster is saved under the cluster directory you specified with `-D` option.

```
# Cluster settings
export PGENV_CLUSTER_ROOT="/Users/guest/mycluster"

# Primary server
primary_server="primary"
primary_port="24312"

# Synchronous standby servers
synchronous_standby_servers=(standby)
synchronous_standby_ports=(24313)

# Asynchronous standby servers
asynchronous_standby_servers=(standby2)
asynchronous_standby_ports=(24314)

# Sync + Async standby servers
all_standby_servers=(standby standby2)
all_standby_ports=(24313 24314)

# Context when setup cluster
pg_setup_version="10.4"

# Version of pgenv
pgenv_version="pgenv2 0.1.2-beta"

# Other information
pg_start_port=24315   # Starting port number used when port number was not passed.
working_directory="/Users/guest/mycluster"    # This is the directory where you were when creating a cluster.

# Replication graph
# This information is extracted from pg_stat_replication view.
# So to analyze current exact replication state, all instances need to be started.
replication_tree["primary"]="standby"
replication_tree["standby"]=""
replication_tree["standby2"]=""
```

These settings are normally updated and stored into `cluster_config.sh` file by pgenv, so you do not need to edit them directly.

## Configuration at cluster setup

You can customize database configuration at cluster setup. By default, pgenv reads `libexec/pgenv--cluster-callback`, but you can overwrite by loading the your script which defines behaviors.

If `pgenv-cluster-callback.sh` exists on `PGENV_LOAD_PATH`, pgenv will load it after default script loaded at cluster setup.

```bash
on_primary_setup() {
  log_trace "on_primary_setup"
  cat <<EOF > "$include_file"
port = $port
EOF
}

on_primary_started() {
  log_trace "on_primary_started"
  : Do something
}

on_standby_setup() {
  log_trace "on_standby_setup"
  cat <<EOF > "$include_file"
port = $port
EOF
}

on_standby_recovery_setup() {
  log_trace "on_standby_recovery_setup"
  cat <<EOF >> "$recovery_conf"
recovery_target_timeline = 'latest'
EOF
}

on_standby_started() {
  log_trace "on_standby_started"
  : Do something
}
```